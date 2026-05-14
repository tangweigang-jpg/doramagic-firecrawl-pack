# Differentiation — firecrawl Doramagic Pack

## Why This Doramagic Pack Is Different

This pack transforms raw firecrawl documentation and community issue history into portable agent instructions with behavioral guardrails, source-linked pitfalls, and eval-backed acceptance criteria.

## What This Pack Adds vs Upstream firecrawl

| Capability | Upstream firecrawl Docs | This Doramagic Pack |
|---|---|---|
| Agent host instructions | Not provided | `AGENTS.md` + `CLAUDE.md` — ready to load into Claude Code, Codex, and other AI coding hosts |
| Crawl scope enforcement | Generic rate-limit warnings | Explicit max page limits, depth limits, and stop conditions enforced via `04_BOUNDARY_RISK_CARD.md` |
| robots.txt handling | Installation note | Dedicated check sequence with 403 recovery path |
| JavaScript rendering traps | Not documented as agent failure mode | Named failure signal + recovery table entry (P3, P5) |
| Cost/rate-limit surprises | Generic warning | Named boundary card with 429 stop conditions |
| Output quality acceptance | Not covered | Smoke eval with explicit check list (content presence, encoding, truncation) |
| Pitfall log | Not provided | 21-item log, top 3 immediately actionable with recovery steps and source links |
| Eval suite | Not provided | smoke, boundary, and failure evals — each with pass/fail criteria |
| Recovery table | Not provided | Maps 7 failure signals to specific recovery steps and stop conditions |
| Source evidence | Not linked | `SOURCE_MAP.md` with Doramagic and upstream source links |

## What This Pack Is NOT

| Characterization | Why It Does Not Apply |
|---|---|
| Not an official mirror | Independent Doramagic pack; not affiliated with firecrawl/firecrawl |
| Not a generic starter | Specific to firecrawl + AI agent host workflow; not a generic web scraper |
| Not an awesome list | Curated recovery rules, not a link collection |
| Not an SEO backlink repo | Pack serves agent capability, not search ranking |

## Existing GitHub Assets Found

- Official docs at https://github.com/firecrawl/firecrawl — installation, API reference, SDK usage
- Official upstream README — explains how to install and use the project
- Release and issue history — expose setup, runtime, and integration failure modes
- Community issues — reveal real user pain points (JS rendering, rate limits, scope balloon)

This pack takes those raw assets and packages them as **portable agent instructions** with:
1. Behavioral guardrails for AI coding agents
2. Source-linked failure modes with recovery steps
3. Eval-backed acceptance criteria before claiming success

## Source Attribution

This pack was assembled by [Doramagic](https://doramagic.ai). All source evidence is linked in `SOURCE_MAP.md`. This pack is not affiliated with or endorsed by `firecrawl/firecrawl` unless explicitly stated.
