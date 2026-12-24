# Installation guide — server deployment with Docker

This guide installs the Digital Driving Log on a Linux server that runs Docker, using the
images published to DockerHub on each `vX.Y.Z` release tag (`ddl-backend`, `ddl-frontend`).

It is written for a **clean server with only Docker installed**. Steps that an existing
server may already have done (shared Docker networks, a reverse proxy) are marked
**[skip if present]**: they are kept here so the guide also covers a full setup from scratch.

> **Passwords and secrets.** Every value shown as `CHANGE_ME_…` is a placeholder. Replace
> each one with your own value before you start anything. Section 3 shows how to generate
> strong values. Never reuse the repository defaults (`digidrivelog` / `secret`) on a server.

---

## 0. Target layout

```
Internet ──► reverse proxy (80/443) ── network "proxy" ──► ddl-frontend (nginx :8080)
                                                               │  /ddl/api/* proxied
                                                   network "ddl-internal"
                                                               ▼
                                                           ddl backend (:8080)
                                                               │
                                                     network "db"
                                                               ▼
                                                        ddl-postgres (:5432)
```

| Network | Purpose | Who joins |
|---|---|---|
| `proxy` (external, shared) | Reverse proxy reaches the web front of every stack | reverse proxy, `frontend` |
| `db` (external, shared) | Applications reach databases | `backend`, `ddl-postgres` |
| `ddl-internal` (created by this stack) | Frontend nginx reaches the backend under the fixed hostname `backend` | `frontend`, `backend` |

Why a separate internal network: the frontend image's `nginx.conf` proxies `/ddl/api/` to the
hard-coded host `http://backend:8080`. Keeping that hop on a stack-private network avoids
name clashes with other containers called `backend` on the shared `proxy` network.

No container port is published on the host. Only the reverse proxy listens on 80/443.
(Docker-published ports bypass host firewalls such as `ufw`, so not publishing 5432/8080 matters.)

The application itself has **no login**. Anyone who can reach the URL can read and change all
data. Protect it at the reverse proxy (basic auth, see section 6) or keep it on a VPN/LAN.

---

## 1. Prerequisites

- Linux server with Docker Engine and the Docker Compose plugin (`docker compose version` works).
  Install instructions: <https://docs.docker.com/engine/install/>
- A DNS record (e.g. `ddl.example.com`) that points at the server, if you want HTTPS from the internet.
- Firewall: allow only SSH, 80 and 443, for example:

  ```bash
  sudo ufw allow OpenSSH
  sudo ufw allow 80/tcp
  sudo ufw allow 443/tcp
  sudo ufw enable
  ```

- The DockerHub namespace the images are published under (`DOCKERHUB_USER`) and a released
  version (`TAG`, e.g. `1.0.0`, see `git tag`). There is **no `latest` tag**.
  If the repositories are private, run `docker login` on the server first.

---

## 2. Shared Docker networks [skip if present]

```bash
docker network ls --format '{{.Name}}' | grep -Ex 'proxy|db'   # check what already exists

docker network create proxy
docker network create db
```

Optional on a clean server: create `db` as `docker network create --internal db`, so containers
attached only to it get no route to the internet. The backend still works because it is also on
`ddl-internal`.

---

## 3. Application directory and secrets

```bash
sudo mkdir -p /opt/digital-driving-log
sudo chown "$USER": /opt/digital-driving-log
cd /opt/digital-driving-log
```

Generate a strong database password (letters and digits only, which avoids quoting problems
with `$`, `#` or `/` in `.env` files and JDBC settings):

```bash
openssl rand -base64 48 | tr -dc 'A-Za-z0-9' | head -c 32; echo
```

Create `/opt/digital-driving-log/.env`:

```dotenv
# --- Images -----------------------------------------------------------------
DOCKERHUB_USER=CHANGE_ME_dockerhub_namespace
TAG=1.0.0                         # a released version, see git tags (no "latest")

# --- Database ---------------------------------------------------------------
POSTGRES_DB=digidrivelog
POSTGRES_USER=digidrivelog
POSTGRES_PASSWORD=CHANGE_ME_strong_db_password   # replace with the generated value

# --- Backend ----------------------------------------------------------------
# Public URL of the app. Browser traffic is same-origin through the frontend nginx
# (ADR-017); this only governs clients that would call the backend cross-origin.
ALLOWED_ORIGINS=https://ddl.example.com          # CHANGE_ME: your domain

# validate = never touch the schema (ADR-012). Use "update" only for the first start
# or after an upgrade that changes the schema (see sections 5 and 8).
JPA_HIBERNATE_DDL_AUTO=validate
```

