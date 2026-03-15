# odoo-docker

A production-ready Odoo Docker stack with Traefik reverse proxy and SSL.  
**Part of the [ServerMGR](https://github.com/pasinduljay/server-mgr) ecosystem.**

> This repo is deployed automatically by `server-mgr.sh`. You can also clone and use it independently.

---

## Stack

| Service | Image | Purpose |
|---------|-------|---------|
| Traefik | `traefik:latest` | Reverse proxy + TLS termination |
| Odoo | `odoo:18.0` (configurable) | ERP application |
| PostgreSQL | `postgres:15` | Database |

### SSL modes (configured by `server-mgr.sh` at deploy time)
- **Cloudflare Origin Certificate** — provide cert + key PEM files
- **Let's Encrypt (ACME)** — Traefik auto-obtains and renews

---

## Repo Structure

```
odoo-docker/
├── config/
│   └── odoo.conf               # Odoo configuration
├── custom-addons/              # Drop custom Odoo modules here
├── database/                   # Bind-mount dir (optional)
├── traefik/
│   ├── dynamic/
│   │   ├── certificates.yml    # Cloudflare cert config
│   │   └── tls-options.yml     # TLS security options
│   ├── certs/                  # Cloudflare origin certs (NOT committed)
│   ├── acme/                   # Let's Encrypt storage (NOT committed)
│   └── logs/                   # Access logs (NOT committed)
├── docker-compose.yml          # Generated at deploy time by server-mgr.sh
└── odoo_pg_pass                # Generated at deploy time (NOT committed)
```

---

## Manual Deploy (without server-mgr)

```bash
git clone https://github.com/pasinduljay/odoo-docker.git /opt/odoo
cd /opt/odoo

# Generate a DB password
openssl rand -base64 24 > odoo_pg_pass
chmod 600 odoo_pg_pass

# Edit docker-compose.yml – replace domain placeholders
# Then bring up the stack
docker compose up -d
```

---

## Custom Addons

Drop any Odoo module folders into `custom-addons/`. They are auto-mounted at `/mnt/extra-addons` inside the Odoo container.

---

## Managed by ServerMGR

```bash
sudo bash <(curl -Ls https://raw.githubusercontent.com/pasinduljay/server-mgr/main/server-mgr.sh)
# → Odoo Management → Install Odoo (Docker)
```
