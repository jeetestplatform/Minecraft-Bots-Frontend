# Minecraft Bots Frontend

Static dashboard for controlling Minecraft bots via the backend manager API.

Backend repo: https://github.com/jeetestplatform/Minecraft-Bots-Backend

Live URL:

- Frontend: `https://minecraft-bots-frontend.onrender.com`

Tech: vanilla HTML/CSS/JS (no framework) + `fetch()` + browser WebSocket.

## What it does

- Lists bots (`GET /bots`)
- Starts/stops bots (`POST /bots/:id/spawn`, `POST /bots/:id/stop`)
- Streams logs in realtime (WebSocket `/logs?id=<botId>`)

## Architecture

- REST: UI polls `GET /bots` to render the current status + buttons.
- Actions: UI calls `POST /bots/:id/spawn` and `POST /bots/:id/stop`.
- Logs: UI opens `ws(s)://<backend-host>/logs?id=<botId>` and appends stdout/stderr lines to the log panel.

## Repo layout

- `index.html`: UI + client logic
- `config.js`: optional default `window.API_URL`

## How to use (deployed)

1. Open the frontend site.
2. Paste your backend service URL into `Backend API URL` and click `Set`.
3. Click `Spawn` to start a bot process.
4. Watch live logs in the log panel.
5. Click `Stop` to terminate it.

## Configure the backend URL

The UI resolves the backend base URL in this order:

1. Session override (recommended): type a URL in the page and click `Set` (stored in `sessionStorage` for the current browser tab/session)
2. `window.API_URL` from `config.js`

`config.js` default:

```js
window.API_URL = "";
```

Example:

```js
window.API_URL = "http://localhost:3000";
```

## Run locally

Because the UI uses `fetch()`, serve it over HTTP (not `file://`).

Option 1 (Python):

```bash
python -m http.server 5173
```

Option 2 (Node):

```bash
npx http-server -p 5173
```

Open:

- `http://localhost:5173/`

Then set `Backend API URL` to your backend, e.g. `http://localhost:3000`.

## Deploy (Render)

This repo can be deployed as a static site.

- Recommended for this project: keep `window.API_URL = ""` and set `Backend API URL` in the UI after deployment.
- Optional: hardcode `window.API_URL` in `config.js` if you want a "one-click" demo (no manual URL paste).

## Troubleshooting

- If the bot list never loads, confirm the backend URL ends with no trailing slash and the backend `/healthz` is reachable.
- If logs do not stream, confirm the backend is reachable over WebSocket (same host, path `/logs`).
- If requests fail in the browser console with CORS errors, set backend `CORS_ORIGIN` to include your frontend URL (or `*` for a demo).
