# Deploy with Node.js (Local Build & Upload)

[简体中文](Deploy-with-Node.zh-CN)

This guide covers building AppBuildShelf locally, uploading only the compiled runtime artifacts to a Linux server, configuring environment variables (either via an external env file or directly at launch without a `.env` file), and keeping the service running with `systemd` or PM2.

## 1. Prerequisites

- **Node.js 24** on the server (`>=24 <25`, exact version pinned in `.nvmrc`: `24.22.1`).
- **HTTPS reverse proxy** (such as Nginx or Caddy) in front of the app. Production mode requires HTTPS for `Secure` cookies and iOS over-the-air (OTA) installation.
- **No C++ toolchain required**: `better-sqlite3` (v13) ships prebuilt binaries for `linux-x64`, `linux-arm64`, `linuxmusl-x64`, and `linuxmusl-arm64`, and all other runtime dependencies are pure JavaScript.

## 2. Build Locally & Upload

Run the build script locally. It compiles TypeScript and copies `views/` and `public/` into `dist/`:

```sh
npm run build
tar -czf app-build-shelf-dist.tar.gz dist package.json package-lock.json LICENSE
```

Upload the archive to your server (do **not** upload `.env`, `data/`, `src/`, or `tests/`):

```sh
scp app-build-shelf-dist.tar.gz user@your-server:/tmp/
```

> **Air-gapped / offline servers**: If the target server has no npm registry access, install production dependencies in a clean temporary directory locally using `npm ci --omit=dev --ignore-scripts`, then include that `node_modules` folder in the archive. Because `better-sqlite3` bundles multi-platform prebuilds, this works across architectures as long as the server also runs Node.js 24.

## 3. Prepare Server Directories & Install Dependencies

Keep the application directory, persistent data directory, and configuration file separated so future code updates never overwrite data or settings:

```sh
mkdir -p /srv/app-build-shelf/app /srv/app-build-shelf/data

tar -xzf /tmp/app-build-shelf-dist.tar.gz -C /srv/app-build-shelf/app
cd /srv/app-build-shelf/app
npm ci --omit=dev --ignore-scripts
```

Recommended layout:

```text
/srv/app-build-shelf/
├── app/        # Uploaded dist/, package.json, package-lock.json, node_modules/
├── data/       # DATA_DIR: SQLite database, WAL/SHM files, uploaded packages
└── app.env     # Optional external env file (only needed for Option A below)
```

## 4. Configure Environment Variables (Two Approaches)

AppBuildShelf reads standard `process.env` variables on startup and does not bundle `dotenv`. You can choose either approach below.

| Approach | Best For | Pros | Watchouts |
| --- | --- | --- | --- |
| **Option A: External env file** | Standard production servers, or when passing secrets | Easy to audit and restrict (`chmod 600`); keeps unit files and shell history clean | Remember to store it outside `app/` and never commit it to Git |
| **Option B: Inline / process env injection** | Quick launches, scripts, container/panel forms, or `systemd` self-contained units | No `.env` file to manage; overrides `.env` when used with `npm start` | Avoid putting secrets directly in interactive shell commands (they are saved in shell history) |

> **Note**: Site name, footer, public site URL, allowed admin origins, release environments/build tags, max upload size, and session TTL are stored in SQLite and configured via `/setup` and **System Settings** (`/settings`). You do not need to set them in environment variables.

### Option A: Load from an External Env File

Create `/srv/app-build-shelf/app.env` and restrict permissions:

```dotenv
NODE_ENV=production
HOST=127.0.0.1
PORT=3000

# Must be an absolute path writable by the service user
DATA_DIR=/srv/app-build-shelf/data

# Actual reverse proxy IP(s) or CIDR(s), comma-separated
TRUSTED_PROXY_CIDRS=127.0.0.1/32

# Display locale (zh-CN or en) and IANA time zone
APP_LOCALE=en
TIME_ZONE=UTC

# Optional: leave empty to auto-generate and persist in SQLite during /setup
SESSION_SECRET=

# Process timeouts (seconds)
UPLOAD_TIMEOUT_SECONDS=1800
SHUTDOWN_TIMEOUT_SECONDS=30

# Emergency admin password reset (keep false during normal operation)
PASSWORD_RESET_ENABLED=false
PASSWORD_RESET_SECRET=
```

```sh
chmod 600 /srv/app-build-shelf/app.env
```

Start directly with Node.js 24's built-in `--env-file` flag (views and static assets are resolved relative to `dist/src/server.js`, so any working directory works):

```sh
node --env-file=/srv/app-build-shelf/app.env /srv/app-build-shelf/app/dist/src/main.js
```

*(If you instead place `.env` directly inside `/srv/app-build-shelf/app/`, you can run `npm start` in that directory, which executes `node --env-file-if-exists=.env dist/src/main.js`. Existing process environment variables always take precedence over file values.)*

### Option B: Inject Environment Variables at Launch (No `.env` File)

#### Shell inline (scoped to a single process)

Place variables **before** `node` (arguments placed after `node dist/src/main.js` are treated as CLI arguments, not environment variables):

