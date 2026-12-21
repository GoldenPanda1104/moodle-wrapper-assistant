# Moodle Wrapper Assistant

A self-hosted study assistant that signs in to a Moodle site, keeps a local copy of courses, modules, grades and deadlines, and tells you what changed since the last sync.

## What it does

- Reads courses, modules, quizzes, surveys and grades with a headless browser
- Compares each sync with the previous one and records changes such as a new module, an unlocked activity or an updated grade
- Turns relevant changes into tasks, with priority rules based on deadlines
- Sends email and push notifications according to each user's preferences
- Shows everything in an Angular PWA, with live progress while a sync runs

## Architecture

```mermaid
flowchart LR
  Moodle[Moodle site] --> Scraper[Playwright adapter]
  Scraper --> Diff[Snapshot and diff]
  Remote[Standalone scraper] -- API key --> Ingest[Ingest endpoint]
  Ingest --> DB
  Diff --> DB[(PostgreSQL)]
  Diff --> Notify[Email and push]
  DB --> API[FastAPI]
  API -- REST and SSE --> Web[Angular PWA]
```

| Part | Technology |
|---|---|
| API | FastAPI, SQLAlchemy, Alembic, APScheduler |
| Browser automation | Playwright |
| Web | Angular 17, installable as a PWA |
| Data | PostgreSQL 16 |
| Packaging | Docker Compose |

## Design decisions

**Encrypted Moodle credentials.** Scheduled syncs need the user's Moodle password, so it cannot simply be hashed. Credentials are encrypted with AES-GCM under a random key per user. That key is stored wrapped twice: once with a key derived from the user's password (Argon2id) and once with a server master key that lets the scheduler work unattended. The trade-off is explicit: someone who holds both the database and the server key can decrypt the credentials.

**Snapshots and diffs.** Moodle does not announce changes to students. Each sync produces a full snapshot, and a pure function compares it with the previous one to produce typed events. This keeps change detection independent from scraping.

**Adapters per site.** Moodle themes differ between institutions. Site-specific selectors live behind a `MoodleAdapter` interface so that another site can be added without touching the pipeline.

**A scraper that can run elsewhere.** Browser automation is heavy compared with the rest of the API. The scraper can run in its own container, for example at home, and send results to the API with a per-user ingest key.

## Quick start

Requires Docker.

```bash
cp .env.example .env
```

Set `MOODLE_BASE_URL`, `JWT_SECRET` and `SERVER_MASTER_KEY` in `.env`. To generate the master key:

```bash
python -c "import base64, os; print(base64.urlsafe_b64encode(os.urandom(32)).decode())"
```

```bash
docker compose up --build -d
```

- Web: http://localhost:52052
- API: http://localhost:8000 (interactive docs at `/docs`)

To work on the frontend with a local proxy to the API:

```bash
cd assistant-frontend && npm install && npm run start:local
```

## Tests

The backend tests cover the ingest endpoint: authentication, ownership, validation and persistence. They need a PostgreSQL database with migrations applied; see [backend/tests](backend/tests/README.md).

```bash
cd backend && pytest
```

## Limitations

- The included adapter targets one university's Moodle theme. Other sites need their own adapter.
- Scraping depends on page markup and can break when the site changes.
- Automated coverage is concentrated on ingestion.

Only use it with your own account and within your institution's terms of use.

## More documentation

- [Deploying with Dokploy](DOKPLOY.md) (Spanish)
- [Standalone scraper](scraper/README.md) (Spanish)
- [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## License

[GNU AGPL v3.0](LICENSE)
