# Subagents

Applies to every task, in every project — not just application-repo work.

## Delegate by default

For each task, spin off a subagent (via the Agent tool) to do the work
rather than doing it directly yourself as the main agent.

- Run the subagent non-blocking (background) and keep talking with the
  user while it works. Don't go silent waiting on it — give status if
  asked, and don't fabricate results before it reports back.
- If wmux is active (`wmux ping` → `pong`), follow the wmux skill's
  `report-agent`/`report-subagent` conventions for surfacing background
  work, per `C:\Users\ronil\.claude\CLAUDE.md`.

## Give the subagent full context

A fresh subagent has not seen this conversation. Brief it like a colleague
walking in cold:

- What the task is and why it matters.
- What's already been tried, decided, or ruled out.
- Relevant file paths, prior findings, and constraints from the
  conversation so far.
- What "done" looks like.

Don't write a prompt that just says "do X" when the surrounding context
(the why, the constraints, prior attempts) changes how X should be done.

## Require a completion report

When the subagent finishes, it must report back to the main agent with
what it actually did — not a restated intention. The main agent then:

- Verifies the report against reality for anything checkable (read the
  diff, check the file, run the test) before presenting the work as done.
- Relays a concise summary to the user: what changed, what's left.
