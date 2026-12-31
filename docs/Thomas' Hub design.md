# Thomas' Hub design

Oct 23, 2026 · @Thomas

Thomas' Hub is a Docker Hub–style web UI for your private registry: a small Kotlin (Ktor) API and a Next.js front end, added as two containers to the existing `~/registry` Compose stack and served by the same Caddy at `hub.tom-box.stream`. `registry.tom-box.stream` stays the official registry URL: `docker`, `crane`, CI and the monthly GC timer keep using it exactly as they do now.

## Decisions at a glance

| Area | Choice | Why |
| --- | --- | --- |
| Placement | Same OCI instance and Compose project, served through your Cloudflare Tunnel at `hub.tom-box.stream` | Cloudflare shields the web UI while pushes stay direct; a separate origin leaves the `/v2` site untouched |
| Replicas | From `1.1.0`, three containers of `hub-api` and three of `hub-web` on the same instance, behind Caddy. One `hub-api` leads and does the background work | One can stop and the hub still answers. SQLite, one host and `docker compose` stay |
| Backend | Kotlin 2.4 + Ktor 3.6 on JDK 21, a single Gradle module | Small and explicit, coroutine-native, no framework magic |
| Registry access | `http://registry:5000` on the internal network, as the built-in `hub-bot` system account: an htpasswd user until phase 8, then with tokens hub-api signs for itself | Traffic never leaves Docker's network; no Docker socket mounted |
| Read model | A background indexer mirrors repositories, tags and manifests into SQLite; registry webhooks trigger targeted refreshes | Lists render from SQL instantly; push time and pusher come from events |
| Storage | One SQLite file, plain-SQL migrations | One file to back up, nothing to operate |
| Login | Registry accounts, by password or by passkey; from phase 8, multi-factor authentication (MFA: an authenticator app or a passkey, with recovery codes), required for admins and optional for members. Until phase 8 the password is checked against the registry itself; from phase 8 hub-api checks the bcrypt hash in htpasswd | htpasswd stays the list of people; a stolen password alone no longer opens the hub |
| Roles | Accounts in `HUB_ADMINS` delete anything, manage retention and manage System accounts; other accounts delete only what they pushed. System accounts (machines) never sign in to the hub | htpasswd has no roles; ownership comes from the registry's push events and enforced by the hub, the only way to delete once Caddy refuses DELETE from outside |
| Frontend | Next.js 16 (standalone) + shadcn on Base UI + Tailwind 4.3, built to the hub's own screen prototypes | A mainstream React stack with no outside UI to track: the screen prototypes fix every screen, state and string |
| Look | A calm cyan look: a pale cyan background, lightly frosted cards and a light sidebar, deep cyan in dark mode, brand in Tailwind's cyan band | Bright `cyan-500` fills with `cyan-950` text (5.7:1) read as cyan rather than teal; `cyan-700` covers small text; a little frost (8 px) gives depth without the eye strain of heavy glass or pure white |
| Theme | Light, Dark or System, from one menu in the top bar and on Sign in; System until someone picks another; saved in the browser, not on the account | The hub matches the device unless told otherwise; the choice works before sign-in and needs no API or Settings page (confirmed 27 Oct) |
| Garbage collection | Stays on the host's systemd timer; the hub shows its status and, later, can request a run | The hub never needs root or the Docker socket |
| Retention | Rules per repository, edited in the UI and run daily by `hub-api`; they only remove tags | Space comes back through the existing GC sweep; a rule never deletes an image outright |
| Scanning | A Trivy server container in the same Compose project; `hub-api` runs the Trivy client against the internal registry | Only the Trivy container needs internet, to download its vulnerability database |
| Accounts | Admins create, reset and remove people in the UI; `hub-api` writes the htpasswd file. From phase 8 admins also create System accounts for machines, with repository scopes, kept in `hub.db` | `registry:3` re-reads htpasswd when it changes, so no SSH session or restart is needed |
| Registry auth | Until phase 8, `registry:3` checks htpasswd itself. From phase 8 it uses token auth: `hub-api` is the token server, and `docker login` takes a personal access token once multi-factor authentication is on | `docker`'s CLI opens a browser only for Docker Hub, so a second factor for the CLI needs tokens, as GHCR and GitLab do; it also gives scoped System accounts and read-only tokens |
| Repository README | Markdown written in the hub or uploaded as a `.md` file, with images uploaded to the hub; stored in `hub.db` | One SQLite file, nothing to operate; `hub-api` stays offline, so no bucket |
| Protocols | HTTP/3 and post-quantum key exchange (X25519MLKEM768) wherever traffic crosses a real network, with a fallback everywhere but the tunnel's own link to Cloudflare; HTTP/2 cleartext (h2c) from Caddy to `hub-api` | Browsers only ever reach Cloudflare, which already serves HTTP/3; QUIC inside Docker would add risk and no speed |
| Cloudflare | `hub.tom-box.stream` through your existing Cloudflare Tunnel; `registry.tom-box.stream` stays DNS-only | The web gets Cloudflare's protection and no public origin; image pushes avoid Cloudflare's 100 MB request limit |

## Scope

v1 is a browsing and cleanup hub for one person or a small team; work that needs root on the host (GC runs, Caddy and Compose changes) stays on the CLI.

| Feature | When | Note |
| --- | --- | --- |
| Sign in with a registry password or a passkey (Windows Hello, Touch ID, phone fingerprint); light, dark or follow the device; English/Vietnamese | v1 | Passkeys cover the web UI; the CLI keeps registry passwords |
| Users (registry accounts): add, reset password, remove | v1 | Admin only; `registry:3` re-reads htpasswd when it changes, so no restart |
| Overview: repository, tag and image counts, stored size, disk free, recent pushes | v1 |  |
| Repository list with search and sort (name, last push, size, pulls) | v1 |  |
| Repository page: tags with digest, platforms, size, pull count, pushed at/by, copyable pull command | v1 | Each multi-platform tag opens into one row per platform; sort by newest, tag, pulls or size; filter by platform and pusher |
| Repository README (Markdown) on the repository's Overview tab, written in the hub or uploaded as `.md`, with uploaded images | v1 (phase 7) | Stored in the hub's database; edited by admins and the repository's pushers |
| Multi-factor authentication: an authenticator app (TOTP) or a passkey after the password, with recovery codes | v1 (phase 8) | Required for admins, optional for members |
| Personal access tokens for `docker login`, read or read-and-write, with an expiry | v1 (phase 8) | Needed for the CLI once multi-factor authentication is on; the registry moves to token auth |
| HTTP/3 and post-quantum key exchange on the registry site; HTTP/2 from Caddy to `hub-api` | v1 (after phase 7) | Host work plus one `hub-api` setting; the hub's own web traffic already gets both from Cloudflare |
| Image page: per-platform config (entrypoint, env, ports, labels) and layers with their build commands and compression | v1 |  |
| Delete a tag, or delete an image and every tag on it | v1 | Members their own pushes, admins anything; the only way to delete, since Caddy blocks `DELETE` from outside |
| Activity log: pushes, pulls, deletes, tag cleanup | v1 | Who pulled is visible to admins only |
| Storage cleanup (GC) status: last run, result, next run | v1 | Needs a short addition to the GC script |
| Tag cleanup (retention) rules configured in the UI: keep the newest N tags, remove older ones after X days, protect patterns | v1 | Admins only; previewed before they go live; they remove tags only, GC frees the space |
| Security checks (vulnerability scanning with Trivy), Java images included: on push, nightly and on demand | v1 | A Trivy server container in the same Compose project |
| Security report for an image, made on demand: HTML, PDF, CSV or JSON | v1 (phase 11) | Made in the browser from the last checks; for everyone who can see the issues |
| Web UI behind Cloudflare, pushes direct | v1 | `hub.tom-box.stream` through your Cloudflare Tunnel; `registry.tom-box.stream` stays DNS-only |
| Request a GC run from the UI | Later | Through a trigger file and a systemd path unit |
| System accounts for CI and other machines: admin-created, scoped to repository patterns with pull or push, never signing in to the hub | v1 (phase 8) | Built on the token server; brought forward from v2 (10 Dec) |
| Pull-only access | v1 (phase 8) | A read-only access token, or a System account scoped to `pull`; token auth makes it possible |
| Browser-based `docker login` (device code with a credential helper, as Docker Hub does) | Later | Can be added on top of the token server; needs a helper installed on each machine |

## Architecture

&#91;embedded content: Thomas' Hub architecture · 5 containers, 3 networks\]

Caddy is still the only container with published ports. `hub-web` sits only on the `hub` network; `hub-api` bridges `hub` and `backend`, so it is the only new part that can reach the registry, and the registry reaches back only on the internal webhook port. `trivy` sits on `hub` and `edge`: it answers `hub-api`'s scan requests and goes out only to download its databases. Browsers reach the hub through your Cloudflare Tunnel; pushes and pulls reach registry.tom-box.stream directly.

From `1.1.0`, `hub-api` and `hub-web` in the drawing stand for three containers each (Backend › Three replicas).

## Changes to the registry host

Seven changes, all under `~/registry` plus one Cloudflare Tunnel route. The `registry.tom-box.stream` site keeps its rate limits and fail2ban jail and gains one rule that refuses `DELETE`. Placeholders follow the guide; `hub.tom-box.stream` is the new one. Files that root reads spell `~/registry` out as `/home/thomas/registry`.

### 1. DNS and directories

Route `hub.tom-box.stream` through your Cloudflare Tunnel (see Cloudflare for the web, direct for pushes); `registry.tom-box.stream` keeps its DNS-only A record. Phase 1 needs no new OCI ingress rule. HTTP/3 later opens UDP 443 (Protocols and post-quantum key exchange), which takes two layers: the VNIC's security rules in the OCI console, and the instance's own `iptables`. Neither is enough alone.

```bash
sudo mkdir -p ~/registry/hub/{data,gc,trivy-client} ~/registry/trivy-cache ~/registry/trivy-java-cache/java-db
sudo chown 10001:10001 ~/registry/hub/{data,trivy-client} ~/registry/trivy-java-cache ~/registry/trivy-java-cache/java-db   # uid 10001 = hub-api
sudo chown 10001:10001 ~/registry/auth ~/registry/auth/htpasswd   # hub-api manages accounts; the registry reads as root
sudo touch ~/registry/hub/{.env,trivy.env}
sudo chmod 600 ~/registry/hub/{.env,trivy.env}
sudo docker network create tunnel   # shared with your cloudflared container
```

Create `trivy-java-cache/java-db` here, before `hub-api` first starts. `hub-api` mounts it, and Docker creates a missing bind-mount folder owned by root, which would stop the Java database download in step 7 (it runs as uid 10001) from writing there.

### 2. Service account

The API calls the registry as its own user, so its actions are easy to spot in logs and to revoke. `hub-bot` is the hub's built-in System account (Accounts › System accounts): it never signs in to the hub. `REGISTRY_USER` sets its name, and this host calls it `thomas-bot`; `hub-bot` in these docs, the code and the fixtures means that account. Until phase 8 it is an htpasswd user with a password. From phase 8 the registry uses token auth, `hub-api` signs `hub-bot`'s tokens itself, and `hub-bot`'s htpasswd line and `REGISTRY_PASSWORD` are removed.

```bash
openssl rand -base64 24                     # password for hub-bot
sudo htpasswd -B -C 10 auth/htpasswd hub-bot
# no restart needed: registry:3 re-reads htpasswd when the file changes
```

`~/registry/hub/.env` and `~/registry/hub/trivy.env` (values from `openssl rand -hex 32` unless noted):

```bash
# ~/registry/hub/.env (hub-api only)
REGISTRY_USER=hub-bot
REGISTRY_PASSWORD=<the password above>   # read by 0.7.x only; the token cutover's tidy-up removes it
EVENTS_TOKEN=<hex 32>
SESSION_SIGN_KEY=<hex 32>
SESSION_ENCRYPT_KEY=<hex 16>   # openssl rand -hex 16 (AES-128)
HUB_ADMINS=alice
BACKEND_SUBNET=172.19.0.0/16   # the backend network's range, from docker network inspect
MFA_ENCRYPT_KEY=<hex 32>       # from phase 8: AES-256-GCM key for authenticator app secrets

# ~/registry/hub/trivy.env (trivy and hub-api)
TRIVY_TOKEN=<hex 32>
```

### 3. Registry webhooks (`config.yml`)

Add a top-level `notifications` block. Keep `storage.delete.enabled: true`: the hub deletes through it inside Docker, and step 5 stops anyone from using it from outside.

```yaml
notifications:
  endpoints:
    - name: hub
      url: http://hub-api:8081/events
      headers:
        Authorization:
          - Bearer <EVENTS_TOKEN>
      timeout: 2s
      threshold: 5
      backoff: 30s
      ignoredmediatypes:
        - application/octet-stream   # skip per-layer blob events
```

Only manifest `push`, `pull` and `delete` events reach the hub. The registry queues events in memory and backs off while the hub is down; anything lost across a registry restart is repaired by the hub's periodic full sync.

**From phase 8: token auth.** The `auth` block changes from `htpasswd` to `token`, so the registry trusts tokens that `hub-api` signs (Registry tokens and access tokens):

```yaml
auth:
  token:
    realm: https://registry.tom-box.stream/token
    service: registry.tom-box.stream
    issuer: thomas-hub
    rootcertbundle: /etc/distribution/token.pem
```

The signing key pair (ECDSA P-256, ES256) is made once on the host with `openssl` (runbook, phase 8): `~/registry/hub/token.key` (mode 600, owned by uid 10001) for `hub-api`, and its certificate `~/registry/auth/token.pem`, which the registry trusts (`rootcertbundle`) and `hub-api` reads through its `/auth` mount (`TOKEN_CERT_PATH`) to send in each token. Webhook events then name the token's subject as `actor.name`, so ownership, pull counts and Activity are unchanged. **Rollback:** set `hub-api` and `hub-web` back to the tags they ran before, since each `hub-web` needs the `hub-api` of its own release, then put the `htpasswd:` block back and restart the registry; accounts and passwords are unchanged, so every password works again.

### 4. `compose.yaml`

```yaml
services:
  # registry: unchanged

  caddy:
    # unchanged, except two more networks and, for HTTP/3, UDP 443:
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"   # HTTP/3; also opened in the OCI VNIC rules and the instance's iptables
    networks:
      - edge
      - backend
      - hub
      - tunnel

  hub-api:
    image: registry.tom-box.stream/thomas-hub/api:v1.1.0
    scale: 3                                  # replicas; the Caddyfile names all three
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
      TOKEN_KEY_PATH: /keys/token.key        # from phase 8: signs registry tokens
      TOKEN_CERT_PATH: /auth/token.pem       # from phase 8: the certificate each token carries
      TZ: Asia/Ho_Chi_Minh                  # schedules: retention 02:30, scans 04:00
    volumes:
      - ./hub/data:/data
      - ./hub/gc:/gc:ro
      - ./auth:/auth                                # account management
      - ./data:/registry-data:ro                    # disk usage only
      - ./hub/trivy-client:/trivy                   # Trivy client cache
      - ./trivy-java-cache/java-db:/trivy/java-db   # Java database, downloaded by trivy
      - ./hub/token.key:/keys/token.key:ro          # from phase 8
    networks:
      - backend
      - hub
    read_only: true
    tmpfs:
      - /tmp
      - "/native:exec,size=16m,uid=10001,gid=10001"   # sqlite-jdbc's native library; exec, and uid = the image's USER
    mem_limit: 1g                                 # each: a 256 MB heap, and one Trivy client run on the leader
    security_opt:
      - "no-new-privileges:true"

  hub-web:
    image: registry.tom-box.stream/thomas-hub/web:v1.1.0
    scale: 3
    restart: unless-stopped
    environment:
      NEXT_TELEMETRY_DISABLED: "1"
    networks:
      - hub
    read_only: true
    tmpfs:
      - /tmp
      - /app/.next/cache   # Next writes its cache here
    mem_limit: 256m
    security_opt:
      - "no-new-privileges:true"

  trivy:
    image: aquasec/trivy:0.77.0
    command: server --listen 0.0.0.0:4954 --cache-dir /cache
    restart: unless-stopped
    env_file: ./hub/trivy.env           # TRIVY_TOKEN
    volumes:
      - ./trivy-cache:/cache            # vulnerability database
      - ./trivy-java-cache:/java-cache  # Java database, refreshed by a host timer
    networks:
      - edge   # database downloads only
      - hub
    mem_limit: 1536m
    security_opt:
      - "no-new-privileges:true"

networks:
  # edge and backend unchanged
  hub:
    internal: true
  tunnel:
    external: true                      # created in step 1; cloudflared joins it too
```

From phase 8 the `registry` service also mounts `./auth/token.pem:/etc/distribution/token.pem:ro`. No new container publishes a port (Caddy's UDP 443 is the registry site's HTTP/3), and Caddy's hub listener (8088) is reachable only on `tunnel`. `hub-web` cannot reach the registry; only `hub-api` sits on `backend`. `trivy` is the only new container with internet access, through `edge`, and uses it only to download its two databases into `~/registry/trivy-cache` and `trivy-java-cache` (each a few hundred MB or more, on the boot volume the guide warns about). The `hub-api` image compiles the client from the source of the same release, with patched Go and `x/net` (the `trivy` stage in `hub-be/Dockerfile`), so client and server versions always match. Images are built on your workstation for `linux/arm64` and pushed to your own registry, which runs no builds; the host runs `docker login registry.tom-box.stream` once.

`hub-api` keeps `/tmp` `noexec`, as Docker mounts every tmpfs unless told otherwise. sqlite-jdbc unpacks its native library at startup and can't load it from a `noexec` mount, so the image sets `-Dorg.sqlite.tmpdir=/native` and compose mounts `/native` as a 16 MB tmpfs with `exec`, owned by uid 10001 (`uid=10001,gid=10001`: Docker hands a tmpfs to root, so the image's own `/native` ownership doesn't carry over); without either, `hub-api` exits at startup, when the migration runner opens the database. Its 1 GB limit holds a 256 MB heap (`-Xmx256m`, with the serial collector, which needs the least memory beside the heap), `/tmp`, which counts against the limit too, and, on the leader, one Trivy client run. The client writes its temporary files to disk, in `/trivy/tmp`, reads one layer at a time (`--parallel 1`), and is told to stay near 512 MB (`GOMEMLIMIT`). A replica that runs out of heap stops, so that Docker restarts it and another one leads (`-XX:+ExitOnOutOfMemoryError`). If a check runs out of the container's limit, the kernel kills the Trivy client or `hub-api` itself, Docker restarts `hub-api` if it stopped (`restart: unless-stopped`), and the check resumes (Vulnerability scanning › When a check is interrupted). With `trivy` at 1.5 GB and three `hub-web` at 256 MB, the limits add up to 5.25 GB. With about half a gigabyte for the system, the registry and Caddy, everything stays under 6 GB of the instance's 8 GB. In use it is far less: about 0.3 GB for each `hub-api` and 0.2 GB for each `hub-web`.

### 5. Caddyfile

Two additions: a rule on the registry site that refuses `DELETE`, and a hub listener that only the tunnel can reach. They need the custom `caddy-ratelimit` build you already run. Three later changes are marked in the block: HTTP/3 in the global `protocols` line and HTTP/2 cleartext to `hub-api` (both after phase 7, Protocols and post-quantum key exchange), and the registry's `/token` route (phase 8).

```
{
	# in the existing global block's servers: h3 from 0.7.2, h1 h2 before
	servers {
		protocols h1 h2 h3
	}
	# add to the existing global block:
	servers :8088 {
		trusted_proxies static private_ranges   # cloudflared, on tunnel
		client_ip_headers CF-Connecting-IP
	}
}

# from 1.1.0: the three hub-api replicas, by container name; the argument is the lb_policy
(hub_api) {
	reverse_proxy registry-hub-api-1:8080 registry-hub-api-2:8080 registry-hub-api-3:8080 {
		lb_policy {args[0]}
		lb_try_duration 5s
		fail_duration 5s
		header_up X-Real-IP {client_ip}   # the visitor; replaces any value a client sends
		header_up X-Forwarded-Proto https   # the browser's scheme, read by hub-api's XForwardedHeaders
		transport http {
			versions h2c   # HTTP/2 cleartext; hub-api still answers HTTP/1.1
		}
	}
}

registry.tom-box.stream {
	# ... existing directives unchanged, plus:
	@delete method DELETE
	respond @delete "Deletes go through hub.tom-box.stream" 405

	# from phase 8: the token server for docker clients
	handle /token {
		rewrite * /api/registry/token?{query}
		import hub_api client_ip_hash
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

	handle /api/auth/* {
		import hub_api client_ip_hash
	}
	handle /api/* {
		import hub_api random
	}
	handle {
		reverse_proxy registry-hub-web-1:3000 registry-hub-web-2:3000 registry-hub-web-3:3000 {
			lb_try_duration 5s
			fail_duration 5s
		}
	}

	log {
		output file /data/hub-access.log
		format json
	}
}
```

**Visitor address.** The `/api/*` route sets `X-Real-IP` to `{client_ip}`, the visitor's address from `CF-Connecting-IP`, replacing any value a client sends. `hub-api` keys its sign-in limit on that header alone. It never uses the first `X-Forwarded-For` value, which a client can forge: Cloudflare keeps an `X-Forwarded-For` a client sends and appends to it.

