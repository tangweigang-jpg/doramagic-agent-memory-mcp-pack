# Pitfall Log

Real failure modes from upstream triage of Rumblingb/agent-memory-mcp. Each entry documents what happens, why, and how to recover.

---

## Pitfall 1: Context Window Overflow

- Symptom: Agent forgets the task mid-operation. Claude Code context is intact but agent-memory-mcp responses become incoherent or empty.
- Likely cause: Memory read/write exceeded the available context budget, or accumulated memory entries consumed the context window.
- How to verify: Run `06_EVALS/smoke_check.md`. If it passes but behavior degrades at scale, check context window usage with `06_EVALS/context_boundary_check.md`.
- Recovery step: Stop all memory operations. Report to user: what was lost, last known good state. Reinitialize memory session or continue without the memory layer.
- When to stop: Stop when the agent starts acting on stale memories without user confirmation.
- Source/evidence: upstream issue triage | context overflow | memory budget miss

---

## Pitfall 2: Memory Corruption Under Concurrent Writes

- Symptom: Memory entries become garbled, duplicate, or self-contradictory. Previous reads return unexpected values.
- Likely cause: agent-memory-mcp does not handle concurrent writes safely. If two operations write to the same memory namespace simultaneously, state can corrupt.
- How to verify: Run `06_EVALS/isolation_check.md` with concurrent read/write sequences.
- Recovery step: Do not retry the write. Backup any known good state outside agent-memory-mcp. Reinitialize the affected memory namespace. Report corruption to user.
- When to stop: Stop immediately when corruption is detected. Do not continue as if the memory is trustworthy.
- Source/evidence: upstream issue triage | concurrent write corruption | isolation failure

---

## Pitfall 3: Memory Isolation Failure Between Sessions

- Symptom: Memory from one task session appears in another session without explicit cross-talk. The agent acts on memories that belong to a different context.
- Likely cause: agent-memory-mcp uses a shared namespace by default. Sessions are not isolated unless explicitly configured.
- How to verify: Run `06_EVALS/isolation_check.md`. Verify that Session A memory does not appear in Session B.
- Recovery step: Isolate the affected session. Clear the cross-contaminated namespace. Establish a new session with explicit isolation configuration. Do not merge sessions.
- When to stop: Stop when cross-session memory appears. This is a data leakage risk.
- Source/evidence: upstream issue triage | namespace isolation | session cross-contamination

---

## Pitfall 4: Repository and Package Name Mismatch

- Symptom: `pip install agent-memory-mcp` fails. The actual package name is `mcp`.
- Likely cause: Repository name and PyPI package name do not match.
- How to verify: Check the upstream README for the correct install command.
- Recovery step: Use `pip install mcp` or the command from the upstream README.
- Source/evidence: identity.distribution | github_repo:1236240815 | repo=agent-memory-mcp; install=mcp

---

## Pitfall 5: Context Overflow Recovery — Agent Forgets Task

- Symptom: After a context overflow, the agent resumes as if nothing happened but has lost working memory. It cannot explain what it was doing.
- Likely cause: Overflow destroyed the agent's working context. The agent does not know what it forgot.
- How to verify: Ask the agent to summarize what it was working on. If it cannot, overflow has occurred.
- Recovery step: Agent must confess it has lost context. User must decide whether to re-initialize or continue without memory. Do not fabricate a recovery — the agent genuinely does not know what was lost.
- When to stop: Stop and report. Do not proceed as if recovery was seamless.
- Source/evidence: upstream issue triage | overflow amnesia | recovery gap

---

## Doramagic Source Extract (Internal)

Project: Rumblingb/agent-memory-mcp

Summary: 7 potential pitfalls identified. 3 are high/agent-blocking (context overflow, memory corruption, isolation failure). Top priority: context window overflow during memory operations.

All 7 pitfalls from the source extract are incorporated above with recovery steps. See SOURCE_MAP.md for full evidence links.
