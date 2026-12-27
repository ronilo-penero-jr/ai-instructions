# Design System

Applies to any project with a UI/frontend surface. Projects with no UI
(APIs, infra, CLIs) can ignore this file.

## Precedence

If a project has a `DESIGN.md`, follow it for anything styling-related.
**Design Doc > CLAUDE.md**: when a project's `DESIGN.md` and its own
`CLAUDE.md` (including anything imported from this shared repo) disagree on
a styling matter, `DESIGN.md` wins.

## A design doc isn't done until it's tokens

Never let a styling decision live only as prose in `DESIGN.md`. Every value
it specifies (a color, a spacing step, a radius, a size) must exist as an
actual design token the app/components reference — not a literal value
copied out of the doc into code. If `DESIGN.md` describes something that
doesn't have a corresponding token yet, add the token as part of that work,
not as a follow-up.

## Default basis: rdesystem

Unless a project specifies a different basis, the design system a project's
tokens build on is **rdesystem**
(https://github.com/ronilo-penero-jr/rdesystem). Its own `DESIGN.md` is the
baseline — read it before writing or reviewing a project's own `DESIGN.md`.

Consume it as a real dependency, not by hand-mirroring values:

- Depend on rdesystem's published tokens package (`@rde/tokens`) rather than
  copying token values into the project. A version bump is how updates
  arrive; copied values silently drift and no one notices.
- Define new tokens locally only for what's genuinely project-specific —
  values rdesystem doesn't have an opinion on, or a documented deviation
  (see below). Don't redefine a token rdesystem already provides just to
  have a local copy.

## Deviations must be written down

If a project's `DESIGN.md` (or a specific instruction being followed) does
not conform to — or deliberately deviates from — rdesystem's `DESIGN.md` or
its tokens, note that deviation explicitly in the **project's own**
`DESIGN.md` (not in code comments, not only in a commit message). State what
the deviation is and, where known, why. This keeps rdesystem's baseline
trustworthy: anyone reading a project's `DESIGN.md` can tell what's inherited
vs. intentionally different, without having to diff token files.
