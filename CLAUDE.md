# Shared AI Instructions

Entry point for this repo's instructions. Consuming apps import this file (see
README.md for how), which pulls in each topic file below.

@rules/development-practices.md
@rules/release.md
@rules/testing.md
@rules/security.md
@rules/style.md
@rules/design.md
@rules/subagents.md
@rules/fullstack-contracts.md
@rules/knowledge-management.md

## Release Notes

Newest first.

### v1.0.1
- Added job-queue concurrency rules: one job at a time; code-writing
  subagents within a job limited to one per repo, never two in the same
  repo (non-code-writing subagents exempt).
- Removed rdesystem as the hardcoded default design-system basis; the
  "consume as a dependency" / "deviations must be written down" guidance
  now applies to whatever basis a project chooses, if any.
