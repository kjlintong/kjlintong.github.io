---
layout: post
title: "SRCP: A Coordination Protocol for Shared Agent Resources"
title_zh: "SRCP：给 Agent 的共享文件加一层协议"
subtitle: "No new database, no universal merger — just a thin contract layer for versions, leases, conditional writes, conflicts and audit"
subtitle_zh: "不造新数据库、不做万能合并器，只补一层薄薄的契约——把版本、租约、条件写、冲突和审计放到一个所有 Agent 都能用的地方"
description: "This is the follow-up to the previous post, describing SRCP, our own protocol. It covers why concurrency semantics live in one coordinator and the backends are reduced to atomic containers; the trade-offs behind two-counter fencing, validation order, version vectors and audit idempotency; how the capability layer turns compliance work into useful capabilities; and how disk authority removes shadow copies. It ends with 122 tests, 100 rounds of concurrent writes, and the cases where this design does not apply."
date: 2026-12-03
author: Ryan
permalink: /blog/srcp-shared-resource-coordination-en/
lang: en
lang_pair: /blog/srcp-shared-resource-coordination/
catalog: true
categories:
  - Tech
  - Project
tags:
  - Agent
  - SRCP
  - Concurrency Control
  - MCP
  - Consistency Protocol
  - fencing
  - Open Source
---

