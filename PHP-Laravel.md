# PHP Laravel

How we deploy a Laravel app on a Denlin-provisioned VPS: the `docker-compose.yml` shape, the CI/CD pattern, how secrets flow, and the real problems we've hit running this in production.

This guide is written from `sparkshop.co.za` and its staging environment `sparkshop.monatemedia.com` — the first Laravel app deployed through Denlin, and the reference every future Laravel app on this stack should follow. Nothing here is sparkshop-specific by design; wherever you see `{app}`, substitute your own app's name.

> [!IMPORTANT]
> This guide assumes you've already been through the [README](https://github.com/monatemedia/docker-engine-on-linux#readme) up to and including **Set Up Nginx Proxy**. Everything below is what happens *after* that — you already have Docker, a working `proxy-network`, and Let's Encrypt SSL working end-to-end.

## Overview

A Laravel app on this stack runs as **four containers**, split across two Docker networks:

```
{app}-web      Laravel on Apache/PHP — the actual HTTP-facing app
{app}-queue    Same image, running `php artisan queue:work` — background jobs
{app}-db       PostgreSQL
{app}-redis    Redis — queue driver + cache
```

`{app}-web` and `{app}-queue` share one image (built once, run twice with a different `command:`) and both need the database and Redis, so all four sit on a project-scoped `internal` network for service-to-service DNS. Only `{app}-web` also joins the shared, external `proxy-network` that `nginx-proxy` uses to route traffic in — `{app}-db` and `{app}-redis` are never reachable from outside the VPS at all, by design.

> [!NOTE]
> Postgres and Redis do still publish a host port each (`DOCKER_POSTGRES_PORT` / `DOCKER_REDIS_PORT`) even though they're not on `proxy-network` — that's for connecting a local DB client (TablePlus, DBeaver) or debugging over SSH tunnels, not for public traffic. `nginx-proxy` only ever reaches `{app}-web`.

## The `docker-compose.yml` shape

The full annotated shape, trimmed of one real app's specifics:

```yaml
name: {app}-production   # or {app}-staging — see "Two environments, one VPS" below

services:
  {app}-web:
    image: ghcr.io/{org}/{app}:${IMAGE_TAG:-production}
    depends_on:
      {app}-db:
        condition: service_healthy
      {app}-redis:
        condition: service_healthy
    restart: always
    entrypoint: /usr/local/bin/docker-entrypoint.sh
    command: apache2-foreground
    environment:
      APP_KEY: ${APP_KEY}
      APP_URL: ${APP_URL}
      VIRTUAL_HOST: ${VIRTUAL_HOST}
      LETSENCRYPT_HOST: ${VIRTUAL_HOST}
      VIRTUAL_PORT: 80
      DB_HOST: {app}-db
      REDIS_HOST: {app}-redis
      # ...rest of the app's runtime config
    env_file:
      - .env
    volumes:
      - ./storage:/var/www/html/storage
      - ./bootstrap/cache:/var/www/html/bootstrap/cache
    networks:
      - internal
      - proxy-network
    healthcheck:
      test: ["CMD", "curl", "--fail", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 5

  {app}-queue:
    image: ghcr.io/{org}/{app}:${IMAGE_TAG:-production}   # same image as web
    entrypoint: /usr/local/bin/docker-entrypoint.sh
    command: php artisan queue:work redis --verbose --tries=3 --timeout=300
    # ...same DB/Redis env as web, no VIRTUAL_HOST (not web-facing)
    networks:
      - internal
      - proxy-network   # stays on proxy-network too, purely for DNS to other

  {app}-db:
    image: postgres:18-alpine
    environment:
      POSTGRES_DB: ${DB_DATABASE}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - {app}-db-data:/var/lib/postgresql
    ports:
      - "${DOCKER_POSTGRES_PORT}:5432"
    networks:
      - internal
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USERNAME} -d ${DB_DATABASE}"]

  {app}-redis:
    image: redis:alpine
    volumes:
      - {app}-redis-data:/data
    ports:
      - "${DOCKER_REDIS_PORT}:6379"
    networks:
      - internal
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]

volumes:
  {app}-db-data:
  {app}-redis-data:

networks:
  internal:
    driver: bridge
  proxy-network:
    external: true
```

A few details worth calling out explicitly:

- **`entrypoint: /usr/local/bin/docker-entrypoint.sh`, not the image's default.** This is what makes `{app}-web` and `{app}-queue` safe to boot in any order, every time — the entrypoint script waits for Postgres/Redis to actually be ready, clears and rebuilds Laravel's caches, runs `php artisan migrate --force` (idempotent — safe to run on every single boot, not just the first), and seeds a superuser only if none exists yet, before finally handing off to `command:` (`apache2-foreground` for web, `queue:work` for the queue container). You never run migrations by hand as a separate deploy step — every container boot does it.
- **`IMAGE_TAG` defaults via `${IMAGE_TAG:-production}`.** The deploy step updates this in `.env` right before pulling, so `docker compose up -d` always launches the version that was just built — see the CI/CD section below.
- **`deploy.resources.limits`** (cpus/memory) is worth setting per service once you know roughly what an app needs — it stops one runaway container from starving everything else on a shared VPS. Not shown above for brevity; see `docker-compose.yml` on any live app for real numbers.
- **`storage/` and `bootstrap/cache/` are bind-mounted, not baked into the image.** Laravel writes to both at runtime (logs, cached views, uploaded files), and the entrypoint's own cache-clearing needs them to persist across container restarts and redeploys — losing them on every deploy would mean losing uploaded files.

