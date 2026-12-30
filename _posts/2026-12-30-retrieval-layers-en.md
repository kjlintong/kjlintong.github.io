---
layout: post
title: "Retrieval Layers: RAG Without Putting Retrieved Text in the Context"
title_en: "Retrieval Layers: RAG Without Putting Retrieved Text in the Context"
subtitle: A trainable sparse cross-attention layer inside the LLM queries a pre-encoded KV bank
subtitle_en: "A trainable sparse cross-attention layer inside the LLM queries a pre-encoded KV bank"
description: "Retrieval Layers (arXiv:2612.44477), by Columbia PhD student Rohun Agrawal with advisors Micah Goldblum and Pavel Izmailov, inserts a trainable sparse cross-attention layer into the LLM that queries a pre-encoded document KV bank during generation. Multi-hop QA accuracy 70.49% vs 63.41% for RAG@20, with 3.29x lower TTFT; ablations show the gain comes from end-to-end retrieval training."
date: 2026-12-30
author: Ryan
permalink: /blog/retrieval-layers-en/
lang_pair: /blog/retrieval-layers/
catalog: true
categories:
  - Tech
  - RAG
tags:
  - RAG
  - Retrieval Layers
  - ReLay-LM
  - sparse attention
  - KV bank
  - end-to-end retrieval
---

![Retrieval Layers: retrieved text stays out of the context; the layer queries a KV bank](/img/retrieval-layers-cover.webp)

Standard RAG concatenates retrieved documents into the context before generation, which ties recall to prefill cost. Retrieval Layers (arXiv:2612.44477, Dec 28, 2026), by Columbia PhD student Rohun Agrawal with his advisors, Columbia assistant professor Micah Goldblum and NYU assistant professor Pavel Izmailov, and co-authors, proposes a different shape: a trainable sparse cross-attention layer inside the LLM that queries a pre-encoded document KV bank during generation. Retrieved text never enters the context. This post walks through the mechanism, the controlled comparisons, and the engineering costs.

## Mechanism

Offline, a bidirectional encoder maps every corpus token to a hidden state and projects it into a key and a value; concatenated, these form a KV bank computed once and reused across queries. Online, a Retrieval Layer inserted into the LLM runs top-k sparse cross-attention over the bank and adds the result back to the residual stream. Retrieval happens at every decoding step, so evidence for the next hop can be pulled in using tokens generated for the current one. The top-k search can be exact or use CAGRA, a GPU approximate nearest-neighbor method.

The experimental setup: Qwen3-4B as the base model, the retrieval layer after the 35th self-attention layer, 4 query heads, 1 KV head, 1024-dimensional keys and values; the document encoder initializes from Qwen3-Embedding-0.6B.

The training difference matters most. In standard RAG the retriever and generator are trained separately, because the generation loss cannot flow back through discrete text pasted into the context. Here the top-k selection is discrete, but attention weights and the selected KV entries are differentiable, so gradients reach the document encoder. SFT adds a document-access loss that pushes attention mass onto labeled positive documents; RL then optimizes retrieval and generation jointly against answer correctness. The SFT data totals 801M tokens of reasoning traces and 5.09B tokens of documents, plus synthetic multi-hop questions built from DBpedia relation chains.

## Controlled results

Multi-hop QA (average over HotpotQA, MuSiQue, and 2WikiMultihopQA validation sets), against a RAG baseline with the same base model and the same post-training data:

| Method | Accuracy | Per-query TTFT | Decode throughput |
|---|---|---|---|
| RAG@20 | 63.41% | baseline | baseline |
| ReLay-LM | 70.49% | 3.29x lower | 8.8% lower |

The ablation is the informative part. After SFT and before RL, ReLay-LM scores 44.70%, below RAG@20's 54.04%; RL flips the ranking. Freezing the encoder during RL leaves the training reward 13.11% lower than end-to-end training, and attention mass on positive documents 6.59% lower. The gain comes from the retriever being shaped directly by the generation objective.

On long context, RULER needle-in-a-haystack at 32M tokens reaches 95.83% with exact search and 92.71% with CAGRA on two H100 GPUs, while full-context Qwen3-4B runs out of memory beyond 1M tokens — each evidence token stores one key/value pair instead of one per layer. On BEAM information extraction at 1M tokens, ReLay-LM beats the strongest baseline, MSA-4B with its retrieval harness, by 11.43 percentage points at 34% lower end-to-end latency.

## How it differs

| Dimension | Standard RAG | Long context | Retrieval Layers |
|---|---|---|---|
| How evidence enters | Text in context | Full prefill | Latent top-k lookup |
| Retriever training | Separate from generator | No retriever | End-to-end with the LLM |
| Online cost | Prefill grows with retrieval | Prefill grows with corpus | Question-only prefill, per-token lookup |
| Evidence storage | Vector index | KV cache per layer | Single-layer KV bank |
| Citations / ACL / deletion | Mature at pipeline level | N/A | Not addressed in the paper |

## Assessment

Retrieval Layers moves cost from online prefill to offline encoding, bank storage, and model coupling. Because the encoder and LLM are jointly trained, upgrading either may force a full bank recompute. Citation display, permission filtering, and document deletion under latent retrieval have no design in the paper. And the training data scale puts full reproduction out of reach for small teams; using the released checkpoint is the realistic path.

It will not replace mature RAG pipelines soon. What it does is remove a long-standing default assumption — that retrieval and generation are two separate systems. If retrieval layers ship inside base models, the RAG application layer gets redrawn.

## Reproducing it

```bash
git clone https://github.com/rohunagrawal/retrieval-layers
cd retrieval-layers
uv sync
uv run python -m inference \
  --documents inference/examples/documents.jsonl \
  --question "Where is the River Archive located?"
```

A CUDA GPU is required. The checkpoint is ragrawal36/relay-lm on Hugging Face (100k SFT steps + 300 RL steps) and depends on encoder.safetensors, meta.json, and the project's vLLM plugin.

Source: Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention, arXiv:2612.44477 (2026-12-28). All numbers are author-reported; no independent reproduction yet.
