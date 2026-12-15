# OCI host runbook · rework and deploy

This runbook takes your instance from the setup in the [registry guide](https://claude.ai/artifact/K6e3uQXUXPp65pjnv4UkVD) to the one in the [design doc](<Thomas' Hub design.md>), phase by phase as the design doc's delivery plan runs. Parts 1–3 are phase 1: you edit files with the registry still running, switch over, and check. Part 4 deploys each build from phase 2 to 10 (and `0.7.1`), and Part 5 releases `1.0.0` in phase 11. The registry is down for a few seconds, once, in Part 3.

## Before you start

**What changes on the host**

| Item | Change |
| --- | --- |
| `~/registry/config.yml` | `storage.delete.enabled: true`; new `notifications` block |
| `~/registry/compose.yaml` | Caddy joins `hub` and `hub-tunnel`; new `hub-api`, `hub-web`, `trivy`; new networks |
| `~/registry/Caddyfile` | `servers :8088` options; `DELETE` refused on the registry site; new `:8088` hub site |
| `~/registry/auth/` | Owned by uid 10001 so `hub-api` can manage accounts; new `hub-bot` user |
| `~/registry/hub/`, `trivy-cache/`, `trivy-java-cache/` | New directories and two secret files |
| `/usr/local/sbin/registry-gc` | Writes `hub/gc/last-run.json` after each sweep |
| systemd | New `trivy-java-db.service` and `.timer` |
| fail2ban | New `hub-auth` filter and jail, banning through Cloudflare |
| `cloudflared` | Joins the `hub-tunnel` Docker network |
| OCI VNIC security rules and the instance's `iptables` | From `0.7.1`: UDP 443 opened in both, for HTTP/3 |
| `~/registry/compose.yaml`, later | From `0.7.1`: Caddy publishes `443/udp`. From phase 8: `TOKEN_KEY_PATH` and the key mount on `hub-api`, `token.pem` on `registry` |
| `~/registry/Caddyfile`, later | From `0.7.1`: h2c to `hub-api`. From phase 8: the registry site's `/token` route |
| `~/registry/config.yml`, later | From phase 8: `auth: token` in place of `auth: htpasswd` |
| `~/registry/hub/token.key`, `auth/token.pem` | From phase 8: the registry token signing key and its certificate |
| `hub/.env`, later | From phase 8: `MFA_ENCRYPT_KEY`; `REGISTRY_PASSWORD` removed, and `hub-bot`'s htpasswd line |
| `hub.db` | Phase 7: the one-off owner backfill (`scripts/hub-backfill-owners`, `DRY_RUN` first) |
| Cloudflare | Published application `hub.tom-box.stream` on your tunnel; a rate-limiting rule; an API token for fail2ban |

**Have ready**

- [ ] SSH to the instance (through your tunnel or your IP), and `sudo`.
- [ ] At least 3 GB free on `/` (`df -h /`): Trivy's two databases are a few hundred MB or more each, on the boot volume.
- [ ] A free volume backup slot for step 1: Always Free tenancies keep at most five volume backups, boot and block volumes together, and refuse a sixth.
- [ ] At least 4 GB of free memory (`free -h`; the instance has 8 GB) by phase 10, when all three services run: `hub-api` 2.5 GB, `trivy` 1 GB, `hub-web` 384 MB, about 3.9 GB together.
- [ ] Access to the Cloudflare dashboard for your zone, plus the zone ID.
- [ ] From `0.7.1`, the OCI console for the instance's VNIC security rules, and OpenSSL 3.5 or later and a `curl` with HTTP/3 on your workstation for the checks.
- [ ] From phase 2, your workstation with Docker Buildx and the `hub-api` / `hub-web` source.
- [ ] Your registry username, which becomes the first admin (`HUB_ADMINS`). This runbook writes it as `thomas`.

**Placeholders**, as in the guide: `registry.tom-box.stream`, `203.0.113.10`, plus `hub.tom-box.stream`, `<zone id>`, `<API token>`. Replace them everywhere.

The registry lives in `~/registry`, in your home folder on the host. Run every host command from there, as that user, with `sudo`. The GC script, the systemd unit and the fail2ban jail run as root, where `~` is not your home folder, so they spell the path out as `/home/thomas/registry`.

## Part 1 · Back up and prepare (phase 1)

Nothing in this part interrupts the registry.

**1. Back up the instance's disk, then copy the files you are about to change.**

In the OCI Console, create a backup of the instance's boot volume, and of any block volume you mounted under `~/registry` (put both in one volume group and back up the group, so they are taken at the same moment). The registry keeps running. Wait until the backup shows Available, then copy the four files this runbook changes, next to the originals:

```bash
cd ~/registry
for f in config.yml compose.yaml Caddyfile; do sudo cp -a $f $f.pre-hub; done
sudo cp -a /usr/local/sbin/registry-gc /usr/local/sbin/registry-gc.pre-hub
```

The volume backup is the full fallback (Rollback, Full restore). The `.pre-hub` copies let Rollback undo the hub without losing images pushed since.

**2. Check today's setup matches the guide.**

```bash
sudo docker compose ps                        # registry and caddy running
grep -n rate_limit Caddyfile                  # the caddy-ratelimit build is in use
grep -n 'registry-caddy:local' compose.yaml   # caddy builds from caddy.Dockerfile
sudo docker version --format '{{.Server.Version}}'   # 23 or later, to pull zstd layers
```

If `rate_limit` is missing, do the guide's **Rate limiting › 2. Request rate and timeouts** first: the hub listener needs that Caddy build.

**3. Create the `hub-bot` account.**

```bash
openssl rand -base64 24                          # save this as hub-bot's password
sudo htpasswd -B -C 10 auth/htpasswd hub-bot
curl -s -o /dev/null -w '%{http_code}\n' -u hub-bot https://registry.tom-box.stream/v2/   # expect 200
```

`registry:3` re-reads htpasswd when the file changes, so `200` should come back without a restart. If it says `401`, run `sudo docker compose restart registry` and try again.

**4. Create directories and set ownership** (uid 10001 is `hub-api`).

```bash
sudo mkdir -p ~/registry/hub/{data,gc,trivy-client} ~/registry/trivy-cache ~/registry/trivy-java-cache/java-db
sudo chown 10001:10001 ~/registry/hub/{data,trivy-client} ~/registry/trivy-java-cache ~/registry/trivy-java-cache/java-db
sudo chown 10001:10001 ~/registry/auth ~/registry/auth/htpasswd
sudo touch ~/registry/hub/{.env,trivy.env}
sudo chmod 600 ~/registry/hub/{.env,trivy.env}
```

`auth/htpasswd` keeps mode 600; the registry still reads it, because it runs as root. Create trivy-java-cache/java-db now: hub-api mounts it from phase 2, and if it's missing Docker creates it owned by root, which stops the phase 10 download (step 24, run as uid 10001) from writing there.

**5. Write the two secret files.** Put hub-bot's password from step 3 in place of the placeholder.

```bash
sudo tee hub/.env >/dev/null <<EOF
REGISTRY_USER=hub-bot
REGISTRY_PASSWORD=<hub-bot password>
EVENTS_TOKEN=$(openssl rand -hex 32)
SESSION_SIGN_KEY=$(openssl rand -hex 32)
SESSION_ENCRYPT_KEY=$(openssl rand -hex 16)
HUB_ADMINS=thomas
EOF
sudo tee hub/trivy.env >/dev/null <<EOF
TRIVY_TOKEN=$(openssl rand -hex 32)
EOF
sudo grep EVENTS_TOKEN hub/.env    # you'll paste this value into config.yml in Part 2
```

**6. Put `cloudflared` on a shared network with Caddy.**

```bash
sudo docker network create hub-tunnel
sudo docker network connect hub-tunnel <cloudflared container name>   # live, no restart
sudo docker network inspect hub-tunnel --format '{{range .Containers}}{{.Name}} {{end}}'
```

Then make it permanent in `cloudflared`'s own Compose file: add `networks: [hub-tunnel]` to its service and `hub-tunnel: {external: true}` under `networks`. Don't recreate it now if you are connected over SSH through the tunnel, because recreating it cuts that session; it picks the file up at its next restart.

## Part 2 · Rework the existing config (phase 1)

Edit the files in place now. Nothing reloads them until Part 3, so the registry keeps serving. If the host reboots in between, Caddy and the registry start with the new files; that is harmless, but finish Part 3 soon after.

**7. `config.yml`** — turn the delete API on (Caddy will refuse it from outside) and add the webhook. Change only the `delete` line and append the block at the end:

```yaml
storage:
  # ...filesystem, cache and maintenance unchanged...
  delete:
    enabled: true          # the hub deletes through registry:5000; Caddy blocks DELETE from outside

notifications:
  endpoints:
    - name: hub
      url: http://hub-api:8081/events
      headers:
        Authorization:
          - Bearer <EVENTS_TOKEN from hub/.env>
      timeout: 2s
      threshold: 5
      backoff: 30s
      ignoredmediatypes:
        - application/octet-stream   # skip per-layer blob events
```

**8. `compose.yaml`** — the whole file after the change. `registry` is untouched; `caddy` gains two networks; three services and two networks are new. The hub images show their final `v1.0.0` tags; until phase 11, each deploy in Part 4 sets the tag it ships, and only the services started so far run.

```yaml
services:
  registry:
    image: registry:3
    restart: unless-stopped
    environment:
      OTEL_TRACES_EXPORTER: none
    volumes:
      - ./config.yml:/etc/distribution/config.yml:ro
      - ./auth:/auth:ro
      - ./data:/var/lib/registry
    networks:
      - backend
    security_opt:
      - "no-new-privileges:true"

  caddy:
    build:
      context: .
      dockerfile: caddy.Dockerfile
    image: registry-caddy:local
    restart: unless-stopped
    depends_on:
      - registry
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./caddy/data:/data
      - ./caddy/config:/config
    networks:
      - edge
      - backend
      - hub
      - hub-tunnel
    security_opt:
      - "no-new-privileges:true"

  hub-api:
    image: registry.tom-box.stream/hub/api:v1.0.0
    restart: unless-stopped
    env_file:
      - ./hub/.env
      - ./hub/trivy.env
    environment:
      REGISTRY_URL: http://registry:5000
      REGISTRY_PUBLIC_HOST: registry.tom-box.stream
      HTPASSWD_PATH: /auth/htpasswd
      DB_PATH: /data/hub.db
      GC_STATE_DIR: /gc
      REGISTRY_DATA_DIR: /registry-data
      TRIVY_SERVER: http://trivy:4954
      HUB_ORIGIN: https://hub.tom-box.stream   # Origin check; its host is the passkey relying party ID
      TZ: Asia/Ho_Chi_Minh                  # schedules: retention 02:30, scans 04:00
    volumes:
      - ./hub/data:/data
      - ./hub/gc:/gc:ro
      - ./auth:/auth
      - ./data:/registry-data:ro
      - ./hub/trivy-client:/trivy
      - ./trivy-java-cache/java-db:/trivy/java-db
    networks:
      - backend
      - hub
    read_only: true
    tmpfs:
      - /tmp
      - "/native:exec,size=16m,uid=10001,gid=10001"   # sqlite-jdbc's native library; exec, and uid = the image's USER
    mem_limit: 2560m                           # 2.5 GB: heap up to 40% (~1 GB) + one Trivy client run, sized for multi-GB images
    security_opt:
      - "no-new-privileges:true"

  hub-web:
    image: registry.tom-box.stream/hub/web:v1.0.0
    restart: unless-stopped
    environment:
      NEXT_TELEMETRY_DISABLED: "1"
    networks:
      - hub
    read_only: true
    tmpfs:
      - /tmp
      - /app/.next/cache
    mem_limit: 384m
    security_opt:
      - "no-new-privileges:true"

  trivy:
    image: aquasec/trivy:0.76.1
    command: server --listen 0.0.0.0:4954 --cache-dir /cache
    restart: unless-stopped
    env_file: ./hub/trivy.env
    volumes:
      - ./trivy-cache:/cache
      - ./trivy-java-cache:/java-cache
    networks:
      - edge
      - hub
    mem_limit: 1g
    security_opt:
      - "no-new-privileges:true"

networks:
  edge: {}
  backend:
    internal: true
  hub:
    internal: true
  hub-tunnel:
    external: true
```

**9. `Caddyfile`** — the whole file after the change: your current global block and registry site, plus the `servers :8088` options, the `DELETE` rule and the hub site.

```
{
	email you@example.com
	servers {
		protocols h1 h2
		timeouts {
			read_header 10s
			idle 2m
		}
	}
	servers :8088 {
		trusted_proxies static private_ranges
		client_ip_headers CF-Connecting-IP
	}
}

registry.tom-box.stream {
	rate_limit {
		zone per_ip {
			key    {remote_host}
			events 600
			window 1m
		}
		zone login_ping {
			match {
				path /v2 /v2/
			}
			key    {remote_host}
			events 30
			window 1m
		}
		log_key
	}

	@notapi not path /v2 /v2/*
	respond @notapi 404

	@delete method DELETE
	respond @delete "Deletes go through hub.tom-box.stream" 405

	header {
		Strict-Transport-Security "max-age=31536000"
		-Server
	}

	reverse_proxy registry:5000

	log {
		output file /data/access.log {
			roll_size 20MiB
			roll_keep 5
		}
		format json
	}
}

http://:8088 {
	rate_limit {
		zone hub_ip {
			key    {client_ip}
			events 300
			window 1m
		}
		zone hub_login {
			match {
				method POST
				path /api/auth/login /api/auth/passkey/login
			}
			key    {client_ip}
			events 10
			window 1m
		}
	}

	header {
		Strict-Transport-Security "max-age=31536000"
		X-Content-Type-Options nosniff
		Referrer-Policy same-origin
		-Server
	}

	handle /api/* {
		reverse_proxy hub-api:8080 {
			header_up X-Real-IP {client_ip}   # the visitor, from CF-Connecting-IP; replaces any value a client sends
			header_up X-Forwarded-Proto https   # the browser's scheme, read by hub-api's XForwardedHeaders
		}
	}
	handle {
		reverse_proxy hub-web:3000
	}

	log {
		output file /data/hub-access.log
		format json
	}
}
```

**Until phase 2, the hub site is a placeholder.** Leave out the `handle /api/*` block, and in the last `handle` block put `respond "Thomas' Hub is on its way." 200` in place of `reverse_proxy hub-web:3000`. Part 4 puts both back: `/api/*` in phase 2, hub-web in phase 4.

If your registry site still logs to `stdout` (you skipped the guide's fail2ban step), keep that `log` block as it is.

**10. fail2ban `hub-auth` jail.** In Cloudflare, create an API token (My Profile › API Tokens › Custom token) with only **Zone · Firewall Services · Edit** on your zone. Then:

```bash
ls /etc/fail2ban/action.d/cloudflare-token.conf    # must exist
sudo tee /etc/fail2ban/filter.d/hub-auth.conf >/dev/null <<'EOF'
[Definition]
failregex = ^.*"client_ip":"<HOST>".*"uri":"/api/auth/(login|passkey/login)".*"status":401
datepattern = "ts":{EPOCH}
EOF
sudo tee /etc/fail2ban/jail.d/hub.local >/dev/null <<'EOF'
[hub-auth]
enabled  = true
filter   = hub-auth
logpath  = /home/thomas/registry/caddy/data/hub-access.log
maxretry = 5
findtime = 10m
bantime  = 1h
action   = cloudflare-token[cfzone="<zone id>", cftoken="<API token>"]
EOF
sudo chmod 640 /etc/fail2ban/jail.d/hub.local
```

Don't restart fail2ban yet: the log file it watches appears in Part 3.

**11. GC script.** Replace `/usr/local/sbin/registry-gc` with this version: the guide's script with its trap and `garbage-collect` lines swapped for the design doc's step 6 block. Its one `EXIT` trap restarts the registry first, even when the sweep fails, then writes `hub/gc/last-run.json` through a temporary file with `result` `ok` or `failed` (G3). A registry that fails to restart also counts as failed, and a missing summary line or timer doesn't stop the script. Both times are ISO 8601 with the host's offset, as `date -Is` writes them: `nextRun` converts systemd's `Sun 2026-11-01 03:07:12 +07` and stays empty when no run is scheduled.

```bash
#!/bin/bash
# Stop-the-world GC for the private registry. DRY_RUN=1 (default) only reports.
set -euo pipefail
cd /home/thomas/registry

FLAGS="--delete-untagged"
[ "${DRY_RUN:-1}" = "1" ] && FLAGS="--dry-run $FLAGS"

echo "GC start (DRY_RUN=${DRY_RUN:-1}): $(du -sh data | cut -f1) used"
docker compose stop registry
OUT=$(mktemp)
on_exit() {
  RC=$?
  docker compose start registry || RC=$?        # restart even if GC fails
  if [ "$RC" -eq 0 ]; then RESULT=ok; else RESULT=failed; fi
  SUMMARY=$(grep -Eo '[0-9]+ blobs marked, [0-9]+ blobs and [0-9]+ manifests eligible for deletion' "$OUT" | tail -1 || true)
  NEXT=$(systemctl show registry-gc.timer -p NextElapseUSecRealtime --value || true)
  if [ -n "$NEXT" ]; then NEXT=$(date -Is -d "$NEXT" 2>/dev/null || true); fi   # ISO 8601 like finishedAt; empty when no run is scheduled
  cat > hub/gc/last-run.json.tmp <<JSON
{"finishedAt":"$(date -Is)","dryRun":${DRY_RUN:-1},"result":"$RESULT","summary":"$SUMMARY","usedAfter":"$(du -sh data | cut -f1)","nextRun":"$NEXT"}
JSON
  mv hub/gc/last-run.json.tmp hub/gc/last-run.json
  rm -f "$OUT"
}
trap on_exit EXIT                               # replaces the restart-only trap
docker compose run --rm registry garbage-collect $FLAGS /etc/distribution/config.yml | tee "$OUT"
echo "GC done: $(du -sh data | cut -f1) used"
```

**12. Java database timer.** Create the two units from the design doc's step 7 now; you enable them in phase 10 (step 24).

```bash
sudo tee /etc/systemd/system/trivy-java-db.service >/dev/null <<'EOF'
[Unit]
Description=Refresh Trivy's Java database for the hub
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
WorkingDirectory=/home/thomas/registry
ExecStart=/usr/bin/docker compose exec -T --user 10001 trivy trivy image --download-java-db-only --cache-dir /java-cache
EOF
sudo tee /etc/systemd/system/trivy-java-db.timer >/dev/null <<'EOF'
[Unit]
Description=Daily Trivy Java database refresh

[Timer]
OnCalendar=*-*-* 03:30:00 Asia/Ho_Chi_Minh
Persistent=true

[Install]
WantedBy=timers.target
EOF
```

**13. Cloudflare dashboard.**

1. Delete any existing DNS record for `hub.tom-box.stream`.
2. Zero Trust › Networks › Tunnels › your tunnel, then add a published application. In the **Add published application** dialog:
   - **Subdomain:** `hub`
   - **Domain:** your zone
   - **Path:** empty, so every path goes to Caddy
   - **Service URL:** `http://caddy:8088`. Plain HTTP: TLS ends at Cloudflare and the tunnel is encrypted
   - **Additional application settings:** leave as they are

   Select **Add route**. Cloudflare creates the proxied DNS record. It answers `502` until Part 3, then serves the placeholder.
3. Leave Zero Trust for the main dashboard (`dash.cloudflare.com`) and open your domain, then Security › **Security rules** › Create rule › **Rate limiting rules**: when URI Path equals `/api/auth/login` or `/api/auth/passkey/login`, the two sign-in paths Caddy's `hub_login` zone limits, counted by IP, more than 10 requests in 10 seconds → Block for 10 seconds. These are the Free plan's only choices: one rule, the path field, IP, a 10-second period and a 10-second block. Every other option on the form (more characteristics, longer periods, throttling) is Enterprise. Don't widen it to all of `/api/auth/`: the hub refetches `/api/auth/me` each time the tab regains focus.
4. Leave caching at its default; it doesn't cache the API's JSON.
5. Keep `registry.tom-box.stream` **DNS only** (grey cloud).

## Part 3 · Switch over and check (phase 1)

The order matters: Caddy starts refusing `DELETE` before the registry starts allowing it. The registry is down for a few seconds, once, in step 16.

**14. Validate the edited files.**

```bash
sudo docker compose config -q
sudo docker compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
```

**15. Caddy first.**

```bash
sudo docker compose up -d --no-deps --force-recreate caddy
sudo docker compose logs --tail 50 caddy
curl -s -o /dev/null -w '%{http_code}\n' -X DELETE https://registry.tom-box.stream/v2/test/alpine/manifests/1   # expect 405
```

**16. Registry** (a few seconds of downtime).

```bash
sudo docker compose up -d --force-recreate registry
curl -s -o /dev/null -w '%{http_code}\n' https://registry.tom-box.stream/v2/   # expect 401
```

Until hub-api takes webhooks (phase 3), the registry logs failed deliveries and retries with backoff. That is expected: hub-api receives the events the registry still holds, and its first full sync finds anything lost to a restart, with approximate push times.

**17. fail2ban.** Caddy now writes the hub's log, so the jail can start.

```bash
sudo ls -l caddy/data/hub-access.log       # must exist
sudo fail2ban-client -t && sudo systemctl restart fail2ban
sudo fail2ban-client status hub-auth
```

**18. Phase 1 check.** Start a stand-in for hub-api's webhook port on the registry's network, push any image from your workstation, and stop the stand-in with Ctrl-C once the event prints.

```bash
sudo docker network ls --filter name=backend --format '{{.Name}}'   # the registry's network, usually registry_backend
sudo docker run --rm --network registry_backend --network-alias hub-api python:3.13-alpine python -u -c '
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_POST(self):
        print(self.rfile.read(int(self.headers["Content-Length"]))[:400].decode())
        self.send_response(200)
        self.end_headers()
http.server.HTTPServer(("", 8081), H).serve_forever()'
```

| Check | Command or action | Expected |
| --- | --- | --- |
| Webhooks reach port 8081 | The stand-in above, then a `docker push` | An event with `"action":"push"` prints within seconds |
| The hub goes through Cloudflare | `curl -s https://hub.tom-box.stream` | The placeholder text |
| Outside deletes are blocked | `crane delete registry.tom-box.stream/test/alpine:1` | `405` |
| Only Caddy publishes ports | `sudo docker ps --format '{{.Names}} {{.Ports}}'` | Only `caddy` with 80 and 443 |
| No hub on the public IP | `curl -sk --resolve hub.tom-box.stream:443:203.0.113.10 https://hub.tom-box.stream/` | TLS error: Caddy has no site for that name on 443 |
| 8088 is not reachable | `nc -vz -w 3 203.0.113.10 8088` | Timeout or refused |

## Part 4 · Deploy each build (phases 2–10)

Each phase from 2 to 10 ends here: build its pre-release version, point `compose.yaml` at its tag, start the service, then run the phase's check. Versions are named for the phase (`0.2.0` … `0.10.0`), and a fix within a phase bumps the patch (`0.3.1`); the protocols work after phase 7 ships as `0.7.1`. Each is pushed under two tags: `vX.Y.Z`, which is never overwritten and is the one `compose.yaml` names, and `latest`, which moves to the newest push. Until phase 11, start hub services by name: a bare `docker compose up -d` would try to pull images that don't exist yet.

**19. Prepare Buildx once,** on your workstation, in the folder that holds `hub-be/` and `hub-web/`.

```bash
docker login registry.tom-box.stream
sudo dnf install qemu-user-static-aarch64   # only on an amd64 workstation
docker buildx create --name hub --use
docker buildx ls                            # hub *, with linux/arm64 under PLATFORMS
docker info -f '{{.DriverStatus}}'          # io.containerd.snapshotter.v1: pushes keep zstd layers
```

`qemu-user-static-aarch64` registers the arm64 emulator through `systemd-binfmt` at every boot, for Docker and everything else on the workstation. `cat /proc/sys/fs/binfmt_misc/qemu-aarch64` shows `enabled` and an `F` among its flags.

**20. Let the host pull from its own registry,** once.

```bash
cd ~/registry
sudo docker login registry.tom-box.stream             # your account; stored for root
curl -s -o /dev/null -w '%{http_code}\n' https://registry.tom-box.stream/v2/   # expect 401
```

If the `curl` can't connect from the instance itself, add `127.0.0.1 registry.tom-box.stream` to `/etc/hosts`; Caddy answers on the published 443 port with the same certificate.

**21. Build and push the phase's images,** on your workstation. `push-images` sits in `scripts/` of the folder that holds `hub-be/` and `hub-web/`, and runs from that folder; the back-end plan's Container images section has the script. It takes the version from `hub-be/build.gradle.kts` builds each image into the workstation's Docker, then pushes it with `docker push` as `vX.Y.Z` and as `latest`. From phase 4, its `IMAGES` line also names `web:hub-web`.

```bash
cd ~/Coding/thomas-registry
scripts/push-images     # each image ends with Platform: linux/arm64
```

**22. Deploy it.** Set the `hub-api` image tag in `compose.yaml` to the new `vX.Y.Z` tag (and `hub-web`'s, from phase 4). When the build brings a new migration (the back-end plan's Database table lists them), stop `hub-api` and copy its data folder first, so Rollback has something to put back: `sudo docker compose stop hub-api && sudo cp -a hub/data hub/data.pre-vX.Y.Z`.

At the phase 3 deploy, add `BACKEND_SUBNET` to `hub/.env` before `up -d`, once: `0.3.0` stops at startup without it. It is the range Docker gave the `backend` network, so it stays right until that network is removed and made again (`docker compose down`). If that happens, delete the line from `hub/.env`, run these two lines again, then the `up -d` below.

```bash
cd ~/registry
echo "BACKEND_SUBNET=$(sudo docker network inspect -f '{{(index .IPAM.Config 0).Subnet}}' registry_backend)" | sudo tee -a hub/.env   # prints BACKEND_SUBNET=172.x.0.0/16
sudo grep -c BACKEND_SUBNET hub/.env   # 1
```

Then:

```bash
sudo docker compose up -d hub-api              # add hub-web from phase 4
sudo docker compose logs --tail 100 hub-api    # migrations applied; from phase 3, first full sync finished
sudo docker compose exec caddy wget -qO- http://hub-api:8080/api/system/health   # "registry":"up"
```

**23. Phase steps and checks.** Do the host step, then run the design doc's check for that phase. After a `Caddyfile` change, reload Caddy with `sudo docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile`.

| Phase | On the host first | Check |
| --- | --- | --- |
| 2 · API skeleton | Add step 9's `handle /api/*` block, with its two `header_up` lines (`X-Real-IP` and `X-Forwarded-Proto`), back to the hub site and reload Caddy | Your account signs in as admin; a wrong password gets `401`; the sixth sign-in try in a minute gets `429` (`rate_limited`) from hub-api. Then, from another network such as a phone hotspot, five wrong passwords get that address banned: its next request gets Cloudflare's `403` with error `1006`. Commands below |
| 3 · Indexer and read model | `BACKEND_SUBNET` in `hub/.env`: step 22's phase 3 lines, before its `up -d` | Tags, digests, platforms and owners match `crane ls`, `crane manifest` and the push log for three images, one multi-arch; a `docker pull` raises the tag's pull count by exactly 1; after the next full sync (15 minutes, or `sudo docker compose restart hub-api`) every count is unchanged; an image another account pushes to a second repository shows them as its owner there and you in the first |
| 4 · Front-end shell | In the hub site's last `handle` block, swap the placeholder `respond` for `reverse_proxy hub-web:3000`, reload Caddy, and start `hub-web` | Open `https://hub.tom-box.stream` and sign in: the top bar shows **Admin**, and the front-end plan's Acceptance checks pass for these screens in light, dark and Vietnamese; with the theme set to System, the page follows the device as it switches between light and dark |
| 5 · Repository and image pages | Nothing | Every copied command works as pasted |
| 6 · Accounts and passkeys | Nothing | A new member signs in with the generated password, enrolls Windows Hello and an Android passkey (Google Password Manager, plus Samsung Pass on a Galaxy phone) and signs in with each; after you remove them, their next passkey sign-in fails |
| 7 · Deletes, activity, GC card, fixes and README | The owner backfill (**Owner backfill**, below), then A GC dry run, so the Storage cleanup card has data: `sudo DRY_RUN=1 /usr/local/sbin/registry-gc` (not `systemctl start registry-gc.service`, which runs live once the guide's `DRY_RUN=0` drop-in is in place), then `sudo cat hub/gc/last-run.json` shows `"result":"ok"`, `"dryRun":1` and an ISO 8601 `nextRun`. The registry stops for the sweep, and afterwards the Storage cleanup card reads "Would remove {count} unused files (dry run)" | A member deletes their own scratch image but gets `403` on yours; you delete both; both show in Activity; a dry run lists them, and a live run (`sudo DRY_RUN=0 /usr/local/sbin/registry-gc`) frees the space; a `docker pull` with hub-bot's password from your workstation shows in Activity as **Unexpected** |
| `0.7.1` · Protocols | **UDP 443 and h2c**, below: the fallback check, then the OCI rule, then `iptables`, then the Caddyfile and compose changes | `curl --http3` answers; `X25519MLKEM768` completes; hub-api answers `HTTP/2 200` to an HTTP/2 prior-knowledge request inside the `hub` network, and the hub still works through Caddy; Chrome shows `X25519MLKEM768` for the hub; the fail2ban filters still match an HTTP/3 line |
| 8 · Two-step sign-in, tokens, System accounts | Add `MFA_ENCRYPT_KEY` to `hub/.env` before `up -d`; after the deploy, **Token cutover**, below | The design doc's phase 8 check: an admin without two-step sign-in reaches only setup; a code and a recovery code each sign in; after the cutover, `docker login` with your password is refused with the two-step message and works with a token; a read-only token can't push; a System account pushes only inside its pattern and can't sign in to the hub |
| 9 · Retention | Nothing | On a scratch repository with 15 tags, "keep newest 10, no age limit" in Preview lists exactly the tags beyond the newest 10, skipping `latest` and `v*`; turned On, they go at the next run (or `POST /api/system/retention-run`) and show in Activity as **Cleaned up** |
| 10 · Scanning | Step 24, before deploying hub-api | `alpine:3.10` and a Java image with an old JAR report CVEs with fixed versions; a new push is checked without a click; no check adds a pull; a member sees **Check now** only on images they pushed, and an admin on every image; a check survives a crash, and your largest image is checked without hub-api restarting (Phase 10 crash check, below); Trivy pulls with a minted token (`--registry-token`), and an `ENV` holding a test secret shows as a finding |

**Phase 2 commands,** from your workstation. `login` tries one password and prints the status, then the error code from the body: hub-api's JSON `code`, or the `1006` or `1015` that Cloudflare puts in its own pages. `HUB` is the only line that names the hub; it is also the `Origin` that hub-api checks.

```bash
HUB=https://hub.tom-box.stream   # no trailing slash
printf 'Password: '; read -rs PW; echo
login() {   # $1 = the password to try
  curl -sS -o login.out -w '%{http_code} ' -b hub.cookies -c hub.cookies \
    -H "Origin: $HUB" -H 'Content-Type: application/json' \
    -d "$(printf '{"username":"thomas","password":"%s"}' "$1")" "$HUB/api/auth/login"
  grep -oE '"code":"[a-z_]+"|10(06|15|20)' login.out | head -1 | tr -d '\n'; echo
}
login wrong-password                         # 401
for i in 1 2 3 4; do login "$PW"; done       # 204, four times
login "$PW"                                  # 429 "code":"rate_limited", from hub-api
curl -sS -b hub.cookies "$HUB/api/auth/me"   # "admin":true
awk '/__Host-session/ {print "Secure:", $4}' hub.cookies    # Secure: TRUE
```

hub-api counts every try toward its limit, right password or wrong, while fail2ban counts only wrong ones. With a single wrong password, this run shows the `429` without tripping the ban.

**Ban check.** Move your workstation to another network, such as a phone hotspot, so the ban doesn't lock out your usual address. In the same shell, so `HUB` and `login` are still set:

```bash
for i in 1 2 3 4 5; do login wrong-password; done   # 401, five times: fail2ban bans this address
for i in $(seq 12); do                               # poll for up to a minute until Cloudflare applies the ban
  code=$(curl -sS -o health.out -w '%{http_code}' "$HUB/api/system/health")
  if [ "$code" = 403 ] && grep -q 1006 health.out; then echo "banned: 403, error 1006"; break; fi
  sleep 5
done
rm -f hub.cookies login.out health.out
```

| Response | From | Meaning and what to do |
| --- | --- | --- |
| `429` with `"code":"rate_limited"` | hub-api | Its sign-in limit; the phase 2 check expects it on the sixth try |
| `403` with `1006` in the body | Cloudflare | fail2ban banned the address through a Cloudflare IP Access rule, for an hour. Lift it on the host with `sudo fail2ban-client set hub-auth unbanip <ip>`, which deletes the rule. If the first `login` already gets this, an earlier run within the last 10 minutes banned your address: unban it and start again |
| `429` with `1015` in the body | Cloudflare | Its rate-limiting rule: more than 10 requests to the two sign-in paths in 10 seconds. Wait a minute and run again more slowly |
| `429` with no code in the body | Caddy | Its `hub_login` zone: more than 10 sign-in tries in a minute. Wait a minute |

While banned, every proxied hostname in your zone answers that address with `403` and error `1006`. `registry.tom-box.stream` is DNS-only, so its pushes and pulls are not affected. `sudo fail2ban-client status hub-auth` lists the banned addresses.

**Owner backfill** (phase 7). Every tag pushed before the hub has no owner and a `~` time. `scripts/hub-backfill-owners` (in the folder that holds both projects) gives each `thomas` and its real push time, from the modification time of the registry's own tag `link` file. It touches only rows with an empty `pushed_by`, and it needs `sqlite3` on the host: if `sqlite3 --version` finds none, install it with the host's package manager. Copy it to the host, preview, then write while `hub-api` is stopped:

```bash
scp scripts/hub-backfill-owners thomas@<host>:~/
```

```bash
cd ~/registry
sudo DRY_RUN=1 ~/hub-backfill-owners    # one line per tag: repo, tag, owner thomas, push time; nothing written
sudo docker compose stop hub-api && sudo cp -a hub/data hub/data.pre-backfill
sudo DRY_RUN=0 ~/hub-backfill-owners    # writes one transaction; prints the rows it changed
sudo docker compose start hub-api
sudo DRY_RUN=1 ~/hub-backfill-owners    # prints nothing: no ownerless rows left
```

On the Repository page, every pre-hub tag now shows "by thomas" and its push time without `~`. To undo, stop `hub-api` and put `hub/data.pre-backfill` back.

**UDP 443 and h2c** (`0.7.1`). HTTP/3 needs UDP 443 open in two places, and neither is enough alone: the VNIC's security rules in the OCI console, and the instance's own `iptables`. First the fallback check, while the port is still closed:

```bash
curl -sS -o /dev/null -w '%{http_version} %{http_code}\n' https://registry.tom-box.stream/v2/   # 2 401, over TCP
```

1. **OCI:** in the OCI console, open the instance's VNIC security rules (its network security group, or the subnet's security list) and add an ingress rule: source `0.0.0.0/0`, protocol UDP, destination port 443, beside the existing TCP 443 rule.
2. **`iptables`:** insert the rule before the image's final `REJECT`, then save it so it survives a reboot.

```bash
sudo iptables -L INPUT --line-numbers -n | tail -3               # note the REJECT rule's number, N
sudo iptables -I INPUT N -p udp --dport 443 -m state --state NEW -j ACCEPT
sudo iptables -L INPUT --line-numbers -n | grep -B1 REJECT       # the UDP 443 ACCEPT sits just above REJECT
sudo netfilter-persistent save                                   # writes /etc/iptables/rules.v4
```

3. **Caddy:** add `- "443:443/udp"` to `caddy`'s `ports` in `compose.yaml`, and `transport http { versions h2c }` to the hub site's `/api/*` `reverse_proxy` (design doc, step 5). Then `sudo docker compose up -d caddy` (it recreates Caddy to publish the port) and deploy `0.7.1` (step 22).

```bash
curl --http3 -sI https://registry.tom-box.stream/v2/ | head -1                # HTTP/3 401
curl --http2 -sI https://registry.tom-box.stream/v2/ | head -1                # HTTP/2 401
openssl s_client -groups X25519MLKEM768 -connect registry.tom-box.stream:443 </dev/null 2>/dev/null | grep -i 'negotiated\|group'   # X25519MLKEM768 (OpenSSL 3.5+)
sudo docker run --rm --network registry_hub curlimages/curl:8.11.1 --http2-prior-knowledge -sI http://hub-api:8080/api/system/health | head -1   # HTTP/2 200: hub-api speaks h2c
curl -sS https://hub.tom-box.stream/api/system/health                         # "registry":"up" through Caddy
```

Then, in Chrome on `https://hub.tom-box.stream`, DevTools › Security shows `X25519MLKEM768`, and `cloudflared`'s log shows its connections registered over `quic`. Leave `cloudflared`'s `--post-quantum` unset: it would remove the HTTP/2 fallback. To close the port again, remove both the OCI rule and the `iptables` rule (`sudo iptables -D INPUT -p udp --dport 443 -m state --state NEW -j ACCEPT && sudo netfilter-persistent save`).

**Token cutover** (phase 8). The registry moves from `auth: htpasswd` to `auth: token`, with hub-api as its token server. Admins must use two-step sign-in, so at the switch their passwords stop working for `docker`: move every machine logged in as an admin to an access token first.

1. **Key pair**, on the host:

```bash
cd ~/registry
sudo openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out hub/token.key
sudo openssl req -new -x509 -key hub/token.key -out auth/token.pem -days 3650 -subj "/CN=thomas-hub"
sudo chown 10001:10001 hub/token.key && sudo chmod 600 hub/token.key
```

2. **Mounts and route.** In `compose.yaml`, add `TOKEN_KEY_PATH: /keys/token.key` and `- ./hub/token.key:/keys/token.key:ro` to `hub-api`, and `- ./auth/token.pem:/etc/distribution/token.pem:ro` to `registry`. In the `Caddyfile`, add the registry site's `handle /token` block (design doc, step 5) and reload Caddy. Deploy the phase 8 hub-api (step 22).
3. **Check a token by hand**, before anything trusts it. Make an access token in Settings › Access tokens, then:

```bash
curl -s -u thomas:<access token> 'https://registry.tom-box.stream/token?service=registry.tom-box.stream&scope=repository:test/alpine:pull' | head -c 60; echo   # {"token":"eyJ...
```

4. **Move the machines.** For each machine logged in as an admin (the workstation's `push-images`, the Jetson devices, anything else), make an access token named after it (**Read** for machines that only pull) and run `docker login registry.tom-box.stream -u thomas` there with the token as the password. Until the switch it still works through htpasswd. Settings › Access tokens' Last used column shows each machine once it has pulled or pushed after the switch.
5. **Switch.** Copy `config.yml` to `config.yml.pre-token`, replace its `auth:` block with the design doc's `token` block (step 3), and restart the registry:

```bash
sudo cp -a config.yml config.yml.pre-token
sudo docker compose up -d --force-recreate registry
sudo docker compose logs --tail 20 registry     # no auth errors
```

6. **Check.**

```bash
docker logout registry.tom-box.stream && docker login registry.tom-box.stream -u thomas   # your password: refused, "Two-step sign-in is on. Use an access token from hub.tom-box.stream"
docker login registry.tom-box.stream -u thomas                                            # an access token: Login Succeeded
docker pull registry.tom-box.stream/test/alpine:1 && docker push registry.tom-box.stream/test/alpine:1   # both work; Activity shows them by thomas
```

A member without two-step sign-in still logs in with their password. Then the System account check: add `ci-test` scoped to `scratch/* · push`, `docker login` with its secret, push to `scratch/x` (works) and to `test/x` (`denied`).

7. **Tidy up**, once the phase 8 check passes: remove `hub-bot`'s line from `auth/htpasswd` (`sudo htpasswd -D auth/htpasswd hub-bot`) and `REGISTRY_PASSWORD` from `hub/.env`, then `sudo docker compose up -d hub-api`. Point the `registry-auth` fail2ban filter at `/token` `401`s (design doc, step 5) and restart fail2ban.

**24. Trivy and its Java database** (phase 10).

```bash
sudo docker compose up -d trivy
sudo docker compose logs -f trivy          # wait until the vulnerability database download finishes, then Ctrl-C
sudo systemctl daemon-reload
sudo systemctl enable --now trivy-java-db.timer
sudo systemctl start trivy-java-db.service
sudo ls trivy-java-cache/java-db           # the Java database files are there
sudo docker compose exec hub-api ls /trivy/java-db   # and hub-api sees the same files
```

**Phase 10 crash check.** Press **Check now** on an image and wait until Settings › Security checks shows it as Checking…. Then kill `hub-api`'s process from the host, as the kernel's out-of-memory killer would. Don't use `docker compose kill` or `stop`: Docker counts those as a manual stop and won't restart the container.

```bash
CID=$(sudo docker compose ps -q hub-api)
sudo docker inspect -f '{{.RestartCount}}' "$CID"                  # note the number
sudo kill -9 "$(sudo docker inspect -f '{{.State.Pid}}' "$CID")"
sleep 15; sudo docker inspect -f '{{.RestartCount}} {{.State.Status}}' "$CID"   # one more, running
```

The check shows Waiting, then Checking…, and finishes as usual. Then push your largest image (a CUDA or TensorRT build, for example) and watch `sudo docker stats "$CID"` while it is checked: `hub-api` stays under 2.5 GB, the check finishes, and `RestartCount` doesn't change.

## Part 5 · Release 1.0.0 (phase 11)

**25. Build the release.** Pin both Dockerfiles' base images by digest, set `version = "1.0.0"` in `hub-be/build.gradle.kts`, then run step 21. Set both image tags in `compose.yaml` to `v1.0.0` and run `sudo docker compose up -d hub-api hub-web`.

**26. Verify.**

| Check | Command or action | Expected |
| --- | --- | --- |
| Only Caddy publishes ports | `sudo docker ps --format '{{.Names}} {{.Ports}}'` | Only `caddy` with 80, 443 and 443/udp |
| HTTP/3 and post-quantum | The `0.7.1` checks under **UDP 443 and h2c** | `HTTP/3 401`; `X25519MLKEM768` |
| Token auth | `docker login registry.tom-box.stream -u thomas` with your password, then with an access token | Refused with the two-step message, then `Login Succeeded` |
| Hub goes through Cloudflare | `curl -sI https://hub.tom-box.stream/en/login` | `200`, `server: cloudflare`, a `cf-ray` header |
| No hub on the public IP | `curl -sk --resolve hub.tom-box.stream:443:203.0.113.10 https://hub.tom-box.stream/` | TLS error: Caddy has no site for that name on 443 |
| 8088 is not reachable | `nc -vz -w 3 203.0.113.10 8088` | Timeout or refused |
| Outside deletes are blocked | `crane delete registry.tom-box.stream/test/alpine:1` | `405` |
| Webhooks arrive | Push a test image from your workstation | It shows in Activity as **Pushed** within seconds |
| Pulls are counted | Pull it again | Its tag's pull count goes up by 1 |
| The hub's own pulls aren't | Wait for a full sync (15 minutes) | Pull counts unchanged; no `hub-bot` rows in Activity |
| Scanning works | Push `alpine:3.10` | Security issues appear on its Image page within a few minutes |
| Check now by owner | Sign in as a member | **Check now** shows on images they pushed and nowhere else; as an admin, on every image |
| Memory fits | `sudo docker stats --no-stream` | Each service under its limit |
| Sign-in limits | The phase 2 commands and ban check in step 23 | `429` with `rate_limited` on the sixth try; after five wrong passwords from another network, Cloudflare's `403` with error `1006` until you unban the address |
| Backups restore (phase 11 check) | Restore the newest volume backup to a new volume and attach it to a spare instance as a second disk, never as its boot disk: booted, its copy of `cloudflared` would join your tunnel. Mount it, install `sqlite3`, and run `sudo sqlite3 <mount>/home/thomas/registry/hub/data/hub.db 'PRAGMA integrity_check; SELECT count(*) FROM tags'`. Delete the spare and the restored volume afterwards: they count against the 200 GB of free storage | `ok`, then the number of tags on Overview, less any pushed since the backup |

**27. Hand it over.** Add people on the **Users** page and send each generated password privately. Enroll your own passkeys and set up two-step sign-in under **Settings › Sign-in**, and give each machine its own access token or System account.

## Rollback

**Back to registry-only, keeping your images,** from any phase. The `.pre-hub` copies from step 1 restore the three files and the GC script; `--remove-orphans` stops and removes the hub containers.

```bash
cd ~/registry
for f in config.yml compose.yaml Caddyfile; do sudo cp -a $f.pre-hub $f; done
sudo docker compose up -d --force-recreate --remove-orphans
sudo systemctl disable --now trivy-java-db.timer
sudo rm /etc/fail2ban/jail.d/hub.local && sudo systemctl restart fail2ban
sudo cp -a /usr/local/sbin/registry-gc.pre-hub /usr/local/sbin/registry-gc
```

Then remove the `hub.tom-box.stream` published application from the tunnel in Cloudflare. `hub-bot`, the `hub/` folder and the `auth/` ownership can stay; they do nothing without the hub. Tags and images already deleted through the hub are gone; only a volume backup taken before the delete has them.

**Back one version.** Set the `hub-api` tag in `compose.yaml` to the version before and run `sudo docker compose up -d hub-api`. That works only while both versions read the same schema. `0.2.0` can't follow `0.3.0`: `registry_v2.sql` drops `sessions.last_seen_at`, which `0.2.0`'s sign-in still writes, so nobody could sign in. To go back past a migration, stop `hub-api`, put `hub/data` back from the copy step 22 made before that deploy, and start the older tag. Everything the hub recorded since that copy is lost: owners, pull counts and Activity.

**Back from token auth** (phase 8): put the registry's `htpasswd` block back and set `hub-api` to the `0.7.x` tag it ran before. Before the cutover's tidy-up step, `hub-bot`'s htpasswd line and `REGISTRY_PASSWORD` are still there, so nothing else is needed; `registry_v5.sql` only adds tables and a column that `0.7.x` ignores.

```bash
cd ~/registry
sudo cp -a config.yml.pre-token config.yml
sudo docker compose up -d --force-recreate registry
sudo docker compose up -d hub-api     # after setting its tag back to v0.7.x
```

Every password works for `docker login` again; access tokens and System account secrets don't until you switch back.

**Close UDP 443:** remove the OCI VNIC rule and the `iptables` rule (step 23's **UDP 443 and h2c**), and `443:443/udp` from `compose.yaml`. Browsers and `curl` fall back to TCP by themselves.

**Full restore**, if the registry itself is broken: in the OCI Console, replace the instance's boot volume with one restored from the step 1 volume backup or a newer one, and do the same for any block volume under `~/registry`. Everything pushed after that backup is lost.

## After go-live

| Task | When | How |
| --- | --- | --- |
| Base image updates | Monthly | `sudo docker compose build --pull caddy && sudo docker compose pull registry && sudo docker compose up -d && sudo docker image prune -f` |
| Hub releases | Per release | Build and push the new tag (step 21), change the tag in `compose.yaml`, then `sudo docker compose up -d hub-api hub-web` |
| Trivy upgrade | With a hub-api release | Bump the `trivy` image and the client copied into hub-api to the same version, in the same release |
| Backups | Weekly by policy, and by hand before any change | OCI volume backups of the instance's disk: a custom backup policy on the boot volume, and on any block volume under `~/registry` (one volume group). Backups are crash-consistent, so nothing needs stopping. Always Free keeps five volume backups in all, each volume counting once, and refuses a sixth: keep few enough that the scheduled ones plus one taken by hand fit (boot volume alone: weekly, kept 3 weeks), and delete the hand-taken one once the change has settled. Oracle's Bronze, Silver and Gold policies keep more than five |
| GC go-live | After one or two clean dry runs | The guide's drop-in `Environment=DRY_RUN=0`; the Storage cleanup card then shows real removals |
| Tag cleanup go-live | When the preview looks right | Switch the general rule to **On** in Settings › Tag cleanup; the next GC frees the space |
| Monitoring | Always on | An external uptime check on `https://hub.tom-box.stream/api/system/health` expecting `"registry":"up"`, plus the guide's checks for `/v2/` returning `401` and for certificate expiry |
| Disk | Monthly | `df -h /` and `sudo du -sh trivy-cache trivy-java-cache hub/data data` |
| SSH key exchange | Once, after `0.7.1`, and after OS upgrades | `ssh -Q kex \| grep mlkem` on the host and your workstation, then `ssh -v <host> 2>&1 \| grep 'kex: algorithm'`: `mlkem768x25519-sha256` when both ends have OpenSSH 9.9 or later. Set `KexAlgorithms` in `/etc/ssh/sshd_config.d/` only if it isn't chosen by default |
| Access tokens and System accounts | Monthly | Settings › Access tokens and Users › System accounts: revoke what hasn't been used, and note tokens that expire soon |

**Rotating secrets**

| Secret | Change in | Then restart |
| --- | --- | --- |
| `hub-bot` password (until phase 8) | `htpasswd` and `hub/.env` | `hub-api` |
| Registry token key (phase 8) | `hub/token.key` and `auth/token.pem`, made again together (Token cutover, step 1) | `registry`, `hub-api`; tokens already handed out stop within 5 minutes and clients ask again |
| `MFA_ENCRYPT_KEY` (phase 8) | `hub/.env` | `hub-api`. Stored authenticator secrets can't be read with a new key, so everyone sets up the authenticator app again; recovery codes and passkeys still work |
| `EVENTS_TOKEN` | `config.yml` and `hub/.env`, same value | `registry`, `hub-api` |
| `SESSION_SIGN_KEY`, `SESSION_ENCRYPT_KEY` | `hub/.env` | `hub-api` (everyone signs in again) |
| `TRIVY_TOKEN` | `hub/trivy.env` | `trivy`, `hub-api` |
| Cloudflare API token | `/etc/fail2ban/jail.d/hub.local` | `fail2ban` |

Change the hub's hostname only with care: passkeys are bound to `hub.tom-box.stream`, so everyone would enroll again.