> [!WARNING]
> The deploy job's "Set directory permissions" step runs `rm -f {WORK_DIR}/docker-compose.yml` on every single deploy before copying the new one over. If staging and production ever point at the same `WORK_DIR`, one environment's deploy silently deletes and overwrites the other's compose file the next time either one pushes. Always use two separate directories — see "Two environments, one VPS" below.

## The `Dockerfile` and `docker-entrypoint.sh`

Not reproduced in full here since the concrete implementation is app-specific (PHP version, whether you're on Apache or PHP-FPM+Nginx, Composer/npm build steps) — copy an existing app's `Dockerfile` and `docker-entrypoint.sh` as your starting point rather than writing from scratch. What matters for this pattern to hold:

- The final image needs both PHP and the app server (`apache2-foreground` is the `command:` in the compose file above, so the image needs Apache configured to serve Laravel's `public/` as document root).
- `docker-entrypoint.sh` is where the "wait for DB, migrate, seed, then start the server" sequence described above actually lives — it's a shell script, not a Composer/Artisan hook, since it needs to run before Laravel's own bootstrapping (including waiting on services that aren't up yet).
- Keep dev dependencies (Composer `--dev`, Vite build tooling) out of the final production image where practical — a multi-stage build (a `build` stage with Node/Composer, copying only build output into a lean final stage) keeps the shipped image smaller.

## Two environments, one VPS

Staging and production can share a single VPS — `docker-compose.yml`'s `name:` (i.e. `COMPOSE_PROJECT_NAME`) namespaces every container, volume, and network per environment, so `{app}-staging-{app}-web-1` and `{app}-production-{app}-web-1` coexist without collision. Two things still have to be unique **per environment**, and Denlin won't catch it for you if they aren't:

1. **`WORK_DIR`** — e.g. `/home/{user}/{app}-staging` vs `/home/{user}/{app}-production`. See the warning above for exactly what goes wrong if these ever match.
2. **Host ports** — `DOCKER_WEB_PORT`, `DOCKER_POSTGRES_PORT`, `DOCKER_REDIS_PORT` must not collide between the two environments (or with any other app on the same VPS).

## Secrets: two separate systems, on purpose

Laravel apps on Denlin split their secrets into two completely separate stores, and it's worth understanding why before setting either one up:

**1. SSH deploy access** (4 values: `HOST`, `USER`, `SSH_KEY`, `WORK_DIR`) — goes through **GitHub Actions secrets**, because CI genuinely needs them to reach the VPS at all. Set up with Denlin's `create-deploy-ssh` service.

**2. Everything else** — DB credentials, `APP_KEY`, mail, superuser, ports, all the app-runtime config (~13 values) — is provisioned **directly to the VPS's `.env`** via Denlin's `provision-app-env` service, and never touches GitHub's secret store at all.

> [!IMPORTANT]
> This means CI's "Verify .env exists" deploy step only *checks the file is there* — it does not, and cannot, regenerate it. If a VPS's `.env` is ever lost (server rebuild, `WORK_DIR` deleted by accident), there's no automatic recovery. Re-run `provision-app-env` for that environment before pushing again.

`provision-app-env` reads a local `deploy-secrets.{env}.env` file (filled from a `.example` template you keep in the repo, never committed once filled in) and `scp`s the built `.env` straight to the VPS — nothing in that file ever passes through GitHub. Delete the filled local copy once you're confident it landed correctly; it holds plaintext credentials and shouldn't linger on disk.

Regarding SSH key type: use `ed25519`, generated locally, **with no passphrase** for this specific key. That's the opposite of the personal-login-key guidance in the README's SSH section — and deliberately so. GitHub Actions' `ssh-agent` step loads this key completely unattended; there's no human present to answer a passphrase prompt, so a protected key here fails silently in CI the same way it would fail a local `ssh -o BatchMode=yes` check.

For a GitHub repo with a `production` Environment configured (approval gating, required reviewers), only secrets defined at that Environment level respect those protections — `create-deploy-ssh` already places `PRODUCTION_*` there and `STAGING_*` as plain repository secrets automatically, based on which environment you tell it you're generating a key for.

## The CI/CD workflow

One workflow file (`.github/workflows/docker-publish.yml`) handles both environments, gated by branch/tag:

```
Push to release/**          →  builds image, tags :staging + :v{version}, deploys to staging
Push tag v* (or push main)  →  builds image, tags :production + :v{version}, deploys to production
```

The shape, in order:

1. **Test** — Pint + full test suite, hard prerequisite. No green check, no build, no deploy either way.
2. **Publish** — builds and pushes the Docker image to `ghcr.io`, determines the environment/version/APP_URL from the ref that triggered the run.
3. **Deploy** (staging or production, whichever matched) — SSH in, verify `.env` exists (see above), create `storage`/`bootstrap/cache` if this is a fresh `WORK_DIR`, transfer `docker-compose.yml` + entrypoint script, pull the new image, bump `IMAGE_TAG` in `.env`, bring up DB/Redis first then web/queue, fix in-container storage permissions, restart the queue gracefully, external HTTP health check against the real public URL.

> [!WARNING]
> Every `run:`/`script:` block that touches `${{ env.WORK_DIR }}` (or any secret-backed path) inside an `appleboy/ssh-action` step should quote it: `cd "${{ env.WORK_DIR }}"`, not `cd ${{ env.WORK_DIR }}`. GitHub Actions expressions are substituted as raw text before the shell ever parses the script — an unquoted path containing a space would word-split into multiple arguments. Cheap insurance, always worth doing even when today's path doesn't have a space in it.

## Troubleshooting

<details>
<summary><strong>"Verify .env exists" fails immediately (~1s), no crash — but the file is genuinely on the server</strong></summary>

If `ls -la {WORK_DIR}` on the VPS shows `.env` sitting there correctly, the CI job is operating on a **different directory than the one you think** — almost always because the `{ENV}_WORK_DIR` secret itself is corrupted, not because the file is actually missing. `mkdir -p` silently creates whatever path the secret actually contains (even a garbled one) and `cd` follows it without error, so a fast, clean "not found" is exactly what a wrong-but-valid path looks like.

Confirm this before chasing anything else — add a temporary debug step to the workflow (remove it again once you're done):

```yaml
- name: Debug WORK_DIR (temporary — remove after)
  run: |
    printf '%s' "$WORK_DIR" | wc -c
    printf '%s' "$WORK_DIR" | md5sum
```

(`$WORK_DIR` works directly here — no `${{ }}` needed — because it's already set at the job's `env:` level.)

Compare the byte count and hash against the same commands run locally against the value you *meant* to set. GitHub masks any log line containing the literal secret text, so printing it directly just shows `***` — but a length and a hash aren't the literal secret, so they print in the clear without ever exposing the actual value. If they don't match, the secret is corrupted; if you need to see exactly *how*, `od -An -c` dumps it byte-by-byte in a form that also survives the masking (no contiguous run of the log text matches the registered secret):

```yaml
- name: Debug WORK_DIR bytes (temporary — remove after)
  run: printf '%s' "$WORK_DIR" | od -An -c
```

</details>

<details>
<summary><strong>Windows/Git Bash: a `{ENV}_WORK_DIR` secret keeps coming out wrong no matter how carefully you retype it</strong></summary>

This is a real, well-known Git-for-Windows/MSYS2 behaviour, not a typo and not paste corruption. When Git Bash runs a **native Windows** program — `gh.exe` is one, since the `gh` CLI isn't an MSYS binary — its runtime auto-detects command-line arguments that *look like* a POSIX absolute path (anything starting with `/`) and silently rewrites them to a Windows path by prepending the MSYS install root, before the program ever sees the original value. So `gh secret set STAGING_WORK_DIR --body "/home/edward/sparkshop-staging"` run from Git Bash can silently become `C:/Program Files/Git/home/edward/sparkshop-staging` — `gh` never receives the value you typed, and retyping it reproduces the exact same corruption every time, since it's the shell doing this, not you.

Fix: bypass the translation for that one command with `MSYS_NO_PATHCONV`:

```sh
MSYS_NO_PATHCONV=1 gh secret set STAGING_WORK_DIR --body "/home/edward/sparkshop-staging"
```

If you set `{ENV}_WORK_DIR` for either environment from Git Bash on Windows without this, assume it needs re-setting this way — check with the byte-count/hash technique above rather than guessing.

</details>

<details>
<summary><strong>SSH deploy key rejected / CI can't connect, even though your personal key works fine</strong></summary>

Confirm the CI deploy key genuinely has **no passphrase** — see "Secrets: two separate systems" above for why. A protected key loaded by `webfactory/ssh-agent` in CI fails with no human available to unlock it, and the failure mode can look like a generic connection/auth failure rather than an obvious "wrong passphrase" message.

</details>

<details>
<summary><strong>One environment's deploy wiped the other environment's `docker-compose.yml`</strong></summary>

`{ENV}_WORK_DIR` for staging and production pointed at the same directory. See "Two environments, one VPS" above — the "Set directory permissions" step deletes `docker-compose.yml` (and the entrypoint script) from `WORK_DIR` on every deploy before copying the new ones in, so a shared `WORK_DIR` means every deploy of either environment clobbers the other's files. Fix by pointing each environment's `WORK_DIR` secret at its own directory and redeploying both.

</details>

## See also

- [`create-deploy-ssh`](https://github.com/monatemedia/docker-engine-on-linux#create-a-github-actions-cicd-pipeline) and `provision-app-env` — both available from `denlin services` on the VPS.
- `sparkshop.co.za` / `sparkshop.monatemedia.com` — the live reference implementation this guide is drawn from.
