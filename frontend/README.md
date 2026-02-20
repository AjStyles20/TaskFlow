# TaskFlow

TaskFlow is a FastAPI + React to-do list app with Nginx reverse proxy and Docker Compose support.

## Current Project Layout

```text
Project2/
  backend/
    src/
      server.py
      dal.py
    requirements.txt
  frontend/
    src/
      App.js
      ListTodoLists.js
      ToDoList.js
  nginx/
    nginx.conf
  compose.yaml
  .env
```

## Tech Stack

- Backend: FastAPI (Python)
- Frontend: React (Create React App)
- Database: MongoDB (via `MONGODB_URL`)
- Proxy: Nginx
- Container orchestration: Docker Compose

## Environment Variables

Your backend currently reads:

```env
MONGODB_URL=<your-mongodb-connection-string>
DEBUG=true
```

Put these in the project root `.env` file (`Project2/.env`).

## Run With Docker

From project root:

```powershell
cd C:\CODES\Python\Fast_API_Class\FastAPI_React\Project2
docker compose up --build
```

Main URL:
- App via Nginx: `http://localhost:8000`

## Run Without Docker

### Backend

```powershell
cd C:\CODES\Python\Fast_API_Class\FastAPI_React\Project2\backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python src\server.py
```

### Frontend

```powershell
cd C:\CODES\Python\Fast_API_Class\FastAPI_React\Project2\frontend
npm install
npm start
```

Frontend URL:
- `http://localhost:3000`

## API Endpoints (from current `backend/src/server.py`)

- `GET /api/lists`
- `POST /api/lists`
- `GET /api/lists/{list_id}`
- `DELETE /api/lists/{list_id}`
- `POST /api/lists/{list_id}/items`
- `DELETE /api/lists/{list_id}/items/{item_id}`
- `PATCH /api/lists/{list_id}/checked_state`
- `GET /api/dummy`

## Notes

- `compose.yaml` is the compose file name (not `docker-compose.yml`).
- If `docker` is not recognized, install Docker Desktop and restart PowerShell.
- Frontend currently builds successfully (`npm run build`).
