# Portainer Templates — zanesville.online

Custom Portainer app templates pre-configured with Traefik reverse proxy labels for the `zanesville.online` domain.

## What This Does

Every template in this repo deploys with:

- **Traefik labels** — `Host()` rules, TLS via Cloudflare, HTTPS entrypoint
- **Proxy network** — all services join the external `proxy` network
- **Security headers** — HSTS, XSS filter, content-type nosniff
- **Single-word subdomains** — following the `<service>.zanesville.online` pattern
- **Persistent volumes** — using relative `./data` paths under `/portainer/Files/AppData/Config/<service>/`

## Setup in Portainer

1. Go to **Settings → App Templates**
2. Set the URL to:
   ```
   https://raw.githubusercontent.com/jordolang/portainer-templates/main/templates.json
   ```
3. Click **Save**
4. Navigate to **App Templates** — all templates should appear

## Adding New Templates

1. Create a new directory under `stacks/<service-name>/`
2. Add a `docker-compose.yml` with Traefik labels following the existing pattern
3. Add an entry to `templates.json`
4. Push to GitHub

## Traefik Label Pattern

Every service uses this standard label set:

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.SERVICE.rule=Host(`SERVICE.zanesville.online`)"
  - "traefik.http.routers.SERVICE.entrypoints=https"
  - "traefik.http.routers.SERVICE.tls=true"
  - "traefik.http.routers.SERVICE.tls.certresolver=cloudflare"
  - "traefik.http.services.SERVICE.loadbalancer.server.port=PORT"
networks:
  - proxy
```

## Deploy Path Convention

All configs go to: `/portainer/Files/AppData/Config/<service-name>/`