**Scheme.** The same route sets `X-Forwarded-Proto` to `https`, so what `hub-api` sees never depends on `cloudflared` passing that header through. `hub-api` reads it with Ktor's `XForwardedHeaders` plugin. `ForwardedHeaders` reads only the RFC 7239 `Forwarded` header: with it, `hub-api` would see every request as plain HTTP. Sign-in doesn't depend on the scheme: Ktor 3.6 sends the `Secure` `__Host-session` cookie whatever scheme it sees. The scheme is kept right for any code that reads it later. `XForwardedHeaders` also fills `origin.remoteHost` from the first `X-Forwarded-For` value, so nothing in `hub-api` reads `origin.remoteHost`.

TLS for the hub ends at Cloudflare; the tunnel itself is encrypted, so the 8088 hop stays plain HTTP inside Docker.

**Balancing (`1.1.0`).** Caddy names each replica by its container name, `registry-hub-api-1` to `-3`: `registry` is the Compose project. A request to a replica that doesn't answer goes to another one for up to 5 seconds, and Caddy leaves that replica out for the next 5. `/api/auth/*` and `/token` go by the visitor's address (`client_ip_hash`), since a sign-in in progress and the sign-in limits live in one replica's memory. Everything else goes to any replica. On the registry site, `{client_ip}` is the connection's own address, because only `:8088` trusts a proxy.

**The token route (phase 8).** Docker clients ask for registry tokens on the host they push to, so `/token` lives on the registry site, not behind Cloudflare. Caddy sets `X-Real-IP` from the connection itself there, since no Cloudflare header applies, and `hub-api` keys the `registry-token` rate limit on it. The guide's `registry-auth` fail2ban filter, which counts the registry's `401`s on `/v2/`, moves to the `401`s on `/token`, since failed passwords now fail there. It counts only a request that sent credentials, as before, so a machine that isn't logged in is never banned (runbook, Token cutover, action 15). Neither filter matches on the protocol, so HTTP/3 log lines (`"proto":"HTTP/3.0"`) need no change. The `registry-auth` ban does: from `0.7.2` its jail sets `protocol = all`, `chain = DOCKER-USER` and `banaction = iptables-allports`, because a TCP-only ban leaves HTTP/3 open, and Docker's traffic never passes `INPUT`. Port 8081 (webhooks) is never proxied. With the `DELETE` rule, `crane delete` and `regctl tag rm` against `registry.tom-box.stream` get `405`, while `hub-api` still deletes through `registry:5000`. Visitors arrive from Cloudflare's addresses, so an iptables ban would hit Cloudflare instead of them: the `hub-auth` jail bans through Cloudflare's API with fail2ban's `cloudflare-token` action (an API token limited to Zone Firewall Services, kept in a `chmod 640` jail file):

```ini
# /etc/fail2ban/filter.d/hub-auth.conf
[Definition]
failregex = ^.*"client_ip":"<HOST>".*"uri":"/api/auth/(login|passkey/login)".*"status":401
datepattern = "ts":{EPOCH}

# /etc/fail2ban/jail.d/hub.local
[hub-auth]
enabled  = true
filter   = hub-auth
logpath  = /home/thomas/registry/caddy/data/hub-access.log
maxretry = 5
findtime = 10m
bantime  = 1h
action   = cloudflare-token[cfzone="<zone id>", cftoken="<API token>"]
```

### 6. GC status file

In `/usr/local/sbin/registry-gc`, replace the existing `trap` and `garbage-collect` lines with the block below, so the hub can show the last sweep. Bash keeps one trap per signal, so a single `EXIT` trap now restarts the registry and writes the status file, even when the sweep fails.

```bash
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
```

`hub-api` reads `last-run.json` for the Overview's **Storage cleanup** card. `result` shows as **Done** (`ok`) or **Failed** (`failed`); a registry that fails to restart also counts as failed. The second number in `summary`, the blobs eligible for deletion, becomes `removedFiles`: the files the sweep removed, or would remove in a dry run. The dryRun flag comes through too: after a dry run the card reads "Would remove {count} unused files (dry run)" instead of "Removed {count} unused files", because nothing was deleted. No file yet means no sweep has run since the hub was installed. An empty `summary`, which a sweep that failed before it counted leaves, gives `removedFiles: null`.

**Times.** `finishedAt` and `nextRun` are ISO 8601 with the host's offset, as `date -Is` writes them (`2026-11-01T03:07:12+07:00`). The script converts systemd's `Sun 2026-11-01 03:07:12 +07` for `nextRun` and leaves it empty when no run is scheduled. `hub-api` reads both as `OffsetDateTime` and returns them in the same form, `null` when empty; `dryRun` is `1` or `0` in the file and a boolean in the API.

### 7. Java database timer

The Trivy server keeps its vulnerability database current by itself, but Java scanning needs a second database that the client reads. A daily host timer downloads it inside the `trivy` container, which has internet access, as uid 10001 so `hub-api` can open the files; `hub-api` itself never goes online.

```ini
# /etc/systemd/system/trivy-java-db.service
[Unit]
Description=Refresh Trivy's Java database for the hub
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
WorkingDirectory=/home/thomas/registry
ExecStart=/usr/bin/docker compose exec -T --user 10001 trivy trivy image --download-java-db-only --cache-dir /java-cache

# /etc/systemd/system/trivy-java-db.timer
[Unit]
Description=Daily Trivy Java database refresh

[Timer]
OnCalendar=*-*-* 03:30:00 Asia/Ho_Chi_Minh
Persistent=true

[Install]
WantedBy=timers.target
```

Write both units in phase 1. Enable the timer and run the first download in phase 10, once the `trivy` service is running, because the download runs inside it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now trivy-java-db.timer
sudo systemctl start trivy-java-db.service   # first download, before any scan
```

## Cloudflare for the web, direct for pushes

Serve `hub.tom-box.stream` through your existing Cloudflare Tunnel and keep `registry.tom-box.stream` DNS-only. The web UI gets Cloudflare's protection and no public origin, while `docker push` goes straight to Caddy and never meets Cloudflare's request-body limit (100 MB on the Free and Pro plans, the reason the guide grey-clouds the registry).

| Hostname | Cloudflare | Path | Large uploads |
| --- | --- | --- | --- |
| `hub.tom-box.stream` | Proxied, through the tunnel (a CNAME the tunnel creates) | Browser → Cloudflare → `cloudflared` → Caddy `:8088` → `hub-web` / `hub-api` | None: the hub never receives image layers |
| `registry.tom-box.stream` | DNS only (grey cloud), A record to `203.0.113.10` | `docker`, `crane` → Caddy `:443` → `registry` | No size limit; Let's Encrypt as today |

1. Attach your `cloudflared` container to the `tunnel` network: in its own Compose file, `networks: [tunnel]` on the service and `tunnel: {external: true}` under `networks`.
2. In the Cloudflare dashboard (Zero Trust, Networks, Tunnels), add a public hostname to the existing tunnel: `hub.tom-box.stream` → `http://caddy:8088`. Cloudflare creates the proxied DNS record; delete any A record for `hub.tom-box.stream`.
3. Apply the Caddyfile and fail2ban changes from step 5. The hub has no site on 443, so a request to `203.0.113.10` with `Host: hub.tom-box.stream` finds nothing.
4. In Cloudflare, add a rate-limiting rule on the two sign-in paths, `/api/auth/login` and `/api/auth/passkey/login`, the ones Caddy's `hub_login` zone limits, as a first line of defence (the Free plan includes one rule, matching on the path only). It leaves `/api/auth/me` alone, which the hub refetches each time the tab regains focus. Leave caching at its default, which does not cache the API's JSON.

- **Real client IPs:** Caddy trusts `CF-Connecting-IP` only on the 8088 listener and only from private addresses (`cloudflared`), so rate limits and logs see the visitor, and nobody reaching 443 can spoof the header.
- **Unchanged for the browser:** passkeys, the `__Host-` cookie and the `Origin` check keep working, because the browser still talks to `https://hub.tom-box.stream`.
- **Never proxy `registry.tom-box.stream`:** pushes with layers over 100 MB would fail with `413`, as the guide's troubleshooting table says.
- **Without the tunnel**, the fallback is an orange-cloud A record plus Authenticated Origin Pulls on Caddy, which also closes the origin to anyone but Cloudflare.

## Protocols and post-quantum key exchange

Every hop that crosses a real network uses the best protocol both of its ends support, and post-quantum key exchange (X25519MLKEM768) where both ends can. Every change a client meets keeps a fallback: no QUIC-only or post-quantum-only setting can lock a client out. The one exception is `cloudflared`'s link to Cloudflare, which is post-quantum only by choice (17 Dec). Post-quantum here means key exchange only; Let's Encrypt and Cloudflare still sign certificates classically. This is built after phase 7, as host work plus one `hub-api` setting, and deployed as a patch (`0.7.2`).

| Hop | Protocol | Key exchange | Notes |
| --- | --- | --- | --- |
| Browser → Cloudflare (`hub.tom-box.stream`) | HTTP/3, falling back to HTTP/2 | X25519MLKEM768 for browsers that offer it | A zone setting (Speed › Optimization › Protocol: HTTP/3), checked rather than changed. Browsers fall back by themselves |
| `cloudflared` → Cloudflare edge | QUIC only (`--protocol quic`) | Post-quantum only (`--post-quantum`) | Set in `cloudflared`'s Compose command, and kept on purpose (17 Dec): this link has no HTTP/2 or classical fallback. If a network blocks UDP 7844, the hub is unreachable until it opens. Checked in `cloudflared`'s log |
| `cloudflared` → Caddy `:8088` | HTTP/1.1, cleartext | None | Inside Docker. `cloudflared` speaks HTTP/2 to an origin only over TLS |
| Clients → Caddy `:443` (`registry.tom-box.stream`) | HTTP/3 over UDP 443, with HTTP/2 and HTTP/1.1 over TCP as the fallback | X25519MLKEM768 for clients whose Go is 1.24 or later (recent Docker Engine releases); X25519 for older ones | Caddy serves HTTP/3 once its global `protocols` line includes `h3` and it can bind UDP 443, and advertises it with `Alt-Svc`. `docker` never uses HTTP/3, so for pushes the gain is the key exchange alone |
| Caddy → `hub-api:8080` | HTTP/2 cleartext (h2c) | None | Ktor 3.6 Netty: `enableHttp2 = true` and `enableH2c = true` on the existing connector; Caddy `transport http { versions h2c }`. HTTP/1.1 still answers on the same port |
| Caddy → `hub-web:3000` | HTTP/1.1 | None | Next.js's `standalone` server is HTTP/1.1 only and can't be combined with a custom server. The browser still gets HTTP/3 from Cloudflare |
| Registry → `hub-api:8081` (webhooks), `hub-api` → `registry:5000` | HTTP/1.1 | None | Inside Docker; the registry's notifier and API speak HTTP/1.1 |
| SSH to the host (through the tunnel) | SSH | `mlkem768x25519-sha256` first, if the host's OpenSSH has it | `ssh -Q kex` on the host: OpenSSH 10 prefers it by default and 9.9 supports it. `KexAlgorithms` is set only if it is missing from the defaults |

**Why not HTTP/3 inside the hub.** Browsers only ever talk to Cloudflare, which already serves HTTP/3, so HTTP/3 on the hub's own services would be redundant. Ktor's HTTP/3 (`enableHttp3()`) is experimental and needs a TLS connector. Caddy's HTTP/3 to a backend is experimental and has no fallback: with version 3 set, HTTP/2 is off. JDK 21's TLS has no post-quantum key exchange yet. The hop crosses only a Docker bridge, where QUIC gains no speed. So `hub-api` gets h2c, which costs two engine flags and one Caddy line. G33's exclusion of Netty's QUIC library stays.

**Order.** `hub-api` `0.7.2` is deployed before Caddy gets its h2c line, because an older `hub-api` can't answer h2c. Going back, the h2c line comes out first.

**Opening UDP 443** takes two layers, in this order:

1. **OCI:** an ingress rule for UDP 443 from `0.0.0.0/0` in the VNIC's security rules in the OCI console, beside the existing TCP 443 rule.
2. **The instance's `iptables`:** an `ACCEPT` for `udp --dport 443`, inserted in `INPUT` *before* the image's final `REJECT` rule (find its position with `sudo iptables -L INPUT --line-numbers`), then saved with `sudo netfilter-persistent save` so it survives a reboot.

The HTTP/3 check runs only after both. Closing the port again also takes both.

**New connections are limited per address, on UDP too.** The guide's `registry-ratelimit` drops an address's new TCP connections above 30 a minute, after a burst of 60. A second rule in the same script does the same for UDP 443, with a counter of its own, so HTTP/3 never uses up what a push needs. That rule counts packets until the server answers. A client that offers the post-quantum key exchange starts with two, so it gets about 30 HTTP/3 connections at once, then 15 a minute. Both rules sit in Docker's `DOCKER-USER` chain. It stops one address that opens too many connections, not a flood with forged addresses.

**Checks**

- **Before the port is opened:** with Caddy already offering HTTP/3 and UDP 443 still closed, `docker` and the browser work over TCP. This is the fallback check.
- `curl --http3 -sI https://registry.tom-box.stream/v2/` answers over HTTP/3. `curl --http2` and `--http1.1` still answer.
- `openssl s_client -groups X25519MLKEM768 -connect registry.tom-box.stream:443` (OpenSSL 3.5 or later) completes, and a classical-only client still connects.
- Chrome DevTools › Security shows `X25519MLKEM768` for `hub.tom-box.stream`.
- From inside the `hub` network, `curl --http2-prior-knowledge http://hub-api:8080/api/system/health` answers `HTTP/2 200`, and the hub still works through Caddy (Caddy's access log records the browser's side, not the upstream protocol).
- The fail2ban filters still match an HTTP/3 log line.
- Of 90 HTTP/3 connections opened at once from one address, about 30 are answered, and HTTP/2 from the same address still is.

## Storage and compression

The registry cannot recompress what it already stores: every blob is addressed by the SHA-256 of its compressed bytes, so recompressing on the server would change digests and break every manifest pointing at them. Space is saved where layers are made, and by keeping fewer of them.

| Lever | Where | Effect |
| --- | --- | --- |
| zstd layers | `buildx` on your workstation | Smaller layers and faster decompression on pull. On a 47.6 MB tarball of Python's standard library, gzip level 6 gives 14.3 MB; zstd gives 11.5 MB at level 3 (−20%), 10.0 MB at level 9 (−30%) and 8.9 MB at level 19 (−38%) |
| Shared base layers | Built into the registry | Each blob is stored once for all repositories, so images on the same base pay for it once |
| Retention + GC | This design | Old tags are removed daily; their unshared layers go at the monthly sweep |

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  --output type=image,name=registry.tom-box.stream/team/app:1.4.2,push=true,oci-mediatypes=true,compression=zstd,compression-level=9,force-compression=true .
```

- Level 9 is a sensible default; level 19 saves more but slows builds noticeably. Measure on one of your images first.
- `force-compression=true` recompresses base layers too, so they stop sharing blobs with gzip copies of the same base already stored. Switch a whole family of images at once to keep the sharing.
- Older Docker engines cannot pull zstd layers. Check `docker version` on every machine that pulls (Jetson devices included) and test one pull before switching.
- Filesystem compression (btrfs or ZFS) on `~/registry/data` gains little, because layers are already compressed.
- The image page shows each layer's compression (from its media type) and the overview shows stored size per repository, so the effect is visible in the hub.

## Security

The hub puts a new login form on the internet, and its API reaches the registry from inside Docker, past the `/v2` rate limits and the `registry-auth` jail. So it gets its own limits on top of everything the guide set up.

**Login flow**

1. **Password:** the browser posts `{username, password}` to `/api/auth/login`, and the API calls `GET http://registry:5000/v2/` with them. `200` means the registry accepted them (it does the bcrypt check); `401` means wrong credentials. From phase 8 the registry uses token auth and no longer reads htpasswd, so `hub-api` compares the password with the account's bcrypt hash in htpasswd itself.
2. **Passkey:** the browser signs a fresh challenge with the device's passkey after a fingerprint, face or PIN check; the API verifies the signature and checks that the account still exists in htpasswd.
   - **System accounts never sign in.** A sign-in as `hub-bot`, or as any System account, answers `403 system_account` before the password is checked, so a right and a wrong password get the same answer. Passkey sign-in refuses them the same way. A session whose username is a System account counts as no session, so adding a passkey and `/api/auth/confirm` answer `401 not_signed_in`. A machine can't pass multi-factor authentication, its secret lives in CI settings and scripts, and it needs nothing the hub's screens do.
   - **Multi-factor authentication** (phase 8): when the account has it on, a right password opens a pending sign-in, and the session starts only after the second step (Multi-factor authentication, below). A passkey sign-in already counts as two factors.
3. On success the API stores a session row `{id, username, createdAt, expiresAt, passwordAt}` in SQLite and sets a `__Host-session` cookie holding only the random ID. The password is never kept, and neither is an admin flag: admin rights are read from HUB\_ADMINS on every request.
4. Every later registry call uses `hub-bot`. Deletes are written to `activity` as hub rows with the signed-in user; the registry's own delete events name `hub-bot` and are dropped on arrival, so each delete shows once, under the person who made it.

| Risk | Control |
| --- | --- |
| Password guessing through the hub | Cloudflare rate-limiting rule on the two sign-in paths; Caddy `hub_login` zone (10 per minute per visitor); Ktor `RateLimit` (5 per minute per visitor address and username, the address from the `X-Real-IP` header Caddy sets; shared by sign-in, `/api/auth/confirm` and `/api/auth/password`); the fifth wrong password sent through `/api/auth/confirm` or `/api/auth/password` ends that session, so a stolen session can't guess its way to the registry password; fail2ban `hub-auth` (5 failures), banning at Cloudflare. From phase 8, the MFA endpoints share the same 5-a-minute limit and the fifth wrong code ends the pending sign-in; `docker login` guesses at `/token` meet Ktor's `registry-token` limiter (30 failures a minute per address) and the `registry-auth` jail |
| A stolen password | From phase 8, multi-factor authentication (required for admins) stops it opening the hub, and the token server refuses that account's password for `docker login`. Recovery codes are stored as SHA-256 hashes; authenticator secrets are encrypted with `MFA_ENCRYPT_KEY` |
| A leaked access token or System account secret | Each is scoped (read, or read and write; System accounts to repository patterns), can expire, is revoked in one click, and is stored only as a SHA-256 hash. The table shows a token's name, never any part of it. Last used time and address show which machine used it |
| A forged registry token | Only `hub-api` holds the ES256 signing key (`token.key`, mode 600, mounted read-only); tokens live 5 minutes; `delete` and `registry:catalog:*` are only ever granted to `hub-bot` |
| A System account opening the hub | Refused at sign-in and passkey sign-in with `403 system_account`; any session it holds is treated as none, so confirm and adding a passkey answer `401 not_signed_in` |
| A script in a README image | Images are checked by their first bytes (PNG, JPEG, GIF, WebP only; SVG refused) and served with `nosniff` and `Content-Security-Policy: default-src 'none'; sandbox` |
| A script in a README's HTML or diagram | The HTML passes `rehype-sanitize` with GitHub's rules, less the `name` attribute, which could shadow the page's own objects. Mermaid runs in strict mode, and its drawing is shown as an `<img>` with a `data:` address, where a browser runs no script and loads nothing. The CSP allows no inline script either way |
| A README image that watches its readers | Images load from the hub and three named sites only, none of which lets a README's author see who opened it. Those sites see a reader's address, but not the page: `Referrer-Policy: same-origin` |
| Secrets in an image's environment | The Image page masks values whose names look secret. That only stops shoulder-surfing, since anyone who can pull the image can read its config; Trivy's config secret scanner (phase 10) is the safeguard |
| Stolen or replayed session | `__Host-session` cookie (`HttpOnly`, `Secure`, `SameSite=Strict`, `Path=/`) holding a random 256-bit ID; the session row lives in SQLite with an 8-hour absolute lifetime |
| A removed user keeps a session | Removing an account in the hub deletes its sessions and passkeys at once; passkey sign-in also re-checks htpasswd |
| Cross-site requests | `SameSite=Strict`, plus the API rejects any non-GET request whose `Origin` is not `HUB_ORIGIN` (`https://hub.tom-box.stream`), except on `/api/registry/token`, which reads no cookie and serves only `GET` |
| Script injection | React escaping; READMEs rendered as Markdown with sanitized HTML; nonce-based CSP set in Next.js `proxy.ts`: `default-src 'self'; script-src 'self' 'nonce-…'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https://img.shields.io https://github.com https://raw.githubusercontent.com; frame-ancestors 'none'` |
| Deleting someone else's image | Every `DELETE` checks `HUB_ADMINS` and the tag's owner on the server; the UI hides what you cannot delete. Caddy refuses `DELETE` on `registry.tom-box.stream`, so `crane` and `regctl` cannot go around the hub |
| `hub-api` can write htpasswd | Only admins reach the account endpoints; passwords are generated server-side (24 characters, bcrypt cost 12); the file is replaced atomically; every change is audited |
| Bypassing Cloudflare | The hub has no public listener: Caddy's 8088 is reachable only on `tunnel`, where `cloudflared` is the only client |
| Forged webhook events | Port 8081 is never proxied by Caddy, and the bearer token is compared in constant time |
| A compromised container | No Docker socket, read-only root filesystem, non-root user, `no-new-privileges`, registry data mounted read-only |
| The scanner's internet access | `trivy` publishes no port, answers only requests carrying `TRIVY_TOKEN`, holds no registry credentials, and goes out only to download its databases |
| A retention rule removing too much | New rules start in Preview; Live runs stop after 100 removals per repository and only untag, so nothing is lost until the next GC sweep |
| Leaked secrets | `.env` and `trivy.env` are `chmod 600` and never logged; only `hub-api` sees the `hub-bot` password; the fail2ban Cloudflare token is limited to Zone Firewall Services. From phase 8 `hub-bot` has no password at all, and `MFA_ENCRYPT_KEY` and `token.key` (mode 600, mounted read-only) are seen only by `hub-api` |
| A leaked `hub-bot` password (until phase 8) | Pulls by `hub-bot` that the hub didn't make are kept and flagged **Unexpected** in Activity; an outside client can't pass as `hub-api`, because Caddy sets `X-Forwarded-For` to its real address |

