# WEBASH

## Description

Webash is a browser-based terminal. Each user gets their own isolated, resource-limited
Docker container (Alpine Linux) and works with its shell from the web page over a WebSocket.

Authentication goes through a Telegram bot:

1. The user opens the bot and shares their contact (`/contact`) or logs in (`/login`).
2. The bot creates the user (if new) and sends a one-time passcode that expires after 1 minute.
3. The web client exchanges the passcode for JWT access and refresh tokens (`POST /api/v1/user/token`).
4. With the access token, the client opens the console WebSocket (`/api/v1/console/ws`), and the
   backend starts a container for the user and proxies the terminal session to it.

**Tech stack:** FastAPI, aiogram 3, SQLAlchemy 2 (async) + asyncpg, Alembic, PostgreSQL,
Docker SDK for Python, PyJWT, Jinja2, pytest.

## Project Structure

```text
webash/
├── src/
│   ├── main.py                # FastAPI app: routers, static files, index page, healthcheck
│   ├── config.py              # Settings loaded from .env and logging config
│   ├── api/
│   │   └── v1/
│   │       ├── routers/       # HTTP & WebSocket endpoints (user auth, console)
│   │       ├── schemas/       # Pydantic request/response schemas
│   │       └── services/      # Business logic (auth/tokens, console sessions)
│   ├── bot/
│   │   ├── app.py             # Telegram bot entry point (aiogram)
│   │   ├── command.py         # Custom bot commands (/login, /contact)
│   │   └── service.py         # User creation and one-time passcode generation
│   └── core/
│       ├── database.py        # Async SQLAlchemy engine and sessions
│       ├── models/            # ORM models (User, Code)
│       ├── repositories/      # Database access layer
│       └── base/              # Shared building blocks: JWT auth & tokens, Docker
│                              # container manager, WebSocket manager & proxy, exceptions
├── migrations/                # Alembic migrations
├── templates/                 # Jinja2 templates (web terminal page)
├── static/                    # Static assets (logos, icons)
├── tests/                     # pytest tests for the API and the bot
├── .deployment/               # Dockerfile and docker-compose for deployment
├── .github/workflows/         # CI/CD pipelines
├── docker-compose.yaml        # Local PostgreSQL
├── alembic.ini
├── Makefile                   # Shortcuts for common commands
├── pyproject.toml             # Poetry dependencies
└── .env.example               # Required environment variables
```

## Set Up

## Commands

1. Launch main(fastapi) app

```shell
make app
```

2. Launch bot app

```shell
make bot
```

3. Make database with docker

```shell
make db
```

4. Make migration file

```shell
make migration message="<migration message>"
```

5. Make database migration

```shell
make migrate
```
