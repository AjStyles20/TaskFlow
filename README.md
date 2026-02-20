# FastAPI + React ToDo App

This project contains:
- `frontend/`: React app (Create React App)
- `backend/`: FastAPI API
- `nginx/`: Reverse proxy config
- `compose.yaml`: Multi-service Docker setup

## Current Status

- Frontend builds successfully (`npm run build`).
- Docker is not currently available on this machine (`docker` command not found).
- Backend source still has syntax and naming issues that must be fixed before running end-to-end.

## Project Structure

```text
Project2/
  backend/
    src/
      server.py
      dal.py
  frontend/
    src/
  nginx/
    nginx.conf
  compose.yaml
```

## Run Frontend (without Docker)

```powershell
cd frontend
npm install
npm start
```

Frontend default URL: `http://localhost:3000`

## Run with Docker (when Docker is installed)

```powershell
cd C:\CODES\Python\Fast_API_Class\FastAPI_React\Project2
docker compose up --build
```

App URL through nginx: `http://localhost:8000`

## Backend Notes

Before backend can run, fix issues in:
- `backend/src/dal.py`
- `backend/src/server.py`

Examples of current blockers:
- indentation/syntax errors
- incorrect imports/names (`contextlib`, `ObjectId`, `AsyncIOMotorCollection`)
- request variable mismatches in create-list endpoint

## Git Setup

This folder can be initialized as a git repo with:

```powershell
git init
git add .
git commit -m "Initial project snapshot"
```

If you have a remote:

```powershell
git branch -M main
git remote add origin <YOUR_REPO_URL>
git push -u origin main
```