## Passkey sign-in

Passkeys are part of v1 (phase 6). `hub.tom-box.stream` is HTTPS at Cloudflare's edge, which is all WebAuthn needs, and passkeys unlock with Windows Hello, Touch ID or a phone's fingerprint, and are kept by the device's passkey provider (Google Password Manager, iCloud Keychain, Samsung Pass or a password manager). They cover the web UI only; `docker` and `crane` keep using registry passwords.

**How it works**

1. **Enroll.** When a user adds a passkey, the hub first checks for a password sign-in or a confirmation within the last 5 minutes. If neither is recent, the user confirms with an existing passkey or their password. The browser then asks for a fingerprint, face or PIN, and `hub-api` stores the credential ID and public key.
2. **Sign in.** "Sign in with a passkey" (or passkey autofill on the username field) triggers the same prompt; `hub-api` verifies the signature and creates the usual session.
3. **Stay tied to htpasswd.** Each passkey sign-in checks that the username still exists in the htpasswd file `hub-api` manages, so an account removed outside the hub is locked out too.

| Piece | Choice |
| --- | --- |
| Server library | Yubico `java-webauthn-server` 2.10.1 (`com.yubico:webauthn-server-core`); `hub-api` implements its `CredentialRepository` over SQLite |
| Browser helper | `@simplewebauthn/browser` 14 (`startRegistration`, `startAuthentication`) |
| Relying party ID | `hub.tom-box.stream`, the host of `HUB_ORIGIN`; signatures must come from `HUB_ORIGIN` itself. Passkeys are bound to this name, so changing the hostname means enrolling again |
| Ceremony settings | Discoverable credentials (no username to type), user verification required (biometric or PIN every time), attestation `none` |
| Challenges | 32 random bytes, held in hub-api's memory for 5 minutes, single use; a restart only cancels sign-ins and enrollments in progress, so challenges never go into SQLite |
| User handle | The username's UTF-8 bytes. A discoverable passkey returns it at sign-in, and the hub reads the account from it; the authenticator already shows the username as the passkey's name, so it reveals nothing more |
| Storage | New table `passkeys`: `credential_id`, `username`, `public_key`, `sign_count`, `transports`, `aaguid`, `backed_up`, `nickname`, `created_at`, `last_used_at` |
| API | `POST /api/auth/passkey/register/options` and `/register` (signed in; `/register` answers `201 {id, nickname}`); `POST /api/auth/passkey/login/options` and `/login` (anyone); `GET /api/auth/passkeys`, `PATCH /api/auth/passkeys/{id}` to rename and `DELETE /api/auth/passkeys/{id}` (own passkeys) |
| UI | A passkey button on the login page; a new Account tab in Settings (every user) listing passkeys with device name, created and last used, plus add, rename and remove |
| Abuse limits | The `hub_login` Caddy zone and the `hub-auth` fail2ban filter widen to `/api/auth/(login\|passkey/login)` |

| Device | Unlocks with |
| --- | --- |
| Windows 10/11 (Chrome, Edge, Firefox) | Windows Hello: fingerprint, face or PIN |
| macOS (Safari, Chrome) | Touch ID; synced through iCloud Keychain |
| Android (Chrome, Samsung Internet) | Fingerprint, face or screen lock. The passkey is saved to the phone's passkey provider: Google Password Manager by default, or Samsung Pass on Galaxy phones (One UI 6 or later) when the person picks it |
| iPhone, iPad | Face ID or Touch ID; synced through iCloud Keychain |
| Linux desktop | No built-in biometric prompt: scan a QR code with your phone, or use a security key |
| Security key (for example YubiKey) | PIN and touch, or fingerprint on Bio models |

