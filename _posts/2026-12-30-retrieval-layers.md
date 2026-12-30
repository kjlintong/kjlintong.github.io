---
layout: post
title: "RAG 的检索结果，为什么一定要拼进上下文？"
title_en: "Why Must Retrieved Text Go Into the Context?"
subtitle: Retrieval Layers 把检索层插进模型内部，文本不进上下文
subtitle_en: "Retrieval Layers moves retrieval inside the model; retrieved text never enters the context"
description: "哥伦比亚大学博士生 Rohun Agrawal 与导师 Micah Goldblum、Pavel Izmailov 等人的论文 Retrieval Layers（arXiv:2612.44477）在 LLM 内部插入可训练的稀疏交叉注意力层，生成时直接查询预编码的文档 KV bank。多跳问答 70.49% 对 RAG@20 的 63.41%，首 token 延迟低 3.29 倍；消融显示增益来自检索器可被生成目标端到端塑形。"
date: 2026-12-30
author: Ryan
permalink: /blog/retrieval-layers/
lang_pair: /blog/retrieval-layers-en/
catalog: true
categories:
  - 技术
  - RAG
tags:
  - RAG
  - Retrieval Layers
  - ReLay-LM
  - 稀疏注意力
  - KV bank
  - 端到端检索
---

![Retrieval Layers：文档不再拼进上下文，检索层直接查询 KV bank](/img/retrieval-layers-cover.webp)

标准 RAG 把检索到的文档拼进上下文再生成，召回和 prefill 成本被绑在一起。2026 年 12 月 28 日，哥伦比亚大学博士生 Rohun Agrawal 与他的两位导师（哥伦比亚大学助理教授 Micah Goldblum、纽约大学助理教授 Pavel Izmailov）等人的论文 Retrieval Layers（arXiv:2612.44477）提出另一种形态：在 LLM 内部插入一层可训练的稀疏交叉注意力，生成时直接查询预先编码好的文档 KV bank，检索文本不进上下文。本文梳理其机制、对照实验与工程代价。

## 机制

离线阶段，双向编码器把语料中每个 token 编码为隐藏状态并投影为 key/value，拼成 KV bank，计算一次、跨查询复用。在线阶段，插入 LLM 的 Retrieval Layer 以 top-k 稀疏交叉注意力查询 bank，结果加回残差流；每个解码步都检索一次，多跳证据可随生成逐步引入。top-k 搜索可用精确计算或 GPU 近似最近邻 CAGRA。

实验配置：基座 Qwen3-4B，检索层位于第 35 个自注意力层之后，4 个 query head、1 个 KV head，key/value 维度 1024；文档编码器初始化自 Qwen3-Embedding-0.6B。

训练上，top-k 选择虽为离散操作，注意力权重与被选 KV 条目可微，生成损失的梯度可传回文档编码器。SFT 阶段加入 document-access loss 鼓励注意力落在正例文档上，随后以答案正确性为奖励做 RL，检索与生成联合优化。SFT 数据包含 8.01 亿 token 推理轨迹与 50.9 亿 token 文档，另有基于 DBpedia 关系链合成的多跳问题。

## 对照实验

多跳问答（HotpotQA、MuSiQue、2WikiMultihopQA 验证集平均），基线为同基座、同后训练数据的 RAG：

| 方法 | 准确率 | 每查询 TTFT | 解码吞吐 |
|---|---|---|---|
| RAG@20 | 63.41% | 基准 | 基准 |
| ReLay-LM | 70.49% | 低 3.29 倍 | 低 8.8% |

消融显示增益主要来自端到端联训：SFT 后、RL 前 ReLay-LM 为 44.70%，低于 RAG@20 的 54.04%，RL 后反超；冻结编码器做 RL，训练奖励比联训低 13.11%，正例文档注意力质量低 6.59%。

长上下文方面，RULER 大海捞针在 3200 万 token 时精确搜索准确率 95.83%、CAGRA 92.71%（两张 H100）；全上下文 Qwen3-4B 超过 100 万 token 显存不足。原因是每个证据 token 只存一份 key/value，而非每层一份。BEAM 信息抽取 100 万 token 时，ReLay-LM 准确率比最强基线 MSA-4B（带检索 harness）高 11.43 个百分点，端到端延迟低 34%。

## 与现有方案的差别

| 维度 | 标准 RAG | 长上下文 | Retrieval Layers |
|---|---|---|---|
| 证据进入方式 | 文本拼入上下文 | 全文 prefill | 隐空间 top-k 查询 |
| 检索器训练 | 与生成模型独立 | 无检索器 | 与 LLM 端到端联训 |
| 在线成本 | prefill 随检索量涨 | prefill 随全文涨 | 只 prefill 问题，解码多一次查询 |
| 证据存储 | 向量索引 | 每层 KV cache | 单层 KV bank |
| 出处/权限/删除 | 管线层成熟 | 不适用 | 论文未展开，需重新设计 |

## 判断

Retrieval Layers 把成本从在线 prefill 转移到离线编码、bank 存储与模型耦合：编码器与 LLM 联训意味着任一升级都可能要求重算 bank；隐空间检索下的出处展示、权限过滤、文档删除在论文中没有方案；完整训练数据规模（亿级 token）也超出小团队复现范围，现实路径是使用作者发布的 checkpoint。

短期看它不会替代成熟的 RAG 管线；长期看，它拆掉了「检索与生成是两个独立系统」这个默认前提。若检索层随基座模型一起发布，RAG 应用层的分工会随之变化。

## 复现入口

```bash
git clone https://github.com/rohunagrawal/retrieval-layers
cd retrieval-layers
uv sync
uv run python -m inference \
  --documents inference/examples/documents.jsonl \
  --question "Where is the River Archive located?"
```

需要 CUDA GPU；checkpoint 为 Hugging Face 上的 ragrawal36/relay-lm（10 万步 SFT + 300 步 RL），依赖 encoder.safetensors、meta.json 与项目自带 vLLM 插件。

来源：Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention，arXiv:2612.44477（2026-12-28）。文中数字为论文作者自测，尚无独立复现。
