# LOINC & Seek

A FastAPI scaffold for turning vague local lab test descriptions into likely LOINC matches with review, approval, and export workflows.

## Features
- Single search with candidate ranking
- Bulk CSV/TSV preview
- Approved mapping persistence in SQLite
- Synonym curation for vague phrases
- Mock mode and live mode for LOINC Search/FHIR integrations
- Render deployment configuration included

## Local run
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

## Environment variables
Copy `.env.example` to `.env` and fill in credentials when ready.

- `LOINC_API_MODE=mock` keeps the app runnable without upstream credentials.
- Set `LOINC_API_MODE=live` after adding valid Search API and FHIR credentials.
- Search endpoint default: `https://loinc.regenstrief.org/searchapi/loincs`
- FHIR endpoint default: `https://fhir.loinc.org`

## Publish on Render
1. Create a new GitHub repository and push this project.
2. In Render, create a new Web Service from that repo.
3. Use build command: `pip install -r requirements.txt`
4. Use start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
5. Add environment variables from `.env.example` in the Render dashboard.
6. Deploy. Render will assign an `onrender.com` URL.

Render documents this deployment pattern for FastAPI, including the same build and `uvicorn` start approach. FastAPI’s deployment guide also notes that deployment generally means placing the app on a remote machine with a server process so users can access it reliably.

## Recommended production path
- Start with Render for fastest publishing.
- Keep SQLite only for prototype or light internal use.
- Move to Postgres before broader multi-user adoption.
- Treat the LOINC FHIR service as enrichment, not your only production dependency, because the LOINC documentation labels it beta.
- Put live credentials only on the backend, never in browser code.

## Project structure
- `app/main.py` FastAPI application and routes
- `app/templates/loinc-seek-app.html` main UI
- `app/static/style.css` styles
- `app/static/app.js` browser interactions
- `render.yaml` Render deployment manifest
- `.env.example` starter environment variables
