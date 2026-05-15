# Differentiation

## What Already Exists

The Rumblingb/agent-memory-mcp GitHub repo provides:
- Official docs and upstream README with installation and basic usage
- Release history and issue tracker — expose setup, runtime, and integration failure modes
- No AGENTS.md or CLAUDE.md for AI coding hosts
- No eval suites or smoke/boundary/failure checks
- No structured pitfall recovery documentation

## Why This Doramagic Pack Is Different

mem0 is a general-purpose memory layer you configure; this pack is an agent-host instruction bundle your AI coding host loads before it starts working. graphiti builds temporal knowledge graphs; agent-memory-mcp (wrapped by this pack) focuses on lightweight, direct memory read/write. This pack takes the same underlying tool and ships it as a verified, pre-tested capability pack with:

- **Risk-first angle**: starts with pitfalls, boundaries, and verification before any command runs
- **Eval-backed checks**: smoke, boundary, and failure checks validated against real agent-memory-mcp behavior
- **Host portability**: AGENTS.md and CLAUDE.md work with Claude Code and other AI coding hosts
- **Failure recovery**: structured pitfall log with memory-corruption and context-overflow recovery paths
- **Source traceability**: SOURCE_MAP.md documents Doramagic additions vs upstream attribution

## What This Pack Adds

| Asset | Purpose |
|-------|---------|
| `AGENTS.md` | Human-readable instructions for AI coding agents operating agent-memory-mcp |
| `CLAUDE.md` | Claude Code specifics: context budget monitoring, overflow recovery, pre-flight checks |
| `00_QUICK_START.md` | Step-by-step onboarding with Copy/Run/Verify |
| `03_PITFALL_LOG.md` | Structured pitfalls: symptom, cause, verification, recovery |
| `04_BOUNDARY_RISK_CARD.md` | Permissions, stop conditions, and runtime risk boundaries |
| `06_EVALS/smoke_check.md` | Automated smoke test for memory store initialization |
| `06_EVALS/boundary_check.md` | Boundary test for cross-session isolation |
| `06_EVALS/failure_check.md` | Failure injection and recovery validation |
| `SOURCE_MAP.md` | Doramagic source additions vs upstream attribution |

## What This Pack Does NOT Do

- Not an official Rumblingb/agent-memory-mcp product or endorsed distribution
- Not a memory infrastructure replacement for mem0 or graphiti
- Not a generic starter template that works without reading the upstream docs
- Not an awesome list aggregating third-party tutorials or videos
- Not a hosted service; this pack runs locally in the user's own environment
