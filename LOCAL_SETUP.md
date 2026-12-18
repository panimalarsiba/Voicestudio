# Chapter 1: Run the app — who starts who

VoiceStudio has three ways to start. All three end at the same Python backend.

## Way 1: Desktop app (the normal way)

The Electron shell owns the backend process.

1. You open VoiceStudio. Electron main process starts (`electron/src/main/`).
2. The shell finds a free local port (`electron/src/main/backend-port.ts`).
3. The shell starts the Python backend as a child process (source: `uvicorn main:app`;
   packaged app: a bundled backend binary). See `electron/src/main/backend.ts`
   and `backend-download.ts` for the bundled-runtime path.
4. The shell waits for the backend health check before it opens the window.
5. If the backend dies, the shell can restart it (`backend-auto-restart.ts`).
   If you quit the app, the shell stops the backend cleanly (`close-behavior.ts`).

The backend also protects itself against this handover. At the very top of
`backend/main.py` it arms crash checks and installs a supervisor mode
(`--supervise`) before any heavy library loads. So the behavior is the same
in source mode and in the packaged app.

## Way 2: Browser only (web mode)

Run the backend, then serve the web build of the same screens.

```
bun run dev:web        # root package.json
```

This starts the API and the frontend side by side. No desktop shell.
Good for a server, a home lab, or fast development.

## Way 3: Command line and Docker

- CLI: `cli/voicestudio_cli/` (see Chapter 7).
- Docker: `backend/docker_entrypoint.py` and the `deploy/` folder.
- Build the desktop app: `bun run dist` (root `package.json`), which calls
  `electron-builder` in `electron/`.

## The start order inside the backend

The backend does not load everything at once. It loads in two phases
(`backend/main.py`, `_phase_a_finalize`, `_phase_b`, `lifespan`):

- Phase A: import the router files, register them on the FastAPI app,
  mount the MCP server at `/mcp`.
- Phase B (background): warm the text-to-speech model (`_start_tts_preload`),
  reconcile voice profiles, start analytics. The server answers health
  checks first, so the desktop window opens fast.

This split is the reason startup feels quick even though the AI models are big.

## Files to open next

- `electron/src/main/backend.ts` — how the shell starts and watches the backend.
- `backend/main.py` lines 1–100 — supervisor, safety installs, import order.
- `backend/main.py` `lifespan()` — the two startup phases.

## Try it

Run the backend alone and open its docs page. The path `/docs` is served
at the end of `backend/main.py` (`scalar_docs`). If the page loads,
the server is up — no desktop shell needed.
