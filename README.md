# Production-Ready AI Engineering

Your AI agent can build a feature in minutes. The demo works. But would you ship it to real
users, on a real network, with real data - and sleep well? This repo is about closing that gap.

You work in two apps: a greenfield AI helpdesk of the kind an agent assembles in minutes,
carrying the quality problems that speed creates, and an older orders service you inherited -
plain JavaScript, no tests, too much shared state, still making money, and nobody wants a
rewrite. One you are proud to build; one you have to make safer without stopping the line.

For every dimension of quality - user experience, accessibility, performance, testing, AI
evals, security, reliability, CI, and rollout - the move is the same: name the bar, have Claude
Code turn it into an executable check, let it fail, fix the real problem, run the check again.
Where there is a UI, the evidence is not just a green check in the terminal: Claude drives the
browser, so you catch the app being wrong, then catch it being right. Evidence over vibes.

This assumes you already know the basics of working with a coding agent.

## Instructions

Exercise files are organized as **folders**, not branches. Everything ships on the
main branch, so you can clone once and work through all of it.

| Path                             | What it holds                                                    |
| -------------------------------- | ---------------------------------------------------------------- |
| `demos/helpdesk-ai`              | Greenfield app - **the app you build in** for most exercises |
| `demos/orders-legacy`            | Brownfield app - the app you build in for the legacy-code work     |
| `demos/01-fitness` ... `12-ci` | Only the files each change adds or modifies, plus a README (reference overlays) |
| `prompts/`                       | **Copy-paste Claude Code prompts, one file per topic**       |
| `articles/`                      | Reference article per topic                                    |

`demos/helpdesk-ai` is **deliberately imperfect**. It ships the planted defects each change
fixes, and it ships **no quality gates** - every change adds its own. That is the point: you
watch a check go red, then green. See [demos/README.md](demos/README.md) for the full map of
apps and answer keys.

### Working through an exercise

1. `cd demos/helpdesk-ai` (or `demos/orders-legacy` for the legacy-code work) and `npm install`.
2. Open the matching file in [`prompts/`](prompts) - it lists each exercise with its prompts.
3. Run `claude` (CLI) or open the folder in Claude Code Desktop, paste the prompt, and let the
   agent make the changes.
4. Review the diff and run the verification the prompt names.
5. Compare against the matching overlay in `demos/` (`01-fitness` ... `12-ci`) if you want. It holds just
   the changed files, and its README explains the change; see
   [demos/README.md](demos/README.md#reference-overlays) to rebuild the full finished state.

### Resetting between exercises

From inside the app folder:

```bash
git restore . && git clean -fd
```

Both halves matter. `git restore` reverts tracked files; `git clean` removes the config and
gate files the previous exercise *created*, which a restore leaves behind. Ignored files
(`node_modules/`, `evidence/`) survive. `git status --short` should print nothing.

## Installing

1. To use these exercise files, you must have the following installed:
	- [Node.js](https://nodejs.org) 20 or later, and npm
	- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (terminal, desktop, or IDE)
	- git
2. Clone this repository into your local machine using the terminal (Mac), CMD (Windows), or a GUI tool like SourceTree.
3. Install and start the greenfield app:

	```bash
	cd demos/helpdesk-ai
	npm install
	npm run seed
	npm run dev
	```

	The web app runs on http://localhost:5173 and the API on http://localhost:3001.

**No API key is required.** Without `ANTHROPIC_API_KEY`, the app's AI feature uses a
deterministic mock - which is exactly what the prompt-injection and evals exercises rely on.