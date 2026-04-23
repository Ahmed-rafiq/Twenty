# Twenty CRM — Portainer + Nginx Proxy Manager deployment

Self-hosts Twenty CRM behind Nginx Proxy Manager (NPM). The `server` container joins an **external docker network** (`proxy`) that NPM is also on, so NPM can reach Twenty by container name without exposing any host ports.

```
           HTTPS
Internet ───────▶ Nginx Proxy Manager (npm)  ──── proxy (external net) ────▶ twenty-server:3000
                                                                                │
                                           internal net ─────────────────▶ db / redis / worker
```

---

## One-time host prep

SSH into the host where Portainer runs:

```bash
# 1) Create the shared proxy network (idempotent — safe to run again)
docker network create proxy 2>/dev/null || true

# 2) If NPM is already running, attach it to the same network
#    (replace 'nginx-proxy-manager' with your actual container name)
docker network connect proxy nginx-proxy-manager 2>/dev/null || true
```

Confirm: `docker network inspect proxy` should list both NPM and (after deploy) `twenty-server`.

---

## Portainer repo stack deploy

1. Push this folder to a git repo (GitHub/GitLab/Gitea).
2. **Portainer → Stacks → Add stack → Repository**
   - Repository URL: `https://github.com/<you>/<repo>`
   - Repository reference: `refs/heads/main`
   - Compose path: `docker-compose.yml` (or the path inside the repo)
   - **Environment variables** — paste every line from `.env.example`, filling in real values:
     - `SERVER_URL` — full `https://` URL the user types in the browser (must match the domain set in NPM)
     - `APP_SECRET` — run `openssl rand -base64 32` and paste the output
     - `PG_DATABASE_PASSWORD` — strong random string
     - `PROXY_NETWORK` — default `proxy`; only change if NPM uses a different network name
3. **Deploy the stack**.

---

## Nginx Proxy Manager config

1. NPM UI → **Proxy Hosts → Add Proxy Host**:
   - Domain Names: `twenty.example.com`
   - Scheme: `http`
   - Forward Hostname / IP: `twenty-server`   ← the container name
   - Forward Port: `3000`
   - Block Common Exploits: **on**
   - Websockets Support: **on** (required — Twenty uses WS)
2. **SSL tab**:
   - Request a new Let's Encrypt certificate
   - Force SSL: **on**
   - HTTP/2 Support: **on**
   - HSTS Enabled: **on**
3. Save.

If NPM cannot resolve `twenty-server`, the proxy network attachment from the prep step is missing — fix with `docker network connect proxy twenty-server` and `docker network connect proxy <npm-container>`.

---

## First-time login

1. Browse to `https://twenty.example.com`
2. Twenty's first-run wizard creates the initial workspace + admin user.
3. Issue an API key (Settings → Developers) and store it in your own secret manager.

---

## Updating

Portainer → Stacks → this stack → **Pull and redeploy**. Or bump `TAG` in env vars to a specific version.

---

## Backup

Postgres volume `twenty_db-data` holds everything. Snapshot from the host:

```bash
docker run --rm -v twenty_db-data:/v -v "$PWD":/backup alpine \
  tar -czf /backup/twenty-db-$(date +%F).tar.gz -C / v
```

Restore: stop stack, extract tarball back into the `twenty_db-data` volume, start stack.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| NPM returns `502 Bad Gateway` | `docker network inspect proxy` — both NPM and `twenty-server` must be listed. Reconnect if missing. |
| `CORS` / cookie errors in browser | `SERVER_URL` must exactly match the domain you browse (same scheme + host, no trailing slash). Redeploy after editing. |
| Stack fails on first run: `relation does not exist` | First deploy must run migrations. Keep `DISABLE_DB_MIGRATIONS=` (empty) on `server`. Worker keeps it `true`. |
| Worker logs `connection refused` | Server must finish migrations first. Worker auto-restarts; if stuck, `docker compose restart worker`. |
| Need to expose for debug on host | Uncomment the `ports:` block under `server` (binds to `127.0.0.1:3000` only). |
