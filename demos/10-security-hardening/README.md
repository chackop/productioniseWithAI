# 10-security-hardening - Security challenge: harden the escalate endpoint

Adds an escalation endpoint with SSRF-safe webhook URL validation.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `09-scan`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `10-security-hardening` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| `apps/api/src/routes/escalate.ts` | New. `POST /api/tickets/:id/escalate`: strict body schema (unknown fields rejected), HMAC signing via `node:crypto` (no third-party signer), server-configured SSRF-validated webhook destination, and a note carrying only the escalated ticket's own fields. |
| `apps/api/src/server.ts` | Registers `escalateRoutes`. |
| `packages/core/src/webhook-url.ts`, `webhook-url.test.ts`, `index.ts` | New `isSafeWebhookUrl`: HTTPS only, rejects localhost, loopback, link-local (cloud metadata) and RFC 1918 hosts. Hostname guard only - it does not resolve DNS. Exported from core, with tests. |

Anything not listed here is unchanged from `6.4-scan`.

## Verify

```bash
npm run test
npm run security
```
