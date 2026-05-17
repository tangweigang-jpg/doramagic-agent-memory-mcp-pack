# Agent Memory MCP AI Context Pack for Claude Code, Codex, Cursor, and Aider

Pack version: `v1.0.0` · Last updated: `2026-05-15`

[![Pack v1.0.0](https://img.shields.io/badge/pack-v1.0.0-blue)](./CHANGELOG.md)
[![License](https://img.shields.io/github/license/tangweigang-jpg/doramagic-agent-memory-mcp-pack)](./LICENSE)
[![Issues](https://img.shields.io/github/issues/tangweigang-jpg/doramagic-agent-memory-mcp-pack)](https://github.com/tangweigang-jpg/doramagic-agent-memory-mcp-pack/issues)

Languages: English | [中文](./README.zh-CN.md)

## The Pain

This is an independent AI context resource pack for Rumblingb/agent-memory-mcp.: host instructions, prompt preview, evals, pitfalls, and recovery rules you can load into Claude Code, Codex, Cursor, Aider, and other AI coding agents.

AI coding agents lose context mid-task. Memory bleeds across sessions. Context windows fill faster than expected, and when they overflow, the agent forgets what it was doing. Plain `AGENTS.md` files offer no recovery path when memory corrupts or isolation breaks.

This pack gives your agent verified boundary checks, isolation rules, and overflow recovery for Rumblingb/agent-memory-mcp.

> This is an independent capability pack. It is not affiliated with or endorsed by Rumblingb/agent-memory-mcp unless explicitly stated.

## Copy / Run / Verify

1. Copy `AGENTS.md` into your AI coding host (or `CLAUDE.md` for Claude Code).
2. Run the first prompt in `01_PROMPT_PREVIEW.md`.
3. Verify with `06_EVALS/smoke_check.md`. If it fails, recover with `03_PITFALL_LOG.md`.

Quick links:
[Start](./AGENTS.md) · [Prompt](./01_PROMPT_PREVIEW.md) · [Evals](./06_EVALS/) · [Pitfalls](./03_PITFALL_LOG.md) · [Manual](./05_HUMAN_MANUAL.md)

## When This Helps

Use this pack when you want an AI coding agent to understand the upstream project context, setup boundaries, common pitfalls, and verification steps before it edits files, installs dependencies, or claims the tool is ready.


## What You Get

- Host instructions for AI coding agents (AGENTS.md, CLAUDE.md)
- Copyable prompt preview
- Acceptance checks (smoke, boundary, failure evals)
- Pitfall log with real failure modes and recovery steps
- Boundary and risk card
- Source attribution and upstream links

If this pack helps your agent work from evidence instead of guesses, star the repo so future updates are easier to find. Open an issue for bugs, usage questions, or new pitfall reports.

## Pitfalls and Recovery

Real failure modes and recovery paths are documented in [03_PITFALL_LOG.md](./03_PITFALL_LOG.md). Eval failure signals and recovery paths are in [06_EVALS/](06_EVALS/).

## AGENTS.md for Claude Code and AI Coding Agents

See [AGENTS.md](./AGENTS.md) for host instructions. Claude Code reads `.md` files in the project root as agent instructions.

## Source Attribution

This project pack was assembled by [Doramagic](https://doramagic.ai) to make Rumblingb/agent-memory-mcp usable as a portable AI capability asset.

- Upstream/source: https://github.com/Rumblingb/agent-memory-mcp
- License: MIT
- Pack contents: prompts, host instructions, checks, guardrails, and validation notes
- Relationship: independent pack; not affiliated with or endorsed by Rumblingb/agent-memory-mcp unless explicitly stated

If you maintain the upstream project and want attribution changed or removed, open an issue in this repository.
