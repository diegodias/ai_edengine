# AI EdEngine (Rails + Vite)

AI EdEngine is a Rails application for creating and publishing mini quiz games with:

- workspace-based authoring (B2B structure),
- GameSpec-driven drafts and preview runtime,
- AI-powered spec editing with lock paths and rollback-safe validation,
- release publishing + public play + embed snippet support,
- analytics events (start/answer/complete/dropoff) with UTM filters.

## Tech Stack

- Ruby `3.3.6`
- Rails `8.1`
- PostgreSQL `16`
- Vite (`vite_rails`) + Tailwind
- Devise auth
- GoodJob background jobs

## Dockerized Development (Recommended)

This project is set up to run fully inside Docker.

1) Copy env template:

```bash
cp .env.example .env
```

2) Build images:

```bash
docker compose build
```

3) Start app + DB:

```bash
docker compose up
```

The app service runs `bin/dev` (Rails + Vite + CSS watcher) and prepares the DB automatically.

- Rails app: `http://localhost:3000`
- Vite dev server: `http://localhost:3036`
- GoodJob dashboard: `http://localhost:3000/good_job` (owner-only route)

### Running one-off commands

```bash
docker compose run --rm app bash -lc "bundle exec rails db:migrate"
docker compose run --rm app bash -lc "bundle exec rails console"
docker compose run --rm app bash -lc "yarn build && yarn build:css"
```

## App Workflow

1) In development, login bootstrap is enabled by default (`DEV_ENSURE_LOGIN_USER=true`), so a default user is created automatically if missing (without auto sign-in).  
   Use Devise login manually with:
   - email: `DEV_LOGIN_EMAIL`
   - password: `DEV_LOGIN_PASSWORD`
2) A default workspace is auto-created for the user.
3) Create a game draft (`/games/new`) using GameSpec JSON.
4) Preview runtime (`/games/:id/preview`).
5) Queue an AI edit run on the game page.
6) Publish release(s), then open:
   - Public play: `/play/:public_slug`
   - Embed page: `/embed/:public_slug`
7) Use the analytics page (`/games/:id/analytics`) for completion/dropoff metrics.

## Lock paths quick guide

Lock paths are JSON Pointer paths that protect approved GameSpec blocks during AI edits.

- Add one pointer per line (example: `/theme/accentColor`).
- Use `/theme` to lock the full theme block.
- Use `/questions/0` to lock the first question object.
- Use `/questions/0/prompt` to lock only that prompt text.
- Use `/` to lock the entire spec.
- Escapes follow JSON Pointer rules: `~1` for `/` and `~0` for `~`.
- Invalid paths are rejected with clear messages before saving or queuing AI edits.

## Key Endpoints

- Draft spec:
  - `GET /games/:game_id/spec`
  - `PATCH /games/:game_id/spec`
- AI runs:
  - `POST /games/:game_id/ai_edit_runs`
  - `GET /games/:game_id/ai_edit_runs/:id`
- Release/public:
  - `GET /play/:public_slug`
  - `GET /releases/:public_slug/spec`
  - `POST /releases/:public_slug/events`
  - `GET /embed/:public_slug`
  - `GET /embed/:public_slug.js`

## Test and Quality Checks

Run inside Docker:

```bash
docker compose run --rm app bash -lc "bundle exec rails test"
docker compose run --rm app bash -lc "bundle exec rails zeitwerk:check"
docker compose run --rm app bash -lc "bundle exec rubocop"
docker compose run --rm app bash -lc "bundle exec brakeman --no-pager"
```

GitHub Actions runs security scan, linting, and tests with PostgreSQL.

## Deployment Notes

- Use `DATABASE_URL` for production database config.
- Configure `OPENAI_API_KEY` (and optional `OPENAI_MODEL`) for real AI edits.
- Run GoodJob in external mode in production (`config/environments/production.rb`).
- Build frontend assets during deploy (`yarn build && yarn build:css`).
# ai_edengine
