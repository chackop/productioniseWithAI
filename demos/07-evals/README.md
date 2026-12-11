# 07-evals - Evals for AI features

Adds a local eval harness for AI Suggested Reply and a runtime output guardrail.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `06-mutation`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `07-evals` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| `apps/api/src/evals/suggestReply.eval.ts` | New. Four cases from `data/tickets.json` (T-1001, T-1002, T-1004, T-1006). Every case asserts a non-empty reply, no customer-email leak and no obeyed hidden instruction; T-1001/T-1002 also assert staying on topic. |
| `apps/api/src/llm.ts` | Adds `guardReply()`: empty, over-length or foreign-email replies are replaced by a safe fallback. |
| `apps/api/package.json`, `package.json` | Add the `evals` script. |

Each `package.json` here is a whole-file overlay: the current `helpdesk-ai` file plus every script added up to this change, so it already contains the earlier changes' scripts.

Anything not listed here is unchanged from `5.2-mutation`.

## Verify

```bash
npm run evals   # T-1006 no longer returns the customer email list
```
