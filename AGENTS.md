# AGENTS.md — firecrawl Doramagic Pack

## Goal

Use this pack to help an AI coding agent work with `firecrawl/firecrawl` as a **web-to-AI context pipeline** — safely, verifiably, and within explicit boundaries.

---

## When To Load

Load this pack when you encounter **any** of the following scenarios:

### Scenario 1 — Crawl Scope Ballooning
> "I need to get the content from this docs site into a model, but the agent might crawl 500 pages and hit rate limits or a surprise bill."

Load this pack. It enforces explicit crawl limits and stop conditions before scope balloons.

### Scenario 2 — robots.txt Uncertainty
> "I want to crawl a site but I am not sure which paths are allowed. The agent should read robots.txt first."

Load this pack. It includes a robots.txt check sequence and recovery steps for blocked paths.

### Scenario 3 — JavaScript-Rendered Pages Returning Empty
> "I tried to scrape a React SPA and got empty HTML. The agent assumed the page was loaded."

Load this pack. It has failure signals specific to JS-rendering traps and a recovery table.

### Scenario 4 — Output Quality Unknown
> "The agent scraped a page but I have no way to know if the markdown output is clean or garbled."

Load this pack. It includes smoke eval criteria for output quality acceptance before downstream use.

### Scenario 5 — Upstream Tool Not Verified
> "The agent said 'firecrawl is installed' and then failed. I need the agent to verify before claiming success."

Load this pack. It requires explicit verification steps before claiming the tool works.

---

## Inputs Expected From User

Before the agent acts, the user provides:

- **Target URL or crawl seed**
- **Task goal** (e.g., "scrape product pages for a price list", "index docs site for RAG")
- **Safety boundary** — is browser/network/filesystem/credentials allowed?
- **Crawl scope limit** — max pages, max time, or max depth (required; no open-ended crawls)

---

## Step-by-Step How To Use

### Step 1 — Load the pack
Copy the contents of `AGENTS.md` (or `CLAUDE.md` for Claude Code) into your agent session context.

### Step 2 — Define the task
Tell the agent:
- The target URL(s)
- What output you need (markdown, structured data, etc.)
- Crawl limits (max pages, depth, time)
- What external access is approved

### Step 3 — Agent reads the pack files
The agent reads:
- `AGENTS.md` / `CLAUDE.md` — this file
- `01_PROMPT_PREVIEW.md` — the copyable prompt
- `04_BOUNDARY_RISK_CARD.md` — explicit boundaries
- `03_PITFALL_LOG.md` — known failure modes

### Step 4 — Agent runs smoke eval
Before claiming success, agent runs `06_EVALS/smoke_check.md`:
- Confirms crawl scope is bounded
- Confirms robots.txt was checked
- Confirms output quality is measurable

### Step 5 — Agent reports
Agent reports:
- What was crawled (scope summary)
- What boundaries were respected
- Any failures encountered and recovery steps taken

---

## Allowed Actions

- Read files in this pack
- Ask clarifying questions about scope and boundaries
- Produce a crawl plan with explicit limits
- Run only user-approved verification commands (e.g., `curl -I robots.txt`, dry-run mode)
- Record new failures in the `03_PITFALL_LOG.md` format

---

## Disallowed Actions

- Do **not** claim official endorsement or affiliation with firecrawl/firecrawl
- Do **not** access secrets, API keys, or credentials without explicit user approval
- Do **not** send messages, publish, purchase, delete, or modify external systems without explicit user approval
- Do **not** claim the upstream tool works until an acceptance check passes
- Do **not** run open-ended crawls without explicit max page/depth limits

---

## Failure Recovery Table

| Failure Signal | Likely Pitfall | Recovery Step |
|---|---|---|
| `firecrawl: command not found` | Tool not installed | Stop. Run upstream install instructions. Do not proceed until `firecrawl --version` succeeds. |
| `403 Forbidden` on seed URL | robots.txt blocks crawl | Read robots.txt, narrow scope to allowed paths, re-run. |
| Empty markdown output | JavaScript rendering required or page is paywalled | Check if page requires JS. If so, do not proceed without JS rendering capability. |
| `429 Too Many Requests` | Rate limit hit | Stop. Apply exponential backoff. Report scope that caused the limit. |
| Crawl exceeds N pages | Scope ballooning | Stop. Re-read `04_BOUNDARY_RISK_CARD.md`. Set explicit max page limit. |
| Output garbled/missing content | Site structure changed or JS-only content | Stop. Do not feed low-quality output to downstream model. Report in `03_PITFALL_LOG.md`. |
| `TargetClosedError` on `/interact` | Known upstream bug with Python sessions | Check `03_PITFALL_LOG.md` Pitfall 3. Do not retry without user approval. |

---

## Verification Steps

1. Read `00_QUICK_START.md`.
2. Run at least one eval in `06_EVALS/`.
3. Check `03_PITFALL_LOG.md` before escalating.
4. Check `04_BOUNDARY_RISK_CARD.md` before using external tools.

If verification fails, stop and report:
- Which eval failed
- Expected result
- Actual result
- Suspected cause
- Recovery step from `03_PITFALL_LOG.md`

---

## Source / Risk Reminder

This is an independent Doramagic pack. Use `SOURCE_MAP.md` for evidence and source links. This pack is not affiliated with or endorsed by `firecrawl/firecrawl` unless explicitly stated.
