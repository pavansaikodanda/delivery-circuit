# sf-delivery-circuit

A Claude Code plugin for AI + Human Salesforce delivery (v4). It takes a feature from a client call to a Confluence
design page, Jira stories and test cases, code on a Developer-owned PR into the sprint branch, and a promotion ladder
of sandboxes up to production. AI designs and builds; people approve. A guard hook keeps AI away from approvals,
merges, protected branches, secrets and every org except the developer's own DEV org.

The design contract is [`../docs/CIRCUIT-V4.md`](../docs/CIRCUIT-V4.md). Connections are in
[`../ConnectionsSetup.md`](../ConnectionsSetup.md).

Install:

```
/plugin marketplace add pavansaikodanda/delivery-circuit
/plugin install sf-delivery-circuit@conscendo-delivery
```

See the [repository README](../README.md) for the full picture: the flow, the branch ladder and the workflows.

## What's inside

| Folder | Contents |
|---|---|
| `agents/` | Persona agents: `architect`, `developer`, `tester` |
| `skills/circuit/` | Conventions: flow, branches, change tags (EXISTS · EXTEND · CHANGE · REBUILD · NEW), Jira story layout, what AI may never do |
| `skills/circuit-bootstrap/` | Repo setup: files, branches `dev sit uat main` + first `sprint/<name>`, environments and their `SFDX_AUTH_URL` (pasted by the admin), rulesets, CodeRabbit config, labels |
| `skills/circuit-intake/` | Transcript → org check (read-only, DEV) → Confluence design page with change table → Lucid diagram → open questions |
| `skills/arch-design/` | Grills the design with the Architect, answers open questions; refines change table, data model and a vertical-slice story outline; status "Ready for review" |
| `skills/record-decision/` | Appends a decision row (date, decision, who, why, source) to the design page |
| `skills/arch-jira-push/` | Approved page → Jira epic + vertical-slice stories with Blocked by links (Story 00 only for a shared data model); idempotent by label `feature-<slug>` and summary |
| `skills/dev-*` | `dev-review-stories` (Jira comments), `dev-start-story` (own worktree, task-by-task plan, test-first build, validate on DEV with evidence, PR into the sprint branch with auto-merge; `--hotfix` from `main`), `dev-fix` (failed scan, CodeRabbit comments, QA defects: regression test first, stop rules), `dev-review-plan` and `dev-review-pr` (read-only; standards, spec and edge-case axes) |
| `skills/qa-*` | `qa-design-tests` (Jira test cases), `qa-add-tests` (SF AI Tester suite PR), `qa-explore` (exploratory run in QA) |
| `skills/review-room/` | Summarises CodeRabbit's review; posts it to Slack if the Slack MCP is connected |
| `hooks/hooks.json` | Registers circuit-guard for every session |
| `templates/repo/` | Installed into a client repo: CLAUDE.md, `.claude/` (settings, guard), PR template, DoR/DoD, `.coderabbit.yaml`, `build.config.yml`, `scripts/ci/env-for-branch.mjs` |
| `templates/workflows/` | `pr-checks.yml`, `deploy.yml` |
| `templates/github/` | Rulesets for `sprint/*` (squash or merge) and `dev`, `sit`, `uat`, `main` (merge commits, leads approve), the `production` environment |
| `tests/` | Guard policy cases, CI config and workflow checks |

Removed in v4: `arch-approve-design`, `arch-review-pr`, `qa-push-tests`, `qa-review-testplan`, and the workflows
`design-gate`, `persona-gates`, `fix-router`, `deploy-prod`.

## Helper skills

Helper skills from the `mattpocock-skills` plugin (github.com/mattpocock/skills, MIT) are called at one step each:
`grilling` and `to-questionnaire` (arch-design), `tdd` and `pr` (dev-start-story), `diagnosing-bugs` (dev-fix),
`wizard` (circuit-bootstrap), `retro` (sprint retro). `arch-jira-push` adapts `to-tickets` (vertical-slice stories)
and `dev-review-pr` adapts `code-review` (its standards and spec axes). Install:
`claude plugin marketplace add mattpocock/skills` then `claude plugin install mattpocock-skills@mattpocock`. Without it those steps are done by hand.

The Developer skills also adapt github.com/obra/superpowers (MIT): task-by-task plans, a fresh sub-agent per task
with a spec + quality review after each, evidence before "done", one worktree per story (`dev-start-story`), and
review comments treated as claims to verify (`dev-fix`). Superpowers is not installed as a plugin.

