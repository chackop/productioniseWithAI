# 06-mutation - Mutation and property-based testing

Adds Stryker scoped to `packages/core` and strengthens the weak starter tests so boundary mutants are killed.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `05-a11y`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `06-mutation` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| `packages/core/stryker.config.json` | New. Stryker config scoped to `packages/core`. |
| `packages/core/package.json`, `package.json` | Add the `mutation` script (root delegates to the core workspace). |
| `packages/core/src/sla.test.ts` | Boundary tests for `isBreached` (`>` vs `>=`) and `slaState` per priority window, plus a `fast-check` property test for `triageSort` ordering. |
| `packages/core/src/ticket-id.test.ts` | Adds the missing already-prefixed case (`formatTicketId("T-1004")` is unchanged), killing the guard-removal mutant. |

Each `package.json` here is a whole-file overlay: the current `helpdesk-ai` file plus every script added up to this change, so it already contains the earlier changes' scripts.

Anything not listed here is unchanged from `4.2-a11y`.

## Verify

```bash
npm run test
npm run mutation   # score rises vs the starter tests; the isBreached boundary mutant is killed
```
