# Stack

A lightweight web client for [Miniflux](https://miniflux.app). Single Go binary with embedded frontend.

## Features

- Three-panel layout (sidebar, entry list, article reader)
- Mobile responsive (single-panel with slide navigation)
- Keyboard navigation (`j`/`k` for next/previous article)
- Multi-user auth via Miniflux username/password
- Themeable via CSS (ships with `default` and `dark`)
- Sessions persist across restarts (encrypted cookies)

<img width="1434" height="578" alt="Screenshot 2026-06-04 at 11 36 57" src="https://github.com/user-attachments/assets/3edcd19e-74f2-4d8f-a355-1a75caddd254" />

## Quick Start

```bash
cp .env.example .env
# Edit .env with your Miniflux URL and a secret key
task dev
```

Open http://localhost:8080 and sign in with your Miniflux credentials.

## Configuration

All configuration is via environment variables (or `.env` file):

| Variable | Required | Description |
|---|---|---|
| `MINIFLUX_URL` | Yes | URL of your Miniflux instance |
| `STACK_PORT` | No | Listen port. Defaults to `8080` |
| `STACK_SECRET` | No | 32 hex chars for cookie encryption. If unset, sessions are lost on restart |
| `STACK_THEME` | No | Theme name (`default`, `dark`). Defaults to `default` |
| `STACK_TRUSTED_PROXIES` | No | Comma-separated IPs of reverse proxies whose `Remote-User` header is trusted (e.g. behind Authelia forward auth) |
| `STACK_API_KEYS` | No | Comma-separated `user:miniflux-api-key` pairs used for proxy-authenticated users |

Requests from a trusted proxy carrying `Remote-User` for a user listed in `STACK_API_KEYS` skip the login screen. Everyone else, including direct access to Stack's port, still signs in with Miniflux credentials.

Generate a secret:
```bash
python3 -c "import secrets; print(secrets.token_hex(16))"
```

## Docker

```bash
docker build -t stack .
docker run -p 8099:8099 \
  -e MINIFLUX_URL=https://rss.example.com/ \
  -e STACK_SECRET=$(python3 -c "import secrets; print(secrets.token_hex(16))") \
  stack
```

## Taskfile

Requires [Task](https://taskfile.dev).

| Command | Description |
|---|---|
| `task dev` | Run with `go run` |
| `task build` | Compile to `./stack` |
| `task build-and-run` | Build then run |
| `task deploy` | Deploy the pushed `main` to appbox (waits for its CI image) |
| `task logs` | Follow the live app's logs on appbox |

## Running at home

CI (`.github/workflows/image.yml`) builds `ghcr.io/sgarcez/stack:sha-<commit>` on every push to
`main`; appbox deploys each new `main` build by itself within minutes (meganet `plans/auto-deploy.md`). `task deploy` does it at once. appbox runs that image as `app@stack` (port 8099, behind NPM's
forward-auth at `stack.unto.home`). The image listens on 8099 by default; the container answers
`/health`. Settings live on appbox in `/srv/stack/container.env`, secrets (`STACK_SECRET`,
`STACK_API_KEYS`) in `/srv/stack/secrets.env`.

## Themes

Themes live in `themes/` as CSS files. Set `STACK_THEME` to the filename (without `.css`). Each theme defines CSS custom properties (colors, fonts) and can include `@font-face` declarations referencing fonts in `themes/fonts/`.

## Project Structure

```
├── main.go              # Go backend (API proxy + embedded frontend)
├── frontend/
│   ├── index.html
│   ├── app.js
│   └── style.css
├── themes/
│   ├── default.css
│   ├── dark.css
│   └── fonts/
├── Dockerfile
├── Taskfile.yml
└── .env.example
```
