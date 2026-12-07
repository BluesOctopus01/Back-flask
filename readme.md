# Balto API

**A REST API for a flashcard learning platform.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.0-000000?logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00)
![Tests](https://img.shields.io/badge/Tests-pytest-0A9EDC)

Built during my full-stack development training at Technofutur TIC, Balto is the backend of a learning application that lets users organise flashcards, practise and track their progress.

## Features

| Area | Capabilities |
| --- | --- |
| Authentication | Registration, JWT login, user/admin roles |
| Users | Profile management, password changes, soft and hard deletion |
| Decks | CRUD, tags, public/private access |
| Cards | Question/answer, multiple choice, gap-fill and image cards |
| Learning sessions | Random card selection, answers, pause, history and statistics |
| Administration | User, deck, tag and session management |

## Architecture

```mermaid
flowchart LR
    Client["HTTP client"] --> Routes["Flask blueprints"]
    Routes --> Controllers
    Controllers --> Services["Business services"]
    Services --> Models["SQLAlchemy models"]
    Models --> DB[("SQLite / PostgreSQL")]
```

The application uses a Flask application factory, modular routes, DTOs, services, ORM models and database migrations.

```text
app/
├── configs/       # Application and test configuration
├── controllers/   # HTTP responses
├── DTO/           # Input validation
├── models/        # Database models
├── routes/        # Flask blueprints
├── services/      # Business logic
├── tests/         # User and deck tests
└── utils/         # Authentication and shared helpers
migrations/        # Database schema migrations
main.py            # Application entry point
```

## Getting started

Requirements: Python 3.11, pip and Git. PostgreSQL is optional; the example configuration uses SQLite. Installing psycopg2 may require PostgreSQL development libraries and a C compiler.

```bash
git clone https://github.com/BluesOctopus01/Back-flask.git
cd Back-flask
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1` and copy the configuration with `Copy-Item .env.example .env`.

Generate a local secret with `python -c "import secrets; print(secrets.token_hex(32))"` and place it in `.env`. Then run:

```bash
python -m flask --app main db upgrade
python main.py
```

The development server is available at http://127.0.0.1:5000.

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | /users/register | Register |
| POST | /users/login | Obtain JWT |
| GET | /users/profiles/<id> | View profile |
| POST | /decks/create | Create a deck |
| GET | /decks/ | List decks |
| POST | /decks/<deck_id>/cards | Create a card |
| GET | /tags/ | List tags |
| POST | /sessions/decks/<deck_id> | Start a session |
| GET | /sessions/user/history | View learning history |

Protected operations require authentication. Additional routes are defined in [app/routes](app/routes).

## Testing

```bash
python -m pytest -v
```

The existing tests cover users and decks using an isolated in-memory SQLite database. A GitHub Actions workflow is also present under [.github/workflows](.github/workflows).

## Project status

Training project, not a production deployment. Further improvements include broader test coverage, consistent validation and error handling, authentication hardening (including first-user admin provisioning), and API documentation. The development server and default configuration must not be used in production.

## Author

[Thomas Métens](https://github.com/BluesOctopus01) — junior full-stack developer, backend focus.
