# ai-instructions

Shared AI assistant instructions (Claude Code `CLAUDE.md` style) for all my
applications. Edit here, push, then roll the update out to each app.

Repo: https://github.com/ronilo-penero-jr/ai-instructions

## Layout

- `CLAUDE.md` — entry point, imports everything below it.
- `rules/*.md` — one file per topic (testing, security, style, ...).
- `agents/` — shared Claude Code subagents, one folder each. Not imported by
  `CLAUDE.md`; see [agents/README.md](agents/README.md) for linking one into an app.

## Setup in an app repo (first time)

Run from the root of the app repo:

```bash
git submodule add https://github.com/ronilo-penero-jr/ai-instructions.git .claude/shared
```

This clones the shared repo into `.claude/shared` and records the pinned
commit in the app's `.gitmodules` file. Then add one line to the app's own
`CLAUDE.md` to import it:

```
@.claude/shared/CLAUDE.md
```

Commit both the `.gitmodules` change and the `CLAUDE.md` edit to the app repo.

## Cloning an app that already has this wired in

Submodules aren't checked out by a plain `git clone`— on a fresh clone (or a
fresh machine) run:

```bash
git clone --recurse-submodules <app-repo-url>
# or, if already cloned without that flag:
git submodule update --init --recursive
```

## Picking up updated standards

Each app is pinned to a specific commit of this repo, so edits here don't
take effect anywhere until you bump the pin. In the app repo:

```bash
git submodule update --remote .claude/shared
git add .claude/shared
git commit -m "Bump shared AI instructions"
```

Do this per app, whenever you want that app to pick up the latest standards —
it's deliberately not automatic, so you can roll a change out to one app at a
time instead of changing everyone's behavior at once.

## Editing the standards themselves

Edit the relevant file under `rules/` (or add a new one and `@import` it from
`CLAUDE.md`), commit, and push to this repo. Nothing downstream changes until
each app runs the "picking up updated standards" step above.
