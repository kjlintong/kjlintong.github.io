---
layout: post
title: "Agents Writing Files Is More Complicated Than I Thought"
title_zh: "Agent 写文件这件事，比我想的麻烦"
subtitle: "Starting from a silent overwrite: what consistency protects against, how far current tools go, and what is still missing"
subtitle_zh: "从一次静默覆盖聊起——一致性到底在防什么，现有工具做到哪一步，还差在哪"
description: "I had Claude Code and Hermes edit the same document in WSL at the same time. Both reported success; only one set of changes survived. This post walks through what can go wrong when agents write files — lost updates, stale reads, stale writers, torn writes — how current agent tools and research handle it, and what is still missing."
date: 2026-12-03
author: Ryan
permalink: /blog/agent-file-consistency-landscape-en/
lang: en
lang_pair: /blog/agent-file-consistency-landscape/
catalog: true
categories:
  - Tech
  - Agent
tags:
  - Agent
  - Consistency
  - Concurrency Control
  - File Locking
  - CAS
  - CRDT
  - Lease
  - Audit
---

Last week I had Claude Code and Hermes editing the same document at the same time. When I came back, only one set of changes was left, and both tools reported success.

I looked into it. The tools were doing what they were supposed to. Each read the same document, made its own change, and wrote it back; the later write overwrote the earlier one. From each tool's point of view, that result was expected.

Talking to other people later, I found that anyone using multiple agents has run into this, just in different forms. Sometimes a plan document is missing half its content. Sometimes two agents claim the same task. Sometimes one conclusion ends up stored in three versions in the memory store. The fix is usually the same: notice it, patch it back by hand, and carry on.

This post is an attempt to sort the problem out.

## The problem is not just one thing

I initially called it a concurrent write conflict and assumed that was enough. Sitting down to think about it, several quite different kinds of failure were mixed together, with different names in academia and in engineering.

One kind has nothing to do with concurrency. I hit it while writing a script: the process was killed halfway through a write and the file was left truncated; another time a tool timed out, I retried it, and the same block was appended twice. A single process, a single agent, can still corrupt a file. The first case is a **torn write**, also called a partial write; the second is a failure of **idempotency** — running the same operation once or many times should produce the same result. What these need is **atomicity**: either the whole write lands, or nothing changes.

The second kind is a **lost update**. The case I ran into is the textbook one: two readers see the same version, each writes back its own change, and the later one erases the earlier one. It is completely silent. What you end up with is a valid, complete file that is simply missing half its content. No exception, no log entry. You may not even know anything was lost. The root cause is that the **read-modify-write** sequence is not protected as a single unit.

![Two writes based on the same version](/img/posts/2026-12-03-agent-file-consistency/lost-update-en.svg)

Another kind is a **stale writer**, also called a zombie writer. A acquires a **lease** and then stalls — perhaps a long inference, perhaps a suspended process. The system waits long enough and grants the permission to B. B finishes writing. A wakes up, still holding an expired lease, and writes anyway. It believes it still holds the lock; the lock service already considers the lock gone. This is the classic problem fencing addresses in distributed systems, and agents that can pause for a long time are especially likely to hit it.

The last kind isn't a bug, but it's the one that hurts most when something goes wrong: three days later you want to know who changed this paragraph and when, and there is no record. Not a missing backup — the information about *who, when, based on which version, and with what intent* was never recorded. That is a lack of **auditability**. The data is still there, but the context is gone. The corresponding mechanism is an **audit log**: record that information and chain the entries with a **hash chain** to make tampering detectable. It doesn't prevent conflicts; it makes it possible to explain them afterwards.

These four kinds of problem need different solutions. Below is how far the existing approaches get.

## How existing approaches handle it

Agent tooling and research have been working on these problems for the last couple of years, with different approaches and different coverage. Here is an overview by where they intervene in the write path, then a closer look at each.

![Where six approaches intervene in the write path](/img/posts/2026-12-03-agent-file-consistency/intervention-points-en.svg)

