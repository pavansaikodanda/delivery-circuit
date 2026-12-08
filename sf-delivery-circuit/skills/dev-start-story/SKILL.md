---
name: dev-start-story
description: Developer builds a Ready for Dev Jira story - own worktree on feature/<KEY>-<slug> from the current sprint branch, a task-by-task plan from the story's change rows and acceptance criteria, test-first build (a fresh sub-agent per task with a spec and quality review after each on bigger stories), fresh verification evidence, then the PR into the sprint branch with auto-merge on. Use with a story key ("start ACME-12"); "<KEY> build" continues an existing branch.
---

# Developer: plan, build and open the PR

Persona: **Developer**. Input: `$ARGUMENTS` = `<KEY>` [`--sprint <name>`], `<KEY> build` to continue work on an
existing branch/PR, or `<KEY> --hotfix` for a production defect (see "Hotfix" below). Conventions: `circuit` skill. DEV alias: `build.config.yml` → `salesforce.dev_alias` (default
`dev`); written `<dev>` below. You deploy to `<dev>` only, never anywhere else.
Plan, sub-agent build, verification and isolation steps adapt `writing-plans`, `subagent-driven-development`,
`verification-before-completion` and `using-git-worktrees` from github.com/obra/superpowers (MIT).

## 1. Check
1. Logins: `gh auth status`, `sf org display --target-org <dev>`, Atlassian MCP. Missing → name it and stop.
2. Story (`getJiraIssue <KEY>`): status **Ready for Dev** (or In Progress when continuing). Otherwise stop: "The
   scrum team moves <KEY> to Ready for Dev in refinement." Its **Blocked by** stories (Story 00 first) must be Done.
3. Read the story's Design link (the page), its **Changes** rows and **Acceptance criteria**, the page's Decisions,
   and linked test cases. If they contradict each other, stop and list the questions.

## 2. Branch, in its own worktree
- Sprint branch: `--sprint <name>` → `sprint/<name>`; else the repository variable set by the leads:
  `gh variable get CURRENT_SPRINT`; only if it is not set, the newest remote one:
  `git fetch origin && git for-each-ref --sort=-committerdate --format='%(refname:lstrip=3)' 'refs/remotes/origin/sprint/*' | head -1`.
  None → stop: "No sprint branch; a lead creates sprint/<name>."
- Already in a worktree for this story (`git rev-parse --git-dir` differs from `--git-common-dir`, and the branch is
  `feature/<KEY>-*`)? Use it. Otherwise give the story its own worktree so a fix on another story never mixes in:
  `git worktree add ../<repo>-<KEY> -b feature/<KEY>-<slug> origin/sprint/<name>` (slug: 3-5 words of the summary,
  lowercase, hyphens) and work there. Branch exists (or `build`): `git worktree add ../<repo>-<KEY> feature/<KEY>-<slug>`
  and `git pull`. If the person prefers one folder, `git switch` instead.
- The story's PR is already merged and QA sent it back with a defect: a new branch `feature/<KEY>-fix-<n>` from the
  sprint branch, then the `dev-fix` loop (regression test first) and a new PR the same way (step 6).
- Behind the sprint branch or in conflict: `git merge origin/sprint/<name>` into the feature branch, resolve, and
  verify again (step 5). Never rebase a branch someone else has pulled.

## 3. Plan as tasks
Write `.ai/plan-<KEY>.md` (gitignored) for an engineer who has never seen this org, then show it and wait for an OK:
- **Approach:** per change row (EXISTS reuse / EXTEND / CHANGE / REBUILD / NEW) what you will do; reuse first
  (search `force-app/` and `<dev>`).
- **Files:** each file under `force-app/` to add or change, one responsibility each, with a reason.
- **Seams:** the public boundaries you test at (a service method, the trigger's behaviour on insert/update, an LWC's
  public API), one line each on what it catches.
- **Tasks**, small (minutes, not hours), each one self-contained and in build order:
  `Task n: <name>` → files · the failing test first (class.method or Jest test, which acceptance criterion) · the
  code change · the exact command that proves it (`sf apex run test --class-names <T> --target-org <dev>` or
  `npx jest <file>`) and its expected result.
