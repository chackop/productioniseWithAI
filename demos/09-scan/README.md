# 09-scan - Scan AI-written code and secure the agent

Adds a security gate.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `08-injection`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `09-scan` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| `scripts/security-gate.mjs` | New. Deterministic, offline gate. Blocks on: secrets in the working tree, `.env` not gitignored/tracked, raw-HTML sinks (`dangerouslySetInnerHTML`) in the web app, the AI reply bypassing its output guardrail, escalate-endpoint hardening regressions, and CRITICAL production dependency advisories. HIGH/MODERATE advisories are reported but non-blocking. |
| `package.json` | Adds the `security` script. |

Each `package.json` here is a whole-file overlay: the current `helpdesk-ai` file plus every script added up to this change, so it already contains the earlier changes' scripts.

Anything not listed here is unchanged from `6.3-injection`.

## Verify

```bash
npm run security
```
