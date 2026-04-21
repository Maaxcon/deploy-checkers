# Deploy Checkers

Full-stack checkers game project.

## About The Project

- `backend/` - Django REST API (game logic, timers, move history, undo/restart).
- `frontend/` - React + TypeScript + Vite (board UI, moves, API synchronization).
- `docker-compose.yml` - local orchestration for both services with one command.

## Repository Structure

This repository uses Git submodules:

- `backend` -> `https://github.com/Maaxcon/Checkers-API.git` (branch `dev`)
- `frontend` -> `https://github.com/Maaxcon/Checkers-React.git` (branch `main`)

Important:
- Do not download this project as ZIP if you expect backend/frontend source code.
- Clone with submodules, otherwise `backend` and `frontend` content may be missing.

## Tech Stack

- Backend: Python 3.12, Django 6, DRF, SQLite.
- Frontend: React 19, TypeScript, Vite 8.
- Infrastructure: Docker + Docker Compose.

## Prerequisites

- Docker Desktop installed.
- `docker compose` available (Compose v2).

## Run The Project

Clone and initialize submodules:

```bash
git clone --recurse-submodules <your-root-repo-url>
cd deploy-checkers
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

Run from the repository root:

```bash
docker compose down -v
docker compose up --build
```

After startup:

- Frontend: `http://localhost:3000`
- API: `http://localhost:8000/api/`

## Daily Commands

Run in background:

```bash
docker compose up -d --build
```

Container status:

```bash
docker compose ps
```

Logs:

```bash
docker compose logs -f api
docker compose logs -f web
```

Stop:

```bash
docker compose down
```

Full clean reset (with volume removal):

```bash
docker compose down -v
```

## API endpoints

- `POST /api/games/` - create a new game
- `GET /api/games/{id}/` - get game state
- `POST /api/games/{id}/move/` - make a move
- `POST /api/games/{id}/undo/` - undo move
- `POST /api/games/{id}/restart/` - restart game
- `GET /api/games/{id}/moves/` - get move history

## Verification

Backend tests:

```bash
docker compose exec -T api python manage.py test
```

Frontend production build:

```bash
docker compose exec -T web npm run build
```

## Pre-Push Checklist

Because this project uses submodules, push order matters.

1. Commit and push changes inside `backend` repository.
2. Commit and push changes inside `frontend` repository.
3. In root repo, update submodule pointers and commit:

```bash
git add backend frontend .gitmodules
git commit -m "Update backend/frontend submodule pointers"
git push
```

Recommended quick checks before push:

```bash
docker compose up -d --build
docker compose ps
docker compose exec -T api python manage.py test
docker compose exec -T web npm run build
```
