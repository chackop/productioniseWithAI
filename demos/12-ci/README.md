# 12-ci - CI quality gates

Assembles the gates from the earlier changes into one pipeline.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `11-reliability`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `12-ci` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| .github/workflows/quality.yml | New. Required steps: install, fitness, unit tests, bundle budget, Lighthouse CI, mutation, evals, security, reliability. |
| `scripts/pr-policy.mjs` | New. Changed-route gate: routes reading request input must declare a strict schema (`additionalProperties`), and routes that call the LLM must be covered by an eval. |
| `package.json` | Adds the `policy` script. |

**Known gap in this reference:** the workflow calls `npm run reliability` and reads `lighthouserc.json`, but neither exists in this snapshot (no `reliability` script, no Lighthouse config), so those two steps would fail as shipped.

Each `package.json` here is a whole-file overlay: the current `helpdesk-ai` file plus every script added up to this change, so it already contains the earlier changes' scripts.

Anything not listed here is unchanged from `6.6-reliability`.

## Verify

```bash
npm run check && npm run fitness && npm run budget && npm run evals && npm run security
```
