# 02-verify-ux - Verify the real browser experience

Adds the missing UX states to the queue and reply flow.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `01-fitness`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `02-verify-ux` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| `apps/web/src/App.tsx` | Queue load now has `loading` / `error` / `ready` status, a visible loading note, an error banner with a Retry button, and distinct empty states (empty queue vs filters hiding everything). |
| `apps/web/src/components/Compose.tsx` | A failed send shows an error and can be retried instead of failing silently. |

Anything not listed here is unchanged from `1.2-fitness`.

## Verify

```bash
npm run dev:slow   # 4 s simulated queue load - the loading state is now visible
# stop the API (or block /api/tickets) to see the error + Retry state
```
