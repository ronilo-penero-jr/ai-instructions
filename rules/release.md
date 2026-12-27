# Release Process

Default shape for cutting a release in any app. An app's own `CLAUDE.md` can
override specifics (branch names, deploy pipeline, version-bump tool) but
should state the override explicitly rather than silently diverging.

## Branches

Default to a two-branch model unless the app says otherwise:

- `development` — integration branch. Feature branches merge here via PR.
  This is what **"staging" means in conversation** unless the app has a
  branch literally named `staging`.
- `main` — production. This is what **"production" means in conversation**.
  Pushing here is normally what triggers the real deploy — confirm this
  against the app's actual CI/CD config rather than assuming it.

**Vocabulary mapping (say it this way, act on this branch):**
- "Release to staging" / "staging only" → merge into `development`.
- "Release to production" → merge into `main`.
- "Full release" / "ship it" / no staging-only qualifier → merge into
  `development` **first**, then merge `development` → `main`. Never skip
  straight to `main` from a feature branch.

## Versioning

- SemVer (`MAJOR.MINOR.PATCH[-PRERELEASE]`). The manifest file the app's
  tooling reads (e.g. `package.json#version`) is the source of truth —
  never hand-edit it.
- Pre-release channels, precedence `alpha < beta < rc < stable`:
  - `1.4.0-alpha.1` / `1.4.0-beta.1` / `1.4.0-rc.1` — prereleases, tagged on
    `development` as a change matures there (alpha early, beta once
    feature-complete, rc once believed production-ready pending sign-off).
  - `1.4.0` — stable, tagged on `main` after promotion.
- Bump the version only through the app's own tooling (e.g. for npm projects,
  `npm version prerelease --preid=alpha|beta|rc` or `npm version
  minor|patch|major`). This should create an annotated commit + tag — push
  both (`git push && git push --tags`).
- Tag format: `vX.Y.Z[-alpha.N|-beta.N|-rc.N]`.

**"Release" vs. "update the tag" — these are different requests, don't
conflate them:**
- **"Release"** (cutting a release, "release to production", "ship it")
  means the full process below: merge → version bump → push the tag →
  **create an actual GitHub Release** (`gh release create vX.Y.Z
  --notes-file <release-notes-entry>` or equivalent — not just a git tag
  sitting unpublished) → release notes entry in the app's own `CLAUDE.md`.
- **"Update the tag"** is narrower: just bump the version and push the tag,
  with no GitHub Release object created and no release-notes-entry
  requirement implied. Only do the narrower thing when asked for it.

## Cutting a release

**Before executing any release step** (tagging, pushing to
`development`/`main`, bumping the version), present a short plan — target
version, channel (alpha/beta/rc/stable), branches involved, and whether
migrations are included — and get explicit approval from the user. Do not
proceed on an implied go-ahead; wait for a clear yes.

**Who can merge:** only the repo owner (Ronilo Penero Jr,
`ronilopenerojr@gmail.com`) merges release PRs. Before merging any release
PR, confirm the request is from him. If a different person asks for a
release, open/prepare the PR(s) below as usual but **stop before merging** —
tell them it needs the owner (or someone else with bypass) to actually merge it.

**Release scope — read what's actually being asked for before starting**
(see the vocabulary mapping above):
- "Release to staging" / "staging only" → step 1 only (merge into
  `development`, tag a prerelease there if asked). Do **not** also merge
  into `main` unless production is separately requested.
- "Release to production" on its own (no mention of staging first) → still
  merge into `development` first if the change isn't already there, then
  `development` → `main`. Never merge a feature branch straight into `main`.
- "Full release" / "ship it" → run both steps below in order.
- Each promotion is its own PR — `development` → `main` is never combined
  with the feature PR that landed on `development`.

1. Merge feature branches into `development` via PR. Tag a prerelease
   (`alpha`/`beta`/`rc`) here if the request was staging-only or if a
   prerelease checkpoint is otherwise useful, push with tags. **Stop here if
   the release is staging-only.**
2. On sign-off, merge `development` → `main` via PR. This push is normally
   what triggers the real deploy — verify against the app's own pipeline.
3. Bump to the stable version on `main`, push with tags. Add a release notes
   entry (in the app's own `CLAUDE.md`) alongside this bump.
4. **Create the actual GitHub Release** — a release is not done at the tag
   push. Run `gh release create vX.Y.Z --title "vX.Y.Z" --notes-file <file
   with the release-notes entry>` (or `--notes "..."` inline) so it shows up
   on the repo's Releases page, not just as an unpublished tag. Do this for
   prerelease tags too when the request was a full "release" (mark
   prereleases with `gh release create vX.Y.Z-beta.N --prerelease ...`);
   skip this step if the request was specifically to "update the tag".
5. If `main` ever gets a direct hotfix that bypasses `development`, merge
   `main` back into `development` afterward so they don't diverge.

## Database migrations

- Confirm whether the app's deploy pipeline runs migrations automatically —
  don't assume either way.
- If migrations aren't automated, run them manually against the target
  environment before (or immediately after) a deploy that includes new
  migrations.
- Never edit a migration file that has already been merged into `main`.
  Write a new migration instead.

## Rollback

- House default: `git revert` the bad commit(s) on `main` and push, so the
  pipeline rebuilds and redeploys from the reverted state.
- Precise alternative: repoint the deploy at the previously-good
  SHA-tagged build instead of `latest`, if an immediate rollback is needed
  without waiting on a rebuild.
- If the bad release included a migration, revert the migration before or
  as part of the rollback — reverting code alone won't undo a schema change.

## Release notes

Keep a running, newest-first changelog in the app's own `CLAUDE.md` (not
here — it's app-specific history). Add an entry as part of cutting each
release (step 4 above, alongside the stable version bump), not before,
since the version number isn't final until then.

## Hard rules

- Never execute a release (version bump, tag, push to
  `development`/`main`) without first presenting a plan and getting
  explicit approval from the user.
- Never merge a release PR (`development` → `main`) unless the request
  comes from the repo owner (Ronilo Penero Jr, `ronilopenerojr@gmail.com`)
  — for anyone else, open/prepare the PR and stop; don't merge it.
- Never merge `development` → `main` when the user only asked to release to
  staging (i.e. only to `development`).
- Never reuse or retag an already-published version number.
- Never force-push over a published release tag.
- Never bump the version by hand-editing the manifest file.
- Never assume a tag push deploys anything — confirm what the pipeline
  actually tracks before assuming a push triggers a deploy.
- "Release" means the full process including creating the actual GitHub
  Release object, not just pushing a tag. Don't call something "released"
  if only the tag exists and nothing shows up on the Releases page.
