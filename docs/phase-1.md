# Phase 1 — Foundation, MySQL, and Sample App

This guide explains Phase 1 of **CloudDeploy** in simple English.

## 1. What Was Built

- **Project folders:** `frontend/`, `backend/`, `jenkins/`, `nginx/`, `monitoring/`, and `docs/` (empty folders include a `.gitkeep` file so Git keeps them).
- **`.gitignore`:** Tells Git not to upload secrets (`.env`), Python virtual environments, cache files, `node_modules/`, build output, or editor files.
- **`.env.example`:** A safe template showing which environment variables are needed (`MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_PORT`) with placeholder values only.
- **`README.md`:** A quick overview of the project, folder layout, and Phase 1 commands.
- **`docker-compose.yml`:** Starts **MySQL 8** (`mysql:8.0.40`) in a Docker container with:
  - A **named volume** (`mysql_data` → `/var/lib/mysql`) so database data is saved even if the container stops or restarts.
  - A **health check** using `mysqladmin ping` so Docker knows when MySQL is actually ready to accept connections.
  - **Localhost-only port binding** (`127.0.0.1:${MYSQL_PORT:-3306}:3306`) so only your own computer can reach the database.
  - Settings loaded from `.env` (no real passwords in `docker-compose.yml`).
- **`sample-app/`:** A small, separate Flask app called `student-management` used to test deployments later:
  - `app.py` — Flask object named `app`, listening on port `5000`, with:
    - `/` — HTML home page showing a sample list of students
    - `/health` — returns JSON `{"status": "ok", "app": "student-management"}` with status `200`
  - `requirements.txt` — pinned versions (`Flask==3.0.3`, `pytest==7.1.2`)
  - `tests/test_app.py` — two `pytest` tests (`test_home_page` and `test_health_check`)

## 2. How to Run It

### Start MySQL

1. Make sure Docker Desktop is running.
2. Make sure you have a `.env` file (copied from `.env.example` with your own passwords).
   - **Note for this machine:** A Windows service named `MySQL80` is already using port `3306`, so the local `.env` sets `MYSQL_PORT=3307` to avoid a conflict.
3. Run:

```powershell
docker compose up -d
docker compose ps
```

Wait until `clouddeploy-mysql` shows `(healthy)`.

To stop MySQL without deleting your saved data:

```powershell
docker compose down
```

### Run and Test the Sample App

```powershell
cd sample-app
python -m pytest -v
```

To open it in a browser:

```powershell
python app.py
```

- Home page: `http://localhost:5000/`
- Health check: `http://localhost:5000/health`

## 3. How It Works

- **`.env` vs `.env.example`:** `.env.example` is safe to share because it has fake placeholder values. `.env` holds real passwords and is ignored by Git via `.gitignore`.
- **Docker volume (`mysql_data`):** Containers are temporary — if you delete a container, files inside it disappear. Mounting a named volume at `/var/lib/mysql` stores the database outside the container so your data stays safe.
- **Health check:** Docker runs `mysqladmin ping` inside the container every 10 seconds. It waits up to 30 seconds at startup (`start_period`), and marks the container `(healthy)` once MySQL responds.
- **Port mapping (`127.0.0.1:3307->3306/tcp`):** MySQL still listens on port `3306` *inside* the container, while your Windows computer connects on `127.0.0.1:3307`. This avoids colliding with your existing `MySQL80` service on port `3306`.
- **Flask test client (`app.test_client()`):** `pytest` sends fake HTTP requests directly to Flask in memory, so tests run quickly without starting a real web server.

## 4. Tool Versions Checked in Phase 1

| Tool | Installed Version | Note |
| :--- | :--- | :--- |
| Git | `2.53.0.windows.1` | Ready |
| Docker / Compose | Desktop `4.103.0`, CLI `29.10.2`, Compose `v5.8.1` | Ready (daemon running) |
| Python | `3.10.8` (`pip 25.3`, `Flask 3.0.3`, `pytest 7.1.2`) | Python `3.12` (listed in `AGENTS.md`) is not installed yet; Phase 1 ran on `3.10.8` as approved |
| Node / npm | `v24.11.1` / `11.6.2` | Ready |

## 5. Verification Results

- `docker compose up -d --wait --wait-timeout 120` → `clouddeploy-mysql` started as **`Up 51 seconds (healthy)`** on `127.0.0.1:3307->3306/tcp` with volume `clouddeployment_mysql_data -> /var/lib/mysql`.
- `python -m pytest -v` (inside `sample-app/`) → **`2 passed in 0.55s`** (`test_home_page`, `test_health_check`).
