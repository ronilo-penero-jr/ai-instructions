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

## If a project depends on a shared design system

When a project builds its tokens on a shared design-system package rather
than defining everything locally, consume it as a real dependency, not by
hand-mirroring values:

- Depend on its published tokens package rather than copying token values
  into the project. A version bump is how updates arrive; copied values
  silently drift and no one notices.
- Define new tokens locally only for what's genuinely project-specific —
  values the shared system doesn't have an opinion on, or a documented
  deviation (see below). Don't redefine a token the shared system already
  provides just to have a local copy.

## Deviations must be written down

If a project's `DESIGN.md` (or a specific instruction being followed) does
not conform to — or deliberately deviates from — the design system it
builds on, note that deviation explicitly in the **project's own**
`DESIGN.md` (not in code comments, not only in a commit message). State what
the deviation is and, where known, why. This keeps the shared baseline
trustworthy: anyone reading a project's `DESIGN.md` can tell what's inherited
vs. intentionally different, without having to diff token files.