Lock it down:

```bash
chmod 600 .env
```

> `POSTGRES_PASSWORD` is only applied when the database volume is **initialised for the first
> time**. Changing it in `.env` later does not change the password in PostgreSQL — see
> section 9 ("Changing the database password").

---

## 4. Compose file

The repository's `docker-compose.prod.yml` is meant for a single-host LAN setup: it publishes
ports 5432/8080/4200 and hard-codes the database password. For a server, use this file instead.
Save it as `/opt/digital-driving-log/docker-compose.yml`:

```yaml
name: digital-driving-log

services:
  ddl-postgres:
    image: postgres:16-alpine
    container_name: ddl-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U "$$POSTGRES_USER" -d "$$POSTGRES_DB"']
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - db

  backend:
    image: ${DOCKERHUB_USER:?set DOCKERHUB_USER in .env}/ddl-backend:${TAG:?set TAG in .env}
    container_name: ddl-backend
    restart: unless-stopped
    depends_on:
      ddl-postgres:
        condition: service_healthy
    environment:
      PORT: 8080
      # Must be "prod": when unset the application falls back to the dev profile.
      SPRING_PROFILES_ACTIVE: prod
      DATABASE_URL: jdbc:postgresql://ddl-postgres:5432/${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      ALLOWED_ORIGINS: ${ALLOWED_ORIGINS:?set ALLOWED_ORIGINS in .env}
      JPA_HIBERNATE_DDL_AUTO: ${JPA_HIBERNATE_DDL_AUTO:-validate}
    networks:
      - ddl-internal
      - db

  frontend:
    image: ${DOCKERHUB_USER}/ddl-frontend:${TAG}
    container_name: ddl-frontend
    restart: unless-stopped
    depends_on:
      - backend
    networks:
      - ddl-internal
      - proxy

volumes:
  postgres_data:

networks:
  ddl-internal:
  proxy:
    external: true
  db:
    external: true
```

Notes:

- The service **must** be named `backend`: the frontend's nginx proxies to `http://backend:8080`.
- Do not attach any other container named or aliased `backend` to `ddl-internal`.
- The database container is called `ddl-postgres` (not `postgres`) so it does not collide with
  other databases on the shared `db` network.

Check the file resolves (this prints the merged config, **including the password** — do not paste it anywhere):

```bash
docker compose config --quiet && echo OK
```

### Using an existing shared PostgreSQL on the `db` network instead

If the server already runs a PostgreSQL container on `db`, drop the `ddl-postgres` service (and
its `depends_on`/volume), create a dedicated database and user there, and point the backend at it:

```bash
docker exec -it <existing-postgres-container> psql -U postgres -c \
  "CREATE USER digidrivelog WITH PASSWORD 'CHANGE_ME_strong_db_password';"
docker exec -it <existing-postgres-container> psql -U postgres -c \
  "CREATE DATABASE digidrivelog OWNER digidrivelog;"
```

```yaml
      DATABASE_URL: jdbc:postgresql://<existing-postgres-container>:5432/digidrivelog
```

(The command above puts the password in the shell history; run `history -d` afterwards or
use `\password digidrivelog` inside `psql` instead.)

---

## 5. First start (creates the schema)

Production runs with `ddl-auto=validate` and refuses to start on an empty database. Until
Flyway migrations exist (ADR-012), create the schema with one start using `update`:

```bash
cd /opt/digital-driving-log
docker compose pull
JPA_HIBERNATE_DDL_AUTO=update docker compose up -d

docker compose ps                    # wait until ddl-backend is "healthy"
docker compose logs -f backend       # look for "Started …Application"
```

Then restart the backend with the default `validate`:

```bash
docker compose up -d                 # recreates backend with JPA_HIBERNATE_DDL_AUTO=validate
docker compose ps
```

Smoke test from inside the frontend container (the hop the browser uses):

```bash
docker exec ddl-frontend wget -qO- http://backend:8080/actuator/health   # {"status":"UP"...}
docker exec ddl-frontend wget -qO- http://127.0.0.1:8080/ | head -c 200    # index.html
```

---

## 6. Reverse proxy

The proxy forwards everything for your domain to **`ddl-frontend:8080`** on the `proxy` network.
Requirements for whichever proxy you use:

- Upstream: `http://ddl-frontend:8080` (plain HTTP; TLS terminates at the proxy).
- Request body limit at least **10 MB** (backend limit for CSV imports; the frontend nginx allows 25 MB).
- Read timeout ≥ 300 s for large CSV imports.
- Add authentication (the app has none), unless the app is only reachable inside a trusted LAN (section 6c).

### 6a. Caddy from scratch [skip if a reverse proxy is present]

Caddy obtains and renews Let's Encrypt certificates automatically.

```bash
sudo mkdir -p /opt/proxy && sudo chown "$USER": /opt/proxy && cd /opt/proxy
```

Create a basic-auth password hash (replace the placeholder; the hash, not the password, goes into the config):

```bash
docker run --rm caddy:2 caddy hash-password --plaintext 'CHANGE_ME_web_login_password'
```

`/opt/proxy/Caddyfile`:

```caddyfile
{
    email CHANGE_ME_admin@example.com      # for Let's Encrypt notices
}

ddl.example.com {                          # CHANGE_ME: your domain
    basic_auth {
        CHANGE_ME_username <paste-hash-from-hash-password>
    }
    request_body {
        max_size 25MB
    }
    reverse_proxy ddl-frontend:8080 {
        transport http {
            read_timeout 300s
        }
    }
}
```

`/opt/proxy/docker-compose.yml`:

```yaml
name: proxy

services:
  caddy:
    image: caddy:2
    container_name: caddy
    restart: unless-stopped
    ports:
      - '80:80'
      - '443:443'
      - '443:443/udp'
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - proxy

volumes:
  caddy_data:
  caddy_config:

networks:
  proxy:
    external: true
```

```bash
docker compose up -d
docker compose logs -f caddy     # certificate issuance for ddl.example.com
```

LAN-only server without a public domain: replace `ddl.example.com` with `ddl.lan` (or the server
IP) and add `tls internal` inside the site block; browsers will show a warning for the self-signed CA.

### 6b. Existing reverse proxy (e.g. Nginx Proxy Manager, Traefik)

- **Nginx Proxy Manager:** new Proxy Host → domain `ddl.example.com`, scheme `http`, forward
  hostname `ddl-frontend`, port `8080`, request an SSL certificate, force SSL. Add an
  *Access List* with a username/password (`CHANGE_ME_…`) for authentication.
- **Traefik (docker provider on network `proxy`):** add to the `frontend` service:

  ```yaml
      labels:
        - traefik.enable=true
        - traefik.docker.network=proxy
        - traefik.http.routers.ddl.rule=Host(`ddl.example.com`)
        - traefik.http.routers.ddl.entrypoints=websecure
        - traefik.http.routers.ddl.tls.certresolver=CHANGE_ME_resolver
        - traefik.http.routers.ddl.middlewares=ddl-auth
        # htpasswd -nbB CHANGE_ME_username 'CHANGE_ME_web_login_password'  ($ doubled to $$ in compose)
        - traefik.http.middlewares.ddl-auth.basicauth.users=CHANGE_ME_username:$$2y$$...
        - traefik.http.services.ddl.loadbalancer.server.port=8080
  ```

  `traefik.docker.network=proxy` is required because the container is on two networks.

### 6c. Traefik from scratch, LAN only (HTTP, no authentication) [skip if a reverse proxy is present]

For a home network where the app is only reachable inside the LAN (for example a VM on a
Proxmox host) and a local DNS server (Pi-hole, router) resolves the hostname. There is no TLS and
no login: **anyone on the network can read and change all data.** Never forward port 80 from the
router to this server.

In the examples below, `ddl.example.com` is the hostname and `192.168.1.50` is the server's LAN IP.
Replace both with your own values.

```bash
sudo mkdir -p /opt/proxy && sudo chown "$USER": /opt/proxy && cd /opt/proxy
```

`/opt/proxy/docker-compose.yml`:

```yaml
name: proxy

services:
  traefik:
    image: traefik:v3.6 # v3.6 or newer: older releases cannot talk to Docker Engine 29+
    container_name: traefik
    restart: unless-stopped
    command:
      - --providers.docker=true
      - --providers.docker.exposedbydefault=false # only containers with traefik.enable=true
      - --providers.docker.network=proxy
      - --entrypoints.web.address=:80
      # Traefik v3 stops reading a request after 60 s by default; large CSV imports need longer
      - --entrypoints.web.transport.respondingTimeouts.readTimeout=300s
      - --entrypoints.web.transport.respondingTimeouts.writeTimeout=300s
      - --log.level=INFO
    ports:
      - '80:80'
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - proxy

networks:
  proxy:
    external: true
```

