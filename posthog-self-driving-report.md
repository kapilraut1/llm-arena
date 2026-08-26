# PostHog Self-driving Setup Report

**Project:** LLM Arena  
**Date:** 2026-08-26  
**Inbox:** https://eu.posthog.com/project/258108/inbox

## Summary

Session Replay, Error Tracking, and Conversations (Support) products were turned on; six native signal sources were enabled so findings from those products reach the Self-driving inbox automatically. GitHub is connected so Self-driving can research issues in code and open draft fixes. A custom scout for per-model failure rates was created to cover a surface the built-in troop doesn't reach. Two Replay Vision scanners are armed and ready to watch session recordings the moment they arrive. Findings will start appearing in the [inbox](https://eu.posthog.com/project/258108/inbox) within ~30 minutes.

---

## AI data processing

**Status:** Approved (organization-level AI consent confirmed before this run started).

---

## GitHub

| | |
|---|---|
| **Status** | Connected during this run |
| **Organization** | kapilraut1 |
| **Repos granted** | 1 repository |

Self-driving uses this integration to research findings against the codebase and open draft PRs for what it can fix automatically.

---

## Products enabled

| Product | Status | Notes |
|---|---|---|
| Session Replay | already enabled | `posthog.init` has `disable_session_recording: false` — no code change needed |
| Error Tracking | already enabled | `posthog.init` has `capture_exceptions: true` — no code change needed |
| Support (Conversations) | **enabled this run** | Tickets only arrive once an inbound channel is connected — see Follow-ups |

---

## Signal sources

| source_product | source_type | Action |
|---|---|---|
| `signals_scout` | `cross_source_issue` | On by default — no row needed |
| `health_checks` | `health_issue` | **Created** (`01a03d8d-f975-7329-8db2-160ec91466ce`) |
| `error_tracking` | `issue_created` | **Created** (`01a03d8e-01d8-7640-b66c-3fb73ca312de`) |
| `error_tracking` | `issue_reopened` | **Created** (`01a03d8e-04af-7dda-87c1-6efbc34bda4f`) |
| `error_tracking` | `issue_spiking` | **Created** (`01a03d8e-0a5d-7051-a44f-1823c2049133`) |
| `session_replay` | `session_analysis_cluster` | **Created** (`01a03d8e-0c54-701b-b6bd-cd119932c329`); server set sample_rate 0.1 |
| `conversations` | `ticket` | **Created** (`01a03d8e-1191-763f-9f07-54e82e6ba7f3`); dormant until inbound channel connected |

---

## Connected tools

User cancelled the connected-tools selection — no external issue trackers, error trackers, or support desks connected. No responder rows created.

---

## Scout troop

**Run budget:** 100 runs/day (early access default) · 0 used today  
**Banner:** *"Scouts are in early access. Each project gets up to 100 scout runs a day. Contact team-self-driving@posthog.com if you need more."*  
**Total enabled:** 6 (5 built-in + 1 custom) — well under the 10-scout ceiling

### Enabled scouts

| Scout | Why enabled |
|---|---|
| `general` | Always on — watches cross-product correlations and surfaces no specialist covers |
| `ai-observability` | Primary surface: `@posthog/ai` fully wired; `captureAiGeneration` fires on every model response |
| `product-analytics` | Clear funnel events: `prompt_sent` → `model_answered` → `vote_cast` |
| `web-analytics` | Web app with `capture_pageview: "history_change"` and `capture_pageleave: true` active |
| `health-checks` | Fresh project — valuable for catching instrumentation issues early |
| `signals-scout-model-failure-rate` *(custom)* | Per-model API failures — not covered by any built-in (see Custom scouts) |

### Disabled scouts (22)

| Scout | Reason |
|---|---|
| `error-tracking` | Covered by native `error_tracking` signal source (enabled in step 4) |
| `session-replay` | Covered by native `session_replay` signal source (enabled in step 4) |
| `anomaly-detection` | No dashboard or insight history to baseline against yet |
| `apm` | No OpenTelemetry/distributed tracing in use |
| `conversations` | No inbound Conversations channel connected yet |
| `csp-violations` | No CSP reporting configured |
| `customer-analytics` | No group/accounts analytics — B2C app |
| `data-pipelines` | No CDP destinations, batch exports, or hog flows |
| `data-warehouse` | No warehouse sources connected |
| `experiments` | No active A/B experiments |
| `feature-flags` | No PostHog feature flags in use |
| `inbox-validation` | Fresh setup — no shipped fixes to validate yet |
| `insight-alerts` | No alerts configured yet |
| `logs` | PostHog logs product not in use |
| `mcp-tool-calls` | No MCP tool call telemetry |
| `observability-gaps` | General scout covers gaps; enable once more insights are saved |
| `replay-vision` | Scanners created this run — no accumulated observations yet |
| `revenue-analytics` | No payment SDK or revenue data |
| `skills-store` | Not a priority for initial setup |
| `surveys` | No surveys in use |
| `tasks` | No PostHog tasks configured |
| `web-vitals` | No traffic baseline yet; enable once recordings accumulate |

