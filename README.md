# proxy

Shared [Traefik](https://traefik.io) reverse-proxy manager for hosting multiple apps on a single server with automatic Let's Encrypt TLS. Lives at `/home/cms/proxy` and is version-controlled at [github.com/csmith665/proxy](https://github.com/csmith665/proxy).

Each app on the server declares its own domain via Docker labels and joins the shared `proxy` network — Traefik discovers it automatically and serves it over HTTPS on port 443. Adding a new app = add labels, no central config edits.

## What it does

- Terminates TLS on port 443 with automatic Let's Encrypt certificates (HTTP-01 challenge)
- Redirects all plain HTTP (port 80) to HTTPS
- Discovers apps via Docker labels on the shared `proxy` network
- Provides a basic-auth-protected dashboard
- Works across multiple independent `docker compose` projects (aquascape, growlog, roomcraft, platform, …)

## One-time setup on a server

### 1. Install Docker

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2
sudo usermod -aG docker $USER && newgrp docker
```

### 2. Create the shared network

```bash
docker network create proxy
```

This network is referenced as `external: true` by both the proxy and every app that joins it. Create it once per server.

### 3. Get the proxy manager

```bash
cd /home/cms
git clone https://github.com/csmith665/proxy.git proxy
cd proxy
cp .env.example .env
```

Edit `.env`:

```dotenv
ACME_EMAIL=you@example.com
DASHBOARD_DOMAIN=traefik.example.com
DASHBOARD_AUTH=admin:$$2y$$05$$...    # see below
```

Generate a dashboard auth string (replace `admin` and pick a strong password):

```bash
htpasswd -nbB admin 'YOUR_PASSWORD'
# Then double every $ in the output before pasting into .env, e.g.
# admin:$2y$05$abc... -> admin:$$2y$$05$$abc...
```

> No `htpasswd`? Install it: `sudo apt install -y apache2-utils`. Or generate online at the `htpasswd` tool of your choice — use the bcrypt (`-B`) format.

### 4. DNS

Point A records for **every domain** you intend to serve (the dashboard domain + each app's domain) at this server's public IP. Let's Encrypt needs ports 80 and 443 reachable from the internet.

### 5. Start the proxy

```bash
docker compose up -d
```

Check it:

```bash
docker compose ps
docker compose logs -f traefik    # watch the ACME challenge succeed
```

Open `https://traefik.example.com` — you should see the dashboard after basic-auth login.

## Adding an app (e.g. aquascape)

Each app's `docker-compose.yml` needs three things:

1. Join the shared `proxy` network (in addition to its own internal network).
2. Set `traefik.enable=true` on the service.
3. Declare a router with `Host()` rule, the `websecure` entrypoint, the `le` cert resolver, and the port Traefik should forward to.

Minimal example:

```yaml
services:
  app:
    # ... your app config ...
    networks:
      - default
      - proxy
    labels:
      - traefik.enable=true
      - traefik.http.routers.aquascape.rule=Host(`aquascape.example.com`)
      - traefik.http.routers.aquascape.entrypoints=websecure
      - traefik.http.routers.aquascape.tls.certresolver=le
      - traefik.http.services.aquascape.loadbalancer.server.port=3000

networks:
  proxy:
    external: true
```

Then `docker compose up -d` the app. Traefik picks it up within seconds and serves it at `https://aquascape.example.com`. No proxy restart needed.

> Router and service names (`aquascape` above) must be unique across all apps on the server — use your app's name.

## Dev mode (no proxy)

Apps still work without the proxy running. Each app publishes its own port (e.g. aquascape on `:3000`) for direct HTTP access during development. The Traefik labels are inert when Traefik isn't on the `proxy` network — they do nothing until the proxy is started.

So on a dev box: `docker compose up -d` for the app only, open `http://localhost:3000`. On a prod box: start the proxy once, then start apps, and they're automatically on HTTPS.

## Updating

```bash
cd /home/cms/proxy
git pull
docker compose up -d
```

## Backing up certificates

```bash
docker compose exec traefik cat /letsencrypt/acme.json > acme-backup.json
```

Restore by copying the file back into the `letsencrypt` volume.

## Security notes

- The dashboard is basic-auth protected — use a strong password and a non-obvious subdomain.
- `providers.docker.exposedbydefault=false` means only services with `traefik.enable=true` are routed. No accidental exposure.
- Close app ports (e.g. 3000) in your firewall on prod so traffic only reaches apps through Traefik.
- Let's Encrypt rate limits apply — don't restart the proxy repeatedly against a real domain in quick succession.