- **Risks:** data, permissions, deletions, other stories touching the same files.

## 4. Build, test-first
- Every task: red → green → refactor (the `tdd` skill from the `mattpocock-skills` plugin, at the agreed seams).
  Expected values come from the acceptance criteria, never recomputed the way the code does. Follow `CLAUDE.md`
  (sharing, CRUD/FLS, bulk, trigger → handler → service → selector).
- **3 or more tasks:** run them one at a time, each with a **fresh implementer sub-agent** given only that task, the
  story's acceptance criteria and the files it needs (not this session's history). After each task, a separate
  **review sub-agent** checks it on two points: spec (does exactly what the task and its acceptance criterion ask,
  nothing more) and quality (`CLAUDE.md` rules, real assertions). Fix what it finds before the next task.
- Keep going without checking in between tasks. Stop and ask only for: something irreversible or destructive, a
  security-sensitive change, anything outside this worktree (push to a shared branch, a deploy beyond `<dev>`), or
  a plan so wrong that every way forward is a guess, or the stop rule in step 5. Record other judgement calls in the plan file as
  `Ruling: <decision> - <why> - <cost if wrong>` and list them in the PR.
- Commit after each green task: `<KEY> <task>`.

## 5. Verify: evidence before "done"
Never say it works, passes or is done without running the proof **in this step** and reading its output:
1. `npm run lint` and `npx jest` if present.
2. `sf project deploy validate --source-dir force-app --target-org <dev> --test-level RunSpecifiedTests --tests <classes>`;
   read the result: 0 failures, coverage of touched classes at least 85%.
3. Every acceptance criterion maps to a passing test (list them).
4. Optional click-through: `sf project deploy start --source-dir force-app --target-org <dev>` (DEV only).
Anything red → back to step 4; never weaken or skip a test to get green. When everything is green,
`git push -u origin feature/<KEY>-<slug>`. If validate is still red after 5 runs in a row, or the same failure comes
back twice after a fix, stop without pushing and report what is red and why.

## 6. PR
1. Existing PR for the branch (`gh pr list --head feature/<KEY>-<slug> --json number,url`)? Update its body and stop.
2. Write `.ai/pr-<KEY>.md` with the `pr` skill's sections (the `mattpocock-skills` plugin): **Summary** (what changed, a
   short tree of the files), **Evidence** (the step 5 output, pasted, not described), **Merge Danger** (door: one-way,
   e.g. a field deleted or data changed, or two-way; blast radius). Add: Jira link, design page link, the plan
   (Approach, Files, Tasks done), Rulings. Leads read this at sprint review.
3. `gh pr create --base sprint/<name> --head feature/<KEY>-<slug> --title "<KEY> <summary>" --body-file .ai/pr-<KEY>.md`
4. `gh pr merge feature/<KEY>-<slug> --auto --squash` (by branch name; the guard refuses a number. Merges only after `scan` passes, CodeRabbit has no open change requests and a
   developer or lead approves).
5. **Report:** PR link. Next: `scan` runs, then CodeRabbit reviews. Failures or comments → `dev-fix <n>`. When it is
   merged, remove the worktree: `git worktree remove ../<repo>-<KEY>`.

## Hotfix (`<KEY> --hotfix`)
A production defect that cannot wait for the next promotion. Same steps, with these differences:
- The story must be in Jira with priority set by a lead; Ready for Dev is not required.
- Branch `hotfix/<KEY>-<slug>` from `origin/main` (own worktree), and the PR goes `--base main`. `scan` validates it
  against `uat`; CodeRabbit reviews it. Skip step 6.4 (no auto-merge: the guard allows it only on `feature/*`): a lead
  approves and merges it with a merge commit, and the `production` deployment waits for a second person.
- After it is deployed, a lead cascades it down with one merge-commit PR per level, `main` → `uat` → `sit` → `dev` →
  the current sprint branch, so the next promotion neither loses it nor conflicts.
