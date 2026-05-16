# firecrawl Doramagic Pack

Pack version: `v1.0.0` · Last updated: `2026-05-14`

[![Pack v1.0.0](https://img.shields.io/badge/pack-v1.0.0-blue)](./CHANGELOG.md)
[![License](https://img.shields.io/github/license/tangweigang-jpg/doramagic-firecrawl-pack)](./LICENSE)
[![Issues](https://img.shields.io/github/issues/tangweigang-jpg/doramagic-firecrawl-pack)](https://github.com/tangweigang-jpg/doramagic-firecrawl-pack/issues)

Languages: English | [中文](./README.zh-CN.md)

> **This is an independent capability pack.** It is not affiliated with or endorsed by firecrawl/firecrawl unless explicitly stated.

---

## Copy / Run / Verify

1. Copy AGENTS.md (for AI coding hosts) or CLAUDE.md (for Claude Code) into your agent session.
2. **Preview** the copyable prompt in `01_PROMPT_PREVIEW.md`.
3. **Verify** behavior with `06_EVALS/smoke_check.md`, then recover with `03_PITFALL_LOG.md` if it fails.

Quick links: [Start](./AGENTS.md) · [Prompt](./01_PROMPT_PREVIEW.md) · [Evals](./06_EVALS/) · [Pitfalls](./03_PITFALL_LOG.md) · [Manual](./05_HUMAN_MANUAL.md)

---

## The Problem

You need to feed a website into an AI context window. But:

- **robots.txt blocks you** and you do not know which paths are safe until you read it
- **JavaScript-rendered pages** return empty HTML from naive `curl` scrapers
- **Crawl scope balloons** — one seed URL becomes 500 pages and you hit rate limits or surprise bills
- **Output quality varies** — you get HTML noise, missing content, or encoding garble with no acceptance criteria
- **Upstream tool is not installed** — the agent assumes `firecrawl` works and fails with a confusing error when it does not

This pack gives an AI coding agent the guardrails to handle all five failure modes before they become production incidents.

---

## When This Helps

Use this pack when you want an AI agent to work with `firecrawl/firecrawl` as a **web-to-AI context pipeline** and you need the agent to:

- Respect robots.txt before crawling
- Stop before a crawl scope balloons
- Handle JavaScript-rendered pages that return empty from naive scrapers
- Verify output quality before handing it to a downstream model
- Recover from installation, permission, or runtime failures without guessing

Do **not** use this pack if you need a hosted Firecrawl API key setup wizard — this pack is for AI coding agents that need behavioral guardrails, not end-user UX.

---

## AGENTS.md for Claude Code and AI Coding Agents

Use `AGENTS.md` for agent hosts that support repository instructions. Use `CLAUDE.md` when Claude Code is the target host.

- [AGENTS.md](./AGENTS.md) — full instructions for AI coding agents
- [CLAUDE.md](./CLAUDE.md) — Claude Code specific runtime instructions

---

## Pitfalls and Recovery

Start with `03_PITFALL_LOG.md` when setup, permissions, runtime behavior, or verification fails. Top 3 most actionable pitfalls are at the top of the log for fast triage. Full log contains 21 entries with source-linked evidence.

- [Pitfall Log](./03_PITFALL_LOG.md)

---

## What This Pack Adds vs Upstream

| | Upstream firecrawl docs | This Doramagic Pack |
|---|---|---|
| Agent host instructions | No | Yes — AGENTS.md + CLAUDE.md |
| Crawl scope boundaries | Docs mention limits | Enforced via explicit limits + risk card |
| robots.txt handling | Generic warning | Recovery steps with check sequence |
| JavaScript rendering traps | Not documented as agent failure mode | Named failure signal + recovery table |
| Cost/rate-limit surprises | Not covered | Named boundary card + stop conditions |
| Output quality acceptance | Not covered | Smoke eval with check list |
| Pitfall log with source links | Not covered | 21-item log, top 3 immediately actionable |
| Eval suite | Not covered | smoke, boundary, failure checks |

---

## What You Get

- Host instructions for AI coding agents (`AGENTS.md`, `CLAUDE.md`)
- Copyable prompt preview (`01_PROMPT_PREVIEW.md`)
- Smoke, boundary, and failure evals (`06_EVALS/`)
- Pitfall log with source-linked recovery steps (`03_PITFALL_LOG.md`)
- Boundary and risk card (`04_BOUNDARY_RISK_CARD.md`)
- Source attribution and upstream links (`SOURCE_MAP.md`)

---

If this pack helps your agent work from evidence instead of guesses, star the repo so future updates are easier to find. Open an issue for bugs, usage questions, or new pitfall reports.

---

## Source Attribution

This project pack was assembled by [Doramagic](https://doramagic.ai) to make `firecrawl/firecrawl` usable as a portable AI capability asset.

- **Upstream/source:** https://github.com/firecrawl/firecrawl
- **License:** AGPL-3.0
- **Pack contents:** prompts, host instructions, checks, guardrails, and validation notes
- **Relationship:** independent pack; not affiliated with or endorsed by firecrawl/firecrawl unless explicitly stated

If you maintain the upstream project and want attribution changed or removed, open an issue in this repository.
