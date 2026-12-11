# Evidence library (reference captures)

These frames are **checked in on purpose**. They are the before/after visuals for each quality
change, captured once so you can see what "wrong" and "right" look like without spending the time
to generate them yourself.

**You do not need to reproduce these.** The default path for each change measures before/after
with a fast automated tool and prints the numbers in the terminal - that is the verification that
matters, and it takes seconds. Capturing annotated screenshots takes minutes, which is why it is an
opt-in add-on rather than the default.

If you *do* want to regenerate them, ask Claude Code to capture before/after frames. Frames you
generate land in these same folders and will show up as local modifications -
`git restore demos/helpdesk-ai/evidence` puts the reference set back.

## What is here

| Folder | Related overlay | Format | The story it tells |
| --- | --- | --- | --- |
| `ux-states/` | `02-verify-ux` | 15 screenshots | Silent failed submit and missing states → visible error + retry, loading, empty |
| `a11y/` | `05-a11y` | 8 screenshots + axe output | Low-contrast badges zoomed with their ratios, axe overlay → fixed |
| `perf/` | `03-perf-profile` | 4 screenshots + 2 Lighthouse reports | Oversized hero and a poor Lighthouse score → optimized, LCP far lower |
| `mutation/` | `06-mutation` | 2 screenshots + scores | Stryker report, surviving mutants → killed |
| `injection/` | `08-injection` | 2 screenshots | Leaked customer email list in the reply box → safe reply |
| `reliability/` | `11-reliability` | 2 screenshots + metrics | Hung UI and flat metrics → fast fallback + telemetry |
| `fitness/` | `01-fitness` | terminal output + 1 report | Gate red → green on the illegal `apps/web -> apps/api` edge |
| `perf-budget/` | `04-perf-budget` | terminal output | Bundle over budget → under |
| `perf-challenge/` | `03-perf-profile`, `04-perf-budget` | terminal output + summary | Budget and API p95 before/after |

The last three are terminal captures rather than screenshots - the proof is a number, not a
picture. Evals, security, CI and the brownfield work have no folder for the same reason: their
evidence is eval results, security findings, CI checks and a module map.

## Naming

`before-*.png` / `after-*.png` within a topic folder. Numbered prefixes (`before-1-badges.png`)
keep a multi-frame sequence in reading order.
