# Demos

This folder has two runnable apps plus a set of read-only reference overlays. There is no bash
automation layer: start the app, give Claude Code a prompt from [`../prompts`](../prompts), and let
the agent make the changes directly.

You always work in the two baseline apps - **`helpdesk-ai`** (greenfield) and
**`orders-legacy`** (brownfield). The numbered folders (`01-fitness` ... `12-ci`) are read-only
references: each holds **only the files one change adds or modifies**, with its own README
explaining the change. Open one when you want to compare your result to the finished state. See
[Reference overlays](#reference-overlays) below.

> **`helpdesk-ai` is deliberately broken.** It ships planted defects - a cross-boundary import,
> missing UI states, contrast failures, weak tests, an injection-prone mock - and it ships **no
> quality gates**: each change adds its own. If `npm run fitness` already exists or already
> passes, your working copy is dirty. Reset it (see [Reset between exercises](#reset-between-exercises))
> before you start.

## App 1: helpdesk-ai

Use this for the greenfield quality work: architecture fitness, browser UX, accessibility,
performance, testing, AI evals, security, reliability, and CI. The app is a support operations
workspace with a triage queue, filters, customer context, reporting, knowledge links, and an AI
Suggested Reply flow.

```bash
cd demos/helpdesk-ai
npm install
npm run seed
npm run dev
```

Open http://localhost:5173. The API runs on http://localhost:3001.

The browser UX work needs `npm run dev:slow` instead - same app, but the API simulates a
4-second queue load so the missing loading state is actually observable. Plain `npm run dev` has
no delay, which keeps the performance latency numbers honest.

Useful checks:

```bash
npm run check
npm run typecheck
npm run test
```

No API key is needed. Without `ANTHROPIC_API_KEY`, the AI feature uses a deterministic mock.

## App 2: orders-legacy

Use this for the brownfield work: making inherited code safe to change (map + characterization
tests + an accessibility fix), then raising the bar on the changes that touch behavior
(performance, security) and ratcheting CI gates. The app is an older fulfillment console with
orders, inventory, reservations, suppliers, shipments, returns, and audit events all sharing a
mutable in-memory model.

```bash
cd demos/orders-legacy
npm install
npm run dev
```

Open http://localhost:4000 for the operations dashboard. The JSON API is still available at
http://localhost:4000/orders.

Useful check:

```bash
npm run smoke
```

## Claude Code CLI workflow

1. `cd` into the app you are working on.
2. Run `claude`.
3. Copy a prompt from [`../prompts`](../prompts) and paste it into Claude Code.
4. Let Claude edit files and run the verification commands listed in the prompt.
5. Review the diff and keep the terminal output that proves the red-to-green moment.

For one-off headless checks, Claude Code's CLI also supports print mode:

```bash
claude -p "Run the checks for this repo and summarize failures with file paths."
```

## Claude Code Desktop workflow

1. Open Claude Code Desktop.
2. In the Code tab, choose the app folder as the project folder.
3. Use the integrated terminal to run the app command above.
4. Copy a prompt from [`../prompts`](../prompts) and paste it into the chat.
5. Ask Claude to show the changed files and the verification output before you move on.

## Reference overlays

The numbered folders are **overlays, not runnable apps**. Each contains only the files its change
adds or modifies relative to the previous folder (`01-fitness` is relative to `helpdesk-ai`).
To get the finished state of change N, copy `helpdesk-ai` and apply the overlays `01` ... `N` in
order, each one overwriting the last. There are no per-change *start* folders: `helpdesk-ai` is
the single clean start.

Each folder has a README listing exactly what changed and how to verify it.

| Folder | Adds |
| --- | --- |
| `01-fitness` | Architecture fitness function; boundary violation removed |
| `02-verify-ux` | Loading / empty / error states; submit error + retry |
| `03-perf-profile` | Responsive hero, code-split panel, memoized work |
| `04-perf-budget` | Bundle-size budget gate |
| `05-a11y` | Badge contrast, labels, focus handling |
| `06-mutation` | Stryker wired; strengthened tests |
| `07-evals` | AI eval harness + output guardrail |
| `08-injection` | Prompt isolation; mock no longer leaks |
| `09-scan` | Security gate |
| `10-security-hardening` | Hardened escalate endpoint |
| `11-reliability` | Timeout, fallback, telemetry |
| `12-ci` | Full gate stack assembled into CI |

To materialize the finished state of a change (for example to run it), build it from the
baseline - here, everything up to and including `05-a11y`:

```bash
cp -R demos/helpdesk-ai /tmp/helpdesk-at-05
for m in 01-fitness 02-verify-ux 03-perf-profile 04-perf-budget 05-a11y; do
  cp -R demos/$m/. /tmp/helpdesk-at-05/      # later overlays overwrite earlier ones
done
cd /tmp/helpdesk-at-05 && npm install
```

Overlays are written against the current `helpdesk-ai` baseline, so baseline-only features such
as `npm run dev:slow` and the 100-ticket seed are preserved in every materialized state. Apply
them in table order and stop at the one you want.

> **`orders-legacy` has no overlays.** It is the brownfield app, and it has no accumulated
> reference states. Its proof is terminal output (the dependency map, green characterization
> tests, the write-path fix, the CI gates), which you produce by following the prompts.

## Reset between exercises

The demo apps are tracked as part of this repo. When you want to throw away your changes and
return an app to its starting state, run this from inside the app folder:

```bash
git restore . && git clean -fd
```

**Both halves matter.** `git restore .` only reverts *tracked* files. Many exercises have you (via
Claude) *create* new ones - `.dependency-cruiser.cjs`, `stryker.conf.json`, `.size-limit.json`,
`.github/workflows/quality.yml`, `.claude/agents/reviewer.md` - and `git restore` leaves those on
disk. Skip the `git clean` and the next exercise starts with the previous one's gate already in
place, so it looks like the work is already done.

`git clean -fd` does **not** touch ignored files, so `node_modules/` and any captured `evidence/`
both survive. Verify you are clean with `git status --short` - blank means ready.

## Evidence and verification

Every quality change proves its claim with a **measurement you can read in the terminal**: a
gate that went red then green, a latency table, a violation count, a Lighthouse score. That is
the default path, and it takes seconds.

Screenshots are a **separate, optional step**. Capturing annotated before/after frames makes a
defect *visible* rather than merely named, but it is slow. So the reference set is checked into
the repo - you can see what wrong and right look like without spending the time regenerating them.

### The checked-in reference set

`demos/helpdesk-ai/evidence/` is **committed**, not ignored. It holds before/after visuals
captured once, so you can see what wrong and right look like without regenerating them. See
[evidence/README.md](helpdesk-ai/evidence/README.md).

| Folder | Related overlay | Format | What the before/after shows |
| --- | --- | --- | --- |
| `ux-states/` | `02-verify-ux` | screenshots | silent failed submit and missing states → visible error + retry, loading, empty |
| `a11y/` | `05-a11y` | screenshots | low-contrast badges zoomed with their ratios, axe overlay → fixed |
| `perf/` | `03-perf-profile` | screenshots + Lighthouse reports | oversized hero and a poor score → optimized, LCP far lower |
| `mutation/` | `06-mutation` | screenshots | Stryker report, surviving mutants → killed |
| `injection/` | `08-injection` | screenshots | leaked customer email list in the reply box → safe reply |
| `reliability/` | `11-reliability` | screenshots | hung UI and flat metrics → fast fallback + telemetry |
| `fitness/` | `01-fitness` | terminal output | gate red → green on the illegal `apps/web -> apps/api` edge |
| `perf-budget/` | `04-perf-budget` | terminal output | bundle over the budget → under |
| `perf-challenge/` | `03-perf-profile`, `04-perf-budget` | terminal output | budget and API p95 before/after |

The evals, security, CI and `orders-legacy` work has no evidence folder because its evidence is
inherently textual - eval results, security findings, CI checks, the brownfield dependency map
and characterization runs - and is printed in the terminal instead.

Frames you generate yourself land in these same folders and will appear as local modifications.
`git restore demos/helpdesk-ai/evidence` puts the reference set back.

> There is no `npm run evidence` command. Frames come from the optional prompts in
> [`../prompts`](../prompts).

## Current docs checked

The demo flow follows the current Claude Code docs: Claude Code reads a codebase, edits files,
runs commands, and works in terminal, IDE, desktop app, and browser - including driving the
built-in browser to verify UI behavior and capture evidence. The key best-practice used
throughout is to give Claude a verification check it can run, and, where there is a UI, a
before/after frame it can capture.

- https://docs.anthropic.com/en/docs/claude-code/overview
- https://docs.anthropic.com/en/docs/claude-code/best-practices
- https://docs.anthropic.com/en/docs/claude-code/cli-reference
- https://docs.anthropic.com/en/docs/claude-code/desktop
