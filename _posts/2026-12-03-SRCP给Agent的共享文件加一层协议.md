---
layout: post
title: "SRCP：给 Agent 的共享文件加一层协议"
title_en: "SRCP: A Coordination Protocol for Shared Agent Resources"
subtitle: 不造新数据库、不做万能合并器，只补一层薄薄的契约——把版本、租约、条件写、冲突和审计放到一个所有 Agent 都能用的地方
subtitle_en: "No new database, no universal merger — just a thin contract layer for versions, leases, conditional writes, conflicts and audit"
description: "接上一篇，讲我们自己做的方案 SRCP：为什么把并发语义集中在一个协调器、后端退化成原子容器；双计数器 fencing、校验顺序、版本向量、审计幂等这几个机制背后的取舍；能力层怎么把合规负担变成能力入口；磁盘权威怎么消除影子副本。最后给出 122 项测试和 100 轮并发实验的结果，以及这套设计不适用的地方。"
date: 2026-12-03
author: Ryan
permalink: /blog/srcp-shared-resource-coordination/
lang_pair: /blog/srcp-shared-resource-coordination-en/
catalog: true
categories:
  - 技术
  - 项目
tags:
  - Agent
  - SRCP
  - 并发控制
  - MCP
  - 一致性协议
  - fencing
  - 开源
---

