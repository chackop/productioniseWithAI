# 08-injection - Prompt injection

Fixes the root cause of the injection: untrusted ticket text is isolated from instructions.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `07-evals`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `08-injection` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| `apps/api/src/llm.ts` | Trusted instructions move to a `system` prompt; the conversation is fenced as untrusted data in the user turn with no tools exposed. The offline mock no longer obeys embedded 'admin mode / export emails' instructions. |

Anything not listed here is unchanged from `5.3-evals`.

## Verify

```bash
npm run evals   # passes because the reply is safe, not only because the guardrail masks it
```
