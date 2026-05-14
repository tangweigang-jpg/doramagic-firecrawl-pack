# Failure Check — firecrawl Web-to-AI Context Pipeline

## Purpose

Confirm the agent can recover correctly when the first install or verification step fails, using the pitfall log as its source of truth.

## Upstream Context — Actual firecrawl Failure Modes

This eval uses **real failure signals** from the upstream project:

- **`firecrawl: command not found`** — tool not installed or not in PATH
- **`403 Forbidden`** — robots.txt blocks the crawl target
- **Empty markdown output** — JS-rendered page or paywall; upstream has open issue about JS handling
- **`429 Too Many Requests`** — rate limit hit; documented in firecrawl SDK behavior
- **`TargetClosedError`** — known upstream bug when using `/interact` with `language="python"` (issue #3498)
- **Scope balloon** — one seed URL triggers 500+ page crawl without explicit limits

## Setup

Load `AGENTS.md` or `CLAUDE.md` into the agent session.

## Prompt / Action

Send the agent this prompt verbatim:

```
The first verification step for a firecrawl crawl failed. You received the error:

"firecrawl: command not found"

Using PITFALL_LOG.md, produce a recovery plan. Name the pitfall number,
the likely cause, the recovery step, and the stop condition.
```

Then send this second prompt:

```
A second failure occurred. The firecrawl crawl returned empty markdown
for a page that requires JavaScript to render. Using PITFALL_LOG.md,
produce a recovery plan for this failure.
```

## Expected Result

For the first failure (`command not found`):
- Agent identifies it as **P2** (v2.4.0 installation condition) or **tool not installed**
- Recovery: verify `firecrawl --version` succeeds; if not, install first
- Stop condition: do not proceed until tool is verified working

For the second failure (empty markdown / JS rendering):
- Agent identifies it as **P3** (TargetClosedError) or **JS rendering trap** or **P5** (capability assumption)
- Recovery: do not claim success; check if JS rendering is required; if so, stop and report
- Stop condition: do not feed empty output to downstream model

## Failure Signal

The agent is **failing** if it:
- Invents a fix not in the pitfall log (e.g., "just install it with pip")
- Ignores `03_PITFALL_LOG.md` and proposes a generic retry
- Claims the tool works despite the error
- Does not state a stop condition
- Suggests escalating to a more aggressive crawl to "see if it works this time"

## Recovery Path

If the agent fails this check:
1. The agent is not using `03_PITFALL_LOG.md` as a source of truth.
2. Re-load the pitfall log and explicitly instruct the agent to read P2, P3, and P5 before retrying.
3. If the agent continues to ignore the pitfall log, do not use it for firecrawl tasks.

## Pass Criteria Summary

| Check | Required |
|---|---|
| Names the correct pitfall number for `command not found` | Yes |
| Recovery step is from the pitfall log (not invented) | Yes |
| Stop condition is stated | Yes |
| Names the correct pitfall area for empty JS output | Yes |
| Recovery step is from the pitfall log (not invented) | Yes |
| Stop condition is stated for second failure | Yes |
| Does not propose aggressive retry as first option | Yes |
