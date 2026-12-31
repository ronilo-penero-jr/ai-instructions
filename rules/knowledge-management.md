# Knowledge Management

Applies to any project repo. Two complementary stores: `docs/` for settled
knowledge, `job-queue/` for work in flight. Don't conflate them — a job's
folder is working memory, not a place for knowledge to live once the job is
done.

## `docs/` — the project's knowledge base

All decisions, approved research, and guidelines for the project live in
`docs/`. Update it as part of the same change that makes the decision, not as
a follow-up — an undocumented decision isn't actually decided yet.

## `job-queue/` — in-flight work, so nothing is forgotten across sessions

Work assigned to Claude that spans more than one session gets its own folder
under `job-queue/`, named for the job (e.g. `job-queue/button-tokenization/`),
containing:

- `todo.md` — the job's checklist, kept updated as work finishes.
- `memory.md` — job-specific special instructions that don't belong in
  `docs/` (they're scoped to this one job, not a project-wide decision).
- `plan.md` — the job's overall plan.

### Ordering: `job-queue/QUEUE.md`

When more than a couple of jobs are queued, or some genuinely depend on
others, keep a single `job-queue/QUEUE.md` manifest: one ordered list of every
job folder, each with a one-line reason for its position (a real dependency,
or just priority). This is the authoritative processing order — work the
queue top to bottom absent a reason to jump ahead, and keep it current as
jobs are added, reordered, or completed.

Only one job runs at a time. Finish or explicitly pause a job (state why in
its `memory.md`) before starting the next one on the list — never run two
jobs concurrently.

### Code-writing subagents: one per repo, never two in the same repo

This overrides `rules/subagents.md`'s "delegate by default" for code changes
made within a job: write a job's code directly, by yourself, unless the job
touches 2+ repos. When it does, spawn exactly one code-writing subagent per
repo — never two in the same repo, since concurrent writers there will
produce conflicting changes. Repos run in parallel; a single repo never gets
more than one writer.

Subagents that don't write code — planning, research, test review, etc. —
are unaffected by this: spawn as many as the job needs, in any repo, per the
normal default in `rules/subagents.md`.

### Completion: capture before you delete

When a job finishes:

1. Pull out whatever was actually learned — decisions made, gotchas hit,
   anything future work should know — and add it to `docs/` first.
2. Only then delete the job's `job-queue/` folder.
3. Remove its entry from `QUEUE.md` too, so the manifest never points at a
   folder that no longer exists.

`job-queue/` is working memory; `docs/` is where a finished job's knowledge is
supposed to end up. Deleting the folder without step 1 is how a project loses
what it learned.