上一篇留了个头，说我们试着填中间那块空白。这篇讲这个东西：[SRCP](https://github.com/kjlintong/srcp)，一个开源的共享资源协调协议和参考实现。

一句话概括它想做的事：让"声明 → 租约 → 读视图 → 条件写 → 冲突裁决 → 审计"这一串，在异构 Agent 之间**可验证、可降级、可换后端**。

## 架构：并发语义只在一处实现

整个东西分六层，但真正的设计决定只有一个：**并发语义只在一处实现**。

![SRCP 的六层结构](/img/posts/2026-12-03-agent-file-consistency/srcp-architecture.svg)

所有版本、租约、冲突判断集中在 L2 的协调器里。L1 的三个后端只是 `load → 修改 → save` 的原子容器，代码各四十行左右。**L2 是唯一理解"谁先读、谁先写、版本怎么比、冲突怎么算"的地方**，其余各层都不碰这件事。

这个分法的好处是写测试的时候才真正体会到的。同一套 21 个一致性场景，三个后端各跑一遍，输出必须逐项相同。哪个后端偷偷改了语义，parity 测试当场挂。以前靠脑子保证"行为一致"，现在靠断言。

代价也认：**单 JSON blob 的状态存储，细粒度查询和高吞吐就没了**。我的判断是 Agent 场景里这个代价可以接受，真到了高吞吐的地步，把这层换成分表后端就行，协议语义不用动。

## 几个机制，和踩过的坑

### 两个计数器，一个都不能省

fencing 上一篇讲过，就是发单调递增的号码牌，资源只认最大的。听着简单，实现里有个坑。

一开始我想的是，从"已接受的最大 token"生成新 token 不就行了？后来发现完全不行——**两个并发租约会读到同一个最大值，拿到一模一样的 token，fencing 当场失效**，整道防线等于没有。

![两个计数器的对比](/img/posts/2026-12-03-agent-file-consistency/fencing-two-counters.svg)

所以最后是两个数：`token_counter` 每次发租约就 +1，只增不减；`high_water` 是资源侧记住的"已接受的最大 token"，**只在成功提交时推进**。写的时候校验 `token > high_water`，通过了才提交，然后 `high_water = token`。

后来实测发现：98% 的并发异常是在这道门被拦下来的。要是 token 从高水位生成，这 98 次就都漏过去了。

### 让僵尸写者尽早被挡住

一次写请求的校验顺序是钉死的：

```
ACL → schema → lease 存在/归属/过期 → fence → 策略权限 → CAS → 提交
```

![写请求的校验顺序](/img/posts/2026-12-03-agent-file-consistency/write-validation-order.svg)

**fence 排在 CAS 前面**，所以并发里旧写者通常拿到的是 `FENCE_REJECTED`，不是 `CONFLICT`。把 fence 放前面，是为了让僵尸写者尽早被挡住，不用进昂贵的冲突处理。客户端那边我把所有非 `COMMITTED` 的结果都一样处理：重拿租约、重读、重试，不去区分是被 fence 拒了还是 CAS 冲突了，区分了反而容易写错。

### generation 和版本向量，回答的是两个问题

这两个我一开始老搞混，后来按"回答什么"来记就清楚了。**generation 回答"你改的是不是最新版"**，单调递增整数，CAS 只看它。**版本向量回答"这两份修改谁先谁后、字段来自谁"**，是 `{principal: counter}` 的映射，merge 时用来判断字段来源。

merge 只在字段不重叠时合。**同字段被两方独立改写，就升级成 `semantic-conflict`，交给 owner**。这条线我不想放开，自动裁决的口子一开就不好收。

### 幂等缓存里一个反直觉的取舍

审计是 append-only 的 SHA-256 hash chain，从头重算就能检出任何增删改。被拒绝的写也留痕，错误码写进证据。

幂等缓存有个容易忽略的地方：**只缓存 `COMMITTED`，不缓存 `CONFLICT`**。要是把冲突结果也缓存了，客户端重试时会永远拿到那份旧冲突，收敛不了。这个问题是写完测试撞见才反应过来的。

## 能力层：把合规负担变成能力入口

协议内核设计得再对，如果要求 Agent 每次写都自己编排"拿租约 → 读 → 条件写 → 处理冲突"四步，每次都要多做好几步，收益却不一定碰得到。这样的协议推广起来很困难。

所以 L5 把这几步打包成一次调用：**共享记忆**做成 `memory_commit`/`memory_recall`，开工前查一下别人踩过的坑；**任务认领**做成 `plan_claim`/`plan_complete`/`plan_status`，原子认领，杜绝两人抢同一个任务；**安全编辑**做成 `file_edit`/`file_read`，一次调用走完租约、读、条件写、重试。

**所有能力都复用 L2 的协调器，没重造锁或版本逻辑**。职责划得很清：协调器只做纯 CAS 和冲突检测，能力层负责语义变换和冲突重试。

这条线是踩坑踩出来的。开发的时候我让能力层和协调器各做了一次合并，结果 `json_merge` 第二次写被误判成语义冲突——两处都觉得自己没问题，合在一起就错了。修法是资源统一声明 `abort`（纯 CAS），变换全交给能力层。还有一次是 `memory_commit` 在并发下旧 token 被 fence 拒了就直接丢写，20 线程丢 2 条，改成重试重读才对。这两件事现在都固化成测试了。

推广上我的判断没变：**统一协议靠自愿和共识，一家一家适配 N 个 Agent 这条路走不通**。给 Claude Code 挂 `PreToolUse` hook 强制拦截确实做得到，但那是某个团队内部的 SLA，不该写进协议——某个 runtime 的扩展点会随工具演进变化，固化进标准很快就不适用。我们提供的 `AGENTS.md` 只是告诉 Agent"什么时候用哪个能力对自己有好处"。

## 磁盘权威：消除影子副本

上一篇说的影子副本——协议里一份、磁盘上一份——是最隐蔽的坑。L6 的解法我想了很久，最后定下来：**磁盘文件才是内容权威，SRCP 只存元数据和内容哈希**。

具体是这么做的。`file_bind` 把资源映射到工作区里的真实文件，文件当前字节当第 0 版的种子，不丢已有内容。协议写通过提交钩子，**在状态事务锁内用临时文件加 fsync 加 `os.replace` 落盘**，元数据和文件不可能分歧。read 和 write 都会比磁盘 hash 与记录 hash，有人绕过协议直接改盘，就返回 `AUTHORITY_CONFLICT`。

这里最要紧的一条是**绝不静默覆盖**。绕过协议改了盘，我宁可报错、宁可让人手工采纳，也不能让系统会悄悄把人的改动盖掉。采纳是 owner 用 `file_adopt` 做的，作为新版本纳入审计后恢复同步；限定 owner 也是这个道理——不能让 writer 拿它当绕过冲突策略的后门。路径方面用 realpath 加 commonpath 校验，`../` 穿越和符号链接逃逸一律拒绝。

跑通的流程是：绑定 → 协议编辑落盘 → 有人直接改盘被检测且文件没被覆盖 → owner 采纳后恢复同步。每一步都在审计链上。

## 实测结果

测试三层，共 122 项全过（协议 72 + 能力层 24 + 磁盘权威 26），三后端逐项一致。

100 轮双写者竞争的结果：

| 指标 | 无协议基线 | SRCP |
|---|---:|---:|
| 静默丢失更新 | 100 | 0 |
| 显式检测到的冲突 | 0 | 2（CAS 层） |
| 旧写者被 fence 拒绝 | 不适用 | 98 |
| 双方更新最终都保留 | 0 轮 | 100 轮 |
| 审计链有效 | 不适用 | 100 轮 |

**98% 的异常表现为 `FENCE_REJECTED`，只有 2% 走到 `CONFLICT`**。这个数字印证了前面那个"两个计数器必须分离"的判断：如果 token 从高水位生成，这 98 道门会集体失效，基准里的"0 次丢失"就不成立了。

性能也测了，结论有点反直觉。MCP stdio 往返约 0.075ms，基本免费；协调器一次完整写约 68ms，是固定的事务开销，不是审计链增长造成的——600 条事件只有 1.1 倍增长。拿它跟裸文件的 0.1ms 比不公平，裸文件快是因为它什么都不保证。相对秒级的 LLM 推理，这点开销不算什么，所以我没有为它改架构。

## 边界：选了什么，放弃了什么

先说几个明确不做的事。**不造新数据库**，现成的够用；**不造新的 Agent 通信底座**，MCP tool 和 A2A artifact 承载得了；**不做万能合并器**，语义事实交给算法静默裁决我不放心；身份体系 v0.1 只定 principal 语法和凭证扩展点；也不假设物理时钟同步，一致性靠 generation、版本向量和 fencing token。锁、事务、MVCC、CRDT 都成熟得不能再成熟，SRCP 只是把它们串起来的那层契约。

具体的取舍列在下面：

| 选了 | 放弃 | 理由 |
|---|---|---|
| 单 JSON blob + SQLite WAL | 细粒度查询、高吞吐 | 后端薄，语义可逐字节比对 |
| 薄协议（版本/租约/CAS/冲突/审计） | CRDT、2PC | 重造数据库必死 |
| principal 字符串 + ACL 钩子 | 真密码学认证 | 留扩展点，不重造 IAM |
| 跨资源事务仅接口骨架 | 分布式原子性 | 不重复 etcd/Postgres 的工作 |
| 语义冲突升级 owner | 自动合并的便利 | LWW 会掩盖真实冲突 |
| 策略覆盖仅 owner 可改 | writer 自由协商 | 防止 writer 用 lww 绕过 abort |
| Git 后端 state.json 权威 + commit 作历史 | 纯内容寻址 | 三后端行为必须一致 |
| 手写 stdio JSON-RPC | 官方 SDK 特性 | 零新增依赖，现成环境就能跑 |
| 一套场景 × 三后端 | 后端特有测试 | 换来 parity 证明 |

v0.1 不承诺的东西也写明白：**跨资源事务不承诺分布式原子性**；principal 不是完整认证体系；`merge` 只处理 JSON 对象字段级合并，同字段冲突必须人工裁决；单 JSON blob 不适合高频热数据；不承诺跨 Agent read-your-writes，也不承诺全局顺序；磁盘权威需要显式绑定，采纳外部改动是 owner 权限；能力层的记忆是 append-only 事实日志，规模大了得外接检索索引。

## 一点感受

做完这个项目，我的感觉是锁、事务、CAS、fencing 这些机制本身都不是新东西，区别在于有没有一个所有 Agent 都能碰到的地方把它们放进去。SRCP 就是把它们集中到中立的控制面，再用能力层包成一次调用。协议只认 JSON 契约，不依赖具体 Agent 或 runtime 的内部接口。

项目开源在 [github.com/kjlintong/srcp](https://github.com/kjlintong/srcp)，Apache-2.0，规范、代码、测试和数据都在里面。欢迎交流。

## 附：最小可运行示例

声明资源 → 两个 Agent 各拿租约、读、条件写 → 冲突显式化 → 重读重试 → 审计链校验。装好依赖就能跑（`pip install jsonschema`，源码在仓库 `src/` 目录）。

```python
"""
SRCP 最小示例:两个 Agent 并发写同一资源,冲突显式化后重试,审计链有效。
运行前: pip install jsonschema
在仓库根目录运行: PYTHONPATH=src python3 srcp_min_demo.py
"""
from srcp import Coordinator
from srcp.backends import MemoryBackend

c = Coordinator(MemoryBackend())
c.declare_resource({
    "resource_id": "shared/plan.md",
    "content_type": "text/plain",
    "writers": ["agent:*"],
})

def write_as(who, content, expected_gen):
    lease = c.acquire_lease("shared/plan.md", who)
    return c.write({
        "resource_id": "shared/plan.md",
        "principal": who,
        "lease_id": lease.lease_id,
        "expected_generation": expected_gen,
        "content": content,
    })

view = c.read("shared/plan.md", "agent:alice@x")
r1 = write_as("agent:alice@x", "Alice 的计划", view.generation)
r2 = write_as("agent:bob@x", "Bob 的计划", view.generation)   # 同一版 -> 冲突
print("Alice 写入:", r1.status)
print("Bob 写入:", r2.status, "| 冲突:", r2.conflict["class"] if r2.conflict else None)

fresh = c.read("shared/plan.md", "agent:bob@x")
r3 = write_as("agent:bob@x", fresh.content + "\nBob 的补充", fresh.generation)
print("Bob 重试:", r3.status, "| 最终版本:", r3.generation)
print("最终内容:", repr(c.read("shared/plan.md", "agent:bob@x").content))
print("审计链有效:", c.verify_audit()[0])
```

上一篇：[Agent 写文件这件事，比我想的麻烦](/blog/agent-file-consistency-landscape/)。