The last post left the problem open and said we were trying to fill that gap. This one is about the result: [SRCP](https://github.com/kjlintong/srcp), an open-source coordination protocol for shared resources, with a reference implementation.

What it tries to do, in one sentence: make the sequence of declare, lease, read view, conditional write, conflict adjudication and audit **verifiable, degradable and backend-swappable** across heterogeneous agents.

## Architecture: concurrency semantics live in one place

The system has six layers, but there is really only one design decision: **concurrency semantics are implemented in a single place**.

![The six layers of SRCP](/img/posts/2026-12-03-agent-file-consistency/srcp-architecture-en.svg)

Versions, leases and conflict decisions all live in the L2 coordinator. The three L1 backends are just atomic containers doing `load → modify → save`, about forty lines of code each. **L2 is the only place that understands who read first, who wrote first, how versions compare and when something counts as a conflict**; no other layer touches that.

The benefit only became clear when we wrote the tests. The same set of 21 consistency scenarios runs against each of the three backends, and the outputs have to match item by item. If a backend quietly changes the semantics, the parity test fails. We used to rely on thinking carefully about consistent behavior; now we rely on assertions.

There is a cost, and I accept it: **a single JSON blob for state gives up fine-grained queries and high throughput**. My judgment is that this is acceptable for agent workloads. If throughput really becomes a problem, that layer can be replaced with a table-based backend without changing the protocol semantics.

## A few mechanisms, and the mistakes behind them

### Two counters, and neither can go

Fencing was covered in the last post: hand out monotonically increasing tickets, and the resource only accepts the largest one. It sounds simple, but there is a trap in the implementation.

My first idea was to generate each new token from the largest token accepted so far. That does not work at all — **two concurrent lease requests can read the same maximum and receive identical tokens, at which point fencing stops doing anything**.

![Comparing the two counters](/img/posts/2026-12-03-agent-file-consistency/fencing-two-counters-en.svg)

So there are two numbers. `token_counter` increments on every lease grant and only goes up. `high_water` is the largest token the resource has accepted, and **it advances only on a successful commit**. On write, the check is `token > high_water`; if it passes, the write commits and `high_water = token`.

In testing, 98% of the concurrency anomalies were stopped at this gate. If tokens were generated from the high-water mark, all 98 would have gone through.

### Stopping stale writers early

The validation order for a write request is fixed:

```
ACL → schema → lease existence/ownership/expiry → fence → policy permission → CAS → commit
```

![The validation order of a write request](/img/posts/2026-12-03-agent-file-consistency/write-validation-order-en.svg)

**Fence comes before CAS**, so under contention an old writer usually gets `FENCE_REJECTED` rather than `CONFLICT`. The reason for putting fence first is to stop stale writers as early as possible, before they enter the more expensive conflict handling. On the client side I treat every result other than `COMMITTED` the same way: take a fresh lease, reread, retry. I don't distinguish between a fence rejection and a CAS conflict, because making that distinction is easy to get wrong.

### Generation and version vectors answer two different questions

I kept mixing these two up at first. The way I keep them straight now is by what each one answers. **Generation answers "are you editing the latest version"**; it is a monotonically increasing integer, and CAS only looks at it. **A version vector answers "which of these two changes came first, and which principal a field came from"**; it is a `{principal: counter}` map used during merge to identify field provenance.

Merge only combines non-overlapping fields. **If the same field is changed independently by two parties, it escalates to `semantic-conflict` and goes to the owner**. I don't want to open that up. Once an algorithm is allowed to decide semantic conflicts automatically, it is hard to rein in.

### A counterintuitive choice in the idempotency cache

Auditing is an append-only SHA-256 hash chain; recomputing it from the start detects any addition, deletion or modification. Rejected writes are recorded too, with the error code in the evidence.

One easy-to-miss detail in the idempotency cache: **cache only `COMMITTED`, never `CONFLICT`**. If conflict results are cached, a retrying client keeps receiving the same stale conflict and never converges. I only realized this after the tests ran into it.

## The capability layer: making compliance useful

However sound the protocol core is, if every write requires the agent to orchestrate four steps on its own — take a lease, read, conditional write, handle conflicts — that is several extra steps each time for a benefit it may never see. A protocol like that is hard to get adopted.

So L5 packages those steps into single calls. **Shared memory** becomes `memory_commit` and `memory_recall`, so an agent can check what others have already run into before starting work. **Task claims** become `plan_claim`, `plan_complete` and `plan_status`, with atomic claims so two agents cannot take the same task. **Safe editing** becomes `file_edit` and `file_read`, covering lease, read, conditional write and retry in one call.

**Every capability reuses the L2 coordinator; no locking or version logic is reimplemented.** The division of responsibility is deliberate: the coordinator does pure CAS and conflict detection, while the capability layer handles semantic transformation and conflict retries.

This came out of mistakes made during development. At one point both the capability layer and the coordinator performed a merge, and `json_merge` was misclassified as a semantic conflict on the second write — each half looked correct on its own; together they were wrong. The fix was to declare all resources as `abort` (pure CAS) and leave transformation entirely to the capability layer. On another occasion `memory_commit` dropped writes when an old token was rejected by the fence: two writes lost out of twenty threads. Retrying with a fresh lease and reread fixed it. Both are now covered by tests.

My view on adoption hasn't changed: **a shared protocol has to be voluntary and agreed on. Adapting it agent by agent does not scale.** You can attach a `PreToolUse` hook to Claude Code to force interception, but that is a team-level SLA, not something to write into the protocol — a runtime's extension points change as the tool evolves, and baking them into a standard ages quickly. The `AGENTS.md` we ship only tells agents when using a capability is in their own interest.

## Disk authority: removing shadow copies

The shadow-copy problem from the last post — one copy inside the protocol and another on disk — is the subtlest trap. I spent a while on the L6 design and finally settled on this: **the file on disk is the content authority; SRCP stores only metadata and a content hash**.

Here is how it works. `file_bind` maps a resource to a real file in the workspace and uses the file's current bytes as the seed for version 0, so nothing already there is discarded. Protocol writes go through a commit hook that writes to disk **inside the state transaction lock, using a temporary file plus fsync plus `os.replace`**; metadata and file cannot drift apart. Both read and write compare the disk hash against the recorded hash, and if someone bypasses the protocol and edits the file directly, the result is `AUTHORITY_CONFLICT`.

The most important rule here is **never to overwrite silently**. If someone changed the file outside the protocol, I would rather return an error and have a human adopt the change than let the system quietly erase it. Adoption is done by the owner with `file_adopt`: the external change becomes a new version, goes into the audit log, and the two sides are back in sync. Restricting it to the owner matters for the same reason — a writer must not be able to use it as a back door around the conflict policy. Paths are checked with `realpath` and `commonpath`; `../` traversal and symlink escapes are rejected.

The flow that works is: bind, edit through the protocol, detect a direct disk edit without overwriting the file, then have the owner adopt it to resynchronize. Every step goes on the audit chain.

## Results

There are three layers of tests, 122 in all (72 protocol, 24 capability layer, 26 disk authority), all passing, with the three backends matching item by item.

Results from 100 rounds of two-writer contention:

| Metric | No-protocol baseline | SRCP |
|---|---:|---:|
| Silent lost updates | 100 | 0 |
| Conflicts detected explicitly | 0 | 2 (CAS layer) |
| Old writers rejected by fence | n/a | 98 |
| Rounds where both updates survived | 0 | 100 |
| Audit chain valid | n/a | 100 |

**98% of the anomalies show up as `FENCE_REJECTED`, and only 2% reach `CONFLICT`.** That number confirms the earlier point about keeping the two counters separate: if tokens were generated from the high-water mark, all 98 of those gates would fail together, and the zero-loss result in the benchmark would not hold.

I measured performance too, and the result was not what I expected. An MCP stdio round trip is about 0.075 ms, effectively free. A full coordinator write is about 68 ms, a fixed transaction cost rather than something caused by audit-chain growth — 600 events only produce a 1.1x increase. Comparing that with a raw file's 0.1 ms isn't fair: the raw file is fast because it guarantees nothing. Against LLM inference measured in seconds, that overhead is small, so I didn't change the architecture for it.

## Limits: what I chose and what I gave up

First, a few things I explicitly did not do. **No new database** — the existing ones are good enough. **No new agent communication substrate** — MCP tools and A2A artifacts carry what is needed. **No universal merger** — I am not comfortable letting an algorithm silently decide semantic facts. Identity in v0.1 only defines principal syntax and a credential extension point. There is no assumption of synchronized physical clocks; consistency comes from generation numbers, version vectors and fencing tokens. Locks, transactions, MVCC and CRDTs are all long-established. SRCP is just the contract layer that strings them together.

The specific trade-offs:

| Chosen | Given up | Reason |
|---|---|---|
| Single JSON blob + SQLite WAL | Fine-grained queries, high throughput | Thin backend, semantics can be compared byte for byte |
| Thin protocol (version/lease/CAS/conflict/audit) | CRDT, 2PC | Rebuilding a database is a losing game |
| Principal string + ACL hook | Real cryptographic authentication | Leave an extension point, don't rebuild IAM |
| Cross-resource transactions as an interface skeleton only | Distributed atomicity | No need to redo etcd/Postgres |
| Semantic conflicts escalated to owner | Convenience of automatic merging | LWW hides real conflicts |
| Policy overrides changeable only by owner | Free negotiation by writers | Stops writers bypassing abort with lww |
| Git backend: state.json authoritative, commit as history | Pure content addressing | All three backends must behave identically |
| Hand-written stdio JSON-RPC | Features of the official SDK | Zero new dependencies, runs in existing environments |
| One scenario set × three backends | Backend-specific tests | Buys parity evidence |

What v0.1 does not promise is stated just as plainly: **cross-resource transactions do not promise distributed atomicity**; a principal is not a full authentication system; `merge` only handles field-level merging of JSON objects, and same-field conflicts require a human decision; a single JSON blob is not suited to high-frequency hot data; there is no promise of cross-agent read-your-writes or a global order; disk authority requires explicit binding, and adopting outside changes is an owner-only operation; capability-layer memory is an append-only fact log and will need an external search index as it grows.

## A few notes at the end

Having finished this, my sense is that locks, transactions, CAS and fencing are not new mechanisms. What matters is whether there is a place every agent can reach where they are actually applied. SRCP puts them in a neutral control plane and wraps them into single calls through the capability layer. The protocol only speaks JSON and does not depend on the internals of any particular agent or runtime.

The project is open source at [github.com/kjlintong/srcp](https://github.com/kjlintong/srcp), Apache-2.0, with the spec, code, tests and data all there. Feedback is welcome.

## Appendix: a minimal runnable example

Declare a resource → two agents each take a lease, read and write conditionally → the conflict becomes explicit → reread and retry → verify the audit chain. Once dependencies are installed it runs as is (`pip install jsonschema`; source is in the repository's `src/` directory).

```python
"""
SRCP minimal example: two agents write the same resource concurrently,
the conflict is made explicit and retried, and the audit chain verifies.
Before running: pip install jsonschema
From the repo root: PYTHONPATH=src python3 srcp_min_demo.py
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
r1 = write_as("agent:alice@x", "Alice's plan", view.generation)
r2 = write_as("agent:bob@x", "Bob's plan", view.generation)   # same version -> conflict
print("Alice write:", r1.status)
print("Bob write:", r2.status, "| conflict:", r2.conflict["class"] if r2.conflict else None)

fresh = c.read("shared/plan.md", "agent:bob@x")
r3 = write_as("agent:bob@x", fresh.content + "\nBob's addition", fresh.generation)
print("Bob retry:", r3.status, "| final version:", r3.generation)
print("Final content:", repr(c.read("shared/plan.md", "agent:bob@x").content))
print("Audit chain valid:", c.verify_audit()[0])
```

Previous post: [Agents Writing Files Is More Complicated Than I Thought](/blog/agent-file-consistency-landscape-en/).