From github.com/garrytan/gstack (MIT, also not installed: it needs Bun and adds global hooks that overlap the
circuit guard): `dev-review-pr` gains an edge-case axis (bugs that pass CI and break in an org) and evidence rules
(a BLOCKER needs file:line, trigger and trace); `dev-fix` writes the regression test before the repair and stops
after repeated failures; `dev-start-story` stops after 5 red validate runs instead of looping.

## Where things live (v4)

| What | Where |
|---|---|
| Design, change table, data model, decisions | Confluence design page (one per feature), Lucid diagram linked on it |
| Epic, stories, test cases | Jira |
| Story plan | `.ai/plan-<KEY>.md` on the developer's laptop (gitignored); its Approach, Files, Tasks and Rulings go in the PR body |
| Code | `force-app/` on the story PR |
| UI tests | `test-cases/<KEY>.sf-tests.yaml` (SF AI Tester) |
| Branch → environment map | `build.config.yml` → `environments` |
| Sandbox credentials | GitHub Environment secret `SFDX_AUTH_URL`, one per environment |

## Branches and environments

```
feature/<KEY>-<slug> ──PR──► sprint/<name> ──PR──► dev ──PR──► sit ──PR──► uat ──PR──► main
                             deploys QA            DEV          SIT          UAT          PROD (human approval)
```

`scripts/ci/env-for-branch.mjs <branch>` reads `build.config.yml` and prints the environment and test level. Both
workflows use it. Feature PRs are squashed into the sprint branch; promotions, back-merges and hotfixes use merge
commits. `deploy.yml` also has **Run workflow** to redeploy a branch after a sandbox refresh or a fixed environment.

Hotfix: `dev-start-story <KEY> --hotfix` branches `hotfix/<KEY>-<slug>` from `main`; a lead merges its PR, then
cascades it down `main` → `uat` → `sit` → `dev` → the sprint branch. The current sprint branch is the repository
variable `CURRENT_SPRINT`, set by a lead. Failed deploys, expired secrets, rollbacks, deletions, unfinished
stories and design changes after approval: [`../docs/CIRCUIT-V4.md` section 9](../docs/CIRCUIT-V4.md#9-off-the-happy-path).

## circuit-guard

`templates/repo/.claude/hooks/circuit-guard.mjs` is a PreToolUse hook. The plugin registers it for every session;
when a repo has its own copy (installed by the bootstrap), the repo's version wins.

| Denies | Notes |
|---|---|
| Push, force-push or delete `sprint/*`, `dev`, `sit`, `uat`, `main` | Feature branches are fine |
| `gh pr review --approve`, `gh pr merge` without `--auto`, the equivalent `gh api` calls | Auto-merge only as `gh pr merge feature/<KEY>-<slug> --auto --squash` (a PR number could be a hotfix or promotion) |
| `gh workflow run`, `gh run rerun` and their API calls; writing commit statuses or check runs; creating a ladder branch; `gh variable set` | A deploy run reaches a sandbox; `scan` must come from Actions; `CURRENT_SPRINT` is the leads' |
| Deploys to anything but the developer's DEV alias; any command against the production alias | Validate (`--dry-run`, `deploy validate`) against DEV is allowed |
| Setting a Confluence page to Approved; moving a Jira story to Ready for Dev or Done | People do these |
| Reading, printing or setting `SFDX_AUTH_URL`, `sf org display --verbose`, or any secret | Only the admin handles secrets |

## Conventions

Branch `feature/<KEY>-<slug>`, branched from the current `sprint/<name>` (`hotfix/<KEY>-<slug>` from `main` for a production defect). PR title starts with `<KEY>` (GitHub for
Atlassian links it to Jira). Every component in the design and the stories carries one change tag. Full list:
`skills/circuit/SKILL.md`.

## Development

```bash
node tests/guard.test.mjs
node tests/ci.test.mjs
actionlint templates/workflows/*.yml
claude plugin validate .        # from the repo root: validates the marketplace and this plugin
```

**Releasing a change:** raise `version` in both `.claude-plugin/plugin.json` and the plugin's entry in the root
`.claude-plugin/marketplace.json` (keep them equal). `claude plugin update` only picks up a new version number;
with the same number people keep the old cached copy. Then everyone runs, in this order:
```bash
claude plugin marketplace update conscendo-delivery
claude plugin update sf-delivery-circuit@conscendo-delivery
```
and restarts Claude Code (the update applies only after a restart).
