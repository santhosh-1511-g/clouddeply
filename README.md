# CloudDeploy

A simple platform to deploy a Python Flask app from a GitHub repository with one click.

## Tech Stack
- **Frontend:** React + Vite
- **Backend:** Python Flask, SQLAlchemy
- **Database:** MySQL 8
- **CI/CD & Containers:** Jenkins, Docker, Docker Compose
- **Web Server & Monitoring:** Nginx, Prometheus, Grafana
- **Cloud:** AWS EC2

## Folder Structure
```text
.
├── frontend/      # React + Vite dashboard (later phase)
├── backend/       # CloudDeploy Flask API (later phase)
├── jenkins/       # Platform Jenkinsfile and setup (later phase)
├── nginx/         # Reverse proxy config (later phase)
├── monitoring/    # Prometheus and Grafana configs (later phase)
├── docs/          # Phase-by-phase explanations
├── sample-app/    # Sample Flask app (student-management) for testing
├── docker-compose.yml
├── .env.example
└── .gitignore
```

## Phase 1 Quick Start

### 1. Create your local `.env` file
Copy `.env.example` to `.env` and set your own local passwords. Never commit `.env` to Git.

```powershell
Copy-Item .env.example .env
```

> **Tip:** If your machine already runs a local MySQL service on port `3306`, set `MYSQL_PORT=3307` in `.env`.

### 2. Start MySQL with Docker Compose
```powershell
docker compose up -d
docker compose ps
```
Wait until `clouddeploy-mysql` shows `(healthy)`.

To stop MySQL without deleting your data:
```powershell
docker compose down
```

### 3. Run and test the sample Flask app
```powershell
cd sample-app
python -m pip install -r requirements.txt
python -m pytest -v
```

To run it locally on port `5000`:
```powershell
python app.py
```
- Home page: `http://localhost:5000/`
- Health check: `http://localhost:5000/health`

## Documentation
- [Phase 1 Guide](docs/phase-1.md)
