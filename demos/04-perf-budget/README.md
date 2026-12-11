# 04-perf-budget - Performance budgets

Turns the bundle size into an enforced budget.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `03-perf-profile`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `04-perf-budget` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| `apps/web/.size-limit.json` | New. One budget: the initial JS bundle (`dist/assets/index-*.js`) must stay under 165 KB. |
| `apps/web/package.json` | Adds the `budget` script (`size-limit`). |
| `package.json` | Adds the root `budget` script (build, then check the budget). |

Each `package.json` here is a whole-file overlay: the current `helpdesk-ai` file plus every script added up to this change, so it already contains the earlier changes' scripts.

Anything not listed here is unchanged from `3.2-perf-profile`.

## Verify

```bash
npm run budget   # passes after the 3.2 fixes; fails on the unoptimized baseline
```