| Approach | Representative implementations | Core mechanism | Solves | Doesn't solve |
|---|---|---|---|---|
| Workspace isolation | Claude Code `--worktree`, Agent Teams | A separate directory and branch per agent, shared `.git` object store | No overwrites while editing | Conflicts at merge time, including semantic conflicts |
| Permission sandbox | Codex `workspace-write` | OS-level filesystem and network constraints | Out-of-scope writes, security boundaries | Write ordering across instances |
| Snapshot rollback | Aider, Claude Code checkpoint, Cline, Gemini CLI | Automatic Git commits before and after edits | Recovery after a bad edit | Lost updates themselves |
| Write-time consistency checks | STORM | Read-snapshot version validation, direct and transitive conflict detection | Stale writes and dependency changes | Requires changes to the agent's I/O path |
| CRDT + explicit claims | AgentRoom, Agent Coherence | Byte-level convergence plus pre-write claims, or single-writer/multi-reader with invalidation | No lost bytes, no colliding intents | Semantic conflicts |
| Shared state service | agent-comm, lockstep-mcp | Central SQLite with CAS locks | Cross-agent coordination | Requires agents to call it |

**Workspace isolation** is the current mainstream approach, and the one the official documentation recommends. Claude Code's `--worktree` (along with `EnterWorktree` in a session and `bgIsolation` for background tasks) gives each session its own directory and branch while sharing one `.git` object store. It solves **stepping on each other during editing**. A few things it doesn't handle are worth noting: cross-session messaging and the experimental Agent Teams only deal with communication and task lists — the docs explicitly say teammates don't get their own working directories, so you have to carve up the file scope yourself; isolation doesn't handle concurrent editing either, it just defers the conflict to merge time. The academic critique of this approach is direct: two agents writing the same file on separate branches, or designing incompatible changes to a shared interface, only blow up at merge time, and because neither can see what the other is doing, conflicts accumulate. A writes a helper against one signature, B changes that signature on another branch, both branches look fine alone, and the combination is broken. My own habit is to split things up whenever possible — once the shared thing is gone, this class of concurrency problem doesn't exist at runtime, at the cost of moving the conflict to the moment you finish.

**Permission sandboxes** are a different line. Codex's sandbox is a permission boundary: in `workspace-write` mode you can edit source code in the workspace, but directories like `.git` and `.codex` stay read-only and networking is off by default. **This is security isolation, not concurrency isolation.** Two Codex instances writing to the same workspace on the same machine will not be coordinated by the sandbox. It controls whether you *can* write; it does not control what happens when two processes write at once.

**Snapshot rollback** uses Git as a safety net. Aider commits automatically after each AI edit, and first commits any existing uncommitted user changes before touching anything; `/undo` rolls back when something breaks. Claude Code's checkpoint, `/rewind`, and Esc rollback are the same idea, and Cline and Gemini CLI each have their own Git snapshots. **This solves the problem of getting back to a working state, as after-the-fact recovery; it does not prevent lost updates**: two agents editing from the same version each write their own change, Git records only the last write, and rollback can only pick one side.

