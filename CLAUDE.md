# CLAUDE.md

<!-- Team memory, read by every Claude Code session. Keep it under one page. Filled in by /sdlc-setup;
     prune it whenever it grows. Anything Claude must ALWAYS obey goes in a hook, not here. -->

## Project
CHANGE-ME: one paragraph on what this product is, who uses it, and the main moving parts.

## Commands
Exact commands live in `sdlc.config.json` → `commands`. Summary:
- Install: `CHANGE-ME`
- Build: `CHANGE-ME` — healthy output ends with `CHANGE-ME`
- Test: `CHANGE-ME` — all green
- Lint: `CHANGE-ME` — zero warnings
- Run: `CHANGE-ME`

## Verifying your work
Run build, test and lint before you report a task done, and paste their literal output.
Never skip, delete or weaken a failing test; if a test fails, fix the code, not the test.
For UI changes: screenshot, compare with the mock or spec, adjust (two or three rounds is normal).
Before saying "done", run the `verifier` subagent and include its report.

## How we work (the SDLC loop)
- Every change lives in `changes/<id>/`: `intent.md` → `spec.md` → `plan.md`. Read all three before touching code.
- Start non-trivial work in **plan mode**. Do not edit files until the plan is accepted and committed as `plan.md`.
- If the implementation departs from `plan.md`, update `plan.md` in the same commit.
- Bug fixes: failing test first, commit it, then fix the code without editing the test (`/fix-bug`).
- Agent work reaches `main` only through a PR. Never push to `main`, never approve a PR, never deploy to production.
- Commit messages reference the change id, e.g. `[2026-12-05-export-csv] add CSV writer`.

## Conventions
CHANGE-ME: language/framework conventions, naming, error handling, logging rules, where new code goes.

## Architecture
CHANGE-ME: the 5–10 lines a new joiner needs: main modules, data flow, external services.

## Things Claude gets wrong
<!-- Add a line every time Claude repeats a mistake. Each line here should eventually become an eval. -->
- (none yet)
