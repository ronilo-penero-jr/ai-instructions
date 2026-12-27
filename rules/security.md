# Security

TODO: fill in remaining shared security standards (e.g. dependency review,
auth conventions, what needs a security-review pass before merge).

## Never commit keys/secrets to GitHub

API keys, credentials, tokens, and other secrets never go into the repo —
not in code, not in config files, not in a commit even if later removed
(it's still in history). Use an environment variable instead, read at
runtime (`process.env.X` or the app's equivalent), and keep the real values
out of version control (`.env` in `.gitignore`, only `.env.example` with
placeholder values committed).

If a key is ever accidentally committed, don't just delete it in a new
commit — treat it as compromised: rotate/revoke it, then remove it from
history if feasible.
