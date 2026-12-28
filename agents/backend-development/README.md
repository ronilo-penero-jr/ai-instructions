# backend-development agent

A Claude Code subagent for server-side work in an application repo: APIs,
business logic, data models, migrations, background jobs, integrations, and
backend features that call an LLM. It plans first, waits for approval,
builds with tests, verifies, and returns a fixed report.

**Current version:** `backend-development-v1.0.2`

## Files

| File | What it is | When it's read |
| --- | --- | --- |
| `.claude-plugin/plugin.json` | Plugin manifest (name, version, description, author, repo) | Read by `claude plugin install`/`validate` |
| `agents/backend-development.md` | The agent: frontmatter + system prompt | Loaded by Claude Code |
| `reference/workflow.md` | Plan → checkpoint → build → verify → report loop, replan triggers, report rules | Every task |
| `reference/backend-standards.md` | API, validation, data, migrations, reliability, observability, security, testing defaults | Any code change |
| `reference/pull-requests.md` | PR size, splitting into chained PRs, PR description format | Planning and opening PRs |
| `reference/ai-features.md` | Rules for backend code that calls an LLM | Only when relevant |
| `evals/cases.md` | Fixed test set, rubric, scorecard | When the agent changes |
| `evals/results/` | Notes from each eval run | When the agent changes |

The system prompt stays short and loads the reference files on demand, so the
agent's context isn't filled with rules it doesn't need for the task.
The shared `rules/` files stay the source of truth; the agent points to them
instead of copying them.

## Using it

See [`../README.md`](../README.md) for installing it, either as a plugin
(`claude plugin install ...`) or by symlinking it in via the submodule. Once
installed, ask Claude Code for backend work ("use the backend-development
agent to add pagination to GET /orders"), or let it pick the agent from its
description.

The first run returns a plan and stops. Reply with approval (or changes),
and the next run builds it.

## How it maps to *30 Days of AI Engineering*

Structured on the guidelines of
[Asabeneh/30-Days-Of-AI-Engineering](https://github.com/Asabeneh/30-Days-Of-AI-Engineering):

| Course guideline | Day | Where it lives here |
| --- | --- | --- |
| Prompt anatomy: role, goal, context, constraints, output format, examples; critical rules early | 4 | Section order of `backend-development.md` |
| Output format as a contract | 4, 10 | Plan and Report templates |
| Policy layers; user and retrieved text is untrusted data | 5, 28 | Hard rule 3 |
| Version prompts like code | 4, 5 | `prompt_version` comment + changelog below |
| Agents are bounded loops with state and stop conditions | 22 | "How you work", "Stop and replan" |
| Plan-and-execute with checkpoints and replanning | 23 | `reference/workflow.md` |
| Start with one agent; clean handoff payloads | 24 | Single agent; "Handoff payload" in workflow |
| Tool permission boundaries; human approval for dangerous actions; small tool output | 11, 28 | `tools:` allowlist, hard rule 4, workflow §3 |
| Fixed test set, rubric per dimension, baseline and regression | 27 | `evals/cases.md` |
| Layered guardrails, helpful refusal | 28 | Hard rules + "needs approval" status |
| LLM API, structured output, streaming, deployment practices | 6, 10, 13, 29 | `reference/pull-requests.md` | PR size, splitting into chained PRs, PR description format | Planning and opening PRs |
| `reference/ai-features.md` |

## Changing the agent

1. Edit one thing at a time.
2. Bump the `prompt_version` comment in `backend-development.md` (SemVer:
   patch for wording, minor for new behavior, major for changed rules or
   output formats).
3. Re-run `evals/cases.md` and record the scores.
4. Add a changelog entry.

## Changelog

- **v1.0.2** (2026-12-28): packaged as an installable Claude Code plugin.
  Added `.claude-plugin/plugin.json`; moved the agent file to
  `agents/backend-development.md` (plugins require the agent under an
  `agents/` subfolder); the prompt now tries `${CLAUDE_PLUGIN_ROOT}/reference/`
  first and falls back to the submodule path for reference files. The
  symlink/submodule install path still works, but any app repo symlinking
  the old file path needs to retarget it.
- **v1.0.1** (2026-12-27): scored on all 14 cases with the full rubric, pass (see `evals/results/v1.0.1.md`). First eval run of v1.0.0 in `evals/results/v1.0.0.md`.
  v1.0.0 passed all 12 cases; plans and reports ran long. Added length caps
  (plan about 30 lines, report about 20, at most three open questions with
  defaults), told it to leave `.claude/` and `node_modules/` out of code
  searches, and added a test-cleanup rule to `reference/backend-standards.md`.
  Also added on request: tests run on a separate instance on an
  unused port and cleanup frees the port; a new `reference/pull-requests.md`
  with 10 reviewable-PR standards, sizing and chained-PR rules, and the PR
  description format (a repo's own PR template wins; the rules can be broken
  only on the user's word); a PR stack section in the plan; eval cases 13
  and 14; Reviewability, Readability and Maintainability added to the rubric.
- **v1.0.0** (2026-12-27): first version.
