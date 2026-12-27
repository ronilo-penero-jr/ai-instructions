# ai-instructions

Shared AI assistant instructions (Claude Code `CLAUDE.md` style) for all my
applications. Edit here, push, then update each app.

## Layout

- `CLAUDE.md` — entry point, imports everything below it.
- `rules/*.md` — one file per topic (testing, security, style, ...).

## How an app consumes this

1. Add this repo as a git submodule in the app repo, at a fixed path:

   ```bash
   git submodule add <this-repo-url> .claude/shared
   ```

2. In the app's own `CLAUDE.md`, import it:

   ```
   @.claude/shared/CLAUDE.md
   ```

3. To pick up updates later:

   ```bash
   git submodule update --remote .claude/shared
   ```

## Updating standards

Edit the relevant file under `rules/`, commit, push. Apps won't see the change
until they run the `submodule update --remote` step above (so a change can be
rolled out to apps one at a time rather than breaking everyone at once).
