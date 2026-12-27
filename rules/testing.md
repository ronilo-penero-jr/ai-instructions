# Testing

TODO: fill in remaining shared testing standards (e.g. how to handle flaky
tests).

## Coverage

Minimum 80% test coverage, always. Raise a project's configured coverage
floor as real coverage grows; never lower it to make a failing check pass.

## When to mock

Only mock:

- **Third-party services** — anything outside the app's own codebase
  (external APIs, payment providers, email/SMS senders, etc.).
- **Dependencies with no predictable value** — a response that's
  inherently non-deterministic or environment-dependent (current time,
  random IDs, network latency, filesystem/OS state) where a real call
  can't be asserted against a fixed expected value.

Everything else — the app's own services, repositories, database access,
internal modules — gets tested against the real dependency, not a mock. A
mocked internal dependency can drift from what it actually does and still
pass, which is exactly the failure mode that matters most to catch.

## Test against realistic values

Don't hand-write placeholder values (`"test"`, `"foo"`, `"123"`, `1`) for
test input — use a faker library to generate realistic data instead (e.g.
`@faker-js/faker` for JS/TS projects; use the ecosystem's equivalent
elsewhere). Placeholder literals pass trivially and hide bugs that only show
up on real-shaped data — email/phone/date formatting, string-length
validation, numeric ranges, uniqueness.

- Seed the faker instance so a run is deterministic — a test failing only on
  some random seeds is a flaky test, not a real one.
- Prefer shared factories/fixtures (one per entity/shape) over generating
  fields ad hoc in every test — keeps realistic-data generation consistent
  and in one place to update.