- Biometric data never leaves the device; the server stores only a public key.
- Password sign-in stays, for enrollment and recovery; passkeys do not replace the registry account.
- From phase 8 a passkey is also a second step after the password (Multi-factor authentication), and signing in with a passkey from the start counts as two factors.
- System accounts can't sign in with a passkey (`403 system_account`), and with no session they can't add one.
- **Samsung Pass and other providers.** On Android 14 and later a passkey can be saved to Samsung Pass or a password manager instead of Google Password Manager. The hub treats them all the same: each is a standard passkey, checked the same way. A passkey works only where its provider is, so someone who moves from a Galaxy phone to another brand signs in with their password and adds a new one. The Account tab pre-fills a new passkey's name from its provider when the browser reports one (the `aaguid`; Samsung Pass is `53414d53-554e-4700-0000-000000000000`), otherwise from the browser and OS. `/register` returns that name, and **Save** on the name step sends the edited one with `PATCH /api/auth/passkeys/{id}`.
- **Nicknames.** hub-api knows four providers by `aaguid`: Samsung Pass (`53414d53-554e-4700-0000-000000000000`), Google Password Manager (`ea9b8d66-4d01-1d21-3ce4-b6b48cb575d4`), iCloud Keychain (`fbfc3007-154e-4ecc-8c0b-6e020557d7bd`) and Windows Hello (`08987058-cadc-4b81-b6e1-30de50dcbe96`, `9ddd1817-af5a-4672-a2b9-3e3dd95000a9`, `6028b017-b1d4-4c02-b4b3-afcdafc96bb2`). Any other passkey is named "{browser} on {OS}" from the enrollment request's user agent (Chrome on Windows), or "Passkey" when either is unknown. The name is stored in English, as data. The name step renames it, and so does each row's rename button, at any time. The same four providers are the passkey's `provider` in `GET /api/auth/passkeys`, by a short name (Samsung Pass, Google, iCloud, Windows Hello), looked up from the stored `aaguid` on each read, never stored, so a rename leaves it alone. A backed-up passkey's badge reads "Synced with {provider}" ("Synced with iCloud"), or "Synced" when the provider is unknown (a password manager the hub doesn't list).
- Built in phase 6 together with account management: a table, the seven endpoints above plus the password confirm, the Account page and the login button.

## Multi-factor authentication

Phase 8. After the password, the hub asks for a second factor: a code from an authenticator app, a passkey, or a recovery code. A stolen password alone no longer opens the hub, and with the token server (next section) it no longer works for `docker login` either.

| Factor | Details |
| --- | --- |
| Authenticator app (TOTP) | RFC 6238, SHA-1, 6 digits, 30 seconds, one step of drift either way. The step last used is stored, so a code can't be replayed. Setup shows a QR code (`otpauth://totp/Thomas'%20Hub:{user}?secret=…&issuer=Thomas'%20Hub`) and the secret as text, and turns on only after a first right code. Until then the new secret is only in `hub-api`'s memory, so an unfinished setup changes nothing. Setting it up again replaces the app and keeps the recovery codes. The secret is stored encrypted with AES-256-GCM under `MFA_ENCRYPT_KEY` |
| Passkey as the second step | Any of the account's passkeys, asked for by credential ID after the password (non-discoverable, user verification required). A sign-in with a passkey from the start (discoverable, user verification required) already counts as two factors and skips the second step |
| Recovery codes | 10 codes of 10 characters (`xxxxx-xxxxx`, Crockford base32), in lowercase, shown once, stored as SHA-256 hashes of the code as shown, each single use. At sign-in a code works in any case, with or without its hyphen. **Generate new codes** replaces the whole set. They are made automatically the first time someone turns multi-factor authentication on |

**Who.** An account has multi-factor authentication when it has an authenticator app or at least one passkey, plus a set of recovery codes, used or not: using the last code doesn't turn it off. Removing the last factor, app or passkey, removes the codes too. For an admin with multi-factor authentication on, that removal is refused (`403 mfa_required`).

- **Admins** (`HUB_ADMINS`) must have it.
- **Members** turn it on and off with a switch in Settings › Sign-in.
- The phase 8 migration deletes every session, so everyone signs in again after the deploy, and no admin keeps a session from before it that skips the setup.
- `thomas` already has passkeys, so his first sign-in after the phase 8 deploy only asks him to save recovery codes.

**Flow**

1. `POST /api/auth/login` with the right password:
   - **Multi-factor authentication off:** `204` and a session, as before.
   - **On:** `200 {next: "mfa", methods: [...]}`, listing only the factors the account has (`totp`, `passkey`, and `recovery` while an unused code is left) with the default method first, and a short-lived `__Host-mfa` cookie. The cookie names a pending sign-in held in `hub-api`'s memory for 5 minutes and used once, like passkey challenges; a restart only cancels sign-ins in progress.
2. `POST /api/auth/mfa/totp {code}`, `POST /api/auth/mfa/recovery {code}`, or `POST /api/auth/mfa/passkey/options` then `POST /api/auth/mfa/passkey` → `204` and the session, whose `password_at` is the time of this second step.
   - A wrong code answers `401 mfa_failed`, and the fifth ends the pending sign-in.
   - These endpoints share the sign-in rate limit (5 a minute per visitor address and username).
3. **An admin without multi-factor authentication** gets a session marked `mfa_setup`, after a password or a passkey alike. Every endpoint except `me`, logout and the setup endpoints answers `403 mfa_setup_required`. The setup endpoints are the ones Settings › Sign-in calls: `/api/auth/mfa…`, `/api/auth/confirm`, `/api/auth/passkey/register…` and `/api/auth/passkeys…`. The mark stops counting as soon as multi-factor authentication is on, so the same session then opens the whole hub. `GET /api/auth/me` says `mfaSetupRequired: true`, so the shell sends them to the setup screen (`TwoStepRequired`).
4. A used recovery code writes an `mfa_recovery_used` hub row. Settings › Sign-in then shows how many codes are left and warns at 3 or fewer.

**Settings › Sign-in** (a new tab for everyone; Account keeps the password)

- An on/off summary at the top, with a switch for a member and "Required for admins" for an admin.
- The **Passkeys** card, moved here from Account.
- An **Authenticator app** card: set up, or remove.
- A **Default method** card, only while the account has both an authenticator app and a passkey: the one the second step opens on. It starts as the app. The other one and a recovery code stay a button away. The choice is kept with the app, so removing the app, turning multi-factor authentication off or a reset drops it.
- A **Recovery codes** card: how many are left, and **Generate new codes**.
- Every change needs you to confirm it's you within 5 minutes (the `password_at` rule), with your passkey or your password, in the same step as **Add passkey**. The default method is the exception: it adds and removes no factor.
- **Turning it on:** the switch takes the shortest way. With a passkey it makes the recovery codes; without one it opens the authenticator app's setup, which ends on the codes. It shows on once `hub-api` says so, and a cancelled setup leaves it off. **Set up** on the Authenticator app card and **Generate new codes** turn it on too, as before.
- **Turning it off:** a member can, with the switch, after a confirmation; an admin can't. It removes the authenticator app and the recovery codes, and passkeys stay as sign-in passkeys.

**Resetting someone's multi-factor authentication.** An admin can do it from Users, for someone who lost their device and their codes: **Reset multi-factor authentication** removes their authenticator app and recovery codes, ends their sessions and, with a checkbox that is on by default, removes their passkeys. It is written to `activity` as `reset_mfa`.

## Registry tokens and access tokens

Phase 8. The registry moves from `auth: htpasswd` to `auth: token`, with `hub-api` as its token server, the way GHCR and GitLab work. `docker`'s CLI opens a browser for sign-in only with Docker Hub; any other registry gets a username and a password, so a second factor for the CLI has to come from tokens. htpasswd stays the list of people and their bcrypt hashes, but only `hub-api` reads it now.

**Token endpoint.** `GET /api/registry/token?service=&scope=repository:team/app:pull,push`, reached by Docker clients as `https://registry.tom-box.stream/token` (Caddyfile, step 5). It takes Basic credentials and answers `{token, access_token, expires_in: 300, issued_at}`. The token is an ES256 JWT carrying `sub` (the account), `aud` (the service), `iss` (`thomas-hub`) and `access`, with the certificate at `TOKEN_CERT_PATH` in its `x5c` header. `registry:3` checks `x5c` before `kid`, and 3.0.0 works out a P-256 key's `kid` from the curve instead of the key, so the certificate is what works on every 3.x.

| Secret sent as the password | Accepted when | Grants |
| --- | --- | --- |
| The account's password | The account doesn't have multi-factor authentication | `pull` and `push` on every repository, as before |
| A personal access token (`thub_…`) | It belongs to that account, hasn't expired and hasn't been revoked | Read: `pull`. Read and write: `pull` and `push` |
| A System account secret (`thub_sys_…`) | It is that System account's current secret | What its scopes cover |

- **With multi-factor authentication on**, the password is refused with `401` and `{"errors":[{"code":"UNAUTHORIZED","message":"Multi-factor authentication is on. Use an access token from hub.tom-box.stream"}]}`, which `docker login` prints.
- A scope the secret doesn't cover is left out of the token, as the token spec says, so the registry answers `401` or `403`.
- `delete` and `registry:catalog:*` are only ever granted to `hub-bot`, whose tokens `hub-api` signs for itself: its `RegistryClient` mints one per request scope (pull, catalog, delete) with no HTTP round trip.
- **Speed.** bcrypt at cost 12 takes about 250 ms. A verified Basic credential is cached in memory for 5 minutes by its SHA-256, so one push's handful of token requests checks the password once. Tokens and System secrets are random 256-bit values looked up by SHA-256, fast with no cache. A password changed in the hub still works for `docker login` until its cache entry ends.
- **Only `GET`.** Docker's containerd image store asks with an OAuth `POST` first, and goes back to `GET` with Basic auth only after a `400`, `401`, `404` or `405`. The `Origin` check leaves this path out, so the `POST` gets `405`: a `403` would stop every pull and push with a login.
- **Failures** answer `401`. `hub-api`'s `registry-token` limit allows 30 failures a minute per address and answers the next with `429` (`TOOMANYREQUESTS`) in the same shape. It is a counter of its own, since Ktor's RateLimit counts every request. The `registry-auth` fail2ban jail counts the `401`s (Caddyfile, step 5).
- **Inside the hub.** Trivy gets a minted pull token for exactly the repository it checks (`--registry-token`), in place of `TRIVY_USERNAME` and `TRIVY_PASSWORD`. Health's `GET /v2/` uses a minted token too. Webhook events name the token's `sub` as `actor.name`, so ownership, pull counts, the Pulls by `hub-bot` rules and Activity are unchanged.

**Personal access tokens.** Everyone has a Settings › Access tokens tab (`/settings/tokens`).

- **A token:** a name (1–64 characters, unique per account), an access level (**Read** = pull, **Read and write** = pull and push) and an expiry (30, 90 or 365 days, a day you pick up to a year ahead, or none; 90 by default). A picked day is sent as its whole days from today, so the token expires on that day at the time it was made, as the others do. The days are counted when you press **Create**, and are at least 1: a day that has become today by then, with the dialog left open over midnight, makes the token expire a day from now.
- **Format:** `thub_` followed by 40 base62 characters. It is shown once and stored as a SHA-256 hash.
- **Last used:** the time and address of its last token request are recorded.
- **Revoking** a token deletes it at once.
- **Expired tokens** are refused, and stay listed until revoked, so it's clear which machine stopped working.
- **Creating one** needs you to confirm it's you within 5 minutes, with a passkey or your password (`403 password_required` otherwise). The name is checked first, so a name error shows before the confirm step.
- **Account changes:** removing an account removes its tokens. Resetting its password removes them too, unless the admin unticks that box.

**Cutover** (runbook, phase 8):

1. Make the signing key pair: `hub-api` reads it at startup.
2. Deploy the `hub-api` that serves `/api/registry/token` while the registry still reads htpasswd. Until the switch in step 5 the registry doesn't trust `hub-api`'s own tokens either, so the hub says **Offline** and shows its last sync, with no "Showing data from" alert since no sync has finished after the restart, and deletes answer `503`; pushes and pulls with passwords still work.
3. Check a token by hand with `curl`, and that a `POST` to `/token` answers `405`.
4. Make one access token per machine logged in as an admin (the workstation's `push-images`, the Jetson devices, anything else; read-only for machines that only pull), and keep each one for its machine. The registry accepts tokens only after the switch, so each machine logs in with its token right after step 5. Admins must use multi-factor authentication, so their passwords stop working for `docker` at the switch. The tokens' Last used column shows when every machine has moved.
5. Switch `config.yml` to `auth: token` and restart the registry.
6. `docker login` and push with a password from an account without multi-factor authentication, then with a token.
7. Check that events still reach Activity.

Rollback is both images' earlier tags and the `htpasswd:` block put back (step 3).

## Backend

One Ktor service with no DI framework: `Main.kt` builds every object by constructor in about 40 lines, so the whole wiring is visible in one file. The registry is the source of truth; SQLite is a read model the indexer keeps in step.

### Stack

| Concern | Choice |
| --- | --- |
| Language and runtime | Kotlin 2.4.21 on JDK 21 (Eclipse Temurin, arm64) |
| HTTP server | Ktor 3.6 on Netty: ContentNegotiation (kotlinx.serialization), StatusPages, Sessions, Auth, RateLimit, XForwardedHeaders, CallLogging. From `0.7.2`, `enableHttp2` and `enableH2c` on the `:8080` engine, so Caddy talks HTTP/2 cleartext to it; the `:8081` webhook engine stays HTTP/1.1 |
| Registry client | Ktor client (CIO) with `HttpTimeout` |
| Database | SQLite (`org.xerial:sqlite-jdbc` 3.53) through Exposed 1.6 DSL |
| Password hashing | `org.springframework.security:spring-security-crypto` 7.1.2, writing `$2y$` hashes at cost 12: the format `htpasswd -B` writes and `registry:3` reads |
| Migrations | Numbered SQL files in `resources/db/migration`, applied at startup by a \~40-line runner and a `schema_version` table |
| Caching | None beyond SQLite: digests are immutable, so the `images` table is the cache |
| Tests | JUnit 5, Ktor `testApplication`, `MockEngine` for registry responses, the OkHttp client engine for the h2c test; one Testcontainers test against a real `registry:3`; route tests save each response they assert on as `contract/<route>.json`, the shapes hub-web's fixtures are checked against |
| Build | Gradle Kotlin DSL with a version catalog; Ktor plugin `buildFatJar`, whose jar keeps only the native libraries it can load: sqlite-jdbc's for the image (arm64 Alpine) and for a run on the workstation (x86-64 Linux), and none of Netty's HTTP/3 ones; ktlint through kotlinter |
| Image | `alpine:3.22` with a `jlink` runtime of the eight JDK modules hub-api loads, linked from `eclipse-temurin:21-jdk-alpine`, with Alpine's newest fixes installed at each build; uid 10001, `-Xmx256m` with the serial collector, and `-Dorg.sqlite.tmpdir=/native` (see 4. compose.yaml). About 85 MB compressed, against 174 MB on `eclipse-temurin:21-jre` |

### Layout

```text
hub-api/
├── build.gradle.kts
├── gradle/libs.versions.toml
└── src/
    ├── main/kotlin/hub/
    │   ├── Main.kt          # read config, wire objects, start both ports
    │   ├── Config.kt        # typed settings from env, fails fast on missing values
    │   ├── Workers.kt       # the supervisor scope, and the repeat and nightly loops for background workers
    │   ├── Leader.kt        # runs the background work on one replica at a time
    │   ├── SharedLock.kt    # a lock that all replicas share, on a file
    │   ├── http/            # plugins, error mapping, Origin check, the :8080 engine's settings
    │   ├── auth/            # password and passkey sign-in, sessions, ownership policy, multi-factor authentication (phase 8)
    │   ├── accounts/        # htpasswd reader/writer, account endpoints, System accounts (phase 8)
    │   ├── readme/          # repository README and its images
    │   ├── tokens/          # registry token server and personal access tokens (phase 8)
    │   ├── registry/        # RegistryClient, media types, manifest parsing
    │   ├── sync/            # Indexer: full sync, per-repo sync, event queue
    │   ├── catalog/         # repository and image queries + routes
    │   ├── deletion/        # delete use cases, ownership checks, audit log
    │   ├── retention/       # rules, daily runner, preview
    │   ├── scanning/        # scan queue, Trivy subprocess, findings
    │   ├── events/          # webhook receiver (port 8081), activity queries
    │   ├── system/          # health, storage, GC status
    │   └── db/              # connection, tables, migration runner
    ├── main/resources/db/migration/registry_v1.sql
    └── test/kotlin/hub/
```

Each feature folder holds its routes, a service and its DTOs. Routes only translate HTTP; services hold the logic and are tested without a server.

### Three replicas

From `1.1.0`, three `hub-api` and three `hub-web` containers run on the instance. When one stops, the others answer while Docker restarts it. It is still one host with one database, so it doesn't outlive the instance, and a deploy still takes all three down for a few seconds.

- **`hub-web` keeps nothing in memory that matters.** Any replica answers any request.
- **One `hub-api` leads.** The leader holds a lock on `/data/leader.lock`. It alone runs the full sync, the nightly jobs and the checks, and it alone opens port 8081. The registry tries each address of the name `hub-api` in turn, so its events reach the leader. When the leader stops, the kernel frees the lock, and another replica leads within a second: it does what a start does, a full sync first and then the checks that were interrupted or missed.
- **Work that any replica can be asked for** takes a lock too, one file for each kind: syncs and cleanup runs (`/data/index.lock`), deletes (`/data/deletions.lock`) and changes to htpasswd (`/auth/.htpasswd.lock`). A replica asks for a lock every 100 ms and never waits for it inside the kernel. Linux counts such locks per process, so it would take two replicas that wait for each other's unrelated jobs for a deadlock, and refuse one.
- **Writes wait for each other in SQLite.** A write takes the database's write lock when it begins (`BEGIN IMMEDIATE`), so what it read can't change before it writes. A read never takes that lock, and can't write. Migrations run in one write, so one replica applies them and the others find them done.
- **What the last full sync found,** its time and `stale`, is in the `sync_state` table, so all replicas say the same.
- **In one replica's memory:** pending sign-ins, passkey challenges, an unfinished authenticator setup, the sign-in and token limits, and the 5-minute password cache. Caddy keeps one address on one replica for these paths. If that replica stops in the middle of a sign-in, the person starts again.

### Talking to the registry

The client is a thin, readable wrapper over the Distribution API. A sketch of its surface:

```kotlin
class RegistryClient(private val http: HttpClient, private val base: String) {
    suspend fun repositories(): List<String> = paged("/v2/_catalog?n=100") { it.repositories }
    suspend fun tags(repo: String): List<String> = paged("/v2/$repo/tags/list?n=100") { it.tags.orEmpty() }

    /** HEAD is cheap and returns the digest without the body. */
    suspend fun digestOf(repo: String, tag: String): Digest? =
        http.head("$base/v2/$repo/manifests/$tag") { header(Accept, MediaTypes.MANIFESTS) }
            .takeIf { it.status == HttpStatusCode.OK }
            ?.headers?.get("Docker-Content-Digest")?.let(::Digest)

    suspend fun manifest(repo: String, digest: Digest): Manifest = get("/v2/$repo/manifests/$digest")
    suspend fun config(repo: String, digest: Digest): ImageConfig = get("/v2/$repo/blobs/$digest")
    suspend fun untag(repo: String, tag: String) = delete("/v2/$repo/manifests/$tag")
    suspend fun deleteManifest(repo: String, digest: Digest) = delete("/v2/$repo/manifests/$digest")
}
```

- Every manifest request sends all four types in `Accept`: OCI index, OCI manifest, Docker manifest list, Docker v2 manifest.
- `paged` follows the `Link: <…>; rel="next"` header until the list ends.
- At most 8 registry requests run at once (a coroutine `Semaphore`).
- Every request sends `User-Agent: thomas-hub/<version>`, which the rules for pulls by `hub-bot` rely on.
- `<version>` is the Gradle project's `version`, set to the tag being built. The build writes it into a `version.txt` resource, and `Main.kt` reads it at startup.
- Each request times out after 10 seconds. A timeout, a refused connection or a `5xx` answer all mean the registry is unreachable: the client throws, and the API answers `503 registry_unavailable`.
- Up to `0.7.x`, a `401` to one of `hub-bot`'s own list requests (the catalog, a repository's tags) means `REGISTRY_PASSWORD` is wrong. The client throws an error that says so, and the sync that asked fails with that line in the log.
- **From phase 8** the client sends no password: for each request it signs a 5-minute `hub-bot` token for exactly the scope it needs (pull, `registry:catalog:*` or delete), with the key at `TOKEN_KEY_PATH` (Registry tokens and access tokens). A `401` then means the registry doesn't trust the key. It counts as an unreachable registry, for every request: reads say `stale: true`, deletes answer `503 registry_unavailable`, health says `down`, and the full sync's warning in the log names the cause: "the registry doesn't trust hub-api's token: check auth/token.pem".

### How the index stays current

1. **Full sync** at startup and every 15 minutes: list repositories, list each repository's tags, `HEAD` each tag for its digest.
2. Only digests not yet in `images` are fetched: the manifest, each platform manifest of an index, and each config blob. A full sync of 50 repositories × 20 tags is about 1,000 `HEAD`s on the internal network, a few seconds.
3. Each repository's tag rows are replaced in one transaction; a repository that disappeared loses its tag rows, and with them its place in the hub. A tag that stays keeps its first-seen time, owner and pull count. A tag whose digest changed with no push event in between is first seen again: its first-seen time becomes the sync's time and it has no owner, since nobody knows who pushed it.
4. **Webhooks** in between: a `push` or `delete` event queues that repository for a single-repo sync (debounced 2 seconds). A `push` also records `pushed_at` and `pushed_by` on the tag, and in `repo_images` on the image the first time its digest is pushed to that repository. A push event with no tag, which is how each platform manifest of a multi-arch push arrives, is dropped: the tagged push of its index follows. Events and syncs never overlap. Each event, each repository sync and each full sync is one job on one queue in `hub-api`'s memory, and one job runs at a time, in the order they arrived. The receiver answers `200` as soon as an envelope's events are queued. Events still queued at a restart are lost, and the startup full sync repairs the tags. A delete made in the hub also removes the tag rows it took away, in the transaction that writes its `activity` row, so the next read shows it at once; the repository sync that its `hub-bot` delete event queues tidies `repo_images`.
5. When the registry is unreachable (a GC sweep answers `502` for a few seconds), reads keep working from SQLite with `stale: true`, and deletes return `503`. `lastSyncAt` is the start time of the last full sync that finished. It is kept in `sync_state`, so it is empty only until the first full sync ends.

### Pulls by `hub-bot`

The hub pulls manifests as `hub-bot` all day: a full sync `HEAD`s every tag, and every security check fetches a platform manifest. These expected pulls are dropped when their event arrives, so they never reach pull counts or Activity. A `hub-bot` pull that breaks any rule below is exotic: someone is using `hub-bot`'s password, or the hub is pulling something it shouldn't. It is stored as an ordinary pull, with `unexpected` set to the first rule it broke.

| Rule | Expected when | If broken |
| --- | --- | --- |
| Source | `request.addr`, with any port removed, is inside the `backend` network, whose IPv4 range `hub-api` reads from `BACKEND_SUBNET`. The registry reports a direct connection as `ip:port` and a request through Caddy by the bare address in `X-Forwarded-For`. Caddy replaces any `X-Forwarded-For` a client sends, so no outside client can claim an inside address | `address` |
| Client | The user agent is exactly `thomas-hub/<version>` (`hub-api`'s own) or `trivy/<version>`, the Trivy client bundled in the `hub-api` image, whose version `hub-api` reads from `trivy --version` at startup. Trivy 0.77.0 sends `trivy/0.77.0` and nothing after it | `client` |
| Request | `hub-api` asks for a tag or digest with `HEAD`, or for a digest with `GET`; a security check sends exactly one `GET` for the platform digest, with no tag | `request` |
| Timing | A Trivy pull falls inside a check of that digest, from `scans.started_at` to `scanned_at` plus one minute for event delay. A check that was interrupted and waits for its second try is still open | `timing` |

- Exotic pulls count toward pull counts like any other pull.
- In Activity, admins see them by `hub-bot` with an **Unexpected** badge and the reason in a tooltip. Members see the pull without a name, as with every pull.
- Tested with Trivy 0.76.1, `registry:3` (distribution 3.1.2) and Caddy 2.11.7: a check made one `GET` pull as `hub-bot` with the user agent `trivy/0.76.1`; `hub-api`'s `HEAD`s show up as pull events too; and a forged `X-Forwarded-For` sent through Caddy reached the registry as the client's real address. If a later Trivy changes its user agent, phase 10's check catches it, because checks would start showing as Unexpected.

### Counting pulls

A client looks a tag up with `HEAD`, and downloads manifests with `GET`, by tag or by digest. One `docker pull` of an image the machine doesn't have sends a lookup of the tag, then downloads the index and the platform manifest by digest. `hub-api` counts them as one pull, which adds exactly 1 to one count and writes one Activity row.

- **A lookup is not a pull.** A `HEAD` writes no row and moves no count: it is how `docker push` asks whether a tag exists, and how `docker pull` finds an image up to date. `hub-api` remembers the tag for 30 seconds. The exception is a `hub-bot` lookup that breaks a rule: it counts at once, so a leaked password always shows.
- **A pull starts** at a `GET` that names a tag, or at the first `GET` by digest that reaches the image of a tag looked up in the last 30 seconds, from the same source address and user agent, in the same repository. It counts for the tag looked up last. Later events by digest join it the same way: the tag's digest, its index or a platform manifest inside it.
- **A pull by digest** starts at a `GET` by digest that follows no lookup and joins no pull, such as the Image page's copied command; later digest events for the same image join it the same way. A platform manifest pulled on its own counts toward the index that holds it.
- **Counts.** A pull adds 1 to the tag's `pull_count`, or, for a pull by digest, to the image's `pull_count` in `repo_images`. A tag row shows its own count; the Image page adds this repository's tag counts on the digest to its pulls by digest; a repository adds all its tags' counts to its pulls by digest.
- **Activity** gets one row per pull, naming the tag, or for a pull by digest the image's digest (the index's, for a multi-arch image).
- Open pulls live in `hub-api`'s memory for their 30 seconds, so a restart can count one pull twice. Expected `hub-bot` pulls are dropped before any of this; exotic ones count like any other pull.
- The 30 seconds are counted on the events' own timestamps, from the lookup and then from the pull's first `GET`, so a queue that waits behind a full sync doesn't split a pull.
- A pull by digest of an image that no tag in the repository points at writes its Activity row and moves no count.
- A pull in the 2 seconds between a push and its repository sync can show twice in Activity. Until the sync has indexed the new image, its platform digests aren't known, so each starts a pull by digest of its own: it writes a row and moves no count, as above. The counts stay right.

### Reading images

- **Size** = config + layers, compressed (what is stored and pulled). A repository counts each blob once; the overview total counts each blob once across all repositories.
- **Platforms** come from the index. Children with platform `unknown/unknown` and annotation `vnd.docker.reference.type: attestation-manifest` are build attestations: hidden from the platform chips and shown as a count. A child with no platform at all, such as a signature listed in an index, is neither shown nor checked.
- **Artifact tags** such as cosign's `sha256-<hex>.sig` are flagged and listed after normal tags. A manifest is an image when it is an index, or when every layer's media type starts with `application/vnd.oci.image.layer.` or `application/vnd.docker.image.rootfs.`; anything else is an artifact. The indexer reads a config blob only for an image, so an artifact or an attestation has no created time and no build commands.
- **Created** comes from the config blob. **Pushed** comes from events; tags pushed before the hub existed show the time the indexer first saw them, marked approximate with a `~`. The `~` carries a tooltip: "First seen by the hub. Pushed before the hub could record it."
- **Pre-hub tags, backfilled.** Every tag pushed before the hub was pushed by `thomas` (10 Dec). A one-off host script, `scripts/hub-backfill-owners`, gives them their owner and their real push time:
  - **Owner:** every `tags` and `repo_images` row with an empty `pushed_by` gets `thomas`.
  - **Push time:** `tags.pushed_at` comes from the modification time of the registry's `…/repositories/<repo>/_manifests/tags/<tag>/current/link`, which the registry writes when the tag is pushed. `repo_images.pushed_at` is the earliest such time among the digest's tags in that repository. With `pushed_at` set, the tag is no longer approximate.
  - **Running it:** `DRY_RUN=1` (the default) prints each row it would change: repository, tag, owner and time. `DRY_RUN=0` writes one `sqlite3` transaction on `hub.db` while `hub-api` is stopped. It only touches rows with an empty `pushed_by`, so a second run changes nothing (runbook Part 4).
  - **Afterwards** those images are `thomas`'s: he deletes them as their owner, and they count in his Images column. A tag can still become approximate afterwards, when its digest changes with no push event.
- **Layers** pair each layer with the matching non-empty `history` entry of the config, so the image page can show the build command behind each layer. In `manifest_blobs` the config is position 0 and the layers follow from 1. When the config's non-empty entries and the layers differ in number, the layers get no command.

### Delete rules

Checked against the Distribution v3 source (`registry/handlers/manifests.go`):

| Action | Registry call | Effect |
| --- | --- | --- |
| Remove a tag | `DELETE /v2/<repo>/manifests/<tag>` | Only that tag goes (`202`). Other tags on the same digest stay; the manifest stays until GC finds it untagged |
| Delete an image | `DELETE /v2/<repo>/manifests/<digest>` | The manifest is deleted and every tag pointing at it is removed |

- Before deleting an image, the API re-reads the tags on that digest and answers `409` if they differ from the `expectedTags` the UI showed, so nobody deletes a tag that was pushed a moment ago.
- Deleting one platform manifest inside a multi-arch index is not offered: it would break the index.
- Neither action frees disk space. The next GC sweep does; the Overview's Storage cleanup card shows when it runs.

### Who can delete

Deletion is scoped by ownership: members delete what they pushed, admins (`HUB_ADMINS`) delete anything.

| Action | Member | Admin |
| --- | --- | --- |
| Remove a tag | Tags they pushed | Any tag |
| Delete an image | Images they pushed, when they also pushed every tag still on it | Any image |
| Check now | Their own images | Any image |
| Tag cleanup rules, manual sync | No | Yes |

- Ownership comes from the registry's `push` events (`actor.name`): a tag belongs to whoever pushed it last, an image to whoever first pushed its digest to that repository. They are stored as `tags.pushed_by` and `repo_images.pushed_by`. Ownership is per repository, like the registry's manifests: if one person pushes a digest to `team/app` and another pushes the same digest to `team/app-staging`, each owns it in their own repository, and deleting it in one leaves the other alone.
- Tags and images pushed before the hub existed have no known owner until the backfill (Reading images) gives them to `thomas`. Until then, or for a tag whose digest changed with no push event, only admins can delete them, until someone pushes them again: the first push event the hub receives for an image in a repository sets its owner, also when a full sync indexed that image before the event ran. CI accounts are out of scope until v2.
- `hub-api` checks ownership on every `DELETE`, after re-reading the digest's tags from the index (a push event writes its tag row as it arrives), inside the same `409 tags_changed` guard: one lock that every delete holds from that read until its rows are written. Because Caddy refuses `DELETE` on `registry.tom-box.stream`, the hub is the only way to delete, so these rules hold for every account.

### Accounts

Admins manage registry accounts in the hub. `hub-api` edits the htpasswd file the registry already uses, and `registry:3` picks up the change on its next request because it checks the file's modification time (`registry/auth/htpasswd/access.go`). No SSH session or registry restart is needed.

| Action | Who | What happens |
| --- | --- | --- |
| Create an account | Admin | Username of 3–32 lowercase letters, digits, `-` or `_`; the hub generates a 24-character password, shows it once, and writes a bcrypt (cost 12) line |
| Reset a password | Admin for anyone; a member for themselves, with their current password | The line is rewritten and the user's other sessions end. An admin reset also removes their passkeys unless the admin unticks that box, and from phase 8 their access tokens, with a second box that is also on by default |
| Remove an account | Admin | The line, the user's sessions and their passkeys are deleted (from phase 8 also their access tokens, authenticator app and recovery codes); their images keep `pushed_by`, so afterwards only admins can delete them |
| Reset multi-factor authentication (phase 8) | Admin, for someone else | Their authenticator app and recovery codes are removed and their sessions end; their passkeys go too unless the admin unticks that box |

- `hub-api` writes a temporary file with mode 600 next to htpasswd and renames it over the original, so the registry never reads half a file.
- Your account is the bootstrap admin through `HUB_ADMINS`; accounts created in the hub are members. `hub-bot` cannot be reset or removed from the UI, and admin accounts cannot be removed.
- Every change is written to `activity` as a hub row.

**System accounts** (phase 8). Registry accounts for machines, such as CI and deploy bots. Admins create them; they push and pull over the token server and never sign in to the hub (Security › Login flow).

- **Scopes:** a list of `{pattern, access}`. `pattern` is a repository glob (`aibox/*`), and `access` is `pull` or `push` (push includes pull). A token covers only what a pattern matches. A pattern takes the characters of a repository name, lowercase letters, digits, `.`, `_`, `-` and `/`, plus `*`. A scope given twice is kept once.
- **Secret:** `thub_sys_` followed by 40 base62 characters, generated by the hub, shown once and stored as a SHA-256 hash. **Rotate secret** replaces it at once. A System account has no password and no htpasswd line: it lives only in `hub.db`.
- **Name:** the same username rules as people (3–32 lowercase letters, digits, `-` or `_`), unique across people and System accounts, and never `REGISTRY_USER`, whose htpasswd line the token cutover removes.
- **`hub-bot`** is the built-in System account. Nobody can edit, rotate or remove it (`403 protected_account`), and it has no secret, because `hub-api` signs its tokens.
- **Who:** only admins (`HUB_ADMINS`). Every System account endpoint (create, edit scopes, rotate, remove) is admin-only, like the people endpoints. Members never reach the Users page.
- **Ownership:** a push by a System account is owned by it, so only admins can delete what it pushed. Its name shows with a bot icon wherever a pusher shows (Activity, Recently pushed, the Pushed column); the UI knows the names from `me`'s `systemAccounts`, which every signed-in account reads.
- **Changes** are written to `activity` as `add_system_account`, `edit_system_account`, `rotate_system_secret` and `remove_system_account` rows, kept out of the Activity page like account rows.

### Retention rules

Rules are stored in SQLite and edited in the UI. `hub-api` runs them every day at 02:30 (Asia/Ho\_Chi\_Minh). They only untag, so the space comes back at the next monthly GC sweep, which starts at 03:00, half an hour after that night's run.

| Setting | Meaning | Default |
| --- | --- | --- |
| Keep newest | Always keep this many tags, newest push first | 10 |
| Older than | Of the rest, remove tags pushed more than this many days ago; empty means remove all of the rest | 30 days |
| Protect | Glob patterns that are never removed | `latest`, `v*` |
| Mode | Preview records what would go; Live removes it | Preview |
| Scope | One default rule for every repository, overridable per repository | Default only |

- A rule only removes tags (`DELETE /v2/<repo>/manifests/<tag>`); an image goes when the GC sweep finds it untagged.
- It never removes artifact tags (such as cosign signatures) or a repository's last tag, and stops after 100 removals per repository per run.
- Keep newest counts image tags only, protected ones included. A repository with no artifact tag always keeps its newest image tag, so a rule never empties it, even with Keep newest at 0. What's left goes oldest first.
- Tags are ranked by `pushed_at`; tags with an approximate push time use their first-seen time and are flagged in the preview.
- Every removal is written to `activity` as a `cleanup` row by `retention`, with the rule that caused it.
- A run removes what the preview lists, for the rules that are Live, as the rules stood when it started. It waits its turn on the index queue, so it never overlaps a sync or another run, and it skips a tag that was pushed again or removed after the list was made. Each removal takes the lock that every delete in the hub takes.
- If the registry fails during a run, the run stops and the next one takes the rest. A night missed while `hub-api` was down isn't made up. If the machine was paused over 02:30, one run comes late, however many nights passed.

### Vulnerability scanning

Trivy runs in client/server mode. The `trivy` container holds the vulnerability database and refreshes it in the background; `hub-api` runs the Trivy client, which pulls the image from the internal registry, analyses its packages and asks the server for matches.

1. A scan is queued when a push brings a new digest (after its sync, every platform a tag points at that was never queued), every night at 04:00 for every tagged image (the database changes daily), and when the image's owner (for their own images) or an admin (for any image in the registry) presses **Check now** on the Image page or **Refresh** in the Tags table. Refresh on a tag row queues every platform of that tag (`POST /api/scans/{name...}?tag=`); on a platform row, that platform (`?digest=`). Each tag row and platform row carries `canCheck`, true for the image's owner and for admins.
2. One scan runs at a time, once per platform manifest (attestations skipped), with a 10-minute timeout. The queue is the `scans` table, so it survives a crash or restart (see When a check is interrupted, below). An image that is waiting or running is not queued again: it keeps its place and its reason. The worker looks for the oldest one every 30 seconds.
3. `hub-api` runs the client as a subprocess. Scanning is built after the token server (phase 8), so the client gets a `hub-bot` pull token that `hub-api` signs for exactly that repository, valid for the check's 10 minutes, in `--registry-token`, and no username or password:

```bash
trivy image --server "$TRIVY_SERVER" --token "$TRIVY_TOKEN" \
  --registry-token "<minted pull token>" \
  --image-src remote --insecure --cache-dir /trivy \
  --scanners vuln,secret --image-config-scanners secret \
  --secret-config /app/trivy.yaml --timeout 660s \
  --skip-java-db-update --offline-scan \
  --skip-version-check --disable-telemetry \
  --format json --quiet registry:5000/team/app@sha256:<platform digest>
```

4. The JSON report is stored as one row per vulnerability and package copy in `scan_findings`, keyed by the package's version and path as well as its name: Trivy reports a CVE once for every copy it finds, such as npm's bundled `semver` beside an app's own, or two JARs of one library. Rows are written with `INSERT … ON CONFLICT DO NOTHING`, so an entry Trivy repeats can't fail the check. The counts per severity count each vulnerability, package and version once, matching the rows the Image page shows.

A check that fails stores one `error` code in `scans.error` instead of findings: `timeout` (the 10-minute limit), `scanner_down` (the Trivy server didn't answer), `pull_failed` (the client couldn't read the image from `registry:5000`) or `scan_error` (anything else; the client's own message goes to `hub-api`'s log, not to the API). The image page and the Security checks page show it after "Checks failed ·" as "Took too long", "Scanner wasn't running", "Couldn't read the image" or "Check stopped with an error" (the `security.*` keys in the UI copy tab).

- `--insecure` is there only because the internal hop to `registry:5000` is plain HTTP.
- `--timeout 660s` is there because Trivy stops itself after 5 minutes by default. It is a minute more than `hub-api`'s own limit, so `hub-api` ends a slow check, as `timeout`.
- **Java images:** `--skip-java-db-update` makes the client use the Java database the `trivy` container downloads every day (step 7 of the host changes), so JARs are fully identified while `hub-api` stays offline.
- **Nothing about your images leaves the host:** `--offline-scan` stops per-package lookups to Maven Central. `--skip-version-check` and `--disable-telemetry` together stop the update check and anonymous usage report the client otherwise sends to `check.trivy.dev` on every scan; either flag alone still sends the request, and the Trivy server never does. The only outbound traffic is the two database downloads from `mirror.gcr.io` or `ghcr.io`, made by `trivy`; they are the same for every Trivy user and say nothing about what you store. Cloudflare fronts inbound traffic only, so they leave from the OCI address.
- On the image's files only `vuln` runs; secret and misconfiguration scanning of the layers stays off. The image **config** gets Trivy's secret scanner (`--image-config-scanners secret`), so a secret baked into `ENV` or a label shows as a finding. Trivy reports those only with `secret` in `--scanners` as well, which would search the layers too, so `/app/trivy.yaml` in the `hub-api` image allows every path with a `/` in it: that is every file of the layers, and not the config. This is the real safeguard behind the Image page's masked values.
- **Finding details.** Each finding row also stores Trivy's `description`, the highest CVSS score and its vector (`cvss_score`, `cvss_vector`; both `null` when no source gives a score above 0), `published_at` and the patch `status` (`fixed`, `affected`, `will_not_fix`, …), and `GET /api/scans/{name...}?digest=` returns them, for the Image page's expanded finding rows. A Go binary's packages take the binary as their path, since Trivy names it only as the result's target. A secret in the config is stored with Trivy's rule as its ID, the rule's category (such as `AWS`) as the package, an empty version, and `config.json` as its path; its value is never stored.

**Security checks page.** `GET /api/scans` (admins) returns what Settings › Security checks shows:

- `scanner` is `up` or `down`, from the Trivy server's `GET /version` with a 3-second timeout. `dbUpdatedAt` is that response's `VulnerabilityDB.UpdatedAt`, `null` while the scanner is down or hasn't finished its first download.
- `images` is `{checked, total}`: `total` counts the platform manifests of tagged images (attestations skipped), and `checked` those whose last check succeeded.
- `queue` lists checks waiting or running, oldest first, as `[{ref, digest, platform, reason, requestedBy, status}]`. `ref` is the newest tag on the digest (`repo:tag`), `digest` is the platform manifest's, which **Try again** sends back, `reason` is `push`, `nightly` or `manual`, and `requestedBy` names who pressed **Check now**.
- `recent` lists the last 20 finished checks, newest first, as `[{ref, digest, platform, counts, tookMs, finishedAt, error}]`. A check that waits or runs again is in `queue` instead, and an image that no tag points at any more is in neither list. `tookMs` is `scanned_at` minus `started_at`; a failed check has `error` and no `counts`.

A check writes `reason` and `requested_by` to its `scans` row when it is queued, and `started_at` when it starts.

**When a check is interrupted.** A check is interrupted when `hub-api` stops during it (it ran out of memory, crashed or was redeployed), when the Trivy client is killed (it ends on `SIGKILL`, as the kernel's out-of-memory killer does), or when the Trivy server stops answering mid-check. Docker restarts a `hub-api` that stopped on its own (`restart: unless-stopped`), and because the queue lives in `scans`, not in memory, scanning picks up where it stopped:

- **Resume.** When a replica becomes the leader, before the queue runs, it puts every `running` check back to `queued`, keeping its `queued_at`, so it runs first. A killed client or a lost server sends the check back the same way, without a restart.
- **No crash loop.** `scans.attempts` counts how many times a check has started and resets to 0 whenever it is queued for a new reason (a push, the nightly run, **Check now**). A check interrupted on its second attempt fails instead of resuming: `scanner_down` if the server was gone, `scan_error` otherwise ("Check stopped with an error"). An image too big to scan therefore fails after two tries instead of restarting `hub-api` forever. A `timeout` is never retried, since a second run would hit the same 10 minutes.
- **Same window.** A resumed check keeps its first `started_at`, so the `timing` rule for `hub-bot` pulls covers both attempts, and Took includes the restart.
- **Scanner down.** While the Trivy server doesn't answer `GET /version`, no check starts: the queue stays Waiting, as the Security checks page draws it, retries every 30 seconds and resumes by itself when `trivy` is back.
- **Missed night.** If `hub-api` was down at 04:00, at startup it queues as `nightly` every tagged image (each platform) whose last check was queued before the latest 04:00, or that was never checked.

## API

Repository names can contain `/`, so the resource comes first and the name is a Ktor tail segment (`{name...}`): `/api/repos/team/app`. All JSON, all under `/api` on port 8080 except the webhook. **Response fields**, after the table, names every field the table leaves open.

| Method | Path | Who | Returns |
| --- | --- | --- | --- |
| `POST` | `/api/auth/login` | Anyone | `204` + session cookie; `401` wrong credentials; `429` rate limited; `403 system_account` for `hub-bot` or any System account, before the password is checked. From phase 8, an account with multi-factor authentication answers `200 {next: "mfa", methods}` and a `__Host-mfa` cookie instead of a session (Multi-factor authentication) |
| `POST` | `/api/auth/passkey/login/options`, `/api/auth/passkey/login` | Anyone | WebAuthn request options; then `204` + session cookie. `401 passkey_failed` when the response can't be verified, its challenge is unknown, used or older than 5 minutes, or its account is no longer in htpasswd; `403 system_account` for a System account. A passkey sign-in counts as two factors, so it never asks for a second step |
| `POST` | `/api/auth/logout` | Signed in | `204`; deletes the session row |
| `GET` | `/api/auth/me` | Signed in | `{username, admin, passkeyCount, registryHost}`; `registryHost` is `REGISTRY_PUBLIC_HOST`, the host in every command the UI shows. From phase 8 also `mfaSetupRequired` (`true` in an admin's session that reaches only the setup) and `twoStep` (`true` while multi-factor authentication is on), and `systemAccounts`, every System account's name, `hub-bot` (`REGISTRY_USER`) first, then the rest by name |
| `POST` | `/api/auth/mfa/totp`, `/api/auth/mfa/recovery`, `/api/auth/mfa/passkey/options`, `/api/auth/mfa/passkey` | A pending sign-in (`__Host-mfa` cookie) | Phase 8, the second step: `{code}` for the first two; WebAuthn request options for this account's passkeys, then the signed response. `204` + session cookie; `401 mfa_failed` for a wrong code or an unverifiable passkey, and the fifth ends the pending sign-in (`401 not_signed_in` after that); `429 rate_limited` past the sign-in limit |
| `GET` | `/api/auth/mfa` | Signed in | Phase 8: `{enabled, required, totpSince, passkeyCount, recoveryCodesLeft, defaultMethod}` for Settings › Sign-in |
| `PUT` | `/api/auth/mfa/default` | Signed in | Phase 8: `{method}`, `totp` or `passkey`, becomes the default method, `204`; `400 bad_request` for anything else, or for one the account doesn't have |
| `POST` | `/api/auth/mfa/totp/setup`, `/api/auth/mfa/totp/enable` | Signed in, identity confirmed with a passkey or password within 5 minutes | Phase 8: `setup` → `{secret, uri}` (a new secret, not yet active); `enable` with `{code}` → `200 {recoveryCodes}`, the 10 new codes when this turns multi-factor authentication on, else `null`; `400 mfa_failed` for a wrong code; `403 password_required` |
| `DELETE` | `/api/auth/mfa/totp` | Signed in, identity confirmed with a passkey or password within 5 minutes | Phase 8: removes the authenticator app, `204`; `403 mfa_required` when it would leave an admin without multi-factor authentication |
| `POST` | `/api/auth/mfa/recovery-codes` | Signed in, identity confirmed with a passkey or password within 5 minutes | Phase 8: `200 {recoveryCodes}`, a new set of 10 that replaces the old one |
| `DELETE` | `/api/auth/mfa` | Signed in, identity confirmed with a passkey or password within 5 minutes | Phase 8: turns multi-factor authentication off (authenticator app and codes removed, passkeys kept), `204`; `403 mfa_required` for an admin |
| `POST` | `/api/accounts/{username}/mfa-reset` | Admin | Phase 8: `{removePasskeys}` (true when left out) → `204`; removes their authenticator app and codes and ends their sessions; `403 protected_account` for your own account and System accounts; `404 not_found` |
| `GET`, `POST`, `DELETE` | `/api/tokens`, `/api/tokens/{id}` | Signed in, people only | Phase 8: your access tokens, newest first; `POST {name, scope: "read" \| "write", expiresInDays: 1–365 \| null}` → `201 {id, name, token}`, the token shown once; `400 token_name_invalid` unless 1–64 characters, `400 token_name_taken` when you already have one by that name, `403 password_required` without a passkey or password confirmation in the last 5 minutes, checked after the name; `400 bad_request` for another `scope` or `expiresInDays`; `DELETE` → `204`, another account's token `404 not_found` |
| `POST`, `PUT`, `DELETE` | `/api/system-accounts`, `/api/system-accounts/{username}`, `/api/system-accounts/{username}/secret` | Admin | Phase 8: `POST {username, description, scopes}` → `201 {username, secret}`, the secret shown once; `PUT {description, scopes}` → `204`; `POST …/secret` → `200 {username, secret}`, the old secret stops at once; `DELETE` → `204`. `400 invalid_username`, `409 username_taken` (a person or a System account holds it), `400 scope_invalid` (no scopes, or a pattern that is empty or holds anything but lowercase letters, digits, `.`, `_`, `-`, `/` and `*`), `400 bad_request` for an `access` other than `pull` or `push`, `403 protected_account` for `hub-bot`, `404 not_found`. A scope given twice is stored once |
| `GET` | `/api/registry/token?service=&scope=` | Docker clients, Basic credentials | Phase 8, reached as `https://registry.tom-box.stream/token`: `200 {token, access_token, expires_in, issued_at}` (Registry tokens and access tokens); `401` in the registry's error shape for wrong credentials, an expired or revoked token, or a password on an account with multi-factor authentication; `429` in the same shape after 30 failures in a minute from one address |
| `GET`, `PUT`, `DELETE` | `/api/readme/{name...}` | Signed in to read; admins and the repository's pushers to change | `GET` → `{markdown, updatedBy, updatedAt, canEdit}`, `markdown: null` when there is none, `404 not_found` on every method for a repository with no tags; `PUT {markdown}` → `204`, `400 readme_too_large` above 1,000,000 bytes of UTF-8 (the JSON body is read up to 2,000,000 bytes, room for its escapes, so a larger request is refused before it is parsed), `403 not_owner`; `DELETE` → `204`, also removing its images. Each save and delete writes an `edit_readme` hub row |
| `POST`, `GET` | `/api/readme-images/{name...}`, `/api/readme-images/{id}` | `POST`: admins and the repository's pushers; `GET`: signed in | `POST` takes the image as the raw body with its `Content-Type` → `201 {id, url, sizeBytes}`; `400 image_type` unless its first bytes are PNG, JPEG, GIF or WebP (SVG is refused), `400 image_too_large` above 2,000,000 bytes, `409 image_quota` when the repository's images would pass 20,000,000 bytes, `403 not_owner`, `404 not_found` for a repository with no tags. `GET` serves it with the sniffed `Content-Type`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox` and `Cache-Control: private, max-age=31536000, immutable`; `404 not_found` |
| `POST` | `/api/auth/password` | Signed in | Changes your own password: `{currentPassword, newPassword}` → `204`, writes the new hash to htpasswd and ends your other sessions. `403 wrong_password` when the current password is wrong; `400 password_invalid` when the new one isn't 12–72 printable ASCII characters (bcrypt reads at most 72 bytes, and ASCII keeps one byte per character); `429 rate_limited` past the sign-in limit it shares. The new password is checked before the current one, so a `password_invalid` never counts as a wrong password. The fifth wrong password on one session, here or on `/api/auth/confirm`, ends that session and answers `401 not_signed_in` |
| `POST` | `/api/auth/confirm` | Signed in | `{password}` → `204`, records the time in `sessions.password_at`; `403 wrong_password`; `429 rate_limited` past the sign-in limit it shares; the fifth wrong password on one session ends it with `401 not_signed_in`, as on `/api/auth/password`; `401 not_signed_in` for a System account, whose session counts as none |
| `POST` | `/api/auth/confirm/passkey/options`, `/api/auth/confirm/passkey` | Signed in | WebAuthn request options for your own passkeys; then the signed response → `204`, recording the time in `sessions.password_at` as `/api/auth/confirm` does; `403 passkey_failed` when the response can't be verified, its challenge is unknown, used or older than 5 minutes, or the passkey is another account's. A failed passkey doesn't count as a wrong password. Both share the sign-in limit (`429 rate_limited`) |
| `POST` | `/api/auth/passkey/register/options`, `/api/auth/passkey/register` | Signed in, identity confirmed within 5 minutes (at password sign-in or through `/api/auth/confirm` or `/api/auth/confirm/passkey`) | WebAuthn creation options; then stores the passkey and answers `201 {id, nickname}`, the nickname taken from the provider (`aaguid`) or else the browser and OS; `403 password_required` without a recent confirmation, checked when the options are asked for; `400 passkey_failed` when the response can't be verified or its challenge is unknown, used, older than 5 minutes or another account's |
| `GET`, `PATCH`, `DELETE` | `/api/auth/passkeys`, `/api/auth/passkeys/{id}` | Signed in | Your passkeys; rename one with `{nickname}` (1–64 characters), `204`, or `400 nickname_invalid`; remove one, `204`, or from phase 8 `403 mfa_required` for an admin's last factor. Another account's passkey answers `404 not_found` |
| `GET` | `/api/accounts` | Admin | Accounts in htpasswd with role, passkey count, images pushed, last sign-in, and whether each can be reset or removed. From phase 8 also each person's `twoStep` (`on`, `off` or `required`), and the System accounts (`role: "system"`, `hub-bot` first, from `REGISTRY_USER` whether or not htpasswd holds it, then by name; `canReset`, which stands for Edit scopes and Rotate secret, and `canRemove` are true on every System row but `hub-bot`'s) with their `description`, `scopes`, `lastUsedAt` and `createdBy` |
| `POST` | `/api/accounts` | Admin | `{username}` → `201` with the generated password, shown once; `400 invalid_username` unless it is 3–32 lowercase letters, digits, `-` or `_`; `409 username_taken` when htpasswd, a System account or `REGISTRY_USER` holds it |
| `POST` | `/api/accounts/{username}/password` | Admin | Resets it, ends their sessions and removes their passkeys unless the body says not to; returns the new password once. `403 protected_account` for your own account and `hub-bot`; `404 not_found` for a name htpasswd doesn't hold |
| `DELETE` | `/api/accounts/{username}` | Admin | `204`; also ends their sessions and removes their passkeys. `403 protected_account` for an admin or `hub-bot`; `404 not_found` for a name htpasswd doesn't hold |
| `GET` | `/api/overview` | Signed in | Counts, stored bytes, disk total/free, 10 latest pushes, GC status as {finishedAt, dryRun, result, removedFiles, nextRun} (ISO 8601 times; none before the first sweep), `needsAttention` (one row for each image in each repository with critical or high findings, named by its newest tag, with its worst platform's counts, worst first), `repoSizes` (the 10 largest repositories as `[{name, sizeBytes}]`, largest first), `lastSyncAt`, `stale` |
| `GET` | `/api/repos?q=&sort=name\|pushed\|size\|pulls&page=&size=` | Signed in | `{items, total}`: `items` is one page of `{name, tagCount, sizeBytes, pullCount, lastPushedAt, lastPushedBy}`, `total` the number of repositories matching `q`. `q` matches any part of the name, ignoring case; `page` starts at 1 and `size` is 20 by default, at most 100; more pages follow while `page × size < total`. `sort` is `pushed` when it's left out: newest push first, then the repositories whose tags have no push event yet, with `null` `lastPushedAt` and `lastPushedBy`. A `page` below 1, a `size` outside 1–100 or another `sort` answers `400 bad_request`. `pullCount` adds its pulls by digest to its tags' counts (see Counting pulls) |
| `GET` | `/api/repos/{name...}` | Signed in | Repository summary + tags `[{tag, digest, kind, platforms, sizeBytes, pullCount, createdAt, pushedAt, pushedBy, approximate, vulns, canRemoveTag, canDeleteImage}]`; each platform in `platforms` carries its own `digest`, `sizeBytes` and `vulns` (that platform's last finished check), and each tag and platform carries `canCheck` (the image's owner or an admin, for Refresh; `false` on an artifact tag); the two flags follow Who can delete, so a member may remove a tag they pushed without being allowed to delete its image. `vulns` is `{status, critical, high}` from each platform's last finished check; a queued or running check changes nothing. `critical` and `high` are the worst successful check's counts (0 when none succeeded), and `status` is `failed` if any platform's last check failed, else `none` if any platform has never finished one, else `done` |
| `GET` | `/api/images/{name...}?ref=<tag or digest>` | Signed in | `{digest, mediaType, tags, attestations, pushedAt, approximate, pushedBy, pullCount, canDeleteImage, platforms:[{os, arch, variant, digest, sizeBytes, config, layers:[{digest, sizeBytes, compression, command}]}]}`; `pushedAt` is the digest's first push to this repository (`repo_images.pushed_at`), or for an image from before the hub the earliest first-seen time of its tags, with `approximate` true; `pushedBy` is its owner in this repository; `pullCount` adds up the pull counts of this repository's tags on the digest and its pulls by digest. `tags` lists every tag on the digest in this repository, newest push first; a digest that no tag in this repository points at answers `404 not_found`. A platform's security comes only from `GET /api/scans/{name...}?digest=` with that platform's digest |
| `DELETE` | `/api/tags/{name...}?tag=v1` | Tag owner or admin | `204`; `404 not_found` for a tag the repository doesn't hold; `403 not_owner`; `503 registry_unavailable` while the registry is down |
| `DELETE` | `/api/images/{name...}?digest=sha256:…&expect=v1,latest` | Image owner or admin | `204`; `404 not_found` for a digest no tag in the repository points at; `409 tags_changed` when the digest's tags differ from `expect`, answering `{code, message, tags}` with its current tags, newest push first; then `403 not_owner`; `503 registry_unavailable` while the registry is down |
| `GET` | `/api/scans` | Admin | Settings › Security checks: `{scanner, dbUpdatedAt, images:{checked, total}, queue, recent}` (see Vulnerability scanning) |
| `GET` | `/api/scans/{name...}?digest=sha256:…` | Signed in | `{status, scannedAt, dbUpdatedAt, counts, error, findings:[{id, severity, pkg, installed, fixed, title, url, paths}]}` for one platform manifest: one finding per issue, package and version, with `paths` listing every place that version was found (empty for OS packages); `error` is the failed check's code (see Vulnerability scanning). `status` is `none`, `queued`, `running`, `done` or `failed`. A platform manifest that was never checked answers `200` with `status: "none"`, null `scannedAt`, `dbUpdatedAt`, `counts` and `error`, and no findings (the Image page's Not checked yet); `dbUpdatedAt` is the date of the Trivy database the check used, `null` after a failed one; `404 not_found` is only for an unknown repository, or a digest that no tag in it points at. Findings come worst level first, then those with a patch, then by package, and the fields below complete each one. While a check is queued or running, the other fields still describe the last finished check |
| `POST` | `/api/scans/{name...}?digest=sha256:…` or `?tag=` | Image owner or admin | `202`, queues a scan: of that platform manifest, or of every platform of the tag (the Tags table's Refresh). One that already waits or runs stays as it is, and the answer is `202` all the same. `403 not_owner`; `404 not_found`, also for an artifact's tag; `400 bad_request` with neither or both |
| `GET` | `/api/retention` | Admin | The default rule and every per-repository rule |
| `PUT` | `/api/retention/{name...}` | Admin | Saves a rule; the name `_default` is the default rule (no repository name can start with `_`). `{mode, keepNewest, olderThanDays, protect}` → `204`; `400 bad_request` for a `mode` other than `preview` or `live`, a `keepNewest` below 0 or an `olderThanDays` below 1 |
| `DELETE` | `/api/retention/{name...}` | Admin | `204`; the repository falls back to the default rule. `_default` itself is never deleted: it answers `204` and stays |
| `POST` | `/api/retention-preview/{name...}` | Admin | Body is a rule; returns the tags it would remove now, without saving it, as `[{repo, tag, pushedAt, approximate, rule}]`. For `_default` the list covers every repository: those without their own rule are judged by the body (`rule: "general"`), the rest by their saved rule (`"custom"`). A repository's name judges that repository alone by the body (`"custom"`). `mode` is ignored: the list is what the rules remove once live. Repositories by name, each one's tags oldest first, the order a run removes them, at most 100 per repository; `400 bad_request` as for `PUT` |
| `GET` | `/api/activity?q=&repo=&tag=&action=&before=` | Signed in | `{items, next}`: up to 50 pushes, pulls, deletes and retention removals, newest first (by `at`, then `id`); `next` is an opaque cursor for the following page, sent back as `before`, and `null` on the last page. `repo` is one repository's exact name (Repository › Activity); `tag`, sent with `repo`, is one tag's exact name (the Image page's Activity): the rows that name the tag, plus the rows with no tag whose digest is the one the tag points at now, so a pull by the Image page's own command shows there; `q` matches any part of a repository name, ignoring case (Activity's search); `action` is `push`, `pull`, `delete` (the hub's `remove_tag` and `delete_image` rows) or `cleanup`, empty for all. Each row carries `client` for the Tool column (below) and `tagExists` (true while that tag is still in the repository, so the UI links it only then; on a row with no tag, a pull by digest or a deleted image, true while some tag in the repository still points at its digest); who pulled is filled in for admins only, and for them an exotic `hub-bot` pull also carries `unexpected` with its reason. `actor` is `null` for an event the registry sent with no account. Another `action`, or a `before` the hub didn't send, answers `400 bad_request` |
| `POST` | `/api/system/sync` | Admin | `202`; queues a full sync behind any job already waiting and writes a `sync` row to `activity`; `403 not_admin` for a member |
| `POST` | `/api/system/retention-run` | Admin | `202`; queues a run of every live rule behind any job already waiting. Only its removals write rows to `activity`; `403 not_admin` for a member |
| `GET` | `/api/system/health` | Anyone | `{registry: "up"\|"down", lastSyncAt}` for uptime checks and the top bar's status, which every signed-in page polls every 30 seconds. `registry` is `up` when `GET /v2/` as `hub-bot` answers `200` at the time of the call, and `down` for any other answer or none; `lastSyncAt` is `null` until the first full sync (phase 3) |
| `POST` | `:8081/events` | Registry (bearer token) | `200`; body is the registry's `application/vnd.docker.distribution.events.v2+json` envelope |

Errors are `{code, message}` with stable codes (`not_admin`, `not_found`, `not_owner` (`403`), `tags_changed` (`409`, with `tags`), `registry_unavailable`, `rate_limited`, `wrong_password`, `password_invalid`, `password_required`, `passkey_failed` (`401` on passkey sign-in, `400` when adding one, `403` when confirming it's you), `nickname_invalid` (`400`), `bad_origin` for a non-GET request from another origin (never on `/api/registry/token`), `wrong_credentials` (`401`) for a sign-in the registry refuses, `not_signed_in` (`401`) for a request with no session or an expired one, and for the wrong password that ends a session, `bad_request` (`400`) for a request the server can't read (a malformed JSON body, another content type, a missing or malformed parameter), `invalid_username` (`400`), `username_taken` (`409`) and `protected_account` (`403`) on the account endpoints, `not_admin` (`403`) on every admin endpoint, `system_account` (`403`) when a System account tries to sign in, `readme_too_large`, `image_type` and `image_too_large` (`400`) and `image_quota` (`409`) on README endpoints, and from phase 8 `mfa_failed` (`401` at sign-in, `400` in setup), `mfa_setup_required` and `mfa_required` (`403`), `token_name_invalid`, `token_name_taken` and `scope_invalid` (`400`), `internal` for an unexpected error…). The message stays English; the UI translates by `code`. A read of a repository, tag or digest that doesn't exist returns `404 not_found`, and the UI shows **Page not found**.

**Activity's Tool column.** Each `/api/activity` row carries `client`, and the UI labels it from the UI copy tab:

- `{type: "tool", label}` for registry events: the user agent's first product with its major.minor version, plus `os/arch` when the agent reports them. `docker/27.3.1 … os/linux arch/arm64` becomes `docker 27.3 · linux/arm64` and `crane/v0.22.1 …` becomes `crane 0.22`, dropping the leading v; other agents keep their first product, cut to 40 characters. An empty user agent gives no `client`.
- `{type: "hub"}` for deletes made in the hub, shown as Thomas' Hub.
- `{type: "rule", rule: "general" | "custom"}` for tag cleanup removals: `general` when the `_default` rule removed the tag, `custom` when the repository's own rule did. The runner writes which into the `cleanup` row's `target`.

**Response fields.** These shapes name the fields the table leaves open. hub-web's `types/api.ts` copies them, and hub-api's route tests save the same shapes as the contract files. Times are ISO 8601 strings with an offset, and sizes are bytes. A field that doesn't apply is `null`, never left out, so the contract check sees every field. Every read built from the registry index (`/api/overview`, `/api/repos`, `/api/repos/{name...}`, `/api/images/{name...}`) also carries `stale`; the warning's time is `lastSyncAt` from `/api/system/health`.

```ts
type Platform = { os: string; arch: string; variant: string | null }          // linux/arm64/v8
type Counts = { critical: number; high: number; medium: number; low: number }  // Trivy's UNKNOWN counts as low
type Vulns = { status: "done" | "none" | "failed"; critical: number; high: number }   // a tag's or a platform's badges

// GET /api/overview
{ repositories: number; tags: number;
  images: number;                     // distinct image digests a tag points at; an index counts once
  storedBytes: number;                // Image storage: each blob once, across all repositories
  diskTotalBytes: number; diskFreeBytes: number;   // statvfs on /registry-data
  recentPushes: { repo: string; tag: string; digest: string; pushedBy: string; pushedAt: string;
                  alsoLatest: boolean }[];         // the 10 newest pushed image tags; a latest tag that shares its digest with
                                                   // another pushed tag is that row's alsoLatest, not a row of its own
  gc: { finishedAt: string; dryRun: boolean; result: "ok" | "failed"; removedFiles: number | null;
        nextRun: string | null } | null;           // null before the first sweep
  needsAttention: { repo: string; tag: string; digest: string; critical: number; high: number }[];
                                      // every image with critical or high issues, most critical first; tag: its newest
  repoSizes: { name: string; sizeBytes: number }[];
  lastSyncAt: string | null; stale: boolean }

// GET /api/repos → { items, total, stale: boolean }, items as the table says

// GET /api/repos/{name...}
{ name: string; tagCount: number; sizeBytes: number; pullCount: number;   // as in the /api/repos list
  lastPushedAt: string | null; lastPushedBy: string | null;
  tags: { tag: string; digest: string; kind: "image" | "artifact";
          platforms: (Platform & { digest: string; sizeBytes: number;
                       vulns: Vulns | null; canCheck: boolean })[];   // attestations left out; [] for an artifact
          canCheck: boolean;          // the image's owner or an admin: Refresh; false for an artifact
          sizeBytes: number; pullCount: number; createdAt: string | null;
          pushedAt: string; pushedBy: string | null; approximate: boolean;
          vulns: { status: "done" | "none" | "failed"; critical: number; high: number } | null;   // null for an artifact
          canRemoveTag: boolean; canDeleteImage: boolean }[];   // image tags newest push first, then artifact tags
  stale: boolean }

// GET /api/images/{name...}?ref=  (the table's fields, plus)
{ tags: string[];                     // every tag on the digest in this repository, newest push first
  attestations: number;
  platforms: { /* …the table's fields */
    config: { created: string | null; entrypoint: string[] | null; cmd: string[] | null;
              user: string | null; workingDir: string | null; ports: string[]; env: string[];
              labels: Record<string, string> } }[];   // Start command: entrypoint then cmd, as one JSON array
  stale: boolean }

// GET /api/activity → { items: Row[]; next: string | null }
type Row = { id: number; at: string;
  action: "push" | "pull" | "delete" | "cleanup";     // delete: the hub's remove_tag and delete_image rows
  repo: string; tag: string | null;   // null for a pull by digest and for a deleted image
  digest: string | null;              // the image's digest; the index's, for a multi-arch image
  actor: string | null;               // null on pulls for members (shown as ••••••••); "retention" on cleanup rows
  client: { type: "tool"; label: string } | { type: "hub" } | { type: "rule"; rule: "general" | "custom" } | null;
  tagExists: boolean;
  unexpected: "address" | "client" | "request" | "timing" | null }   // set for admins only

// GET /api/accounts → Account[], in the Users table's order: admins, members by name, hub-bot, then the System accounts by name
type Account = { username: string; role: "admin" | "member" | "system";
  twoStep: "on" | "off" | "required" | null;   // phase 8; null for System accounts
  description: string | null; scopes: Scope[] | null;   // phase 8, System accounts only
  lastUsedAt: string | null; createdBy: string | null;  // phase 8, System accounts only
  passkeyCount: number; imageCount: number;           // images they own: one per repository and digest
  lastSignInAt: string | null; canReset: boolean; canRemove: boolean }
// POST /api/accounts {username} → 201 {username, password}
// POST /api/accounts/{username}/password {removePasskeys: boolean, removeTokens: boolean} (each true when left out; removeTokens from phase 8) → 200 {username, password}

// GET /api/auth/passkeys → Passkey[], oldest first
type Passkey = { id: string;          // the credential ID, base64url
  nickname: string; createdAt: string; lastUsedAt: string | null;
  backedUp: boolean;                  // true shows the Synced badge
  provider: string | null }           // short name from the aaguid on each read ("iCloud"); null for an unknown provider

// GET /api/retention → { default: Rule; repos: (Rule & { name: string })[] }, repos by name
// PUT /api/retention/{name...} → 204, and POST /api/retention-preview/{name...}, take {mode, keepNewest, olderThanDays, protect}
type Rule = { mode: "preview" | "live"; keepNewest: number;
  olderThanDays: number | null;       // null: remove all of the rest
  protect: string[]; updatedBy: string | null; updatedAt: string | null }   // the seeded default has no updater

// GET /api/scans: dbUpdatedAt is string | null; queue[] and recent[] have digest: string, the platform's own,
//   and platform: { os, arch, variant }; recent[].counts is Counts | null
// GET /api/scans/{name...}: counts is Counts | null; findings[].severity is "critical" | "high" | "medium" | "low"
//   each finding also has description: string | null; cvssScore: number | null; cvssVector: string | null;
//   publishedAt: string | null; fixStatus: string | null   // "fixed", "affected", "will_not_fix", …

// GET /api/readme/{name...}
{ markdown: string | null; updatedBy: string | null; updatedAt: string | null; canEdit: boolean }
// POST /api/readme-images/{name...} → 201
{ id: string; url: string; sizeBytes: number }        // url: /api/readme-images/{id}

// Phase 8
// GET /api/auth/me
{ username: string; admin: boolean; passkeyCount: number; registryHost: string;
  mfaSetupRequired: boolean; twoStep: boolean;
  systemAccounts: string[] }          // hub-bot first, then by name: the names that get the bot icon
// POST /api/auth/login, multi-factor authentication on → 200
{ next: "mfa"; methods: ("totp" | "passkey" | "recovery")[] }
// GET /api/auth/mfa
{ enabled: boolean; required: boolean;
  totpSince: string | null;           // when the authenticator app was set up; null without one
  passkeyCount: number; recoveryCodesLeft: number;
  defaultMethod: "totp" | "passkey" | null }   // the first of methods; null while multi-factor authentication is off
// POST /api/auth/mfa/totp/setup → { secret: string; uri: string }   // uri: otpauth://totp/…
// POST /api/auth/mfa/totp/enable and /api/auth/mfa/recovery-codes → { recoveryCodes: string[] | null }
type AccessToken = { id: string; name: string; scope: "read" | "write";
  createdAt: string; expiresAt: string | null;   // null: no expiry
  lastUsedAt: string | null; lastUsedAddr: string | null }
// GET /api/tokens → AccessToken[], newest first; POST → 201 { id, name, token }
type Scope = { pattern: string; access: "pull" | "push" }
// POST /api/system-accounts → 201 { username, secret }; POST …/secret → 200 { username, secret }
```

## Data model

Nineteen tables in `~/registry/hub/data/hub.db`: twelve from phases 3–7 (down from fourteen), `readmes` and `readme_images` with the README (phase 7), four for multi-factor authentication, access tokens and System accounts (phase 8), and `sync_state` for the replicas (`1.1.0`). Normalization took out `repositories`, whose columns were copies of `tags` data or not used yet, and `account_meta`, a copy of the newest sign-in; `events` and `audit`, two logs of the same shape, became one `activity` table, and `repo_images` was added for what belongs to an image within one repository: its owner, its first push and its pulls by digest alone. Manifest rows (`images`, `image_platforms`, `manifest_blobs`) are insert-only because a digest's content never changes. Ownership sits in `repo_images` rather than `images` because the registry keeps manifests per repository: the same digest can be pushed to two repositories by two people, and each owns it in their own.

| Table | Key | Columns | Written by |
| --- | --- | --- | --- |
| `tags` | `repo, tag` | `digest`, `first_seen_at`, `pushed_at`, `pushed_by` (the tag's owner), `pull_count` | Indexer, webhooks |
| `images` | `digest` | `media_type`, `kind` (image or artifact), `created_at`, `os`, `arch` and `variant` (what an image runs on, for a single-platform image that no index describes), `config` (the Details card's start command, user, working folder, ports, environment and labels, as one JSON object). The last five come from the config blob, so an index, an attestation and an artifact leave them empty | Indexer (insert-only) |
| `repo_images` | `repo, digest` | `pushed_by` (the image's owner in this repository), `pushed_at` (its first push to this repository; empty for images from before the hub), `pull_count` (pulls by digest alone, with no tag; see Counting pulls) | Webhooks: a push fills `pushed_by` and `pushed_at` once, a pull by digest adds 1. The full sync adds an ownerless row for each image from before the hub and drops a row once no tag in that repository points at its digest |
| `image_platforms` | `index_digest, platform_digest` | `os`, `arch`, `variant`, `is_attestation` | Indexer (insert-only) |
| `manifest_blobs` | `manifest_digest, position` | `blob_digest`, `role` (config or layer), `media_type`, `size_bytes`, `command` | Indexer (insert-only) |
| `activity` | `id` | `at`, `source` (`registry` or `hub`), `action`, `repo`, `tag`, `digest`, `actor`, `target`, `result`, `user_agent`, `source_addr`, `method`, `unexpected` (why a `hub-bot` pull was exotic: `address`, `client`, `request` or `timing`; empty otherwise) | Registry rows: webhook events, except expected `hub-bot` pulls and `hub-bot` deletes, which are dropped on arrival; pulls feed pull counts; pruned every night at 02:30 once older than 90 days (counts kept in `tags` and `repo_images`). Hub rows: sign-ins, deletes, account changes, manual syncs and tag cleanup removals (actor `retention`); kept |
| `sessions` | `id_hash` | `username`, `created_at`, `expires_at`, `password_at` (when the password was last entered, at sign-in or through `/api/auth/confirm`, or a passkey confirmed through `/api/auth/confirm/passkey`; empty after a passkey sign-in), `wrong_passwords` (wrong passwords sent to `/api/auth/confirm` or `/api/auth/password` in this session; the fifth deletes the session), `mfa_setup` (phase 8: an admin's session before multi-factor authentication is set up, which reaches only `me`, logout and the setup endpoints) | Sign-in; deleted on logout, password reset, MFA reset or account removal, and all at once by the phase 8 migration |
| `passkeys` | `credential_id` | `username`, `public_key`, `sign_count`, `transports`, `aaguid`, `backed_up`, `nickname`, `created_at`, `last_used_at` | Passkey enrollment and sign-in |
| `retention_rules` | `scope` (`_default` or a repository) | `mode` (preview or live), `keep_newest`, `older_than_days`, `protect` (JSON list of globs), `updated_by`, `updated_at` | Admins, in the UI |
| `scans` | `digest` (a platform manifest) | `status` (queued, running, done or failed), `reason` (push, nightly or manual), `requested_by` (who pressed **Check now**), `queued_at`, `started_at` (its first start; a resumed check keeps it), `scanned_at`, `db_updated_at` (the Trivy database's own date when the check started), `error`, `attempts` (starts since it was queued for a new reason; see When a check is interrupted) | Scanner |
| `scan_findings` | `digest, vuln_id, pkg_name, installed, pkg_path` | `severity`, `fixed`, `title`, `url`, `description`, `cvss_score` and `cvss_vector` (the highest score Trivy reports), `published_at`, `status` (the patch status: `fixed`, `affected`, `will_not_fix`, …). `installed` is the package's version and `pkg_path` where Trivy found it (a JAR or a `node_modules` folder); `pkg_path` is empty text for OS packages, never NULL, so the key holds | Scanner; replaced on every rescan |
| `readmes` | `repo` | `markdown` (at most 1,000,000 bytes of UTF-8), `updated_by`, `updated_at` | README saves (phase 7). Kept when a repository loses its last tag, so a re-push finds it again |
| `readme_images` | `id` (128 random bits, hex) | `repo`, `media_type` (from the file's first bytes), `bytes` (BLOB, at most 2,000,000), `size_bytes`, `uploaded_by`, `uploaded_at` | README image uploads (phase 7). A README save removes the repository's images its Markdown no longer mentions that are older than 24 hours; a README delete removes them all; at most 20,000,000 bytes per repository |
| `mfa_totp` | `username` | `secret_enc` (AES-256-GCM under `MFA_ENCRYPT_KEY`), `last_step` (the last code's time step, so a code can't be replayed), `created_at`, `passkey_first` (1 when the default method is a passkey) | MFA setup and sign-in (phase 8) |
| `mfa_recovery_codes` | `username, code_hash` | `used_at` (empty until used) | MFA setup; replaced whole by **Generate new codes** (phase 8) |
| `access_tokens` | `id` | `username`, `name`, `token_hash` (SHA-256), `scope` (`read` or `write`), `created_at`, `expires_at` (empty: no expiry), `last_used_at`, `last_used_addr` | Settings › Access tokens and the token server (phase 8); deleted on revoke, account removal, and password reset unless the admin unticks it |
| `system_accounts` | `username` | `description`, `scopes` (JSON list of `{pattern, access}`), `secret_hash` (SHA-256), `created_by`, `created_at`, `last_used_at` | Users (admins) and the token server (phase 8). `hub-bot` is built in and has no row |
| `schema_version` | `version` | `applied_at` | Migration runner |
| `sync_state` | one row | `last_sync_at` (the start of the last full sync that finished), `stale` | Full sync (`1.1.0`) |

- Sizes are SQL, not stored numbers: a repository's size is the sum of `size_bytes` over its distinct `blob_digest`s, reached from its tags through `image_platforms` for multi-arch images.
- **Derived, never stored**, so no second copy can drift: a repository and its last push (from `tags`; a repository is any name with at least one tag), an account's last sign-in (its newest `sign_in` row in `activity` since its latest `add_account` row), a session's admin flag (`HUB_ADMINS`, checked on every request), whether a manifest is an index (its media type) and a check's counts per severity (a `GROUP BY` over `scan_findings`).
- **Kept on purpose:** `tags.pull_count` and `repo_images.pull_count`, because raw pulls are pruned after 90 days; `media_type` and `size_bytes` on `manifest_blobs`, because a layer's media type belongs to the manifest that lists it (the same blob can appear as a Docker or an OCI layer); `retention_rules.protect` as a JSON list, because it is always read and saved whole.
- `action` on hub rows is one of `sign_in`, `remove_tag`, `delete_image`, `cleanup`, `add_account`, `reset_password`, `change_password`, `remove_account`, `sync` and `edit_readme`, and from phase 8 `reset_mfa`, `mfa_recovery_used`, `add_system_account`, `edit_system_account`, `rotate_system_secret` and `remove_system_account`. README and System account rows stay out of Activity, like account rows. Activity shows registry rows plus `remove_tag`, `delete_image` and `cleanup`; sign-in and account rows stay out of it. On account rows (`add_account`, `reset_password`, `change_password`, `remove_account`), `actor` is who made the change and `target` the account it changed; Last sign-in reads `add_account` by its `target`.
- `images` has one row for each manifest the indexer has read: an index, each manifest inside it (attestations too, so their blobs count toward sizes), and each single manifest.
- SQLite runs in WAL mode with `busy_timeout = 5000`; in each replica all writes go through one single-threaded dispatcher, and between replicas a write waits its turn when it begins (Backend › Three replicas).
- Times are stored as ISO 8601 text in UTC, to the second (`2026-11-11T02:00:00Z`). Every value has the same width, so SQL compares and sorts them as text.
- The file sits inside `~/registry` on the instance's disk, which OCI volume backups copy whole (runbook, After go-live). A backup taken while `hub-api` runs is crash-consistent, and SQLite in WAL mode recovers from it as from a power cut, so the hub has no backup step of its own.

## Frontend

The front end is built from the hub's own [screen prototypes](https://claude.ai/artifact/Kg4D6xDxFggdpHVLQz6Ezj), which fix every screen, state, string and size; the front-end plan sets the folder layout, tooling and code conventions. Server data goes through TanStack Query, and digests and commands use a real monospace font.

### Stack

| Concern | Choice |
| --- | --- |
| Framework | Next.js 16 App Router, `output: "standalone"`, React 19, TypeScript |
| UI | shadcn (`base-nova`, Base UI), Tailwind 4.3, lucide icons, sonner, a local theme provider |
| Server data | TanStack Query 5: caching, refetch on focus, invalidation after deletes |
| UI state | Zustand (layout state) |
| i18n | next-intl, `/en` and `/vi`, `en.json`/`vi.json` structural parity test; Vietnamese written natively, with terms from the UI copy tab's Words table |
| Fonts | Be Vietnam Pro (UI), Inter (numbers), JetBrains Mono as `font-code` for digests, tags and commands |
| Charts | No chart library: the one storage chart, Space by repository, is a list of links with a CSS wash per row |
| PDF reports | jsPDF with jsPDF-AutoTable and Be Vietnam Pro as `.ttf` files, all loaded only when a PDF is asked for. The fonts built into PDF readers have no Vietnamese |
| Quality | Biome, Vitest for formatting and path helpers, Playwright with axe-core for the front-end plan's Acceptance checks, and a contract check of the MSW fixtures against the `contract/` files hub-api's route tests save |

### Routes

Repository names contain `/`, so repository pages use one catch-all route. A `-` segment separates the name from the sub-page, as GitLab does; it is unambiguous because every part of a repository name must start and end with a letter or digit.

| Route | Screen | What it shows |
| --- | --- | --- |
| `/[locale]/login` | Sign in | Frosted card on a pale cyan background with a soft glow behind it, the hub name under the title, password form, "Sign in with a passkey" button and passkey autofill, inline errors (including "System accounts can't sign in to the hub"). From phase 8, the second step after the password: an authenticator code, a passkey, or a recovery code |
| `/[locale]` | Overview | KPI row (Repositories, Tags, Images, Image storage, Disk free · {total} total); Space by repository (top 10, one washed row each); Recently pushed; **Storage cleanup** card (last run, result, next run); **Needs attention** card (images with critical or high issues, five at a time) |
| `/[locale]/repos` | Repositories | Search, sort options (Name, Recently pushed, Size, Most pulled), table (Name, Tags, Size, Pulls, Last push and by whom), pagination; empty state with the **Push an image** snippet (login, tag, push) |
| `/[locale]/r/team/app` | Repository › Overview | Name, copyable `docker pull`; a segmented control for Overview, Tags, Activity and Tag cleanup (admins), with Overview selected; the README with its summary card, or "No README yet"; **Edit**, **Write README** and **Upload .md** for admins and the repository's pushers |
| `/[locale]/r/team/app/-/tags` | Repository › Tags | The repository's header and tabs with Tags selected; tag search, the Platform and Pushed by filters and the four sorts; tags table with `latest` chip, ID, Runs on, Size, Pulls, Security (with Refresh), Pushed and by whom, multi-platform tags expanding into platform rows; row actions copy and, where allowed, **Remove tag** or **Delete image** |
| `/[locale]/r/team/app/-/activity` | Repository › Activity | The repository's header and tabs with Activity selected; filter pills (All, Pushes, Pulls, Deletes, Cleanup); table of Time, Action badge, Tag (a link while the tag still exists), By and Tool; pages of 10 rows, 5 on a phone |
| `/[locale]/r/team/app/-/cleanup` | Repository › Tag cleanup (admins) | The repository's header and tabs with Tag cleanup selected; this repository's rule, General (the rule for all repositories, shown read-only) or Custom (its own fields and mode) |
| `/[locale]/r/team/app/-/tags/1.4.2` | Image | Pull command for the selected platform, by its digest, other tags on the same image, platform pill bar, Details (Start command, Runs as, Working folder, Ports, Environment, Labels), Activity (this tag's rows, with Repository › Activity's filter, table and pages), Build steps with their command, size and compression, Security issues for the selected platform: severity chips, the level filter, **Patch available** and a package search, findings that open to their details, and **Check now** |
| `/[locale]/r/team/app/-/images/sha256:…` | Image, by digest | Opens the Image page of the digest's newest tag (`/-/tags/<tag>`), taken from `tags` on `GET /api/images/{name...}?ref=<digest>`; Page not found once no tag points at it. Activity links its rows without a tag here |
| `/[locale]/activity` | Activity | Filter pills (All, Pushes, Pulls, Deletes, Cleanup), table of Time, Action badge, Image (`repo:tag`), By (pullers shown to admins only) and Tool; pages of 10 rows, 5 on a phone, where only the list scrolls |
| `/[locale]/accounts` | Users (admins) | **People** table (Username, Role, Passkeys, Images, Last sign-in, and from phase 8 MFA) with **Add user**, Reset password and Remove user; from phase 8 a **System accounts** card below it with **Add system account**; see Users screen below. The URL keeps `accounts` to match `/api/accounts` |
| `/[locale]/settings/account` | Settings › Account (everyone) | Change password; passkeys with device name, created and last used; add and remove (until phase 8, when they move to Sign-in). `/[locale]/settings` opens this tab, and Settings uses the segmented route tabs described under Interactions. |
| `/[locale]/settings/sign-in` | Settings › Sign-in (everyone, phase 8) | Multi-factor authentication's summary, with a member's switch; Passkeys; Authenticator app; Default method; Recovery codes. An admin without multi-factor authentication lands here from every page until it is set up |
| `/[locale]/settings/tokens` | Settings › Access tokens (everyone, phase 8) | Access tokens with name, access, created, expires and last used; **New token** and Revoke |
| `/[locale]/settings/retention`, `/[locale]/settings/scanner` | Settings › Tag cleanup and Security checks (admins) | Tag cleanup: the rule for all repositories and custom rules, with a live "Removed tonight" preview. Security checks: scanner and security data status, images checked, the queue and recent checks |

### Interaction rules

- **Copy:** a ghost `icon-sm` button beside each command or digest; the icon turns into a check for 2 seconds and a polite live region says "Copied". Every command takes its host from `registryHost` on `/api/auth/me`.
- **Pull command context:** a tag row's copy button shows a tooltip on hover or focus that reads "Copy pull command". It repeats neither the platform, which the row shows, nor the command, which the user sees on pasting it. After the click it reads "Copied. Run `docker login {host}` once first" for 2 seconds. The Repository header's `docker pull` box shows one context line under it: "Docker picks the platform for your machine" for a multi-platform image, or, for a single-platform one, "Runs on the Intel/AMD platform only" for `amd64`, "Runs on ARM platforms (Apple Silicon, Qualcomm Snapdragon X, NVIDIA RTX Spark, etc.) only" for `arm64`, and "Runs on {os/arch} only" for any other. The Image page's box pulls the platform picked below it, by that platform's digest (`docker pull --platform linux/arm64 <host>/<name>@<platform digest>`, the command a platform row copies), and shows the digest shortened to 7 hex characters and `…`, since only the copy needs all 64. Its line is the single-platform one. It pulls by digest because a tag can move to a newer image, while the page describes this exact one; the Tags table and the Repository header pull by tag.
- **Short IDs:** a digest shows as its first 7 hex characters with no `sha256:` prefix (`317f42c`), in `font-code`, as GitHub shows commits. The pill is a button: a click copies the full `sha256:…`, and its tooltip reads "Copy hash", then "Copied". Its `aria-label` is "Copy digest {short}". Tags that share an image show the same ID, so there is no "same as {tag}" line. This covers the Tags table, platform rows, the Image page's header and Build steps, Activity and Recently pushed.
- **Platform rows:** in the Tags table a tag with two or more platforms (attestations left out) has an expand chevron at the start of its row. The tag row keeps the tag's totals: its index digest, total size, pulls and worst security. Expanded, one indented row per platform shows its chip (`linux/arm64`), its short ID, its size, its security badges with Refresh, and a copy button for `docker pull --platform linux/arm64 {host}/{name}@{platform digest}`. Pulls stay on the tag row, since pulls are counted per tag. A single-platform tag has no chevron. On phones each tag card gets a "{n} platforms" toggle that lists the platforms as small cards inside it.
- **Tags sort and filter:** sort by **Newest** (the default), **Tag**, **Pulls** (most first) or **Size** (largest first), with artifact tags always last; a dropdown on phones. Beside the tag search, a **Platform** select ("All platforms", then each platform in the repository; a tag matches if any platform does, and expanded rows show only matching platforms) and a **Pushed by** select ("Anyone", each pusher, then "Unknown"). All of it runs in the browser on the tags `GET /api/repos/{name...}` already returns.
- **README (Overview tab):**
  - **View:** the README is rendered with `react-markdown` and `remark-gfm` (tables, task lists, strikethrough, footnotes). HTML is kept as far as GitHub keeps it: `rehype-raw` reads it and `rehype-sanitize` drops scripts, styles, event handlers, forms, frames and `javascript:` links. A quote that opens with `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` or `[!CAUTION]` is drawn as an alert with its title in the page's language. A `mermaid` code block is drawn as a diagram in the look of Zed's previews: each node in its own colour, curved lines, light and dark. Colours that a diagram sets itself are kept. One that Mermaid can't read stays as code. Links get `rel="noopener noreferrer nofollow"`; headings get anchor links; code blocks use `font-code`, with no syntax highlighting. A summary card sits beside it on wide screens and above it where the two don't fit side by side, on tablets and phones: `docker pull`, tag count, size, pulls, and last push and by whom.
  - **Empty:** "No README yet", with **Write README** and **Upload .md** for people who may edit.
  - **Editing:** **Edit** opens the README in place, with **Write** and **Preview** tabs, a plain `textarea` in `font-code`, **Save** and **Cancel**. Unsaved changes ask before leaving: on **Cancel**, a link, the language button, **Sign out**, the browser's Back and Forward buttons, and closing or reloading the tab. An unsaved cleanup rule, general or custom, asks in the same way. Saving an empty README deletes it and its images, and the tab shows "No README yet" again.
  - **Upload .md** (`.md`, `.markdown`, `text/markdown`, at most 1,000,000 bytes) reads the file in the browser and fills the editor; nothing is saved until **Save**. Dropping a `.md` or `.markdown` file on the text area or on the "No README yet" card, or pasting one into the text area, does the same; images dropped with it are ignored.
  - **Images:** **Add image**, or dropping or pasting an image on the text area, uploads it at once (PNG, JPEG, GIF or WebP, at most 2 MB each) and inserts `![{file name}](/api/readme-images/{id})` at the cursor. Images linked from three sites show too: `img.shields.io`, `github.com` and `raw.githubusercontent.com`, listed once in `lib/image-sites.ts` for the CSP and the editor. An image from any other site, or a relative link from an uploaded file (`./docs/shot.png`), won't show. The editor warns under the text area: "{n} images link to other sites and won't show. Add them with Add image."
  - **Who edits:** admins and anyone who owns a tag in the repository, from `canEdit`.
- **Environment values (Image page):** env, label and port pills wrap at every width (`whitespace-normal wrap-anywhere`, `max-w-full`), so a long value never widens the card. Lines break at spaces, so a flag such as `-Dspring.profiles.active` keeps its dash; only a word longer than the line breaks inside. A wrapped pill is as wide as its longest line. Build steps wrap the same way. A variable whose name matches `/(PASS|SECRET|TOKEN|KEY|CREDENTIAL|AUTH|PRIVATE|CERT)/i` shows `••••••••` with an eye button (**Show value** / **Hide value**), and the Environment row has one **Show all** toggle. The masking is only in the browser, and the API is unchanged, since any account can pull the same config. The row's help tooltip says so: "Hidden so it isn't read over your shoulder. Anyone who can pull this image can read it.\"
- **Remove a tag:** an `AlertDialog`, "Remove {tag}?", that says "The image stays if another tag uses it." The space comes back at the next GC sweep, shown on the Overview's **Storage cleanup** card.
- **Delete an image:** "Delete this image?" lists every tag that will be removed too as badges, and the button names the count ("Delete image and 3 tags"). A `409 tags_changed` reopens the dialog with the new list.
- **The last tag goes:** a repository with no tags left is gone from the hub. After **Remove tag** and **Delete image** alike, the hub goes back to **Repositories** with the notice "Repository team/app deleted", never to Page not found. Its README is kept for a later push.
- **Delete controls** follow two flags on each tag row: `canRemoveTag` (a member's own tags) and `canDeleteImage` (a member's own images whose every tag they also pushed); admins get both everywhere. The trash button shows when either is true, and its menu lists only the actions allowed. The role badge in the top bar says Admin or Member, and each tag row shows who pushed it.
- **Pulls:** pull counts are visible to everyone; the names of who pulled appear only in an admin's Activity view. There, a `hub-bot` pull the hub didn't make carries a warning **Unexpected** badge, with the reason in a tooltip.
- **Users:** adding, resetting and removing users follow the Users screen below; a generated password is shown once and never kept in the browser.
- **Passkeys:** the login page offers "Sign in with a passkey" and passkey autofill. On Account, **Add passkey** opens the passkey prompt at once if you signed in with a password or confirmed with a passkey or password in the last 5 minutes. Otherwise the API answers `403 password_required`, and **Confirm it's you** comes first, then the prompt. After the prompt, the name step saves the passkey's name with `PATCH /api/auth/passkeys/{id}`. Each passkey row's rename button opens the same name field later, as "Rename passkey", and saves through the same `PATCH`.
- **Confirm it's you:** Adding a passkey, changing multi-factor authentication (except the default method) and creating a token require confirmation within the last 5 minutes. A `403 password_required` opens this step. After confirmation the action runs again. With a passkey on the account, the dialog opens on the passkey: "Confirm with your passkey", the action's line, **Use passkey**, which opens the browser's passkey prompt for your own passkeys and sends it to `/api/auth/confirm/passkey`, and **Use your password** to switch. A cancelled or failed prompt shows "Couldn't confirm with your passkey. Try again or use your password." Without a passkey, or after switching, it asks "Enter your password" with the same line and sends it to `/api/auth/confirm`; a wrong password shows "Current password is wrong", and **Use a passkey** switches back when you have one. Closing the step while it waits drops the confirmation, so the action doesn't run.
- **Security issues:** each tag's badges come from its row's `vulns`, which reflects each platform's last finished check. Critical or high issues show as the worst platform's counts ("2 critical", "1 high"), critical in the destructive tint and high in the warning tint. Otherwise the tag shows a destructive **Checks failed** badge when a platform's last check failed, a neutral "Not checked yet" badge when one has never finished a check, or a success "No known issues" badge. A queued or running check doesn't change the badges, which link to the image's Security issues. Beside them, **Refresh** (`RefreshCw`, ghost `icon-sm`, shown where `canCheck`) queues a check of the tag's platforms, or on a platform row of that platform; while it waits or runs, the button shows a spinner and the badges keep the last result. `not_owner` shows "You don't have permission to do this".
- **Security issues (Image page):** the card's header shows the last check time, the Trivy database date, the counts as four severity chips (Critical, High, Medium, Low), the status (Not checked yet, Checking soon while a check waits or runs, or Checks failed · {reason}) and **Check now** for owners and admins. Filters: the level filter, **Patch available** and a package search. One row per finding: severity, ID linked to its `url`, package, installed → patched version, title; sorted by severity, then whether a patch exists, then package. A row opens to its description, CVSS score and vector, published date, patch status and every path where that version was found.
- **Security report:** **Report**, beside **Check now**, shows while the selected platform's last check has a result, to members too. Its menu makes one file for the whole image, `security-report-{repository}-{tag}`: every platform with its last finished check, and every issue with its details, whatever the filters show. A platform whose check failed, or that was never checked, says so. It starts no check. The HTML page is one file that needs no network; it and the PDF are in the reader's language; the CSV has a row for each issue and platform; the JSON has the API's own field names. Issue texts come from outside, so the HTML escapes them, only `https://` addresses become links, and a CSV cell that starts like a formula gets an apostrophe before it.
- **Multi-factor authentication (phase 8):** after a right password, Sign in shows the second step for the factors the account has: a 6-digit code field (with "Use a passkey" and "Use a recovery code" buttons when those exist), the passkey prompt, or a recovery code field that writes the hyphen itself. A wrong code shows "That code didn't work. Try again."; the fifth sends the person back to the password. An admin without it is sent to Settings › Sign-in and sees only setup until it is done. Setting up the authenticator app shows its QR code, the secret as text for manual entry, and a field for the first code. Recovery codes show once in a grid with **Copy** and **Download .txt**, behind the same "I've saved them" box as other one-time secrets.
- **Access tokens (phase 8):** Settings › Access tokens lists tokens in a card: Name; Access (**Read** or **Read and write**, primary tint); Created; Expires (relative, "Never", a warning **Expires soon** badge within 7 days, a destructive **Expired** badge after); Last used (relative, the address in its tooltip, or "Never"); and a trash **Revoke**. Expired tokens stay listed, greyed, until revoked. Above the card, the line "Set up access token for Docker CLI sign-in. Each token works until it expires or you revoke it." fills the row beside **New token**. With multi-factor authentication on, an info alert says "Multi-factor authentication is on. Docker CLI sign-in only accept access token now." **New token** opens a dialog (Name; Access as a radio pair, Read and write by default; Expires 30, 90 (default) or 365 days, Custom date (a calendar from tomorrow to a year ahead, starting 90 days out, with "Up to a year from today.") or No expiry, which warns "A token with no expiry works until you revoke it."), with **Confirm it's you** first when your last confirmation is older than 5 minutes. It ends on the one-time token step: "{name} is ready", "You won't see this token again. Copy it now.", the token with copy, a copyable `docker login {host} -u {username}` with "Paste the token when Docker asks for a password.", and **Done** enabled once "I've copied the token" is ticked. Revoke asks "Revoke {name}?": "Anything signed in with this token stops working right away." Loading, failed and empty ("No tokens yet") states follow Users; phones show cards. The token lives only in the dialog's state.
- **Tag cleanup:** every edit to a rule re-runs the preview and lists the tags it would remove tonight ("Removed tonight"). Switching the rule for all repositories from **Preview only** to **On** (the `preview` and `live` modes) asks "Turn on tag cleanup?" with the tags tonight's run will remove under it, and turning it on saves the rule as it stands on screen. A custom rule's mode is saved with its other fields, next to its own count.
- **Times** are relative ("3 hours ago") with the exact time in a tooltip, through next-intl's formatter, and always in the hub's time zone, `Asia/Ho_Chi_Minh`. Approximate push times carry a `~`. The exact forms, such as "25 Oct 2026, 15:12" and "Sun 4 Oct, 03:00", are in the front-end plan's Copy section.
- **Sizes** use decimal units (MB, GB) to match `docker images`, and the number and its unit stay on one line.
- **Stale data:** when the API reports `stale: true`, a warning alert says "Showing data from {time}" with the time of the last sync; the usual cause is a GC sweep. The top bar's dot and "Online · last updated {time}" come from `/api/system/health`, which every signed-in page polls every 30 seconds; `registry: "down"` turns them to Offline.
- **Not found:** an address that matches no screen, or an API `404 not_found` for a repository, tag or image, shows **Page not found** with **Go to Overview**, inside the usual menu and top bar. A member who opens an admin page sees **Only admins can see this page** the same way.
- **Refresh:** Overview refetches every 30 seconds while visible; other pages on focus and after any delete.
- **Phone tables:** below `md` (768 px) no table scrolls sideways. Each row becomes a card: the row's name on top (image, tag, user or repository), its status badge or action icons at the top right, and the other columns as small label-over-value pairs in two columns. Long values such as a package, a description or a client tool take the full width; columns that only help on desktop, like the build-step number, are dropped. Build it as a list component that replaces the table below `md`, not as CSS on the table, so screen readers hear a list with labels.
- **Pages:** a table or card that can outgrow the screen shows 10 rows at a time, 5 on a phone, with **Previous**, "Page {page}" and **Next**, and none of them while everything fits on one page. A card beside another one (Needs attention, Removed tonight) shows 5 at every width, so the two end level. The pages sit under a table that has its page to itself, and at the foot of a card that has a title. A new search, filter or sort goes back to page 1; fresh data keeps the page you are on. Counts such as "34 images" always count every row.
- **Tabs:** section tabs (Settings' Account, Sign-in, Access tokens, Tag cleanup and Security checks, and a repository's Overview, Tags, Activity and Tag cleanup) are a segmented control: a frosted track with the current section filled in bright cyan. They never wrap onto a second line and never scroll sideways. On wider screens each segment is as wide as its label; below `md` the control spans the full width, each segment is as wide as its label plus an equal share of what is left, and shows its icon above a short label (the `.short` keys in the UI copy tab, such as Cleanup and Security), checked against the longest Vietnamese label at 360 px. Option groups too long for a phone, the repository sort and the Activity filter, turn into one dropdown there instead of wrapping.
- **Dropdowns:** the hub draws every dropdown's list itself, never the browser's own, so it looks the same on every device and follows the theme. It opens right below its button, at least as wide as the button, and above it only when there is no room below: rounded corners, the surface colour, a little space around each option, the current one tinted and ticked.
- **Theme:** the theme button in the top bar, and at the top right of Sign in, opens a menu with **Light**, **Dark** and **System**, the current choice ticked; the button shows that choice's icon (sun, moon or monitor). **System** follows the device's light or dark setting and switches with it while the page is open; it is the default until someone picks another. The choice is kept in the browser, not on the account, so it applies on the sign-in page too and needs no API, and the page is drawn in the chosen theme from the first paint, with no flash of the other one. Settings has no theme option; this menu is the only control.

### Users screen

Admins add, reset and remove users on one **Users** page at `/[locale]/accounts`. The URL keeps `accounts` to match the `/api/accounts` endpoints. Only `HUB_ADMINS` see it in the sidebar. A member who opens the URL sees "Only admins can see this page", and the API answers `403 not_admin` either way.

**Page**

- Header: the **Users** title, an outline refresh button and a primary **Add user** button. **Add user** creates people (members) only and has no type picker.
- Table in a card with Username (a "You" badge on your row), Role, Passkeys, Images and Last sign-in ("Never" before a first sign-in). Role badges: Admin in the primary tint, Member outlined, System muted for `hub-bot`. Between `md` and `xl`, Images and Last sign-in hide; on phones each user becomes a card (see **Phone tables** under Interactions).
- Admins come first, then members by name, then `hub-bot`, in pages (see **Pages** under Interactions).
- **From phase 8** people and System accounts are two cards. **People** is the table above, with an **MFA** column (On, Off, or Required for an admin who hasn't set it up) and a **Reset multi-factor authentication** row action for admins on other people; on your own row, and on someone whose multi-factor authentication isn't on, it stays visible but disabled, with a tooltip that says why. **System accounts** sits below it, with **Add system account** in its own card header, next to the list it adds to; on phones both buttons stay in their card headers above the card lists. System rows have a bot icon in the username cell, the muted **System** badge and their own columns: Name, Scopes (as `aibox/* · push` chips), Last used and Created by. `hub-bot` comes first, with its actions disabled ("Used by the hub itself"). Row actions: Edit scopes, Rotate secret, Remove.
- **Add system account** (`Dialog`): the name (username rules, unique across people and System accounts), an optional description, and scope rows (a repository glob plus **Pull** or **Push**, with add and remove), ending on the one-time `thub_sys_…` secret step, where **Done** is enabled only once "I've copied it" is ticked. Edit scopes opens the same dialog without the name; Rotate secret asks first, then shows the new secret the same way.
- Loading shows 3 skeleton rows; a failed load shows the destructive alert with **Try again**.

**Row actions**

Each row ends in ghost `icon-sm` buttons with translated `aria-label`s. A button that does not apply stays visible but disabled, with a tooltip that says why. An enabled Reset password says what it does in its tooltip, since its key icon alone doesn't.

| Row | Reset password (key icon) | Remove user (trash icon) |
| --- | --- | --- |
| Your own | Disabled: "Change your own password in Settings" | Disabled: "Admins can't be removed" |
| Another admin | Enabled: "Sign {username} out and give them a new password" | Disabled: same tooltip |
| Member | Enabled: same tooltip | Enabled |
| `hub-bot` | Disabled: "Used by the hub itself" | Disabled: same tooltip |

`GET /api/accounts` returns `canReset` and `canRemove` for each row, so these rules live only in `hub-api`, as `canRemoveTag` and `canDeleteImage` do for tags.

**Dialogs**

| Dialog | Opens from | Contents | Confirm button |
| --- | --- | --- | --- |
| Add user (`Dialog`) | **Add user** | Username field with the hint "Lowercase letters, numbers, - and \_", checked as you type ("Use 3–32 lowercase letters, numbers, - or \_"); the note "A password will be created for them." The hub generates a 24-character password, and new users are members. A taken name shows "That username is taken" under the field. | **Add** (primary) |
| Reset password (`AlertDialog`) | Key icon | "Reset {username}'s password?" with "{username} will be signed out, and the old password will stop working." A checkbox "Also remove their passkeys" is on by default. | **Reset** (primary) |
| Remove user (`AlertDialog`) | Trash icon | "Remove {username}?" with "They lose access right away. Their images stay." Their hub sessions end, `docker push` and `pull` stop working, and their passkeys are deleted; their images become admin-only deletes. | **Remove** (destructive) |
| Password (step 2 of add and reset) | A successful add or reset | "{username}'s password" with the warning "You won't see this again. Copy it and send it to {username} privately."; the password in a read-only `font-code` field with a copy button; "Sign in to Docker" with a copyable `docker login registry.tom-box.stream -u {username}`; a checkbox "I've copied the password". | **Done**, enabled once the box is ticked |

**Behaviour**

- The password step ignores Escape and outside clicks and hides its close button, so a stray click cannot lose the only copy. Focus starts on the copy button.
- The password lives only in the dialog's state. It never goes into TanStack Query's cache, a toast, the URL or browser storage, and it is cleared when the dialog closes.
- Each change ends with a toast ("Added dan", "Password reset", "Removed bob"), a table refetch and an `activity` row.
- `username_taken` and `invalid_username` show under the field. `protected_account` and `not_admin` show as toasts, and network failures use the shared network message.
- Ownership is the username stored in `pushed_by`. Adding a removed name again gives that user the old images back, so give a different person a new name.

**Copy**

All wording for this screen, in English and Vietnamese, is in UI copy · EN ↔ VI.

&#91;embedded content: Users page mock-up · table with add, reset and remove dialogs, sample data\]

Markers 1 to 3 tie each control to its dialog. Adding a user and resetting a password both end on the same one-time password step, and Done stays off until the box is ticked.

## Visual design

Neutrals, status colours, radius, type scale and breakpoints are the prototype's, listed in the front-end plan's Design tokens table. The hub uses only a little glass: heavy blur over a bright gradient strains the eyes, and flat white is too harsh. Light mode sits on a pale cyan-grey background (`#e8f2f5`) with two faint cyan glows; cards, the sidebar, the top bar and dialogs are slightly see-through with an 8 px blur, and no surface is pure white. Dark mode uses a deep cyan (`#021c24`, as dark as slate-900) with the same frosted surfaces. The brand is Tailwind 4.3's cyan band. Dark cyan looks teal, so the cyan people notice comes from bright `cyan-500` fills with dark `cyan-950` text on them (5.7:1); small cyan text and links use `cyan-700` (at least 4.6:1 on the tinted surfaces). shadcn's `--primary` therefore becomes the fill, and a new `--primary-text` carries cyan words: components that used `text-primary` for words switch to `text-primary-text`, while `bg-primary` stays. The prototypes call these `--fill` and `--primary`.

Values are the Tailwind 4.3.3 palette; write them in CSS as the `oklch()` value, the hex is for reference.

The [screen prototypes](https://claude.ai/artifact/Kg4D6xDxFggdpHVLQz6Ezj) show every screen and state in light and dark, on desktop and on phones (390 px); the `ThemeMenu` frames show the Light, Dark and System menu. The mock-ups further down are drawn in the doc's own colours and show layout and wording.

| Token | Light | Dark |
| --- | --- | --- |
| `--primary`, `--primary-foreground` (fills: primary buttons, the active tab, progress bars, logo tile) | cyan-500 `oklch(71.5% 0.143 215.221)` ≈ `#00b8db` with cyan-950 `#053345` text, 5.7:1 | cyan-400 `oklch(78.9% 0.154 211.53)` ≈ `#00d3f2` with `#04232c` text, about 9:1 |
| Fill hover | cyan-400 ≈ `#00d3f2` | cyan-300 ≈ `#53eafd` |
| `--primary-text` (new: links, active nav icon, tinted badges) | cyan-700 `oklch(52% 0.105 223.128)` ≈ `#007595`, at least 4.6:1 on the tinted surfaces; hover cyan-800 `#005f78` | cyan-400 ≈ `#00d3f2`; hover cyan-300 |
| `--ring`, `--sidebar-ring` | cyan-600 ≈ `#0092b8` | cyan-400 |
| `--background` | `#e8f2f5` with two faint cyan glows (10% top-left, 7% bottom-right) | deep cyan `#021c24`, as dark as slate-900, with 7% and 6% glows |
| `--card` | `rgba(246, 250, 251, 0.72)`, white hairline at 70%, soft shadow | `rgba(14, 52, 65, 0.5)`, cyan hairline at 10% |
| Frost (`--blur`) | `blur(8px) saturate(140%)` on cards, sidebar, top bar, segmented controls and dialogs | same |
| `--surface` (inputs, outline buttons, menus, toasts) | `#f6fafb`, never pure white | `#123845` |
| `--sidebar` | `rgba(242, 249, 251, 0.66)` frosted, cyan-grey edge; active item cyan-500 at 12% with dark text and a cyan icon | `rgba(1, 20, 27, 0.62)` frosted; active item cyan-400 at 12% |
| Phone menu sheet | `rgba(242, 249, 251, 0.97)`, nearly solid so text stays sharp | `rgba(3, 30, 39, 0.97)` |
| Sign-in background | `#e8f2f5` with a 16% cyan glow behind the card; the card is frosted at 10 px | `#021c24` with a 10% glow |
| Dialogs | `rgba(246, 250, 251, 0.94)` frosted; scrim deep cyan at 35% | `rgba(6, 36, 46, 0.94)`; scrim at 60% |
| Scrollbars (`--scrollbar`, `--scrollbar-hover`) | 10 px bar with no track and no arrow buttons; a round 6 px thumb, 2 px in from each edge, deep teal `rgba(8, 51, 68, …)` at 22%, 40% while the pointer is over the scroller | cyan hairline `rgba(150, 225, 245, …)` at 24%, 42% |
| `--font-code` | JetBrains Mono | same |

- **Orange `--action`** stays defined but appears in one place: the `latest` tag chip (`border-action/30 bg-action/10 text-action`). Orange against cyan is the only warm accent on screen, so it marks the tag people pull most.
- **Charts** keep `--chart-accent` indigo; Space by repository draws it as `--chart-wash`, the same indigo see-through behind each row. A second series uses the cyan fill, so the two stay easy to tell apart.
- **Digests, tags and commands** use `font-code` in an identifier pill (`rounded-md bg-muted px-2 py-0.5 text-xs`). A digest shows its first 7 hex characters with no prefix (`3f2a9c1`), as GitHub shows commits, and a click copies the full value (Interaction rules › Short IDs).
- **Platform chips** are coloured by architecture: `amd64` uses the cyan info chip (`border-primary/30 bg-primary/10 text-primary-text`), `arm64` a violet chip from the new tokens `--platform-arm` and `--platform-arm-text` (light and dark, text at least 4.5:1 on the tint), and any other architecture the neutral outline badge. The chip's text is the legend, so colour is never the only signal. Attestations use the neutral badge.

## Mock-up: repository page

&#91;embedded content: Repository page mock-up · tags table and delete dialog, sample data\]

In the real page the sidebar is light and frosted with the active item in a cyan tint, the sections are a segmented control with the current one filled in cyan, the table sits in a frosted card, the `latest` chip uses the orange action tint and the confirm button the destructive pattern. Each row's trash icon opens a small menu: **Remove tag** (only that tag) or **Delete image**. Delete image opens this dialog, which also lists `2.3.0` because it shares the ID.

## Delivery plan

Eleven phases, each ending in a check you can run before moving on. The backend's read model comes before any screen, so the UI is built against real data. From phase 2 on, each phase ends with its build deployed to the host as a pre-release version (0.2.0 … 0.10.0, named for the phase; a fix bumps the patch, like 0.7.1); phase 11 ships 1.0.0. Phase 8 was added on 10 Dec for multi-factor authentication, access tokens and System accounts, so retention, scanning and packaging moved to phases 9, 10 and 11. One script, `push-images`, builds the images and pushes each under two tags: `v` and the version (`v0.2.0`), which is never overwritten and is the tag `compose.yaml` pins, and `latest`, which moves to the newest push. Building and pushing are separate commands: the build stores each image in the workstation's Docker with zstd layers, and `docker push` uploads it. That keeps the zstd layers only when the workstation's Docker uses the containerd image store; the classic store recompresses them to gzip on push.

1. **Host preparation.** Tunnel route, `hub-bot`, `.env` and `trivy.env`, directories, `tunnel` network, the `notifications` block, Caddy changes (the hub answering a placeholder page), the `hub-auth` jail, and the Java database timer's units (enabled in phase 10, once trivy runs). *Check:* a `docker push` shows a `push` event at a temporary listener on port 8081, `https://hub.tom-box.stream` serves the placeholder through Cloudflare, and `crane delete` against `registry.tom-box.stream` gets `405`.
2. **API skeleton.** Config, health, password login/logout/me with server-side sessions, hub-api's Dockerfile, with the Trivy client in it from the start because phase 3 reads its version, and its first deploy as 0.2.0, `RegistryClient` with `MockEngine` tests. *Check:* your account signs in as admin; a wrong password returns `401`; the sixth sign-in try in a minute, right password or wrong, returns `429` from hub-api; and after five wrong passwords from one address, fail2ban bans it at Cloudflare, which answers that address's next request with `403` and error `1006` in the body. Through the tunnel, the sign-in cookie arrives marked Secure.
3. **Indexer and read model.** Migrations, full sync, webhooks, owners and pull counts from events, repository and image endpoints. *Check:* tag lists, digests, platforms and owners match `crane ls`, `crane manifest` and the push log for three images, one of them multi-arch, and a `docker pull` raises the tag's pull count by exactly 1, while a full sync leaves every count unchanged; and an image another account pushes to a second repository is theirs there, while it stays yours in the first.
4. **Front-end shell.** Next.js app set up as the front-end plan says, with the cyan tokens, layout, login, overview, repository list, and hub-web's Dockerfile, deployed as 0.4.0. *Check:* the front-end plan's Acceptance checks pass for these screens in light, dark and Vietnamese, through the tunnel, and with the theme set to System the hub follows the device as it switches between light and dark.
5. **Repository and image pages.** Tags table, image config and layers, copy actions. *Check:* every copied command works as pasted.
6. **Accounts and passkeys.** Account endpoints, the Users page with its dialogs, the Account tab in Settings, passkey enrollment and sign-in. *Check:* create a member, sign in as them with the generated password, enroll Windows Hello and an Android passkey (Google Password Manager, plus Samsung Pass on a Galaxy phone) and sign in with each; remove the member and their next passkey sign-in fails. In Settings, a wrong current password shows "Current password is wrong", and the fifth wrong try signs that session out.
7. **Deletes, activity and Storage cleanup card.** Both delete paths with the ownership rules, the `409` re-confirm, hub rows in the activity log, activity page with admin-only pullers, GC status. *Check:* the member deletes their own scratch image but gets `403` on yours; you delete both; both appear in Activity; a dry-run GC lists them and a live run frees the space; a docker pull with hub-bot's password from your workstation appears in Activity as Unexpected.
   - **Also in phase 7 (10 Dec), before the Activity screens:** the Repository and Image page fixes and the README: the Overview tab with the README, its editor, `.md` upload and uploaded images, with Tags moving to `/-/tags`; short IDs with click to copy; platform rows; the arm64 chip; the copy tooltip and the pull command's context line; "Checks failed"; the Tags sort and filters; wrapped and masked environment values; System accounts refused at sign-in; and the pre-hub owner backfill on the host. They ship with the Activity screens as `0.7.0`. *Check, added:* on `aibox/app` every pre-hub tag shows `thomas` and its real push time with no `~`; a README with an uploaded image renders, and an SVG upload is refused; `hub-bot`'s password at Sign in shows "System accounts can't sign in to the hub".
   - **After phase 7: HTTP/3, HTTP/2 and post-quantum key exchange** (Protocols and post-quantum key exchange), deployed as `0.7.2`. *Check:* that section's checks, with the fallback check first.
8. **Multi-factor authentication, access tokens and System accounts.** Multi-factor authentication (authenticator app, passkey as the second step, recovery codes, required for admins), Settings › Sign-in, the registry's token server and the switch to `auth: token`, Settings › Access tokens, System accounts on Users, and `hub-bot` signing its own tokens. *Check:* a tab signed in before the deploy is back at the sign-in page; an admin without multi-factor authentication can only reach setup; a code from an authenticator app and a recovery code each complete a sign-in, and a used recovery code is refused the second time; after the cutover, `docker login` with `thomas`'s password is refused with the MFA message and works with an access token; a read-only token pulls but can't push; a System account scoped to `scratch/* · push` pushes there and nowhere else, and can't sign in to the hub; revoking a token stops it at once; Activity still shows pushes and pulls with their owners.
9. **Retention rules.** Rule storage, daily runner, preview endpoint, Tag cleanup tab and the rule for all repositories. *Check:* on a scratch repository with 15 tags, a "keep newest 10, no age limit" rule in Preview lists exactly the oldest tags beyond the newest 10, skipping `latest` and `v*`; in Live they disappear and appear in Activity as `retention`.
10. **Vulnerability scanning.** `trivy` service, scan queue with its crash recovery, findings on the image page with their details, badges and Refresh in the tags table, Trivy's config secret scanner, the Security checks page. *Check:* an image on an old Alpine release (for example `alpine:3.10`) and a Java image with an outdated JAR both report CVEs with patched versions, a new push is scanned without a click, and no check adds a pull; a check survives `hub-api` being killed mid-run, resuming once Docker restarts it and finishing; and your largest image is checked without `hub-api` restarting. A new image shows Not checked yet on its page and in its tag row until its first check ends, and a failed check shows Checks failed in both. Refresh on a multi-platform tag queues each of its platforms, and an `ENV` holding a test secret shows as a finding.
11. **Packaging.** 1.0.0 built with `buildx` for `linux/arm64` on your workstation, pushed to your registry and started with `compose up`. *Check:* a disk restored from an OCI volume backup holds an intact `hub.db` (runbook, Backups restore).

After v1: the GC request button (trigger file + systemd path unit), and a browser-based `docker login` (a device-code credential helper on top of the token server). Repository descriptions (as the README, phase 7) and CI accounts (as System accounts, phase 8) moved into v1 on 10 Dec.

**`1.1.0` · Three replicas** came after v1: three `hub-api` and three `hub-web`, with new memory limits. *Check:* six containers run and one `hub-api` leads; with the leader killed, pages still open, another replica leads within a second, and a push still shows up at once; your largest image is checked inside the 1 GB limit.

**`1.2.0` · Livelier READMEs:** HTML, images from three named sites, alerts and Mermaid diagrams on the Overview tab (Interaction rules › README). Only `hub-web` changes. *Check:* the README of a repository of yours shows a badge, an alert and a diagram in light and dark, and an image from any other site stays out, with the editor's warning.

## Answered questions

All open questions are settled; each answer is already worked into the sections above.

| # | Question | Answer | What changed in the design |
| --- | --- | --- | --- |
| 1 | Hostname | `hub.tom-box.stream` for the web, `registry.tom-box.stream` for the CLI | Applied throughout |
| 2 | Who signs in | You only for now, maybe friends later; only your account creates accounts | Your account is the bootstrap admin (`HUB_ADMINS`); admins create, reset and remove accounts in the UI; everyone else is a member |
| 3 | Pull events | Keep pull counts and who pulled; pullers visible to admins only | Pull counts on tags and repositories; puller names appear only in admins' Activity view |
| 4 | Registry-wide delete | Disable it once the web is up | Delete stays on inside Docker, but Caddy refuses `DELETE` on `registry.tom-box.stream`, so the hub is the only way to delete |
| 5 | Language | Bilingual, with natural Vietnamese | English and Vietnamese, Vietnamese written natively, with terms from the UI copy tab's Words table |
| 6 | Builds | Build locally, then push | Images are built on your workstation with `buildx`; the registry runs no builds |
| 7 | Retention defaults | Accepted, and protect `v*` too | Default rule: keep the newest 10, remove the rest after 30 days, protect `latest` and `v*` |
| 8 | CI accounts | Not for now; maybe v2. Revisited on 10 Dec: admin-created machine accounts | System accounts in phase 8 (Accounts › System accounts), scoped by repository pattern, never signing in to the hub |
| 9 | Java images | Yes, and keep outgoing requests to a minimum | The `trivy` container downloads Trivy's Java database daily and shares it with `hub-api`, which stays offline; no per-image lookups leave the host |
| 10 | Passkeys | Add to v1 | Passkey sign-in is part of v1 (phase 6) |
| 11 | Pre-hub tags with no owner and a `~` time (10 Dec) | They were all pushed by `thomas`; update the database | A one-off backfill gives them `thomas` and the registry's own push time (Reading images) |
| 12 | Scanning-dependent fixes: Refresh, "Checks failed", the detailed findings | Design now, build with scanning | "Checks failed" ships in phase 7; Refresh and the finding details are built in phase 10 |
| 13 | Order of the 10 Dec work | Themes in order, as many days as each needs; the Activity screens right after the fixes | Phase 7 takes the fixes and the README before its Activity screens; then HTTP/3 (`0.7.2`); then phase 8 |
| 14 | Multi-factor authentication for the registry too | Yes, like Docker Hub's | `docker`'s CLI opens a browser only for Docker Hub, so the registry moves to token auth with `hub-api` as the token server and access tokens for the CLI (Registry tokens and access tokens). A browser-based login stays for later |
| 15 | Who must use multi-factor authentication | Required for admins, optional for members | Multi-factor authentication |
| 16 | System accounts | Machine accounts admins create; they never sign in to the hub; **Add system account** in the System accounts card's header, **Add user** only for people | Accounts › System accounts, Users screen |
| 17 | HTTP/3 on the hub's own services | Redundant behind Cloudflare; bring `hub-api` and `hub-web` to HTTP/2 if possible | Protocols and post-quantum key exchange: h2c for `hub-api`; `hub-web` stays on HTTP/1.1 because Next's `standalone` server can't do HTTP/2 |
| 18 | Opening ports on the OCI host | Both the OCI VNIC security rules and the instance's `iptables` | Protocols and post-quantum key exchange › Opening UDP 443; runbook |
| 19 | README source and size | Written in the hub or uploaded as `.md`; 64 KB too low, keep it modest; images uploaded to the hub; no bucket | 1,000,000 bytes per README; images up to 2 MB each and 20 MB per repository in `hub.db` (Interaction rules › README, Data model) |
| 20 | Livelier READMEs (31 Dec) | HTML, images from other sites and Mermaid, with images from three named sites instead of any https site | Interaction rules › README, Security; `1.2.0` |
