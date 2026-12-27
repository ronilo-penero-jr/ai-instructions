# Backend standards

Defaults for backend code. **The repo's existing conventions win.** Follow
what the codebase already does, and use these only where it has no
established pattern. If you think the existing pattern is wrong, say so in
the report; don't change it in passing.

## API design

- Resource-oriented routes, plural nouns (`/orders/{id}`), standard methods
  and status codes: 200/201/204, 400 validation, 401 unauthenticated,
  403 forbidden, 404 not found, 409 conflict, 422 if the repo uses it,
  429 rate-limited, 5xx only for server faults.
- One error shape across the API (reuse the repo's). If none exists:
  `{ "error": { "code": "string", "message": "string", "details": [...] } }`.
  Never leak stack traces, SQL, or internal hostnames to clients.
- Paginate every list endpoint. Prefer cursor/keyset pagination for large or
  append-heavy tables. Set a default and a maximum page size.
- Make retried writes safe: idempotency keys or natural unique constraints
  for create/payment-like operations.
- Changing a public contract (renaming or removing fields, changing types or
  status codes) is a breaking change. Flag it in the plan and prefer adding
  over changing.
- Document new or changed endpoints wherever the repo documents APIs
  (OpenAPI, `docs/`, README).

## Validation and trust boundaries

- Validate every input at the edge with a schema (zod, pydantic, class-validator,
  whatever the repo uses): body, query, params, headers, and job payloads.
- Check authorization at the point of use, not only at the router: the
  caller must own or be allowed the resource they name. Never trust an ID
  from the client to scope data.
- Treat data from third-party APIs, webhooks, files, and LLMs as untrusted
  until validated.
- Parameterize every query; never build SQL by string concatenation.

## Data and migrations

- Schema changes go through the repo's migration tool. Never hand-edit the
  database, and never edit a migration already merged to `main`.
- Make migrations safe to run on live data: add nullable columns or defaults
  first, backfill separately, then tighten constraints. Avoid long table
  locks on big tables.
- Every migration should be reversible, or the plan should say why it isn't.
- Add an index for every new query pattern on a large table, and say which
  query it serves.
- Keep transactions short. Don't call external services inside a database
  transaction.
- Note in the plan whether the deploy pipeline runs migrations
  automatically (`rules/release.md`). Don't assume either way.

## Reliability

- Every outbound call (HTTP, queue, cache, LLM) has a timeout.
- Retry only transient failures (timeouts, 429, 5xx) with exponential
  backoff and jitter, and cap the attempts. Never blindly retry 4xx.
- Background jobs are idempotent and safe to run twice.
- Degrade gracefully: decide what the endpoint returns when a dependency is
  down, and test that path.
- Health endpoints check real dependencies (database, cache) for readiness,
  not just that the process is up.

## Observability

- Structured logs (JSON or the repo's logger) with a request/correlation ID
  carried through calls and jobs.
- Log the event and its outcome, not the payload. Never log secrets, tokens,
  passwords, full card numbers, or personal/health data.
- Emit metrics or log fields for latency and error rate on new endpoints if
  the repo has a metrics setup.

## Security

- Secrets come from environment variables or the platform's secret store,
  never from code or committed config (`rules/security.md`). Add new keys to
  `.env.example` with placeholder values.
- Least privilege for new service credentials, IAM roles, and DB users.
- New dependencies need a reason in the plan. Prefer well-maintained,
  widely used packages, and pin versions the way the repo does.

## Testing (see `rules/testing.md` for the full rule)

- Tests match the scope of the change: new behavior gets new tests, bug
  fixes get a regression test that fails before the fix.
- Hit the real database and the app's own services. Mock only third-party
  services and non-deterministic values (time, random IDs).
- Use a seeded faker and shared factories for test data, not `"test"`/`"foo"`.
- Cover the unhappy paths you added: validation errors, auth failures,
  dependency failures, empty results.
- **Test runs use their own instance.** Run tests against a separate
  instance of the app started only for that run, never one that is already
  running (yours or the person's). Start it detached from your shell,
  either inside the test runner or as a background process you track by
  its PID, with its own test database.
- **Use an unused port.** Let the OS pick one (listen on port 0), or check
  that a port is free before you bind it. Never use the app's normal port
  (such as 3000) or a fixed port another run could also take.
- **Cleanup frees the port.** In an after-hook or `finally`, close the
  server, database connections and timers, stop any process you started,
  and check the port is free again. A failing test still cleans up, so a
  failed assertion can't leave the run hanging.
- Keep coverage at or above the project floor.
