# Flask DevOps Lab - Containerized Diagnostic App (Git, GitHub & Docker Workflow)

A small Flask diagnostic application used to practice a professional full-stack
workflow with Git, GitHub, and Docker.

## Usage

Activate the virtual environment, install dependencies, and run the app:

```bash
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

The app then listens on http://localhost:8080.

## API Endpoints

- `/api/health` — returns `{"status": "ok"}` so you can confirm the app is running.
- `/api/config` — returns the contents of `config.json` (app name, version, targets).
- `/api/report` — returns the hostname, Python version, and uptime in seconds.
