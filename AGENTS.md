# AGENTS.md

## Running the app (dev)

```
docker compose -f docker-compose.base44.yml up -d --build
```

- Host port **3000** → Vite dev server (HMR). It proxies `/api` and `/ws` to the
  FastAPI backend on port 8000 **inside the same container**, because
  `frontend/vite.config.ts` hardcodes the proxy target to `http://localhost:8000`
  and the client uses relative URLs plus a `location.host` WebSocket.
- Postgres runs as its own service; `DATABASE_URL` is injected by compose. The
  backend still boots without it (it logs `database.no_url` and skips persistence).
- Python deps live in the image (`Dockerfile.base44`, dependency-only — no source
  is baked in). Frontend deps live in the `frontend_node_modules` volume, installed
  at container start.

## Non-obvious quirks

- `frontend/package-lock.json` records Replit's private mirror
  (`package-firewall.replit.local`), which does not resolve outside Replit. Startup
  copies the lockfile to `/tmp`, rewrites that host to `registry.npmjs.org` and runs
  `npm ci` there, then copies `node_modules` into the volume. The lockfile in the
  repo is never modified.
- `frontend/vite.config.ts` sets `server.allowedHosts: 'all'`, which is not a valid
  Vite 6 value and blocks non-localhost hosts (the sandbox preview URL). Startup
  generates `/tmp/base44-vite/vite.config.mjs` that imports the source config and
  only widens `allowedHosts`; Vite is launched with `--config` pointing at it.
- `psutil` was missing from `requirements.txt` although `backend/api/routes/metrics.py`
  imports it; it has been added.

## Verifying

```
curl -s http://localhost:3000/api/health          # {"status":"operational",...}
curl -s http://localhost:3000/api/metrics/overview
```

Dashboard `/` shows live CPU/MEM/AURA metrics, an `ONLINE` WebSocket badge and an
event stream; `/agents`, `/reasoning`, `/memory`, `/knowledge` each render their own
page. `docker compose -f docker-compose.base44.yml ps` must report both services
`healthy` (the app healthcheck probes Vite **and** the API).