Research is a bit ahead of the tools, and in the opposite direction from workspace isolation — keep agents in the same workspace and check things at write time. The representative work is **STORM** (State-ORiented Management, arXiv:2605.20563). Each agent maintains a read snapshot recording every file it read and the version at that time. On write, all files in the snapshot must still be at those versions; if any has changed, the write is rejected and the current content and diff are returned so the agent can redo its work with fresh context. This is **compare-and-swap (CAS)** from **optimistic concurrency control**: write with 'I changed version 7; let me write if it is still version 7'. CAS only reports conflicts; it doesn't resolve them — rereading, recomputing and retrying are the caller's job. STORM also distinguishes direct conflicts (the target file changed) from transitive conflicts (a file you read changed, even though you aren't writing it), the latter being more subtle. The paper reports 18.7 points over a git-worktree baseline on Commit0-Lite. The cost is stated plainly too: you need to insert a manager between the agent and the filesystem that intercepts all reads and writes, and the agent has to speak that interface.

Another research line is **CRDT plus explicit claims**. AgentRoom uses a character-level **CRDT (conflict-free replicated data type)** underneath to merge, so bytes aren't lost; on top sits an MCP service exposing tools like `room_claim`, `room_release`, and `room_state` — claim a file before writing it, and if it's taken, tell the agent to pick something else. It makes explicit a fact that's easy to overlook: **not losing bytes and not having semantic conflicts are two different things** — two agents inserting incompatible function signatures at the same spot preserve every byte and still produce code that doesn't compile. Other automatic merges include three-way merge and LWW (last-write-wins); I only use these where losing data is acceptable: append-only logs, disjoint fields, low-value state. Semantic truth isn't something I want an algorithm to decide. If two people change a design decision to B and C respectively and LWW picks B, the C change disappears silently; code conflicts, decision conflicts and fact conflicts are harder to investigate once they've been merged incorrectly. Agent Coherence (arXiv:2603.15183) borrows the MESI idea from CPU cache coherence: one writer and multiple readers per file, writes through a coordinator, reads through a local cache with invalidation signals, read generation as a timestamp fence, plus a TLA+ formal verification.

The fencing idea here comes from **fencing tokens** in distributed systems: every grant of write permission carries a monotonically increasing token, the resource remembers the largest token it has seen, and anything arriving with an older token is rejected. One detail I only noticed during later testing: **the token must be incremented independently, not derived from the largest token accepted so far**. Otherwise two concurrent requests can read the same maximum and receive identical tokens, and the defense is worthless.

**Shared state services** are the closest to the agent scenario. agent-comm uses a shared SQLite (WAL) store for file locks and KV state, taking an **exclusive lock** before writing — **pessimistic concurrency control**, occupying the lock first, as opposed to CAS's write first and complain if there's a conflict. Locks are acquired with CAS, and a `PreToolUse` hook intercepts Edit/Write at the tool layer. File locks are mostly **advisory locks**, dependent on callers cooperating; a process that writes without taking the lock can't be stopped, and the hook is what pushes the protocol from a prompt suggestion into an enforced path. lockstep-mcp uses shared SQLite plus file locks, switching to worktrees for complex tasks; both modes coexist.

## Current shortcomings and unresolved problems

Putting the six approaches side by side, the gaps cluster in a few places.

First, **isolation granularity stops at the file level**. Directory creation, deletion, and rename are largely unmanaged. If A deletes a directory while B writes a file into it, most existing approaches have no semantics for that and you only find out at merge time.

Second, **semantic conflicts aren't detected**. Text that merges doesn't mean behavior merges. Two sides change the same function signature in incompatible ways; a CRDT can preserve every byte and a three-way merge can fold in every line, and the code still fails to compile or fails at runtime. These conflicts are still mainly found by humans.

Third, **identity is self-reported**. A principal is a string; anyone can claim to be the owner or come back under a different name. Authorization decisions and audit records are built on that premise, and the premise is weak.

Fourth, **everyone stores their own state format**. Claude Code's worktrees, Codex's sandbox, Aider's commits, the various MCP servers each keep their own versions and locks, invisible to each other. Put agents from two different ecosystems together and a human still has to relay state.

Fifth, **most of these mechanisms are optional**. If the agent doesn't call them, they do nothing. The agent-comm write-up makes this clear: relying on prompts alone to make agents follow the protocol works in the first round and then drifts back toward just finishing the task. Plugins, hooks and MCP tools only count when they are invoked.

Sixth, **shadow copies**. Many approaches store content in their own managed store while the real file is a separate copy. If an agent edits the on-disk file with its native tool, the two diverge and the audit record in the store no longer matches the real content. Database transactions (ACID) only cover the database's own data; the disk file is invisible to them.

The first four are capability gaps; the last two are adoption obstacles. Every approach above fills part of the picture, but none handles all of it together. A filesystem only guarantees that a single `write()` isn't torn, a database only guarantees transactions over its own data, and MCP standardizes tool calls without a concept of version. The next post describes our attempt to fill that gap.

## Appendix: a minimal repro you can run

Two writers each read the same file, change it, and write it back with no coordination. Run it a few times and you'll see one person's changes silently disappear. Standard library only.

```python
"""
Minimal repro: two writers update the same file concurrently and one update is lost.
Run: python3 lost_update_demo.py
"""
import os
import tempfile
import threading

def naive_write(path, marker):
    with open(path) as f:
        content = f.read()
    threading.Event().wait(0.01)   # widen the concurrency window
    with open(path, "w") as f:
        f.write(content + marker)

with tempfile.TemporaryDirectory() as d:
    path = os.path.join(d, "plan.md")
    with open(path, "w") as f:
        f.write("Original plan\n")

    t1 = threading.Thread(target=naive_write, args=(path, "[Alice's change]"))
    t2 = threading.Thread(target=naive_write, args=(path, "[Bob's change]"))
    t1.start(); t2.start()
    t1.join(); t2.join()

    final = open(path).read()
    print("Final content:", final.replace("\n", " | "))
    print("Is Alice's change still there:", "[Alice's change]" in final)
    print("Is Bob's change still there:", "[Bob's change]" in final)
    print("-> If either is False, that is a silent lost update")
```

Next post: [SRCP: A Coordination Protocol for Shared Agent Resources](/blog/srcp-shared-resource-coordination-en/).
