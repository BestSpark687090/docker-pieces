# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`/home/www` is the VPS for **bestspark.org**. This repo (`BestSpark687090/docker-pieces`, **public**) tracks only the infra files: everything is ignored by a `*` rule in `.gitignore` and individual files/folders are un-ignored with `!`. Never un-ignore secrets (`caddy.env`, `myaddr-key.txt`).

Several subfolders are their own git repos and are **not** part of this one: `BestSpark687090/`, `linewize-checker/`, `docker-mcp/`, `ports/` (bestspark-web-ports), `singlefiles/`, `studyready/`, `stupid-singlefile/`, `validator/` (bestspark-validator, private), `todo/` (bestspark-todo, private), and `banned-ips/` (private).

## Running Services

```bash
# Start everything
docker compose up -d

# Full redeploy: rebuild all images (--no-cache), recreate containers,
# then git pull BestSpark687090 and deploy it to Firebase + Surge
./rebuild-docker.sh
```

`docker-compose.yml` services:

| Service | What it is |
|---|---|
| `caddy` | Reverse proxy + on-demand TLS (ports 80/443). Env from `caddy.env`. Mounts `Caddyfile`, `studyready-ips.caddy`, `cloudfront-proxies.caddy`, `caddy-errors/`, `caddy-logs/`, `/home/www/studyready` |
| `validator` | `validator/server.py` on port 9000: Caddy's `on_demand_tls` ask-hook. Approves a domain only if it resolves to the VPS and isn't a wildcard-IP DNS service; can ping a Discord webhook (`DISCORD_WEBHOOK_URL`) |
| `coredns` | Authoritative DNS on the public IP:53 that answers every name with the VPS IP, so any domain whose NS points at `vps.bestspark.org` just works (`coredns/Corefile`) |
| `discord-bot` | `linewize-checker/` (separate repo), discord.js bot; image adds chromium |
| `bestspark-site` | Built from `./Dockerfile`, Fastify server on 8080 (host 6870) |
| `todo` | `todo/`, small Express app on 3000 at todo.bestspark.org; data in `todo/data/` (not tracked) |

Outside this compose file: `status/` has its own compose (Uptime Kuma, status.bestspark.org); host processes on `:3131` (`/sparky/`, basic auth) and `:7047` (`vortex-chat`, `/vortex/`). Mail is **mox** in `/home/mail` (own compose, host networking): Caddy proxies mail.bestspark.org / mta-sts / autoconfig to its web listener on `:81`, and mox reads its TLS certs from Caddy's `www_caddy_data` volume, so renaming that volume or the compose project breaks mail. (`/home/www/mail-server/` is an unused empty folder.)

## bestspark-site image

`Dockerfile` is multi-stage. Stage 1 clones `BestSpark687090`, `ultraviolet-proxy`, `scramjet-proxy` and `website-server-modifications` (plus `bestspark-web-ports` with LFS when the `notVPS` build arg is set), then sed-rewrites the proxy paths:
- Ultraviolet lives under `/pxy/`, with `/uv/` renamed to `/ultrav/`, `uv.config.js` to `uv.conf.js` and `uv.bundle.js` to `bundle.js` (renamed so filters don't detect it)
- Scramjet is served under `/sjp/`

Stage 2 is `node:24-alpine` running `server.js` from `website-server-modifications`. On the VPS, compose bind-mounts the live copy from `/home/ubuntu/gitig/website-server-modifications/server.js`, plus `ports/` and a few BestSpark687090 files (`index.html`, `splashes.txt`, `games/sw.js`), so edits to those need no rebuild. Health check is `GET /ping`.

## Caddy

- **On-demand TLS** for any hostname the validator approves; Let's Encrypt first, ZeroSSL fallback (EAB keys from env).
- **CloudFront**: `cloudfront-proxies.caddy` lists CloudFront's edge ranges as trusted proxies, so the client IP comes from `X-Forwarded-For`.
- **studyready**: visitors from IPs in `studyready-ips.caddy` get only the `/studyready` static site on any domain. Edit `force-studyready-ips.txt`, then regenerate with `sync-studyready-ips.py`.
- **Wildcard-IP DNS hosts** (nip.io, sslip.io, ...) are listed in `wildcard-dns-domains.txt`. `sync-wildcard-domains.py` writes that list into marked blocks in both `Caddyfile` and `validator/server.py` (and `test_domains.py`); never edit those blocks by hand. Those validator changes land in the bestspark-validator repo, so commit them there.
- **Scanner bans**: requests to those hosts are logged to `caddy-logs/`. `ban-scanner-subnets.py` (systemd `ban-scanner-subnets.timer`) bans subnets via iptables in the `DOCKER-USER` chain and records them in `banned-ips/banned-ips.txt`.

## Related repos

**BestSpark687090** is a static games site with vanilla JS/CSS. `script.js` fetches the latest commit from the GitHub API through a CORS-proxy fallback chain. `bookmark_code.js` bundles the site into an `about:blank` bookmarklet. It uses Prettier with `htmlWhitespaceSensitivity: ignore` (`.prettierrc.json`). Deploy config in that repo covers Firebase, Fly (`fly.toml`), Replit (static-web-server), a gostatic `Dockerfile`, and GitHub Pages; `rebuild-docker.sh` also pushes it to bestspark.surge.sh.

**linewize-checker** uses discord.js v14; `index.js` loads `commands/<folder>/*.js` and `events/*.js` dynamically. Commands include `/check`, `/checkall`, `/checkfilebatch`, deepscan, DNS check and device-ID tools, which query Linewize's `mvgateway` verdict API. Register slash commands with `node deploy.js`.

## CI/CD

CI/CD lives in the **BestSpark687090** repo (`.github/workflows/`), not this one. `docker-image.yml` runs on push to its main and SSH-deploys to the VPS by running `rebuild-docker.sh`; `static.yml` deploys GitHub Pages. This repo has no workflows, so pushing it deploys nothing.
