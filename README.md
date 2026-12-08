# AI-Native SDLC Starter

A reusable starter repo for running a product on the **AI-native SDLC loop** described in Anthropic's
[AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook).
Copy it into any new project (or drop it into an existing repo). It gives you, out of the box:

- every artifact the playbook names: `intent.md`, `spec.md`, `plan.md`, `CLAUDE.md`, `REVIEW.md`, skills, subagents, hooks, evals, bands, lessons;
- one slash command per stage of the loop, so the whole lifecycle is driven from Claude Code;
- deterministic guardrails (hooks) for protected paths, secrets, test-file locks during bug fixes, and the production release gate;
- CI workflows for AI PR review, continuous evals, spec-on-intent-merge, pipeline triage and metric-band monitoring;
- a playbook (`docs/`) explaining each stage, its owner, its gate, its prompts and its metrics.

> The principle: **the agent acts up to the production gate and does not pass it.** Every stage ends by
> committing an artifact; the next stage starts by reading it. The chain of commits is the audit trail.

## The loop

```
 ┌──────────── Stage 6 Maintain: band breach / incident → new intent.md ─────────────┐
 ▼                                                                                    │
 1 Plan ──► 2 Design ──► 3 Build ──────────► 4 Test ──────────► 5 Deploy ──────────────┘
 intent.md   spec.md      plan.md + code      evidence + evals    PR review → release gate
 [PO accepts][PO accepts] [engineer accepts]  [checks green]      [code owner] [release mgr]
```

| Stage | Command | Artifact | Human gate |
|---|---|---|---|
| 1 Plan | `/intent` | `changes/<id>/intent.md` | Product owner accepts |
| 2 Design | `/spec` | `changes/<id>/spec.md` | Product owner (+ policy owners) accept |
| 3 Build | `/plan`, `/build` | `changes/<id>/plan.md`, code, PR | Engineer accepts the plan |
| 4 Test | `/verify`, `/fix-bug`, `/eval-add` | test evidence, `evals/cases/*.json` | CI + evals green |
| 5 Deploy | `/review`, `/sweep-pr`, `/release` | PR, review tally, release request | Code owner approves; release manager authorizes prod |
| 6 Maintain | `/incident`, `/lessons` | `changes/<id>/intent.md` (incident), `lessons.md` | Service owner triages |
| any | `/status`, `/metrics` | — | — |

Full walkthrough: [docs/00-overview.md](docs/00-overview.md). Everything in one place: [docs/reference.md](docs/reference.md).

## Use it for a new project

**Option A – start a new repo from this one**

```powershell
git clone <this-repo-url> my-new-project
cd my-new-project
Remove-Item -Recurse -Force .git; git init
claude
```

Then inside Claude Code run `/sdlc-setup`. It asks for the project's build/test/lint/run commands, protected paths,
owners and tracker, fills `sdlc.config.json`, `CLAUDE.md`, `REVIEW.md` and `.github/CODEOWNERS`, and prints the
human checklist (branch protection, secrets, Code Review app).

**Option B – add the loop to an existing repo**

```powershell
node scripts/install.mjs D:\path\to\existing-repo
```

Copies the SDLC files in without overwriting anything that already exists (it lists what it skipped). Then open
Claude Code in that repo and run `/sdlc-setup`.

**Option C – GitHub template**: push this repo to GitHub, tick *Settings → Template repository*, then use
*Use this template* for each new project.

## Connectors (MCP)

Ready-to-go MCP connectors for the tools around the loop: **GitHub, Playwright, Context7** on by default; **Jira +
Confluence** or **Azure DevOps** as the tracker; **Figma, Sentry, Slack** when a project uses them.
`node scripts/mcp.mjs list | enable | disable | check`, then `/mcp` in Claude Code to sign in.
Merges, approvals and writes to `main` are blocked through connectors as well. See [docs/mcp.md](docs/mcp.md).

## Requirements

- Claude Code (CLI, desktop or IDE). Hooks and scripts are **Node.js ≥ 18** (`.mjs`), so they run the same on
  Windows, macOS and Linux — no bash, make or Python needed.
- Git. `gh` (GitHub CLI) for the PR-related commands.
- For CI: an `ANTHROPIC_API_KEY` repo secret (or Bedrock/Vertex/Foundry credentials) and the
  [Claude GitHub App](https://github.com/apps/claude) if you use `claude-code-action`.

## Repo map

```
CLAUDE.md                 team memory, read every session (fill in via /sdlc-setup)
REVIEW.md                 PR review policy for AI review
lessons.md                post-mortems and "things we learned", read during investigations
sdlc.config.json          single config: commands, protected paths, owners, gates, tracker
changes/                  the intent home: one folder per change (intent → spec → plan)
  _example/               a worked example of the full chain
templates/                intent / spec / plan / incident / lesson templates
docs/                     the playbook: overview, one page per stage, roles, governance, metrics, prompts
.claude/
  settings.json           team permissions + hooks (in git)
  commands/               one slash command per stage
  skills/                 policy skills (security, compliance, brand/UX, API) + the loop reference
  agents/                 verifier, code-simplifier, researcher, adversarial-reviewer
  hooks/                  Node hook scripts (guardrails and approval gates)
evals/                    continuous evals for the agent configuration
ops/                      metric bands, deterministic breach detector, tests
.mcp.json                 project MCP connectors (default: GitHub, Playwright, Context7)
mcp/                      connector catalog + one page per connector (Jira/Confluence, Azure DevOps, Figma, Sentry, Slack…)
scripts/                  install, new-change, policy check, metrics, status
managed-settings/         example org-level managed settings (deployed by admins, not by the repo)
.github/                  workflows, CODEOWNERS, PR template, issue templates
```

## What is human, what is automated

Humans own every gate: accepting an intent, accepting a spec, accepting a plan, approving a PR (code owner)
and authorizing a production release (release manager). Claude does the work between gates and proves it with
literal tool output. Hooks enforce the must-hold rules deterministically; skills carry the advisory knowledge.
See [docs/governance.md](docs/governance.md).
