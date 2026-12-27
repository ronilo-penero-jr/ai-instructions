# Testing

TODO: fill in remaining shared testing standards (e.g. what must have
coverage, when to mock vs. use real dependencies, how to handle flaky tests).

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
