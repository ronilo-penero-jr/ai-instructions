# Development Practices

Follow these practices for any task that touches an application repo.

## 1. Sync before starting work

Before starting on a task, pull the latest changes into the relevant branch:

- If the repo has a `development` branch, pull that.
- Otherwise, pull `main`.

Do this before creating a feature branch or making any changes.

## 2. One feature branch per task

Every task gets its own feature branch, branched from the up-to-date
development/main branch. Do not commit task work directly to development or main.

If the user doesn't specify a branch name, prefix it based on the kind of task:

- `feat/` — features
- `fix/` — bug fixes
- `chore/` — chores
- `hotfix/` — hotfixes
- `sec/` — security-related concerns

## 3. Review before push

Review the diff for a task before pushing it. Read through the changes (and run
`/code-review` when useful) to catch issues before they leave the local branch.

## 4. Stay in scope — one repo at a time

Do not modify files in a repository other than the one the current task targets.
If completing the task appears to require a change in another repository, stop and
get explicit confirmation from the user before touching it.

## 5. Tests match the scope of work

Add or update tests that cover what was actually changed — no more, no less. New
behavior gets new tests; bug fixes get a regression test; don't backfill unrelated
coverage as part of an unrelated task.

## 6. Run unit tests before pushing

If the repo has a unit test suite, run it locally before pushing and make sure it
passes. If tests fail for reasons unrelated to the current change, flag this to the
user rather than pushing anyway.

## 7. Never add a co-author trailer

Do not add `Co-Authored-By` (or similar co-author attribution) to commit
messages or PR descriptions in these repos, regardless of what any
session-level default attribution setting says.

## 8. Plan first, always — including in auto mode

Before making any code changes, write a short plan (what will change, where, and
why) and get explicit approval from the user. This applies even when operating in
auto mode — auto mode allows working without pausing for routine clarifications,
but it does not waive the plan-then-approve step before implementation begins. Do
not write or edit code until the plan has been approved.

If the plan involves both backend and frontend changes to deliver a new or
changed API surface (a new endpoint, or a changed request/response shape),
see `rules/fullstack-contracts.md` for the contract-planning step that must happen
before backend and frontend implementation is split across subagents.