Any disabled scout can be turned on from the inbox as usage grows. To switch a scout to dry-run (runs but doesn't emit), set `emit: false` on its config in PostHog.

---

## Custom scouts

### Created: `signals-scout-model-failure-rate`

**What it watches:** Per-model failure rates in `model_answered` events. Speaks up when a specific OpenRouter model's failure rate in the last 24h exceeds 20% absolute (with ≥5 responses) OR exceeds 3× that model's own 7-day rolling baseline.

**Why no built-in covers this:**  
- `signals-scout-ai-observability` watches `$ai_*` events, which come from `captureAiGeneration`. That function is called only in `onFinish` (successful completions) — it never fires on `onError`. Model failures are tracked separately via `model_answered { status: "FAILED" }` and don't reach `$ai_*` events.  
- `error_tracking` catches JavaScript exceptions; model API failures are caught by `onError` in `stream-model-response.ts` and not re-thrown, so they never produce `$exception` events.

**Surfaces considered and ruled out:**  
- `signals-scout-arena-funnel` — proposed, declined by user. (Tip: saving a `prompt_sent → model_answered → vote_cast` funnel in PostHog lets the `product-analytics` scout catch conversion regressions automatically.)  
- LLM cost regression — covered by `ai-observability`.  
- Vote bias / leaderboard analytics — not a "something is broken" signal; better suited for a saved insight.

**Noise escape hatch:** Set `emit: false` on this scout's config in PostHog to switch it to dry-run (runs, logs, but writes nothing to the inbox).

---

## Replay Vision scanners

Replay Vision scanners are LLMs that watch individual session recordings on a schedule and push what they find directly into the Self-driving inbox. Each finding arrives at **half weight**; a finding needs independent corroboration before it is promoted into a full inbox report. The two scanners below are the only things in this setup that spend Replay Vision quota. The project has no recordings yet — the scanners are armed and start working automatically the day recordings begin.

| Scanner | Type | Watches | Query scope | Sampling | Est. monthly credits |
|---|---|---|---|---|---|
| Arena model response failures | monitor | Visibly broken UI: blank model panels, missing vote buttons, stuck spinners, locked composer | Sessions entering at `/` (the main arena page) — 50% random sample | 0.5 | 0 (no recordings yet) |
| Arena voting frustration | monitor | Users stuck or frustrated: hammering vote/submit buttons before models finish, rage-clicking unresponsive panels | All sessions with a `$rageclick` event — 100% | 1.0 | 0 (no recordings yet) |

The two monitors are disjoint: the breakage monitor owns the *where* axis (URL-scoped to the entry path); the frustration monitor owns the *what they did* axis (`$rageclick` gate only). This keeps corroboration independent.

---

## Follow-ups

- [ ] **Connect a Conversations inbound channel** so support tickets reach the inbox. In PostHog → Settings → Support, connect an email address, inbox widget, or Slack channel. The `conversations / ticket` responder is already enabled and will start receiving tickets automatically once a channel exists.
- [ ] **Save a funnel insight** for `prompt_sent → model_answered → vote_cast` in PostHog Insights. The `product-analytics` scout watches saved funnels for conversion regressions — without a saved insight, it has nothing to track yet.
- [ ] **Enable `signals-scout-replay-vision`** once the two new scanners have accumulated observations (a few days of traffic). That scout reads trends across observations and files reports on patterns; it has nothing to trend over yet.
- [ ] **Consider `signals-scout-web-vitals`** once traffic establishes a baseline. It watches Core Web Vitals per page against history — valuable once there's enough data.

---

## What happens next

The scout coordinator picks up fresh configs within ~30 minutes — the first scout runs fire then and draw from the project's daily budget (100 runs/day during early access). Scouts that find something file a report in the inbox; ones that find nothing close out cheaply. Replay Vision scanners start observing the moment session recordings arrive. Findings cluster into reports; immediately-actionable reports can kick off automated coding tasks that open draft PRs for review.

→ **Your inbox:** https://eu.posthog.com/project/258108/inbox
