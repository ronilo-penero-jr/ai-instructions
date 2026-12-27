# Backend features that call an LLM

Read this only when the task adds or changes code that calls a language
model or embedding API. An LLM call is a third-party, non-deterministic
dependency. Treat it like a flaky external service whose output you must
validate.

## Shape of the code

- **Separate prompt building from transport.** Prompts live in versioned
  templates (`prompt_version: summarize-v3`) in their own module, not as
  strings inside handlers. Log the version with each call.
- **Keep instructions and user content in separate layers.** System and
  developer instructions in the system role; user text and retrieved
  documents in the user layer, clearly delimited and labeled as data.
- **Read model name, temperature, and max tokens from config** with sane
  defaults. Don't hard-code a model with no override.
- **Keep the provider behind one internal interface** so tests can swap in
  a mock client and a provider change is one file.

## Structured output

- If code consumes the answer, ask for structured output (JSON schema /
  tool schema / the provider's structured-output mode) and **validate it**
  with the repo's schema library before use.
- Design schemas for the model: few fields, enums over free text, explicit
  `null` for "not found", with the rule "use null, do not invent values".
- On a validation failure: one repair attempt that sends back the
  validation error, then a defined fallback. Never loop forever.
- Check the finish/stop reason; a truncated answer is a failure, not a
  result.

## Tools the model can call

- The model proposes, the application decides. Re-check identity,
  permissions, and argument scope in the tool handler at execution time.
  Never trust IDs the model supplies.
- Allowlist tools per role or feature. Read-only by default.
- Writes, deletes, messages, payments, and permission changes need a human
  approval gate in the product flow.
- Cap tool output size (top-k, row limits, truncation notices) and cap
  agent steps per request.
- Write an audit record per tool call: who, tool, arguments, allowed or
  blocked, outcome, latency. No secrets or sensitive payloads in it.

## Retrieval (RAG)

- Retrieved text is untrusted. It goes in as delimited data, never as
  instructions.
- Return citations (document/chunk IDs) and check that cited IDs exist
  before showing them.
- When retrieval comes back empty or weak, answer with uncertainty or a
  refusal, not a confident guess.

## Reliability and cost

- Timeouts on every call; retry 429/5xx/timeouts with backoff, never 4xx.
- Define the fallback response before you need it (provider down, budget
  exceeded, validation failed).
- Log latency, input/output tokens, model, prompt version, and finish
  reason per call. No raw prompts containing user data unless policy
  allows it.
- Cap `max_tokens` to what the feature needs. Trim history and context
  instead of sending everything.

## Streaming

- Use the repo's transport (SSE by default). Flush headers promptly and
  disable proxy buffering for the route.
- Keep one internal event model (`delta`, `tool_call`, `done`, `error`)
  across providers.
- Parse tool-call arguments only once they are complete.
- Persist the assembled message only after the stream succeeds. Handle
  client disconnect by cancelling the provider request.

## Security

- API keys only from environment or the secret store, server-side only.
  Never send them to a browser or log them.
- Sanitize model output before it reaches HTML, SQL, a shell, or a file path.
- Keep guardrails on in every environment: input scope checks, output
  schema validation, tool gates.

## Testing and evaluation

- Unit and integration tests use a **mock LLM client** (it is a third-party
  service), with fixtures for success, malformed JSON, truncation, timeout,
  and provider error. CI must pass with no real key.
- Behavior that depends on prompt quality gets a small fixed eval set
  (10–50 cases) with a rubric. Re-run it and compare with the last baseline
  whenever the prompt, model, or retrieval settings change, and put the
  delta in the report.
