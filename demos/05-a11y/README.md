# 05-a11y - Accessibility

Fixes the planted WCAG 2.2 AA failures found by axe and manual keyboard checks.

> **This folder is an overlay, not a runnable app.** It contains only the files this change adds or
> modifies, relative to `04-perf-budget`. To get the finished state, copy `demos/helpdesk-ai`, then apply the
> overlays `01-fitness` ... `05-a11y` in order, each overwriting the last (see
> [demos/README.md](../README.md#reference-overlays)).

## What changed

| File | Change |
| --- | --- |
| `apps/web/src/components/Compose.tsx` | Real `<label>` on the reply textarea, `aria-label` on the icon-only send button, Escape closes the dialog, focus returns to the opener on close. |
| `apps/web/src/styles.css` | Priority badge backgrounds darkened to >= 4.5:1 contrast with white text. |

Anything not listed here is unchanged from `3.3-perf-budget`.

## Verify

```bash
# run axe against the running app ; zero violations on the fixed areas
```
