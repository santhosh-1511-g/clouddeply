# CloudDeploy rules

## Project
A platform that deploys a Python Flask app from a GitHub repository with one click.
The builder is a student who must be able to explain every part.

## Stack (do not change or add without asking)
React + Vite, Python 3.12 Flask, MySQL 8, SQLAlchemy, Jenkins, Docker,
Docker Compose, Nginx, Prometheus, Grafana, AWS EC2.

## Folders
frontend/  backend/  jenkins/  nginx/  monitoring/  docs/


## Scope
- Only Flask apps with app.py (object named app) and requirements.txt, listening on port 5000.
- The platform supplies the Dockerfile and Jenkinsfile. Never run ones from the user's repository.
- Only registered users can deploy, and only repositories their own token can access.

## Security
- Secrets only in .env, which is in .gitignore. Keep .env.example up to date.
- Hash passwords. Encrypt GitHub tokens before saving them.
- Every API route checks that the record belongs to the logged-in user.
- Validate project names (lowercase letters, numbers, hyphens) and never build shell commands from raw input.
- Deployed containers get memory and CPU limits, no privileged mode and no Docker socket.

## Way of working
- Build only the current phase. Show a plan and wait for approval.
- Pin dependency versions. Write tests for backend code and run them.
- Never say something works unless you ran it. Show the command and its output.
- If something fails, find the cause first. Do not delete tests or hide errors.
- After each phase, write docs/phase-N.md in simple English: what was built, how to run it, how it works.