The Traefik dashboard is deliberately not enabled: without authentication it would be open to
the whole LAN. Traefik sets no request body limit by default, so CSV uploads are not capped here.

Add these labels to the `frontend` service in `/opt/digital-driving-log/docker-compose.yml`
(same indentation as `networks:`):

```yaml
    labels:
      - traefik.enable=true
      - traefik.docker.network=proxy
      - traefik.http.routers.ddl.rule=Host(`ddl.example.com`)
      - traefik.http.routers.ddl.entrypoints=web
      - traefik.http.services.ddl.loadbalancer.server.port=8080
```

In `/opt/digital-driving-log/.env`, use the `http://` URL:

```dotenv
ALLOWED_ORIGINS=http://ddl.example.com
```

Start both stacks and test on the server (no DNS involved yet):

```bash
cd /opt/proxy && docker compose up -d
docker compose logs traefik                       # no errors from the docker provider
cd /opt/digital-driving-log && docker compose up -d   # recreates frontend with the labels

curl -s  -H 'Host: ddl.example.com' http://127.0.0.1/ | head -c 200   # index.html
curl -si -H 'Host: ddl.example.com' http://127.0.0.1/ddl/api/vehicles  # HTTP/1.1 200 OK
```

Open the app at **`http://`**`ddl.example.com`. Browsers that try `https://` first find nothing on port 443.

#### Local DNS with Pi-hole

The hostname must resolve to the server's LAN IP for every client. With Pi-hole v6:

- **Hostname under a domain nobody else uses** (`ddl.home.arpa`, `ddl.lan`): a normal entry under
  *Settings → Local DNS Records* is enough.
- **Hostname under a public domain you or someone else hosts** (`ddl.example.com`): do **not** use
  a Local DNS Record. It only answers IPv4 (A) queries. The IPv6 (AAAA) query is forwarded to the
  internet, returns the public web host's address, and browsers that prefer IPv6 open that site
  instead (typically a styled "Not Found" page from the hosting provider). Instead, make Pi-hole
  answer the name itself and never forward it:

  ```
  address=/ddl.example.com/192.168.1.50
  ```

  This setting (`misc.dnsmasq_lines`) cannot be changed in the web UI. Set it in one of these ways:

  ```bash
  # Pi-hole installed directly (VM, Proxmox CT, Raspberry Pi), as root inside it:
  pihole-FTL --config misc.dnsmasq_lines '["address=/ddl.example.com/192.168.1.50"]'
  systemctl restart pihole-FTL

  # Pi-hole in a Proxmox CT, from the Proxmox host shell (CTID from `pct list`):
  pct exec <CTID> -- pihole-FTL --config misc.dnsmasq_lines '["address=/ddl.example.com/192.168.1.50"]'
  pct exec <CTID> -- systemctl restart pihole-FTL
  ```

  ```yaml
  # Pi-hole in Docker: environment variable (several lines separated by ";"), then recreate the container
  environment:
    FTLCONF_misc_dnsmasq_lines: 'address=/ddl.example.com/192.168.1.50'
  ```

  Pi-hole v5: put the line in `/etc/dnsmasq.d/99-ddl.conf` and run `pihole restartdns`.

Check from a client:

```bash
nslookup ddl.example.com                 # only 192.168.1.50, no "canonical name = …" of the public host
nslookup -type=AAAA ddl.example.com      # no address
```

Clients must actually ask Pi-hole. If a device does not show up in Pi-hole's *Query Log*, it is
bypassing it. Common causes:

- The router hands out itself (or a second server) as DNS server. On a FRITZ!Box:
  *Heimnetz → Netzwerk → Netzwerkeinstellungen → IPv4-Einstellungen → Lokaler DNS-Server* = Pi-hole IP,
  and under *IPv6-Einstellungen* either announce Pi-hole as DNSv6 server or switch off announcing
  the router's DNS server via Router Advertisement.
- The router's DNS rebind protection blocks public names that resolve to private IPs. On a
  FRITZ!Box, add the hostname as an exception under *DNS-Rebind-Schutz*.
- Android *Private DNS*, iCloud *Private Relay*, a browser's *Secure DNS* (DNS over HTTPS) or a VPN app.
- Cached old answers: flush the client's DNS cache (`ipconfig /flushdns`, `resolvectl flush-caches`)
  or reconnect the phone to Wi-Fi.

---

## 7. First use

Open `https://ddl.example.com` and log in with the reverse-proxy credentials (LAN setup from
section 6c: `http://ddl.example.com`, no login), then:

