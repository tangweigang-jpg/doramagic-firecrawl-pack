# Pitfall Log / 踩坑日志

Project: `firecrawl/firecrawl` · 21 known pitfalls · Top 3 are immediately actionable below

---

## Top 3 — Act Now

These three cover the most common blocking issues. Check here first.

### P1 · SECURITY · RFC: Lightweight External Memory Capsule Pattern (HIGH/BLOCKING)

- **Symptom:** Upstream issue https://github.com/firecrawl/firecrawl/issues/3500 is open. Security/permission implications for agent workflows are unresolved.
- **Likely cause:** Security/permissions boundary not yet validated in current version.
- **Recovery:** Stop. Do not proceed with credential or permission-granting steps until you have inspected issue #3500 and confirmed it does not affect your use case.
- **Stop condition:** Stop when license, tool permission, or host compatibility is unclear.

### P2 · INSTALL · v2.4.0 installation condition

- **Symptom:** `pip install firecrawl` or `npm install firecrawl` succeeds but `firecrawl --version` fails, or Python version mismatch errors appear.
- **Likely cause:** Upstream release v2.4.0 introduced a Python-version-dependent condition that may not be resolved in all environments.
- **Recovery:** Check your Python version. If below 3.9, upgrade Python first. Verify with `python3 --version` and `firecrawl --version` before proceeding.
- **Reference:** https://github.com/firecrawl/firecrawl/releases/tag/v2.4.0

### P3 · RUNTIME · `/interact` with `language="python"` fails with `TargetClosedError` on scrape-bound sessions

- **Symptom:** Using `/interact` endpoint with `language="python"` on scrape-bound sessions produces a `TargetClosedError`.
- **Likely cause:** Known upstream bug — https://github.com/firecrawl/firecrawl/issues/3498
- **Recovery:** Do not retry with Python language on scrape-bound sessions. Switch to `node` language or use the batch scrape endpoint instead.
- **Reference:** https://github.com/firecrawl/firecrawl/issues/3498

---

## All Pitfalls — Full List

Navigate by category. Each entry links to its upstream source.

### Security / Permissions (7 items)

| # | Pitfall | Severity | Key Action |
|---|---|---|---|
| P1 | RFC: Lightweight External Memory Capsule Pattern (see Top 3 above) | HIGH | Stop and inspect #3500 |
| P7 | Downstream validation found risk — `no_demo` flag | medium | Do not use in production without sandbox review |
| P8 | No sandbox install executed yet; permissions unverified | medium | User must run sandbox verification before use |
| P9 | Scoring risk flagged — `no_demo` with medium severity | medium | Add to boundary card; flag for human review |
| P10 | Custom HTTP headers feature gap for self-hosted behind proxies | medium | Check v2.8.0 release notes for status |
| P11–P19 | Release-specific security notes (v2.0.1 through v2.9.0) | medium | Check each release page for security changelog before upgrading |

### Installation (1 item)

| # | Pitfall | Severity | Key Action |
|---|---|---|---|
| P2 | v2.4.0 installation condition (see Top 3 above) | medium | Verify Python version before install |

### Configuration (1 item)

| # | Pitfall | Severity | Key Action |
|---|---|---|---|
| P3 | `/interact` with `language="python"` fails with `TargetClosedError` (see Top 3 above) | medium | Use `node` language or batch scrape instead |

### Capability Assumptions (1 item)

| # | Pitfall | Severity | Key Action |
|---|---|---|---|
| P4 | README/docs assumed current; capability may differ from claims | medium | Convert assumptions to downstream verification checklist before stating as fact |

### Runtime / Behavior (1 item)

| # | Pitfall | Severity | Key Action |
|---|---|---|---|
| P5 | Batch scrape failures not emitted to webhook in all versions | medium | Check if webhook is required; if so, verify version supports it before relying on it |

### Maintenance / Community (3 items)

| # | Pitfall | Severity | Key Action |
|---|---|---|---|
| P6 | Maintenance活跃度 unknown — `last_activity_observed` missing | medium | Do not mark as high-trust; note unknown maintenance status in any recommendation |
| P20 | issue/PR response quality unknown | low | Sample recent issues to assess maintainer responsiveness before trusting fast replies |
| P21 | Release节奏 unknown — `release_recency` missing | low | Note install commands may drift from latest release; recommend checking tags before installing |

---

## How To Use This Log

1. When a failure occurs, **match the symptom** to the nearest pitfall above.
2. Check the **Recovery column** — it tells you what to do next.
3. Check the **Stop condition** — some pitfalls require you to stop and escalate, not retry.
4. If you discover a new failure mode not listed here, record it in the same format and add it to the appropriate category.

## Source Evidence

All pitfalls are linked to upstream GitHub issues or releases. Do not treat them as definitive conclusions — treat them as **actionable starting points** that require your own verification against the current version.

- Upstream repo: https://github.com/firecrawl/firecrawl
- Doramagic pack repo: https://github.com/tangweigang-jpg/doramagic-firecrawl-pack
- This log was compiled from community evidence signals; verify each item against your target version before acting.
