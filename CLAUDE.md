## Claude Code — agent-memory-mcp Pack

This pack is for Claude Code. Load `AGENTS.md` first for the full instruction set, then follow this file for Claude Code specifics.

### Claude Code Memory Behavior

- Claude Code has its own working memory (context window). agent-memory-mcp adds persistent memory on top of that.
- When agent-memory-mcp reads or writes, it competes with Claude Code's own context budget. Monitor usage.
- Memory corruption in agent-memory-mcp does NOT corrupt Claude Code's own context — but it can cause the agent to act on stale or incorrect memories.
- Context overflow in agent-memory-mcp causes the agent to forget what it was working on, even if Claude Code itself is fine.

### Before Running agent-memory-mcp

1. Read `00_QUICK_START.md` for setup.
2. Run `06_EVALS/smoke_check.md` to verify the tool is working.
3. Check `03_PITFALL_LOG.md` for known failure modes.
4. Check `04_BOUNDARY_RISK_CARD.md` for tool permissions and boundaries.

### Running and Verifying

```
# Run the smoke check eval
./06_EVALS/smoke_check.md

# If it fails, consult 03_PITFALL_LOG.md for recovery
```

### If Blocked

- Write the failure into `TEST_LOG.md` with: what failed, expected, actual, recovery step from pitfall log.
- Report to the user — do not pretend the pack is working.
- Do not modify this file to hide failures.

### On Context Overflow

Claude Code will appear to "forget" the task. This is the agent-memory-mcp context overflowing, not Claude Code itself failing.

Recovery:
1. Stop all agent-memory-mcp operations.
2. Tell the user what was lost.
3. Ask if they want to reinitialize memory or continue without the memory layer.
