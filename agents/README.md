# Agents

Shared Claude Code subagents. Each agent has its own folder:

```
agents/<agent-name>/
  .claude-plugin/
    plugin.json     plugin manifest (name, version, description, author, repo)
  agents/
    <agent-name>.md the agent: YAML frontmatter + system prompt (Claude Code format)
  README.md         purpose, version, changelog
  reference/        detail files the agent reads only when it needs them
  evals/            fixed test cases and rubric for the agent itself
```

Each agent folder is also a self-contained Claude Code plugin: the
`.claude-plugin/plugin.json` manifest plus the `agents/` subfolder are what
a plugin install needs. `reference/`, `evals/`, and `README.md` stay outside
that structure — plugins only require `agents/`, but nothing stops an agent
from reading its own sibling files at runtime (see below).

| Agent | For |
| --- | --- |
| [`backend-development`](backend-development/README.md) | Server-side work: APIs, data, migrations, jobs, integrations, LLM-backed features |

## Installing an agent

There are two ways to bring an agent into an app repo. Both can be used at
once; they don't conflict.

### Option A: plugin install

Each agent folder under `agents/` is a plugin. From the consuming app, or
any Claude Code session:

```bash
claude plugin install ronilo-penero-jr/ai-instructions/agents/backend-development
# or, if listed in a marketplace:
claude plugin marketplace add ronilo-penero-jr/ai-instructions
claude plugin install backend-development@ai-instructions
```

`claude plugin update` picks up new versions as the manifest's `version`
bumps. Validate a manifest before publishing a change:

```bash
claude plugin validate --strict agents/backend-development
```

### Option B: symlink via submodule

Claude Code also loads project agents straight from the app's
`.claude/agents/` folder, while this repo sits at `.claude/shared` as a
submodule (see the root [README](../README.md)). Link the agent file in
once per app, from the app repo's root:

```bash
mkdir -p .claude/agents
ln -s ../shared/agents/backend-development/agents/backend-development.md \
  .claude/agents/backend-development.md
git add .claude/agents/backend-development.md
git commit -m "Add backend-development agent"
```

The link is committed as a symlink, so it tracks whatever commit the
submodule is pinned to. Bumping the submodule (root README, "Picking up
updated standards") updates the agent too. Agents read their reference files
from `.claude/shared/agents/<agent-name>/reference/`.

On Windows, git needs symlink support (`git config core.symlinks true` with
Developer Mode on). Otherwise copy the file and re-copy it after each bump.

**Note:** the agent file moved from `agents/<agent-name>/<agent-name>.md` to
`agents/<agent-name>/agents/<agent-name>.md` to satisfy the plugin layout.
Any app repo that already symlinks the old path needs its symlink
retargeted.

## Adding a new agent

1. Copy the folder layout above.
2. Keep the system prompt short: hard rules first, then role, goal, context,
   how it works, output format, and one example. Move detail into
   `reference/` and load it on demand.
3. Point to `rules/*.md` instead of repeating them.
4. Give it the fewest tools it needs in the frontmatter `tools:` field.
5. Write evals before you rely on it, and version the prompt.
6. Add it to the table above.
