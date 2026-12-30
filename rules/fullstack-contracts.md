# Full-Stack Contract Planning

Applies whenever a task changes the API surface between a backend and a
frontend — most commonly a new endpoint, but also a changed request/response
shape on an existing one. It does not apply just because a task happens to
touch files in both a backend and a frontend repo: if the interface between
them is unchanged, skip this rule and delegate normally per
`rules/subagents.md`.

## Plan the contract before splitting the work

Don't hand backend and frontend subagents straight to implementation. First
delegate a dedicated planning subagent whose only job is to produce the
contract both sides will build against — no implementation in that pass.
This is in addition to, not instead of, the "plan first" approval gate in
`rules/development-practices.md` §8: the contract is the technical plan for
the interface; the user still approves the overall task plan separately.

## What the contract must contain

The contract is the single source of truth handed to every
implementation subagent on the task. It must be detailed enough that backend
and frontend can each build independently without re-negotiating later:

- **Interface shape** — endpoint path(s), HTTP method(s), and versioning if
  the app has a versioning scheme.
- **Request** — payload schema, which fields are required vs. optional,
  types, validation rules, required auth/headers.
- **Response** — success schema per status code, field types, pagination
  shape if the endpoint is a list.
- **Error behavior** — error status codes, error payload shape, and the
  condition that triggers each one.
- **Behavioral notes** — anything that changes how a caller should use it:
  idempotency, ordering guarantees, async/eventual-consistency behavior,
  rate limits.

A contract that only names the endpoint without payload/response shapes is
not sufficient. Send it back to the planning subagent to fill the gaps
rather than letting backend and frontend infer the missing pieces
independently — independent inference is exactly what this rule exists to
prevent.

## Where the contract lives

The planning subagent writes the contract to a file (e.g. under the
project's scratchpad or a `docs/contracts/` path) rather than only
describing it in a chat reply. That file path is then included verbatim in
the prompt given to each implementation subagent, per
`rules/subagents.md`'s "give the subagent full context" — a contract that
exists only as conversation history is not something a fresh subagent can
read.

This is a deliberate, narrow exception to the general instruction against
creating planning/analysis documents: the contract is a shared work product
consumed by other subagents, not a session note for the user.

## Distribute it unchanged, don't let it drift

Once the contract is settled, both sides treat it as fixed:

- The backend subagent implements the interface the contract describes.
- The frontend subagent(s) consumes the backend exactly as the contract
  describes it, without probing the backend's actual implementation to
  infer behavior the contract left out.

If backend discovers mid-implementation that it must diverge from the
contract (an edge case the plan missed), update the contract first and
re-share the updated file with frontend — don't let the two sides drift
out of sync silently.
