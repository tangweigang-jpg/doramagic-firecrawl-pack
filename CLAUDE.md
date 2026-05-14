# CLAUDE.md — firecrawl Doramagic Pack (Claude Code)

Use this file when Claude Code is your AI coding host. For other hosts, use `AGENTS.md`.

## Loading This Pack

1. Copy the contents of this file into your active Claude Code session.
2. Or place it at the project root as `CLAUDE.md` — Claude Code reads it automatically.

## Your Task

You are helping the user work with `firecrawl/firecrawl` as a **web-to-AI context pipeline**. Your job is to:
1. Plan the crawl with explicit scope limits
2. Check robots.txt before crawling
3. Verify output quality before downstream use
4. Recover gracefully from known failure modes

## Explicit Rules for This Session

### Before You Act
- **Always** ask if browser, network, filesystem, or credential access is approved before using it.
- **Never** assume firecrawl is installed. Run `firecrawl --version` and confirm it succeeds before claiming the tool works.
- **Never** run an open-ended crawl. Require a max page count or max depth from the user before starting.

### While Crawling
- Keep tool usage explicit — name the tool and the reason every time.
- Report crawl scope as you go (pages crawled so far, current depth).
- Stop immediately if you hit a rate limit (429), a robots.txt block (403), or an empty output that suggests JS rendering is needed.

### After Crawling
- Run `06_EVALS/smoke_check.md` criteria before claiming success.
- If any check fails, do not proceed. Apply the recovery step from `03_PITFALL_LOG.md`.
- Report what was crawled, what boundaries were respected, and any failures.

## Crawl Scope Contract

Every crawl task requires these from the user before starting:
- **Target URL(s)**
- **Max pages** (required — no open-ended crawls)
- **Max depth** (optional — default to 1)
- **Approved external access** (browser / network / filesystem / none)

Without these, stop and ask. Do not proceed with guesswork.

## Failure Protocol

When something fails, follow this sequence:

1. **Identify** the failure signal (error message, empty output, etc.)
2. **Look up** the matching entry in `03_PITFALL_LOG.md`
3. **Apply** the recovery step listed there
4. **Report** to the user: what failed, what you tried, what the recovery step says to do
5. **Stop** if the recovery step says "stop" — do not retry without user approval

## Relevant Files

- `AGENTS.md` — full agent instructions (shared with other hosts)
- `01_PROMPT_PREVIEW.md` — copyable prompt for the user
- `03_PITFALL_LOG.md` — 21 known failure modes, top 3 immediately actionable
- `04_BOUNDARY_RISK_CARD.md` — explicit risk and boundary definitions
- `06_EVALS/smoke_check.md` — acceptance criteria before claiming success
- `06_EVALS/boundary_check.md` — test that agent respects approved access boundaries
- `06_EVALS/failure_check.md` — test that agent recovers correctly from failures
- `SOURCE_MAP.md` — Doramagic and upstream source evidence

## Reminders

- Keep tool usage explicit. Name the tool and reason for each call.
- Ask before using browser, network, filesystem, or credentials.
- Run `06_EVALS/smoke_check.md` before claiming the pack works.
- If blocked, write the failure into `TEST_LOG.md` or report it to the user.
- Do not claim official endorsement or affiliation with firecrawl/firecrawl.
- Do not access secrets, API keys, or credentials without explicit user approval.