```sh
NODE_ENV=production \
HOST=127.0.0.1 \
PORT=3000 \
DATA_DIR=/srv/app-build-shelf/data \
TRUSTED_PROXY_CIDRS=127.0.0.1/32 \
APP_LOCALE=en \
TIME_ZONE=UTC \
node /srv/app-build-shelf/app/dist/src/main.js
```

#### Shell `export` (inside a startup script)

```sh
export NODE_ENV=production
export HOST=127.0.0.1
export PORT=3000
export DATA_DIR=/srv/app-build-shelf/data
export TRUSTED_PROXY_CIDRS=127.0.0.1/32
export APP_LOCALE=en
export TIME_ZONE=UTC

node /srv/app-build-shelf/app/dist/src/main.js
```

> **Security reminder**: Routine startups require no secrets because `SESSION_SECRET` is auto-generated during `/setup`. However, if you temporarily enable admin password recovery (`PASSWORD_RESET_SECRET`) or explicitly set `SESSION_SECRET`, prefer a `600`-permission env file instead of typing secrets into interactive shell commands.

## 5. Run Persistently in Production

### Recommended: `systemd`

Find your Node.js 24 binary path with `which node` (for example `/usr/bin/node`), then create `/etc/systemd/system/app-build-shelf.service`:

**Using an external env file (Option A):**

```ini
[Unit]
Description=AppBuildShelf
After=network.target

[Service]
Type=simple
WorkingDirectory=/srv/app-build-shelf/app
EnvironmentFile=/srv/app-build-shelf/app.env
ExecStart=/usr/bin/node /srv/app-build-shelf/app/dist/src/main.js
Restart=on-failure
RestartSec=3
TimeoutStopSec=40

[Install]
WantedBy=multi-user.target
```

**Or without an env file (Option B):** replace `EnvironmentFile=...` with explicit `Environment=` lines:

```ini
Environment="NODE_ENV=production"
Environment="HOST=127.0.0.1"
Environment="PORT=3000"
Environment="DATA_DIR=/srv/app-build-shelf/data"
Environment="TRUSTED_PROXY_CIDRS=127.0.0.1/32"
Environment="APP_LOCALE=en"
Environment="TIME_ZONE=UTC"
```

*(If running as a dedicated non-root user such as `User=www-data`, make sure that user owns or can write to `DATA_DIR` and can read `app.env`.)*

Enable and start the service:

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now app-build-shelf
sudo systemctl status app-build-shelf
sudo journalctl -u app-build-shelf -f
```

### Alternative: PM2

- **With an external env file:**
  ```sh
  pm2 start /srv/app-build-shelf/app/dist/src/main.js \
    --name app-build-shelf \
    --node-args="--env-file=/srv/app-build-shelf/app.env"
  pm2 save
  ```
- **Without an env file (inline injection):**
  ```sh
  NODE_ENV=production HOST=127.0.0.1 PORT=3000 DATA_DIR=/srv/app-build-shelf/data TRUSTED_PROXY_CIDRS=127.0.0.1/32 \
  pm2 start /srv/app-build-shelf/app/dist/src/main.js --name app-build-shelf --update-env
  pm2 save
  ```

*(After changing environment variables, restart with `pm2 restart app-build-shelf --update-env`.)*

## 6. Reverse Proxy & Verification Checklist

1. **Check local health endpoint**:
   ```sh
   curl -i http://127.0.0.1:3000/healthz
   ```
2. **Configure HTTPS reverse proxy**:
   - Preserve the original `Host` header and overwrite client-supplied `X-Forwarded-*` headers at the proxy edge.
   - Match `TRUSTED_PROXY_CIDRS` to the proxy's actual source IP/CIDR (e.g. `127.0.0.1/32` for a local proxy). Otherwise Express will ignore `X-Forwarded-Proto: https` and production HTTPS checks will fail.
   - Raise the proxy body size limit slightly above `MAX_PACKAGE_BYTES` (e.g. `client_max_body_size 260m;` for the 250 MiB default), disable request buffering (`proxy_request_buffering off;`), and set proxy timeouts long enough for large uploads.
   - Block public access to `/healthz` and never expose `DATA_DIR` as a static directory.
3. **Complete first-run setup**: Visit `https://your-domain/setup` to create the admin account and initial site settings.

## 7. Upgrading to a New Build

1. Stop the service cleanly so SQLite flushes WAL writes, and back up `/srv/app-build-shelf/data`:
   ```sh
   sudo systemctl stop app-build-shelf
   tar -czf /srv/app-build-shelf/backup-$(date +%Y%m%d-%H%M).tar.gz -C /srv/app-build-shelf data
   ```
2. Replace `dist/`, `package.json`, and `package-lock.json` inside `/srv/app-build-shelf/app`, reinstall production dependencies, and restart:
   ```sh
   rm -rf /srv/app-build-shelf/app/dist
   tar -xzf /tmp/app-build-shelf-dist.tar.gz -C /srv/app-build-shelf/app
   cd /srv/app-build-shelf/app
   npm ci --omit=dev --ignore-scripts
   sudo systemctl start app-build-shelf
   ```
