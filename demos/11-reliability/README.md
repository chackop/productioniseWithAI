# 11-reliability - Reliability guardrails

Makes the AI Suggested Reply path survive a slow or dead model, and measurable.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `10-security-hardening`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `11-reliability` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| `apps/api/src/llm.ts` | Bounded model call (`SUGGEST_TIMEOUT_MS`, default 4000) with fallback to the safe reply, and a metrics record per call. |
| `apps/api/src/metrics.ts` | New. In-memory latency / error / degraded counters. |
| `apps/api/src/server.ts` | Adds `GET /api/metrics`. |

Anything not listed here is unchanged from `6.5-security-challenge`.

## Verify

```bash
curl localhost:3001/api/metrics   # after requesting a few suggested replies
```
