# DroneGuard AI

Drone security monitoring dashboard: simulated telemetry and frames, frame-by-frame SQLite index, rule-based alerts, and a rule-based event analyst.

**Honest status:** the video feed, telemetry and frame descriptions are simulated. No vision-language model is connected, so confidence scores show "n/a". The analyst answers with rules over the database and labels every answer as such. If the API is down the UI shows a "Demo mode" banner with sample data.

## Run locally (two terminals)
Backend (Python 3.10+):
```
cd backend
python -m venv .venv && .venv\Scripts\activate      # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
pytest tests            # QA tests
```
Frontend (Node 18+):
```
cd frontend
copy .env.example .env      # macOS/Linux: cp
npm install
npm run dev                 # http://localhost:5173  (login: admin / drone123)
```

## Architecture
React UI -> FastAPI -> SQLite (`frames` indexed by timestamp and object, `alerts`). Every ingested frame passes through `rules()` in `backend/main.py`, which creates alerts (person at gate at night = Critical, unknown vehicle in restricted area = High, repeated blue truck = Medium).
Endpoints: GET /frames /events /alerts /summary /health /monitoring/status /events/export, POST /monitoring/start /monitoring/stop /agent/query, PATCH /alerts/{id}/resolve.

## Deploy
Backend on Render: push the repo, create a Blueprint from `render.yaml`, set `ALLOWED_ORIGINS` to your Vercel URL. Note the free tier has an ephemeral disk, so the DB re-seeds on restart.
Frontend on Vercel: import the repo, set Root Directory to `frontend`, add env var `VITE_API_BASE_URL` = your Render URL. Secrets (e.g. a future `VLM_API_KEY`) belong only in the backend environment.

## Next steps
Plug a VLM into `ingest()` (using OpenCV to read frames from a video), then store real confidence values and descriptions.

## Plain HTML/CSS/JS version (no Node needed)
The `plain/` folder is the same dashboard written with vanilla HTML, CSS and JavaScript (Chart.js from a CDN for charts).
Start the backend, then either open http://localhost:8000/app/ (served by FastAPI) or open `plain/index.html` with the VS Code "Live Server" extension.
The API address is set at the top of `plain/js/api.js`. To host it, upload the `plain/` folder to Vercel or Netlify as a static site.
