# sure-app — self-hosted Sure deployment

Local deployment wrapper for [Sure](https://github.com/we-promise/sure),
the open-source personal finance app, running on Shravan's Mac as his
private finance dashboard ("Sure" — live since Nov 16, 2026), with a
local Ollama model (llama3.1:8b) wired in for AI features.

## Layout

- `compose.yml` — Docker Compose stack: `web`, `worker`, `db`
  (Postgres), `redis`, plus backup services and named volumes.
- `src/` — upstream Sure source clone (Rails app). **Not tracked in
  this repo** — it carries its own upstream git history; update it
  with a plain `git pull` inside `src/`.
- `.env` / `sure.env` — local secrets (database password, Rails
  `SECRET_KEY_BASE`, ports). **Never committed** — see `.gitignore`.

## Run

```bash
docker compose up -d
```

Configuration is entirely via the env files above; copy the variable
names from `src/.env.local.example` when setting up a fresh host.