1. Create at least one user under **User management** (`/manage/users`).
2. Create cars under **Car management** (`/manage/cars`).
3. Create cost categories (`/manage/cost-categories`) before importing cost CSVs — the
   `category` column must match an existing category.

---

## 8. Updating to a new release

```bash
cd /opt/digital-driving-log
./backup.sh                                   # see section 9 — always back up first
sed -i 's/^TAG=.*/TAG=1.1.0/' .env            # the new released version
docker compose pull
docker compose up -d
docker compose ps
```

If the backend does not become healthy and its log reports a schema validation error, the
release changed the schema. Run one start with `update`, then go back to `validate`:

```bash
JPA_HIBERNATE_DDL_AUTO=update docker compose up -d backend
docker compose up -d backend
```

Roll back by setting the previous `TAG` and restoring the backup taken before the update.

---

## 9. Operations

### Backups

`/opt/digital-driving-log/backup.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /opt/digital-driving-log
mkdir -p backups
docker exec ddl-postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' \
  > "backups/ddl-$(date +%F_%H%M).dump"
find backups -name 'ddl-*.dump' -mtime +30 -delete
```

```bash
chmod 700 backup.sh
( crontab -l 2>/dev/null; echo '30 2 * * * /opt/digital-driving-log/backup.sh' ) | crontab -
```

Copy `backups/` off the server regularly. Restore:

```bash
docker compose stop backend
docker exec -i ddl-postgres sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --clean --if-exists' \
  < backups/ddl-YYYY-MM-DD_HHMM.dump
docker compose start backend
```

The CSV export (`/cars/:carId/upload` page) is a useful additional, human-readable backup per car.

### Changing the database password

```bash
docker exec -it ddl-postgres psql -U digidrivelog -d digidrivelog -c '\password digidrivelog'
# enter the new password (CHANGE_ME_new_db_password), then put the same value in .env:
sed -i 's/^POSTGRES_PASSWORD=.*/POSTGRES_PASSWORD=CHANGE_ME_new_db_password/' .env
docker compose up -d backend
```

### Logs and status

```bash
docker compose ps
docker compose logs --tail=200 backend
docker compose logs --tail=200 frontend
```

### Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Backend restarts, log: `Schema-validation: missing table …` | Empty or outdated schema: run one start with `JPA_HIBERNATE_DDL_AUTO=update` (sections 5/8). |
| Backend log: `password authentication failed` | `.env` password differs from the one stored in the volume (it is only set on first init). Reset it as above. |
| App loads, but every list shows an error / 502 on `/ddl/api/…` | Frontend cannot reach `backend`: both must be on `ddl-internal` and the service must be named `backend`. |
| Reverse proxy returns 502 | Proxy and `ddl-frontend` not on the same `proxy` network, or wrong upstream port (must be `8080`). |
| Plain-text `404 page not found` | Traefik has no router for the requested hostname: check the `frontend` labels, recreate it with `docker compose up -d`, and open the hostname, not the IP. |
| Traefik log: `client version 1.24 is too old` | Traefik image older than the Docker Engine supports; use `traefik:v3.6` or newer. |
| Styled "Not Found" page from another web host | DNS returns the public server for the hostname, often only for IPv6: see "Local DNS with Pi-hole" in section 6c. |
| CSV import fails with 413 | Raise the body limit in the reverse proxy (≥ 10 MB). |
| `docker compose` complains `set TAG …` / `set DOCKERHUB_USER …` | Missing value in `.env`; `TAG` must be an existing release, there is no `latest`. |

---

## Checklist of values to replace

| Placeholder | Where | Notes |
|---|---|---|
| `CHANGE_ME_dockerhub_namespace` | `.env` → `DOCKERHUB_USER` | Namespace the release workflow pushes to |
| `CHANGE_ME_strong_db_password` | `.env` → `POSTGRES_PASSWORD` (and `CREATE USER` if using a shared DB) | Generate with `openssl rand`; letters/digits only |
| `ddl.example.com` | `.env` → `ALLOWED_ORIGINS`, Caddyfile / proxy host / Traefik rule, Pi-hole `address=` line | Your domain |
| `192.168.1.50` | Pi-hole `address=` line (section 6c) | LAN IP of the server |
| `CHANGE_ME_admin@example.com` | Caddyfile global options | Let's Encrypt contact |
| `CHANGE_ME_username`, `CHANGE_ME_web_login_password` | Reverse-proxy basic auth | Store only the hash in config files |
| `CHANGE_ME_resolver` | Traefik labels | Name of your Traefik certificate resolver |
