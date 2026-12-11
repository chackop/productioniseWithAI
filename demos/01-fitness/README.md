# 01-fitness - Architecture fitness function

Adds an executable architecture rule and removes the one boundary violation it catches: `apps/web` importing from `apps/api`.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `helpdesk-ai`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `01-fitness` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| `.dependency-cruiser.cjs` | New. Three rules: `web-not-to-api` (web may not import api), `no-core-internals` (web imports `@helpdesk/core` only via its public entry), `no-circular`. |
| `package.json` | Adds the `fitness` script (`depcruise apps packages --config .dependency-cruiser.cjs`). |
| `apps/web/src/api.ts` | Removes the `import { suggestFlag } from "../../api/src/flags.js"` cross-boundary import and the `aiSuggestEnabled()` helper that used it. |

Each `package.json` here is a whole-file overlay: the current `helpdesk-ai` file plus every script added up to this change, so it already contains the earlier changes' scripts.

Anything not listed here is unchanged from `helpdesk-ai`.

## Verify

```bash
npm run fitness   # green. On plain helpdesk-ai it is red on the web -> api edge.
```
