# 03-perf-profile - Profile and fix performance

Fixes the planted hot spots found by tracing: the LCP hero, the eager reporting bundle, wasted re-renders, and a per-request O(n^2) scan.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `02-verify-ux`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `03-perf-profile` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| `apps/api/src/routes/tickets.ts` | Related-ticket counts are computed once and cached (`relatedCache`) instead of on every `GET /api/tickets`. |
| `apps/web/index.html` | Preloads the hero image (`rel=preload`, `fetchpriority`, responsive `imagesrcset`). |
| `apps/web/src/App.tsx` | Hero uses a `<picture>` with WebP variants plus `width`/`height` to reserve space; `InsightsPanel` is `lazy()`-loaded behind `Suspense`. |
| `apps/web/src/components/InsightsPanel.tsx` | Reporting scans wrapped in `useMemo`. |

Anything not listed here is unchanged from `2.2-verify-ux`.

## Verify

```bash
npm run build -w @helpdesk/web   # reporting is now a separate chunk
# re-run Lighthouse and the API p95 check against the running app
```
