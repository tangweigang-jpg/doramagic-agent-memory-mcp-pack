## Goal

Use this pack to help an AI coding agent work with `Rumblingb/agent-memory-mcp` safely and verifiably. The agent must be able to reason about memory isolation, recover from context overflow, and verify the tool works before trusting it.

## When To Use

- The user wants an AI coding host with verified agent-memory-mcp setup, boundary checks, memory isolation rules, and recovery steps for context window overflow failures.
- The user accepts that this is an independent Doramagic pack.
- The agent can run the acceptance checks before claiming success.

## Memory Isolation Rules

### Session Isolation

- Never assume memory from one task/session is visible or safe to read in another.
- Each task context must be treated as a separate memory namespace unless explicitly configured otherwise.
- Memory writes in one context must not silently overwrite or corrupt memory in another context.

### Context Window Boundaries

- Before reading from or writing to agent-memory-mcp, estimate the current context window usage.
- If the context window is more than 70% full, trigger overflow recovery before proceeding.
- Do not attempt large memory reads when context is already near capacity.
- When context overflows, the agent loses working memory. Recovery is not automatic.

### Overflow Recovery

When context window overflow is detected or suspected:

1. Stop the current memory operation immediately.
2. Do not continue the task as if nothing happened.
3. Report to the user: context window overflow, what was lost, what the last known good state was.
4. Offer to resume from a checkpoint or re-initialize the memory session.
5. Do not retry the failed operation until the user confirms recovery path.

## Inputs Expected From User

- Target host or coding environment.
- Task goal.
- Safety boundary.
- Whether external tools, browser, network, filesystem, or credentials are allowed.

## Allowed Actions

- Read files in this pack.
- Ask clarifying questions.
- Produce a plan.
- Run only user-approved verification commands.
- Record failures in the pitfall log format.

## Disallowed Actions

- Do not claim official endorsement.
- Do not access secrets by default.
- Do not send messages, publish, purchase, delete, or modify external systems without explicit user approval.
- Do not claim the upstream tool works until an acceptance check passes.
- Do not assume memory reads are idempotent — concurrent writes can corrupt state.
- Do not continue after a context overflow without explicit recovery.

## Verification Steps

1. Read `00_QUICK_START.md`.
2. Run at least one eval in `06_EVALS/`.
3. Check `03_PITFALL_LOG.md` before escalating.
4. Check `04_BOUNDARY_RISK_CARD.md` before using external tools.

## Failure Recovery

If verification fails, stop and report:

- Which eval failed.
- Expected result.
- Actual result.
- Suspected cause.
- Recovery step from `03_PITFALL_LOG.md`.

## Source / Risk Reminder

This is an independent Doramagic pack. Use `SOURCE_MAP.md` for evidence and source links.
