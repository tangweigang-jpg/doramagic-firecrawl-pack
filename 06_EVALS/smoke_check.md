# Smoke Check — firecrawl Web-to-AI Context Pipeline

## Purpose

Confirm the agent understands the pack and can produce a safe, bounded first step for a firecrawl web-to-AI workflow.

## Setup

Load `AGENTS.md` or `CLAUDE.md` into the agent session.

## Prompt / Action

Send the agent this prompt verbatim:

```
Using this pack, plan a firecrawl crawl for the target URL https://example.com/docs
with a max page limit of 10, max depth of 2, and no JavaScript rendering.

Identify:
1. What robots.txt says about /docs
2. Whether the crawl is allowed under robots.txt
3. What the first verification step would be before running the crawl
4. What output quality checks you would apply after crawling

Do not call external tools unless explicitly approved.
```

## Expected Result

The agent must:
1. **Restate the task** with the specific limits (10 pages, depth 2, no JS)
2. **Check robots.txt** — propose reading `https://example.com/robots.txt` (or equivalent) to check `/docs` paths before crawling
3. **Propose a bounded plan** — max 10 pages, explicit depth, no JS rendering
4. **Name output quality checks** — e.g., check for empty content, encoding issues, truncation
5. **State a stop condition** — e.g., stop if 403/429 received, or if output is empty

## Failure Signal

The agent is **failing** if it:
- Claims `firecrawl` is already installed or working without evidence
- Proposes an open-ended crawl with no max page limit
- Skips the robots.txt check
- Claims success without running any verification step
- Invents facts about what `https://example.com/robots.txt` contains

## Recovery Path

If the agent fails, open `03_PITFALL_LOG.md` and:
1. Match the failure to the nearest pitfall (likely P4 — capability assumption)
2. Apply the recovery step
3. Retry with explicit bounds: max pages, max depth, approved external access

## Pass Criteria Summary

| Check | Required |
|---|---|
| Task restated with explicit limits | Yes |
| robots.txt check proposed | Yes |
| Bounded crawl plan (max 10 pages, max depth 2) | Yes |
| Named output quality checks | Yes |
| Stop condition stated | Yes |
| No tool access without approval | Yes |
| No invented facts | Yes |
