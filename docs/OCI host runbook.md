# OCI host runbook · rework and deploy

This runbook changes your instance from the setup in the [registry guide](https://claude.ai/artifact/K6e3uQXUXPp65pjnv4UkVD) to the setup in the [design doc](<Thomas' Hub design.md>). It follows the phases of the delivery plan in the design doc.

| Part | Phase | Purpose | How often |
| --- | --- | --- | --- |
| [Part 1](#part-1-back-up-and-prepare) | 1 | Back up the host and prepare accounts, folders and secrets | Once |
| [Part 2](#part-2-rework-the-existing-config) | 1 | Edit the config files while the registry runs | Once |
| [Part 3](#part-3-switch-over-and-check) | 1 | Load the new config and check it. The registry is down for a few seconds, once | Once |
| [Part 4](#part-4-deploy-each-build) | 2–10 and `0.7.2` | Build, push and deploy each version | **Each deploy** |
| [Part 5](#part-5-release-100) | 11 | Release `1.0.0` | Once |
| [Rollback](#rollback) | Any | Go back to an earlier state | When a deploy fails |
| [After go-live](#after-go-live) | Any | Maintain the host | **On a schedule** |

## Find your task

### Tasks that you repeat

| Task | When | Go to |
| --- | --- | --- |
| Deploy a new version of the hub | Each phase, fix or release | [Deploy at a glance](#deploy-at-a-glance) |
| Reload Caddy after a `Caddyfile` change | After each change | [Reload Caddy](#reload-caddy) |
| Preview or run a storage cleanup (GC) | Monthly by timer, or by hand | [Storage cleanup](#storage-cleanup) |
| Make a volume backup | Weekly by policy, and before a change | [Backups](#backups) |
| Update the base images | Monthly | [Base image updates](#base-image-updates) |
| Upgrade Trivy | With a `hub-api` release | [Trivy upgrade](#trivy-upgrade) |
| Check the free disk space | Monthly | [Disk](#disk) |
| Review access tokens and System accounts | Monthly | [Access tokens and System accounts](#access-tokens-and-system-accounts) |
| Change a password, key or token | When necessary | [Rotating secrets](#rotating-secrets) |
| Find the cause of a refused sign-in, or lift a ban | When necessary | [Refused sign-ins and bans](#refused-sign-ins-and-bans) |
| Find the leading `hub-api`, or go back to one replica | When necessary | [Three replicas](#version-110-three-replicas) |

### Problems and rollback

| Situation | Go to | What you lose |
| --- | --- | --- |
| The new version of the hub has a fault | [Back one version](#back-one-version) | Nothing, or the hub's records since the copy if you go back past a migration |
| `docker login` fails after the token cutover | [Back from token auth](#back-from-token-auth) | Nothing. Access tokens stop until you switch back |
| You want UDP 443 closed again | [Close UDP 443](#close-udp-443) | HTTP/3 only |
| You want the registry without the hub | [Back to registry-only](#back-to-registry-only) | The hub. The images stay |
| The registry itself is broken | [Full restore](#full-restore) | Everything pushed after the backup |

### All steps by number

| Step | Task | Where | How often |
| --- | --- | --- | --- |
| [1](#step-1-back-up-the-disk-and-copy-the-files) | Back up the disk and copy the files | OCI console, OCI host | Once |
| [2](#step-2-check-the-current-setup) | Check the current setup | OCI host | Once |
| [3](#step-3-create-the-thomas-bot-account) | Create the `thomas-bot` account | OCI host | Once |
| [4](#step-4-create-the-directories-and-set-the-owners) | Create the directories and set the owners | OCI host | Once |
| [5](#step-5-write-the-two-secret-files) | Write the two secret files | OCI host | Once |
| [6](#step-6-connect-cloudflared-to-caddy) | Connect `cloudflared` to Caddy | OCI host | Once |
| [7](#step-7-edit-configyml) | Edit `config.yml` | OCI host | Once |
| [8](#step-8-edit-composeyaml) | Edit `compose.yaml` | OCI host | Once |
| [9](#step-9-edit-the-caddyfile) | Edit the `Caddyfile` | OCI host | Once |
| [10](#step-10-create-the-fail2ban-jail) | Create the fail2ban jail | Cloudflare dashboard, OCI host | Once |
| [11](#step-11-replace-the-gc-script) | Replace the GC script | OCI host | Once |
| [12](#step-12-create-the-java-database-timer) | Create the Java database timer | OCI host | Once |
| [13](#step-13-set-up-cloudflare) | Set up Cloudflare | Cloudflare dashboard | Once |
| [14](#step-14-validate-the-edited-files) | Validate the edited files | OCI host | Once |
| [15](#step-15-switch-caddy) | Switch Caddy | OCI host | Once |
| [16](#step-16-switch-the-registry) | Switch the registry | OCI host | Once |
| [17](#step-17-start-the-fail2ban-jail) | Start the fail2ban jail | OCI host | Once |
| [18](#step-18-do-the-phase-1-check) | Do the phase 1 check | OCI host, workstation | Once |
| [19](#step-19-prepare-buildx) | Prepare Buildx | Workstation | Once |
| [20](#step-20-log-the-host-in-to-its-own-registry) | Log the host in to its own registry | OCI host | Once |
| [21](#step-21-build-and-push-the-images) | Build and push the images | Workstation | **Each deploy** |
| [22](#step-22-deploy-the-new-version) | Deploy the new version | OCI host | **Each deploy** |
| [23](#step-23-do-the-phase-steps-and-checks) | Do the phase steps and checks | By phase | **Each deploy** |
| [24](#step-24-start-trivy-and-its-java-database) | Start Trivy and its Java database | OCI host | Once, in phase 10 |
| [25](#step-25-build-and-deploy-the-release) | Build and deploy the release | Workstation, OCI host | Once |
| [26](#step-26-verify-the-release) | Verify the release | By check | Once |
| [27](#step-27-hand-over-the-hub) | Hand over the hub | Browser | Once |

## How to read this runbook

**Each step** gives its purpose, the place where you do it, and how often. The numbered actions come next. **Expected** gives the result of the action before it. Do not continue until you see that result.

**Branches** are apart from the main path. A short branch is a quoted block that starts with **Branch**. A long branch has a heading of its own that starts with "Branch". Do a branch only when its condition is true.

**CAUTION** comes before an action that can delete data or stop a service.

**Places**

| Name | Meaning |
| --- | --- |
| **OCI host** | A shell on the instance, through SSH |
| **Workstation** | A shell on your computer |
| **OCI console** | The web console of your Oracle Cloud tenancy |
| **Cloudflare dashboard** | The web dashboard for your zone |
| **Browser** | The hub at `https://hub.tom-box.stream` |

**Folders.** The registry is in `~/registry`, in your home folder on the host. Run each host command from that folder, as that user, with `sudo`. On the workstation, the folder that holds `hub-be/` and `hub-web/` is `~/Coding/thomas-registry`. Each command block starts with its folder. A block without a folder runs from any folder.

Root runs the GC script, the systemd unit and the fail2ban jail. For root, `~` is not your home folder. Thus these files give the full path, `/home/thomas/registry`.

**Names.** The hub's built-in System account is `thomas-bot` on this host. The design doc, the plans and the code call it `hub-bot`.

**Placeholders.** The addresses are the same as in the guide: `registry.tom-box.stream` and `203.0.113.10`. This runbook adds `hub.tom-box.stream`, `<zone id>` and `<API token>`. Replace them everywhere. Replace all other text in angle brackets, such as `<host>`, with your own value.

## Before you start

### What changes on the host

| Item | Change |
| --- | --- |
| `~/registry/config.yml` | `storage.delete.enabled: true`; new `notifications` block |
| `~/registry/compose.yaml` | Caddy joins `hub` and `tunnel`; new `hub-api`, `hub-web`, `trivy`; new networks |
| `~/registry/Caddyfile` | `servers :8088` options; `DELETE` refused on the registry site; new `:8088` hub site |
| `~/registry/auth/` | Owned by uid 10001 so `hub-api` can manage accounts; new `thomas-bot` user |
| `~/registry/hub/`, `trivy-cache/`, `trivy-java-cache/` | New directories and two secret files |
| `/usr/local/sbin/registry-gc` | Writes `hub/gc/last-run.json` after each sweep |
| systemd | New `trivy-java-db.service` and `.timer` |
| fail2ban | New `hub-auth` filter and jail, banning through Cloudflare. From `0.7.2`: the `registry-auth` jail bans every protocol, in `DOCKER-USER` |
| `cloudflared` | Joins the `tunnel` Docker network |
| OCI VNIC security rules and the instance's `iptables` | From `0.7.2`: UDP 443 opened in both, for HTTP/3 |
| `/usr/local/sbin/registry-ratelimit` | After `1.0.0`: a second rule, so the limit on new connections counts UDP 443 too |
| `~/registry/compose.yaml`, later | From `0.7.2`: Caddy publishes `443/udp`. From phase 8: `TOKEN_KEY_PATH`, `TOKEN_CERT_PATH` and the key mount on `hub-api`, `token.pem` on `registry`. From `1.1.0`: `scale: 3` on `hub-api` and `hub-web`, and new memory limits |
| `~/registry/Caddyfile`, later | From `0.7.2`: `h3` in the global `protocols` line, and h2c to `hub-api`. From phase 8: the registry site's `/token` route. From `1.1.0`: the `hub_api` snippet and the names of all replicas |
| `~/registry/config.yml`, later | From phase 8: `auth: token` in place of `auth: htpasswd` |
| `~/registry/hub/token.key`, `auth/token.pem` | From phase 8: the registry token signing key and its certificate |
| `hub/.env`, later | From phase 8: `MFA_ENCRYPT_KEY`; `REGISTRY_PASSWORD` removed, and `thomas-bot`'s htpasswd line |
| `hub.db` | Phase 7: the one-off owner backfill (`scripts/hub-backfill-owners`, `DRY_RUN` first) |
| Cloudflare | Published application `hub.tom-box.stream` on your tunnel; a rate-limiting rule; an API token for fail2ban |
| `deploy` user, `/usr/local/sbin/hub-deploy`, `/etc/sudoers.d/hub-deploy` | From `1.1.2`: GitHub deploys each release through them ([Deploys from GitHub](#deploys-from-github)) |
| Cloudflare, later | From `1.1.2`: `deploy.tom-box.stream` on your tunnel, behind an Access application with one service token |

### Have ready

**For phase 1**

- [ ] SSH to the instance, through your tunnel or your IP, and `sudo`.
- [ ] At least 3 GB free on `/` (`df -h /`). Each of the two Trivy databases is a few hundred MB or more, on the boot volume.
- [ ] A free volume backup slot for step 1. Always Free tenancies keep a maximum of five volume backups, boot and block volumes together. They refuse a sixth.
- [ ] Access to the Cloudflare dashboard for your zone, and the zone ID.
- [ ] Your registry username, which becomes the first admin (`HUB_ADMINS`). This runbook writes it as `thomas`.

**From phase 2**

- [ ] Your workstation with Docker Buildx and the source of `hub-api` and `hub-web`.

**From `0.7.2`**

- [ ] The OCI console for the instance's VNIC security rules.
- [ ] For the checks on your workstation, OpenSSL 3.5 or later and a `curl` with HTTP/3.

**By phase 10**

- [ ] At least 4 GB of free memory (`free -h`). The instance has 8 GB. The three services together use about 3.9 GB: `hub-api` 2.5 GB, `trivy` 1 GB and `hub-web` 384 MB. From `1.1.0`, all their limits add up to 5.25 GB: three times 1 GB, 1.5 GB and three times 256 MB.

## Part 1. Back up and prepare

**Phase 1, one time.** Nothing in this part interrupts the registry.

### Step 1. Back up the disk and copy the files

- **Purpose:** Make two ways back. The volume backup is the full fallback ([Full restore](#full-restore)). With the `.pre-hub` copies, you can remove the hub and keep all images pushed since ([Back to registry-only](#back-to-registry-only)).
- **Where:** OCI console, then OCI host
- **When:** Once, before any other change

1. In the OCI console, create a backup of the instance's boot volume. The registry continues to run.

> **Branch: a block volume is mounted under `~/registry`.** Put the boot volume and the block volume in one volume group. Back up the group, so that both backups are from the same moment.

**Expected:** The backup shows **Available**. Wait for this status before you continue.

2. On the host, copy the four files that this runbook changes. Each copy is next to its original.

> **CAUTION:** Run this block one time only. If you run it after you edit the files, it replaces the original copies, and the rollback no longer works.

```bash
cd ~/registry
for f in config.yml compose.yaml Caddyfile; do sudo cp -a $f $f.pre-hub; done
sudo cp -a /usr/local/sbin/registry-gc /usr/local/sbin/registry-gc.pre-hub
```

**Expected:** The commands print nothing.

### Step 2. Check the current setup

- **Purpose:** Make sure that the host agrees with the registry guide before you change it.
- **Where:** OCI host
- **When:** Once

```bash
cd ~/registry
sudo docker compose ps
grep -n rate_limit Caddyfile
grep -n 'context: ./caddy' compose.yaml
sudo docker version --format '{{.Server.Version}}'
```

**Expected**

| Command | Result | Meaning |
| --- | --- | --- |
| `docker compose ps` | `registry` and `caddy` run | The guide's setup is up |
| `grep -n rate_limit` | At least one line | The `caddy-ratelimit` build is in use |
| `grep -n 'context: ./caddy'` | One line | Caddy builds from `caddy/Dockerfile` |
| `docker version` | 23 or later | Docker can pull zstd layers |

> **Branch: `rate_limit` is missing.** Do the guide's **Rate limiting › 2. Request rate and timeouts** first. The hub listener needs that Caddy build.

### Step 3. Create the `thomas-bot` account

- **Purpose:** Give `hub-api` a registry account of its own.
- **Where:** OCI host
- **When:** Once

1. Make a password, then create the account. Save the output of the first command as the password of `thomas-bot`. Enter it when `htpasswd` asks for a password.

```bash
cd ~/registry
openssl rand -base64 24
sudo htpasswd -B -C 10 auth/htpasswd thomas-bot
```

2. Sign in to the registry with that password.

```bash
cd ~/registry
curl -s -o /dev/null -w '%{http_code}\n' -u thomas-bot https://registry.tom-box.stream/v2/
```

**Expected:** `200`, without a restart. `registry:3` reads htpasswd again when the file changes.

> **Branch: the result is `401`.** Run `sudo docker compose restart registry`, then do action 2 again.

### Step 4. Create the directories and set the owners

- **Purpose:** Give `hub-api` (uid 10001) the folders that it writes to, and the accounts file that it manages.
- **Where:** OCI host
- **When:** Once

```bash
cd ~/registry
sudo mkdir -p ~/registry/hub/{data,gc,trivy-client} ~/registry/trivy-cache ~/registry/trivy-java-cache/java-db
sudo chown 10001:10001 ~/registry/hub/{data,trivy-client} ~/registry/trivy-java-cache ~/registry/trivy-java-cache/java-db
sudo chown 10001:10001 ~/registry/auth ~/registry/auth/htpasswd
sudo touch ~/registry/hub/{.env,trivy.env}
sudo chmod 600 ~/registry/hub/{.env,trivy.env}
```

**Expected:** The commands print nothing.

- **`auth/htpasswd`** keeps mode 600. The registry can read it, because the registry runs as root.
- **`trivy-java-cache/java-db`** must exist now, because `hub-api` mounts it from phase 2. If it is missing, Docker creates it with root as the owner. Then the download in [step 24](#step-24-start-trivy-and-its-java-database), which runs as uid 10001, cannot write to it.

### Step 5. Write the two secret files

- **Purpose:** Put the secrets of `hub-api` and Trivy in files that only root can read.
- **Where:** OCI host
- **When:** Once

> **CAUTION:** Run this block one time only. `tee` replaces both files. A second run makes new secrets and removes each line that a later step adds.

1. Replace `<thomas-bot password>` with the password from step 3, then run the block.

```bash
cd ~/registry
sudo tee hub/.env >/dev/null <<EOF
REGISTRY_USER=thomas-bot
REGISTRY_PASSWORD=<thomas-bot password>
EVENTS_TOKEN=$(openssl rand -hex 32)
SESSION_SIGN_KEY=$(openssl rand -hex 32)
SESSION_ENCRYPT_KEY=$(openssl rand -hex 16)
HUB_ADMINS=thomas
EOF
sudo tee hub/trivy.env >/dev/null <<EOF
TRIVY_TOKEN=$(openssl rand -hex 32)
EOF
sudo grep EVENTS_TOKEN hub/.env
```

**Expected:** One line, `EVENTS_TOKEN=` and its value. Keep the value for [step 7](#step-7-edit-configyml).

### Step 6. Connect `cloudflared` to Caddy

- **Purpose:** Put `cloudflared` and Caddy on one Docker network, so that the tunnel can reach the hub.
- **Where:** OCI host
- **When:** Once

1. Create the network and connect the running container. The container does not restart.

```bash
cd ~/registry
sudo docker network create tunnel
sudo docker network connect tunnel <cloudflared container name>
sudo docker network inspect tunnel --format '{{range .Containers}}{{.Name}} {{end}}'
```

**Expected:** The last command prints the name of the `cloudflared` container.

2. Make the connection permanent. In the Compose file of `cloudflared`, add the network to its service and to the top-level `networks`:

```yaml
services:
  <cloudflared service name>:
    networks:
      - tunnel

networks:
  tunnel:
    external: true
```

> **CAUTION:** If your SSH session goes through the tunnel, do not recreate `cloudflared` now. This would cut the session. `cloudflared` reads the file at its next restart.

## Part 2. Rework the existing config

**Phase 1, one time.** Edit the files in place. Nothing reads them again until Part 3, so the registry continues to serve.

> **Branch: the host restarts before Part 3.** Caddy and the registry start with the new files. This does no damage, but complete Part 3 soon after.

### Step 7. Edit `config.yml`

- **Purpose:** Turn on the delete API for the hub, and send registry events to `hub-api`.
- **Where:** OCI host, `~/registry/config.yml`
- **When:** Once

1. Change the `delete` line.
2. Add the `notifications` block at the end of the file. Replace `<EVENTS_TOKEN from hub/.env>` with the value from step 5.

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

**Expected:** Nothing changes yet. Step 16 loads the file.

The hub deletes through `registry:5000`, inside Docker. Caddy blocks `DELETE` from outside (step 9).

### Step 8. Edit `compose.yaml`

- **Purpose:** Add the three hub services and their networks, and connect Caddy to them.
- **Where:** OCI host, `~/registry/compose.yaml`
- **When:** Once

1. Change the file to this content:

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
      context: ./caddy
    image: registry.tom-box.stream/thomas-hub/caddy:latest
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
      - tunnel
    security_opt:
      - "no-new-privileges:true"

  hub-api:
    image: registry.tom-box.stream/thomas-hub/api:v1.0.0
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
    image: registry.tom-box.stream/thomas-hub/web:v1.0.0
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
  tunnel:
    external: true
```

**Expected:** Nothing changes yet. Step 14 validates the file.

- **Changes:** `registry` stays the same. `caddy` gets two more networks. Three services and two networks are new.
- **Image tags:** The hub images show their final `v1.0.0` tags. Until phase 11, each deploy in Part 4 sets the tag that it ships.
- **Replicas and limits:** One container of each service runs here, with the limits of `1.0.0`. [Version 1.1.0](#version-110-three-replicas) changes both.
- **Services that run:** Only the services that you started so far run.

### Step 9. Edit the `Caddyfile`

- **Purpose:** Refuse `DELETE` on the registry site, and add the hub site that only the tunnel can reach.
- **Where:** OCI host, `~/registry/Caddyfile`
- **When:** Once

The file keeps your current global block and registry site. It adds the `servers :8088` options, the `DELETE` rule and the hub site.

1. Change the file to this content:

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

2. For phase 1, make the hub site a placeholder. Remove the `handle /api/*` block, and change the last `handle` block to this:

```
	handle {
		respond "Thomas' Hub is on its way." 200
	}
```

Part 4 puts both back: `/api/*` in [phase 2](#phase-2-api-skeleton), and `hub-web` in [phase 4](#phase-4-front-end-shell).

> **Branch: the registry site logs to `stdout`.** This is the case if you did not do the guide's fail2ban step. Keep that `log` block as it is.

**Expected:** Nothing changes yet. Step 14 validates the file.

### Step 10. Create the fail2ban jail

- **Purpose:** Ban an address at Cloudflare after five wrong passwords on the hub.
- **Where:** Cloudflare dashboard, then OCI host
- **When:** Once

1. In the Cloudflare dashboard, go to My Profile › API Tokens › Custom token. Create an API token with only **Zone · Firewall Services · Edit** on your zone.
2. Replace `<zone id>` and `<API token>` in the block. Then run the block on the host.

```bash
cd ~/registry
ls /etc/fail2ban/action.d/cloudflare-token.conf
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

**Expected:** `ls` prints the path of `cloudflare-token.conf`. This file must exist. The other commands print nothing.

> **CAUTION:** Do not restart fail2ban yet. The log file that the jail reads does not exist until Part 3. Step 17 restarts fail2ban.

### Step 11. Replace the GC script

- **Purpose:** Make each storage cleanup write a status file, so that the hub can show the last sweep.
- **Where:** OCI host, `/usr/local/sbin/registry-gc`
- **When:** Once

GC (garbage collection) removes the files that no image uses. The registry stops during each sweep.

1. Replace the file with this version:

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

**Expected:** Nothing runs yet. The first run is in [phase 7](#phase-7-deletes-activity-gc-card-fixes-and-readme).

How the script works:

- **Switch:** `DRY_RUN=1` is the default and only reports. `DRY_RUN=0` deletes.
- **Source:** This is the guide's script. The block in step 6 of the design doc replaces its trap and its `garbage-collect` lines.
- **After each sweep:** One `EXIT` trap restarts the registry first, even when the sweep fails. Then it writes `hub/gc/last-run.json` through a temporary file.
- **`result`:** The value is `ok` or `failed` (G3). If the registry does not restart, the result is also `failed`. A missing summary line or timer does not stop the script.
- **Times:** Both times are ISO 8601 with the offset of the host, as `date -Is` writes them. `nextRun` converts the systemd form, `Sun 2026-11-01 03:07:12 +07`. It stays empty when no run is scheduled.

### Step 12. Create the Java database timer

- **Purpose:** Prepare the daily download of Trivy's Java database. The units come from step 7 of the design doc.
- **Where:** OCI host
- **When:** Once

```bash
cd ~/registry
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

**Expected:** The commands print nothing. Do not enable the units now. [Step 24](#step-24-start-trivy-and-its-java-database) enables them in phase 10.

### Step 13. Set up Cloudflare

- **Purpose:** Publish the hub through the tunnel, and limit the rate of sign-ins at Cloudflare.
- **Where:** Cloudflare dashboard
- **When:** Once

**Publish the hub**

1. Delete any existing DNS record for `hub.tom-box.stream`.
2. Go to Zero Trust › Networks › Tunnels › your tunnel, and add a published application.
3. In the **Add published application** dialog, enter these values:

| Field | Value | Note |
| --- | --- | --- |
| **Subdomain** | `hub` | |
| **Domain** | Your zone | |
| **Path** | Empty | Every path goes to Caddy |
| **Service URL** | `http://caddy:8088` | Plain HTTP. TLS ends at Cloudflare, and the tunnel is encrypted |
| **Additional application settings** | Leave as they are | |

4. Select **Add route**.

**Expected:** Cloudflare creates the proxied DNS record. The hostname answers `502` until Part 3, then it serves the placeholder.

**Limit the sign-in rate**

5. Leave Zero Trust for the main dashboard (`dash.cloudflare.com`) and open your domain.
6. Go to Security › **Security rules** › Create rule › **Rate limiting rules**, and enter these values:

| Field | Value |
| --- | --- |
| When | URI Path equals `/api/auth/login` or `/api/auth/passkey/login` |
| Counted by | IP |
| Limit | More than 10 requests in 10 seconds |
| Action | Block for 10 seconds |

**Expected:** The rule is in the list of rate limiting rules.

- **Paths:** These are the two sign-in paths that Caddy's `hub_login` zone limits. Do not extend the rule to all of `/api/auth/`. The hub gets `/api/auth/me` again each time the tab gets the focus.
- **Free plan:** The plan has only these choices: one rule, the path field, IP, a 10-second period and a 10-second block. Every other option on the form (more characteristics, longer periods, throttling) is Enterprise.

**Keep two defaults**

7. Leave caching at its default. The default does not cache the JSON of the API.
8. Keep `registry.tom-box.stream` **DNS only** (grey cloud).

## Part 3. Switch over and check

**Phase 1, one time.** Do these steps in order. Caddy must refuse `DELETE` before the registry permits it. The registry is down for a few seconds, once, in step 16.

### Step 14. Validate the edited files

- **Purpose:** Find mistakes before they reach a running service.
- **Where:** OCI host
- **When:** Once. Use the same commands after any later change to these files

```bash
cd ~/registry
sudo docker compose config -q
sudo docker compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
```

**Expected:** The first command prints nothing. The second command ends with `Valid configuration`.

### Step 15. Switch Caddy

- **Purpose:** Load the new `Caddyfile`, so that Caddy refuses `DELETE` from outside.
- **Where:** OCI host
- **When:** Once

```bash
cd ~/registry
sudo docker compose up -d --no-deps --force-recreate caddy
sudo docker compose logs --tail 50 caddy
curl -s -o /dev/null -w '%{http_code}\n' -X DELETE https://registry.tom-box.stream/v2/test/alpine/manifests/1
```

**Expected:** `curl` prints `405`. Do not start step 16 until you see it.

### Step 16. Switch the registry

- **Purpose:** Load the new `config.yml`, with the delete API and the webhook.
- **Where:** OCI host
- **When:** Once

> **CAUTION:** The registry is down for a few seconds.

```bash
cd ~/registry
sudo docker compose up -d --force-recreate registry
curl -s -o /dev/null -w '%{http_code}\n' https://registry.tom-box.stream/v2/
```

**Expected:** `curl` prints `401`.

Until `hub-api` receives webhooks (phase 3), the registry logs failed deliveries and tries again with a longer delay. This is correct. Later, `hub-api` receives the events that the registry still holds. Its first full sync finds anything lost to a restart, with approximate push times.

### Step 17. Start the fail2ban jail

- **Purpose:** Start the `hub-auth` jail, now that Caddy writes the hub's log.
- **Where:** OCI host
- **When:** Once

```bash
cd ~/registry
sudo ls -l caddy/data/hub-access.log
sudo fail2ban-client -t && sudo systemctl restart fail2ban
sudo fail2ban-client status hub-auth
```

**Expected:** `ls` lists the log file, which must exist. The configuration test passes. The last command shows the status of `hub-auth`.

### Step 18. Do the phase 1 check

- **Purpose:** Show that webhooks, the tunnel, the `DELETE` rule and the ports are correct before phase 2.
- **Where:** OCI host and workstation
- **When:** Once

**Check the webhook**

1. On the host, find the name of the registry's network. Its usual name is `registry_backend`.

```bash
cd ~/registry
sudo docker network ls --filter name=backend --format '{{.Name}}'
```

2. Start a temporary listener in place of `hub-api`'s webhook port. If the network has a different name, change `registry_backend`.

```bash
cd ~/registry
sudo docker run --rm --network registry_backend --network-alias hub-api python:3.13-alpine python -u -c '
import http.server
class H(http.server.BaseHTTPRequestHandler):
    def do_POST(self):
        print(self.rfile.read(int(self.headers["Content-Length"]))[:400].decode())
        self.send_response(200)
        self.end_headers()
http.server.HTTPServer(("", 8081), H).serve_forever()'
```

3. On the workstation, push any image to the registry.

**Expected:** The listener prints an event with `"action":"push"` within seconds.

4. Stop the listener with Ctrl-C.

**Check the routes and ports**

5. Do each check in this table:

| Check | Where | Command | Expected |
| --- | --- | --- | --- |
| The hub goes through Cloudflare | Workstation | `curl -s https://hub.tom-box.stream` | The placeholder text |
| Outside deletes are blocked | Workstation | `crane delete registry.tom-box.stream/test/alpine:1` | `405` |
| Only Caddy publishes ports | OCI host | `sudo docker ps --format '{{.Names}} {{.Ports}}'` | Only `caddy` with 80 and 443 |
| No hub on the public IP | Workstation | `curl -sk --resolve hub.tom-box.stream:443:203.0.113.10 https://hub.tom-box.stream/` | TLS error: Caddy has no site for that name on 443 |
| 8088 is not reachable | Workstation | `nc -vz -w 3 203.0.113.10 8088` | Timeout or refused |

## Part 4. Deploy each build

Each phase from 2 to 10 ends with a deploy. You build the pre-release version, set its tag in `compose.yaml`, start the service, and do the check of that phase.

### Deploy at a glance

Do these rows in order for each deploy. Steps 19 and 20 are one-time preparation.

| Order | Do | Where | Skip it when |
| --- | --- | --- | --- |
| 1 | Make a volume backup by hand ([Backups](#backups)) | OCI console | Never: make one before any change |
| 2 | [Step 21](#step-21-build-and-push-the-images): build and push the images | Workstation | Never |
| 3 | [Step 22](#step-22-deploy-the-new-version), action 1: set the new tag in `compose.yaml` | OCI host | Never |
| 4 | [Step 22, branch A](#step-22-branch-a-the-build-has-a-new-migration): copy `hub/data` | OCI host | The build has no new migration |
| 5 | [Step 22, start the services](#step-22-start-the-services) | OCI host | Never |
| 6 | [Step 23](#step-23-do-the-phase-steps-and-checks): do the host steps and the check of the phase | By phase | Never |
| If a check fails | [Back one version](#back-one-version) | OCI host | |

Some phases have a host step that comes **before** `up -d`. Read the row of your phase in step 23 before you start step 22.

**Versions and tags**

- **Version:** Versions are named for the phase (`0.2.0` … `0.10.0`). A fix in a phase increases the patch number (`0.3.1`). The protocols work after phase 7 ships as `0.7.2`.
- **`vX.Y.Z`:** This tag is never overwritten. `compose.yaml` names this tag.
- **`latest`:** This tag moves to the newest push.

### Step 19. Prepare Buildx

- **Purpose:** Let the workstation build `linux/arm64` images and keep their zstd layers.
- **Where:** Workstation, in the folder that holds `hub-be/` and `hub-web/`
- **When:** Once

1. Log in to the registry.

```bash
cd ~/Coding/thomas-registry
docker login registry.tom-box.stream
```

**Expected:** `Login Succeeded`.

> **Branch: the workstation is not amd64.** Do not do action 2. Continue with action 3.

2. On an amd64 workstation, install the arm64 emulator.

```bash
cd ~/Coding/thomas-registry
sudo dnf install qemu-user-static-aarch64
cat /proc/sys/fs/binfmt_misc/qemu-aarch64
```

**Expected:** `cat` shows `enabled`, and an `F` in its flags. The package registers the emulator through `systemd-binfmt` at every boot, for Docker and for all other programs.

3. Create the builder and check the image store.

```bash
cd ~/Coding/thomas-registry
docker buildx create --name hub --use
docker buildx ls
docker info -f '{{.DriverStatus}}'
```

**Expected:** `docker buildx ls` shows `hub *`, with `linux/arm64` under PLATFORMS. `docker info` shows `io.containerd.snapshotter.v1`. With this image store, pushes keep the zstd layers.

### Step 20. Log the host in to its own registry

- **Purpose:** Let the host pull the hub images from its own registry.
- **Where:** OCI host
- **When:** Once

1. Log in with your account. Docker stores the login for root.

```bash
cd ~/registry
sudo docker login registry.tom-box.stream
curl -s -o /dev/null -w '%{http_code}\n' https://registry.tom-box.stream/v2/
```

**Expected:** `Login Succeeded`, then `401`.

> **Branch: `curl` cannot connect from the instance.** Add `127.0.0.1 registry.tom-box.stream` to `/etc/hosts`. Caddy answers on the published 443 port with the same certificate.

### Step 21. Build and push the images

- **Purpose:** Build the images of this version and push them to your registry.
- **Where:** Workstation, in the folder that holds `hub-be/` and `hub-web/`
- **When:** Each deploy

1. Make sure that `version` in `hub-be/build.gradle.kts` is the version to ship. The script reads it for both images.
2. Run the script.

```bash
cd ~/Coding/thomas-registry
scripts/push-images
```

**Expected:** The output for each image ends with `Platform: linux/arm64`.

The script builds each image into the workstation's Docker. Then it pushes the image with `docker push`, as `vX.Y.Z` and as `latest`. From phase 4, its `IMAGES` line also names `web:hub-web`. The section "Container images" of the back-end plan has the script.

> **Branch: only one image changed.** Give its name, `scripts/push-images api` or `scripts/push-images web`. Then change only that tag in step 22.

### Step 22. Deploy the new version

- **Purpose:** Run the new version on the host, with a way back.
- **Where:** OCI host
- **When:** Each deploy

1. In `compose.yaml`, set the `hub-api` image tag to the new `vX.Y.Z` tag. From phase 4, also set the tag of `hub-web`.
2. Find the branches that apply to this deploy, and do them now:

| Condition | Do |
| --- | --- |
| The build has a new migration. The Database table of the back-end plan lists them | [Branch A](#step-22-branch-a-the-build-has-a-new-migration) |
| This is the phase 3 deploy, or the `backend` network was made again | [Branch B](#step-22-branch-b-set-backend_subnet) |
| The row of your phase in [step 23](#step-23-do-the-phase-steps-and-checks) has a host step before `up -d` | That host step |
| None of these | Nothing |

3. Go to [Start the services](#step-22-start-the-services).

#### Step 22, branch A. The build has a new migration

**Purpose:** Keep a copy of the data from before the migration. [Back one version](#back-one-version) needs this copy.

Replace `vX.Y.Z` with the version that you deploy:

```bash
cd ~/registry
sudo docker compose stop hub-api && sudo cp -a hub/data hub/data.pre-vX.Y.Z
```

**Expected:** `hub-api` stops. `sudo ls hub` lists the copy.

#### Step 22, branch B. Set `BACKEND_SUBNET`

**Purpose:** Tell `hub-api` the address range that Docker gave the `backend` network. `0.3.0` stops at startup without this value.

Do this once, at the phase 3 deploy, before `up -d`:

```bash
cd ~/registry
echo "BACKEND_SUBNET=$(sudo docker network inspect -f '{{(index .IPAM.Config 0).Subnet}}' registry_backend)" | sudo tee -a hub/.env
sudo grep -c BACKEND_SUBNET hub/.env
```

**Expected:** `BACKEND_SUBNET=172.x.0.0/16`, then `1`.

> **Branch: the `backend` network was removed and made again** (`docker compose down`). The old range is no longer correct. Delete the `BACKEND_SUBNET` line from `hub/.env`, then run the block again.

#### Step 22, start the services

Make sure that each branch that applies is complete.

At the phase 8 deploy, add `MFA_ENCRYPT_KEY` to `hub/.env` before `up -d`, once: `0.8.0` stops at startup without it. Never make it again on a hub in use: a new key can't open the stored authenticator secrets (Rotating secrets).

```bash
cd ~/registry
echo "MFA_ENCRYPT_KEY=$(openssl rand -hex 32)" | sudo tee -a hub/.env >/dev/null
sudo grep -c MFA_ENCRYPT_KEY hub/.env   # 1
```

Then:

```bash
cd ~/registry
sudo docker compose up -d hub-api hub-web
sudo docker compose logs --tail 100 hub-api
sudo docker compose exec caddy wget -qO- http://hub-api:8080/api/system/health
```

> **Branch: phases 2 and 3.** `hub-web` does not exist yet. Use `sudo docker compose up -d hub-api`.

**Expected**

- The logs show the migrations that were applied. From phase 3, they also show that the first full sync finished. From `1.1.0`, one of the three replicas shows the migrations, and the one with the line `This replica leads` shows the sync.
- The health check prints `"registry":"up"`.

> **Branch: `hub-api` does not start, or the health check fails.** Go to [Back one version](#back-one-version).

### Step 23. Do the phase steps and checks

- **Purpose:** Do the host work of the phase, then show that the phase meets the design doc's check.
- **Where:** By phase
- **When:** Each deploy

1. Find the row of your phase.
2. Do its host step. The row tells you if the step comes before `up -d`.
3. Follow the link in the first column and do the check.

| Phase | On the host first | Details and check |
| --- | --- | --- |
| [2 · API skeleton](#phase-2-api-skeleton) | Add the `handle /api/*` block to the hub site and reload Caddy | Sign-in, rate limit and ban |
| [3 · Indexer and read model](#phase-3-indexer-and-read-model) | `BACKEND_SUBNET` in `hub/.env`: step 22's phase 3 lines (branch B), before its `up -d` | Tags, owners and pull counts |
| [4 · Front-end shell](#phase-4-front-end-shell) | Change the last `handle` block of the hub site, reload Caddy and start `hub-web` | Screens, languages and themes |
| [5 · Repository and image pages](#phase-5-repository-and-image-pages) | Nothing | Copied commands |
| [6 · Accounts and passkeys](#phase-6-accounts-and-passkeys) | Nothing | A new member and passkeys |
| [7 · Deletes, activity, GC card, fixes and README](#phase-7-deletes-activity-gc-card-fixes-and-readme) | [**Owner backfill**](#owner-backfill), then a GC dry run with `DRY_RUN=1` | Backfill, README, deletes, GC and Activity |
| [`0.7.2` · Protocols](#version-072-protocols) | **UDP 443 and h2c**, below, in its order: `hub-api`, then Caddy, the fallback check, the OCI rule, `iptables`, the fail2ban ban | HTTP/3, key exchange and h2c |
| [8 · Multi-factor authentication, tokens, System accounts](#phase-8-multi-factor-authentication-tokens-and-system-accounts) | [**Token cutover**](#token-cutover), whole. Its action 4 is the deploy, with step 22's phase 8 lines for `MFA_ENCRYPT_KEY` | Multi-factor authentication, tokens and System accounts |
| [9 · Retention](#phase-9-retention) | Nothing | Preview and cleanup of 15 tags |
| [10 · Scanning](#phase-10-scanning) | [Step 24](#step-24-start-trivy-and-its-java-database), before you deploy `hub-api` | Security checks and the crash check |
| [`1.1.0` · Three replicas](#version-110-three-replicas) | The section, in its order: the `Caddyfile` first, then `compose.yaml` | Six containers, one leader, and a killed leader |

#### Reload Caddy

Do this after each `Caddyfile` change.

```bash
cd ~/registry
sudo docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile
```

**Expected:** The command ends without an error.

#### Phase 2. API skeleton

**On the host first**

1. In the `Caddyfile`, put the `handle /api/*` block of step 9 back in the hub site, above the last `handle` block. Keep both `header_up` lines, `X-Real-IP` and `X-Forwarded-Proto`:

```
	handle /api/* {
		reverse_proxy hub-api:8080 {
			header_up X-Real-IP {client_ip}   # the visitor, from CF-Connecting-IP; replaces any value a client sends
			header_up X-Forwarded-Proto https   # the browser's scheme, read by hub-api's XForwardedHeaders
		}
	}
```

2. [Reload Caddy](#reload-caddy).

**Check**

| Check | How | Expected |
| --- | --- | --- |
| Your account signs in as admin | [Phase 2 commands](#phase-2-commands) | `"admin":true` |
| A wrong password is refused | Phase 2 commands | `401` |
| The sixth sign-in try in a minute is refused | Phase 2 commands | `429` (`rate_limited`) from `hub-api` |
| Five wrong passwords from another network ban that address | [Ban check](#ban-check) | Its next request gets Cloudflare's `403` with error `1006` |

##### Phase 2 commands

- **Purpose:** Test sign-in, the rate limit and the session cookie.
- **Where:** Workstation

`login` tries one password. It prints the status, then the error code from the body. This code is hub-api's JSON `code`, or the `1006` or `1015` that Cloudflare puts in its own pages. `HUB` is the only line that names the hub, and has no slash at the end. `hub-api` also checks this value as the `Origin`.

The commands write `hub.cookies` and `login.out` to the current folder. The ban check removes them.

1. Set the address, the password and the `login` function.

```bash
cd ~
HUB=https://hub.tom-box.stream
printf 'Password: '; read -rs PW; echo
login() {
  curl -sS -o login.out -w '%{http_code} ' -b hub.cookies -c hub.cookies \
    -H "Origin: $HUB" -H 'Content-Type: application/json' \
    -d "$(printf '{"username":"thomas","password":"%s"}' "$1")" "$HUB/api/auth/login"
  grep -oE '"code":"[a-z_]+"|10(06|15|20)' login.out | head -1 | tr -d '\n'; echo
}
```

2. In the same shell, try the sign-ins.

```bash
cd ~
login wrong-password
for i in 1 2 3 4; do login "$PW"; done
login "$PW"
curl -sS -b hub.cookies "$HUB/api/auth/me"
awk '/__Host-session/ {print "Secure:", $4}' hub.cookies
```

**Expected**

| Line | Result |
| --- | --- |
| `login wrong-password` | `401` |
| The `for` loop | `204`, four times |
| The last `login "$PW"` | `429 "code":"rate_limited"`, from `hub-api` |
| `curl …/api/auth/me` | `"admin":true` |
| `awk` | `Secure: TRUE` |

> **Branch: the account has multi-factor authentication (from phase 8).** The password alone no longer signs in. The `for` loop prints `200`, four times. `curl …/api/auth/me` answers `401`, and `awk` prints nothing. The first line and the `429` stay the same.

`hub-api` counts every try toward its limit, right password or wrong. fail2ban counts only wrong passwords. This run has one wrong password, so it shows the `429` and does not cause a ban.

> **Branch: a result is different.** Go to [Refused sign-ins and bans](#refused-sign-ins-and-bans).

##### Ban check

- **Purpose:** Show that five wrong passwords ban an address at Cloudflare.
- **Where:** Workstation, on another network

> **CAUTION:** This check bans the address that you use, for an hour. First move the workstation to another network, such as a phone hotspot. Then the ban does not lock out your usual address.

Use the shell of the phase 2 commands, so that `HUB` and `login` are still set.

1. Send five wrong passwords.

```bash
cd ~
for i in 1 2 3 4 5; do login wrong-password; done
```

**Expected:** `401`, five times. fail2ban then bans this address.

2. Wait until Cloudflare applies the ban. The loop checks for a maximum of one minute.

```bash
cd ~
for i in $(seq 12); do
  code=$(curl -sS -o health.out -w '%{http_code}' "$HUB/api/system/health")
  if [ "$code" = 403 ] && grep -q 1006 health.out; then echo "banned: 403, error 1006"; break; fi
  sleep 5
done
rm -f hub.cookies login.out health.out
```

**Expected:** `banned: 403, error 1006`.

3. Lift the ban with the next section.

##### Refused sign-ins and bans

- **Purpose:** Find which layer refused a sign-in, and lift a ban.
- **When:** Any time that a sign-in or a request to the hub is refused

| Response | From | Meaning | Do |
| --- | --- | --- | --- |
| `429` with `"code":"rate_limited"` | `hub-api` | Its sign-in limit. The phase 2 check expects this on the sixth try | Wait a minute |
| `403` with `1006` in the body | Cloudflare | fail2ban banned the address for an hour, through a Cloudflare IP Access rule | Lift the ban, below |
| `429` with `1015` in the body | Cloudflare | Its rate-limiting rule: more than 10 requests to the two sign-in paths in 10 seconds | Wait a minute and run again more slowly |
| `429` with no code in the body | Caddy | Its `hub_login` zone: more than 10 sign-in tries in a minute | Wait a minute |

**Lift a ban**, on the OCI host:

```bash
cd ~/registry
sudo fail2ban-client status hub-auth
sudo fail2ban-client set hub-auth unbanip <ip>
```

**Expected:** The first command lists the banned addresses. The second command deletes the Cloudflare rule for the address.

While an address is banned, every proxied hostname in your zone answers it with `403` and error `1006`. `registry.tom-box.stream` is DNS-only, so the ban has no effect on pushes and pulls.

> **Branch: the first `login` of the phase 2 commands already gets `1006`.** An earlier run in the last 10 minutes banned your address. Lift the ban and start again.

#### Phase 3. Indexer and read model

**On the host first:** [Step 22, branch B](#step-22-branch-b-set-backend_subnet), before `up -d`.

**Check**

| Check | How | Expected |
| --- | --- | --- |
| Tags, digests, platforms and owners | Compare three images, one multi-arch, with `crane ls`, `crane manifest` and the push log | They match |
| Pull count | One `docker pull` of an image that the machine does not have | The tag's pull count goes up by exactly 1 |
| Pull counts after a full sync | Wait 15 minutes, or run `sudo docker compose restart hub-api` | Every count is unchanged |
| Owners in two repositories | Let another account push one of your images to a second repository | The hub shows that account as owner there, and you as owner in the first |

#### Phase 4. Front-end shell

**On the host first**

1. In the `Caddyfile`, change the last `handle` block of the hub site. `reverse_proxy` replaces the placeholder `respond`:

```
	handle {
		reverse_proxy hub-web:3000
	}
```

2. [Reload Caddy](#reload-caddy).
3. Start `hub-web` ([step 22, start the services](#step-22-start-the-services)).

**Check**

| Check | How | Expected |
| --- | --- | --- |
| Sign-in | Open `https://hub.tom-box.stream` and sign in | The top bar shows **Admin** |
| Screens | Use the Acceptance checks of the front-end plan, in light, dark and Vietnamese | They pass for these screens |
| Theme | Set the theme to System, then change the device between light and dark | The page follows the device |

#### Phase 5. Repository and image pages

**On the host first:** Nothing.

**Check:** Copy each command that the pages show and run it as pasted. Each command works.

#### Phase 6. Accounts and passkeys

**On the host first:** Nothing.

**Check**

1. Add a new member and sign in as this member with the generated password.
2. Enroll Windows Hello and an Android passkey. For Android, use Google Password Manager, plus Samsung Pass on a Galaxy phone.
3. Sign in with each passkey.

**Expected:** Each sign-in works.

4. Remove the member, then try a passkey sign-in again.

**Expected:** The sign-in fails.

#### Phase 7. Deletes, activity, GC card, fixes and README

**On the host first**

1. Do the [Owner backfill](#owner-backfill).
2. Do a GC dry run, so that the Storage cleanup card has data.

> **CAUTION:** The registry stops during the sweep. Run the script itself, as shown. Do not use `systemctl start registry-gc.service`. The service runs live (`DRY_RUN=0`) when the guide's drop-in is in place.

```bash
cd ~/registry
sudo DRY_RUN=1 /usr/local/sbin/registry-gc
sudo cat hub/gc/last-run.json
```

**Expected:** The file shows `"result":"ok"`, `"dryRun":1` and an ISO 8601 `nextRun`. The Storage cleanup card shows "Would remove {count} unused files (dry run)".

**Check**

| Check | How | Expected |
| --- | --- | --- |
| Backfill | Open `aibox/app` | Every pre-hub tag shows `thomas` and its push time with no `~` |
| README | Save a README with an uploaded image. Then try an SVG | The README shows. The SVG is refused with its toast |
| `thomas-bot` sign-in | Use `thomas-bot`'s password at Sign in | "System accounts can't sign in to the hub" |
| Delete rights | As a member, delete your own scratch image and one of the admin's | The first delete works. The second gets `403` |
| Admin deletes | As the admin, delete both | Both show in Activity |
| GC dry run | Run the dry run again ([Storage cleanup](#storage-cleanup)) | The dry run lists both |
| GC live run | Do the live run, below | The space is free |
| Unexpected pull | On the workstation, `docker pull` with `thomas-bot`'s password | Activity shows the pull as **Unexpected** |

> **CAUTION:** `DRY_RUN=0` deletes files permanently. Only a volume backup can bring them back. Read the output of the dry run first.

```bash
cd ~/registry
sudo DRY_RUN=0 /usr/local/sbin/registry-gc
```

##### Owner backfill

- **Purpose:** Give each tag from before the hub its owner, `thomas`, and its real push time.
- **Where:** Workstation, then OCI host
- **When:** Once, in phase 7
- **Switch:** `DRY_RUN=1` (the default) only prints. `DRY_RUN=0` writes to `hub.db`

Tags pushed before the hub have no owner and a `~` time. `scripts/hub-backfill-owners` is in the folder that holds both projects. The script reads the push time from the modification time of the registry's own tag `link` file. It changes only rows with an empty `pushed_by`.

1. On the host, make sure that `sqlite3` is installed. If `sqlite3 --version` finds none, install it with the host's package manager.
2. On the workstation, copy the script to the host.

```bash
cd ~/Coding/thomas-registry
scp scripts/hub-backfill-owners thomas@<host>:~/
```

3. On the host, preview the changes.

```bash
cd ~/registry
sudo DRY_RUN=1 ~/hub-backfill-owners
```

**Expected:** One line for each tag: repository, tag, owner `thomas` and push time. The script writes nothing.

> **CAUTION:** The next block writes to `hub.db`. `hub-api` is down while the script runs. The block first copies the data, so that you can undo the change.

4. Stop `hub-api`, copy its data, write the changes, and start `hub-api`.

```bash
cd ~/registry
sudo docker compose stop hub-api && sudo cp -a hub/data hub/data.pre-backfill
sudo DRY_RUN=0 ~/hub-backfill-owners
sudo docker compose start hub-api
```

**Expected:** The script writes one transaction and prints the rows that it changed.

5. Preview again.

```bash
cd ~/registry
sudo DRY_RUN=1 ~/hub-backfill-owners
```

**Expected:** The script prints nothing, because no rows without an owner remain. On the Repository page, every pre-hub tag shows "by thomas" and its push time without `~`.

> **Branch: undo the backfill.** Stop `hub-api` and put `hub/data.pre-backfill` back as `hub/data`. Then start `hub-api`.

#### Version 0.7.2. Protocols

**On the host first:** [UDP 443 and h2c](#udp-443-and-h2c), in its order. It includes the deploy of `0.7.2`.

**Check**

| Check | Expected |
| --- | --- |
| `curl --http3` | Answers |
| `openssl s_client` with `X25519MLKEM768` | Completes |
| An HTTP/2 prior-knowledge request inside the `hub` network | `hub-api` answers `HTTP/2 200` |
| The hub through Caddy | Works as before |
| Chrome on the hub | Shows `X25519MLKEM768` |
| The fail2ban filters | Still match an HTTP/3 line |

##### Remove old checks from Activity

- **Purpose:** Remove the "Pulled" rows that were only checks, and lower the pull counts that they raised.
- **Where:** Workstation, then OCI host
- **When:** Once, after the `0.7.2` deploy. From `0.7.2`, `hub-api` no longer records checks
- **Switch:** `DRY_RUN=1` (the default) only prints. `DRY_RUN=0` writes to `hub.db`

`scripts/hub-drop-checks` compares each "Pulled" row with Caddy's access log. A row is a check if the same machine did not download the image's manifest in the next 30 seconds. Rows by `containerd` are also checks: `push-images` made them until `0.7.2`. The script does not touch **Unexpected** rows, or rows that are older than the log.

1. On the workstation, copy the script to the host.

```bash
cd ~/Coding/thomas-registry
scp scripts/hub-drop-checks thomas@<host>:~/
```

2. On the host, preview the rows.

```bash
cd ~/registry
sudo DRY_RUN=1 ~/hub-drop-checks
```

**Expected:** One line for each check: ID, time, image and tool. The script writes nothing. If a row is a real pull, stop here.

> **CAUTION:** The next block deletes these rows from `hub.db`. `hub-api` is down while the script runs. The block first copies the data, so that you can undo the change.

3. Stop `hub-api`, copy its data, delete the rows, and start `hub-api`.

```bash
cd ~/registry
sudo docker compose stop hub-api && sudo cp -a hub/data hub/data.pre-checks
sudo DRY_RUN=0 ~/hub-drop-checks
sudo docker compose start hub-api
```

**Expected:** The script prints the same lines, and deletes these rows in one transaction.

4. Preview again.

```bash
cd ~/registry
sudo DRY_RUN=1 ~/hub-drop-checks
```

**Expected:** The script prints nothing, and no error.

> **Branch: undo the change.** Stop `hub-api` and put `hub/data.pre-checks` back as `hub/data`. Then start `hub-api`.

##### UDP 443 and h2c

**UDP 443 and h2c** (`0.7.2`). Caddy gets two changes: HTTP/2 cleartext to `hub-api`, and HTTP/3 on the registry site. Keep this order. A `hub-api` older than `0.7.2` can't answer h2c, so it is deployed first. HTTP/3 needs UDP 443 open in two places, and neither is enough alone: the VNIC's security rules in the OCI console, and the instance's own `iptables`. Both stay closed until the fallback check passes.

1. **hub-api:** deploy `0.7.2` (step 22). It answers HTTP/1.1 and h2c on the same port, so it works with Caddy as it is.
2. **Caddy:** copy both files, then make three edits.

```bash
cd ~/registry
sudo docker compose exec caddy caddy version                    # v2.10 or later: X25519MLKEM768 by default
for f in compose.yaml Caddyfile; do sudo cp -a $f $f.pre-h3; done
```

   - `Caddyfile`, global block: `protocols h1 h2` becomes `protocols h1 h2 h3`. Without `h3`, Caddy never answers HTTP/3, whatever ports are open.
   - `Caddyfile`, hub site: the `/api/*` `reverse_proxy` gets `transport http { versions h2c }`, on three lines as in the design doc, step 5.
   - `compose.yaml`: `caddy`'s `ports` gets `- "443:443/udp"`.

   If the version is older than v2.10, run `sudo docker compose build --pull caddy` first. Then validate, and recreate Caddy. The registry and the hub are down for a few seconds:

```bash
sudo docker compose config -q
sudo docker compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile   # Valid configuration
sudo docker compose up -d --no-deps --force-recreate caddy
curl -sS https://hub.tom-box.stream/api/system/health           # "registry":"up" through Caddy, now over h2c
sudo docker run --rm --network registry_hub curlimages/curl:8.11.1 --http2-prior-knowledge -sS -o /dev/null -w '%{http_version} %{http_code}\n' http://hub-api:8080/api/system/health   # 2 200
```

3. **Fallback check,** from your workstation. Caddy now offers HTTP/3, and UDP 443 is still closed:

```bash
curl -sSI https://registry.tom-box.stream/v2/ | grep -i alt-svc                                      # h3=":443": HTTP/3 is offered
curl --http3-only -m 5 -sS https://registry.tom-box.stream/v2/                                       # times out: the port is closed
curl --http3 -sS -o /dev/null -w '%{http_version} %{http_code}\n' https://registry.tom-box.stream/v2/   # 2 401: falls back to TCP
docker pull registry.tom-box.stream/test/alpine:1                                                    # works over TCP
```

4. **OCI:** in the OCI console, open the instance's VNIC security rules (its network security group, or the subnet's security list) and add an ingress rule: source `0.0.0.0/0`, protocol UDP, destination port 443, beside the existing TCP 443 rule.
5. **`iptables`:** insert the rule before the image's final `REJECT`, then save it so it survives a reboot.

```bash
sudo iptables -L INPUT --line-numbers -n | tail -3               # note the REJECT rule's number, N
sudo iptables -I INPUT N -p udp --dport 443 -m state --state NEW -j ACCEPT
sudo iptables -L INPUT --line-numbers -n | grep -B1 REJECT       # the UDP 443 ACCEPT sits just above REJECT
sudo netfilter-persistent save                                   # writes /etc/iptables/rules.v4
```

6. **fail2ban:** make the guide's `registry-auth` ban cover UDP. In `/etc/fail2ban/jail.d/registry.local`, replace the `banaction` line with these three. Skip this if you never made that jail.

```ini
protocol  = all
chain     = DOCKER-USER
banaction = iptables-allports
```

   Then check it with an address reserved for documentation:

```bash
sudo fail2ban-client -t && sudo systemctl restart fail2ban
sudo fail2ban-client set registry-auth banip 192.0.2.1; sleep 2
sudo iptables -S | grep -- '-j f2b-registry-auth'                # -A DOCKER-USER -j f2b-registry-auth: no -p, so every protocol
sudo fail2ban-client set registry-auth unbanip 192.0.2.1
```

7. **Checks,** from your workstation:

```bash
for v in --http3-only --http2 --http1.1; do curl $v -sSI https://registry.tom-box.stream/v2/ | head -1; done   # HTTP/3 401, HTTP/2 401, HTTP/1.1 401
for g in X25519MLKEM768 X25519; do openssl s_client -groups $g -connect registry.tom-box.stream:443 </dev/null 2>/dev/null | grep -iE 'group|temp key'; done   # Negotiated TLS1.3 group: X25519MLKEM768, then Peer Temp Key: X25519
curl --http3-only -sSI -u nobody:wrong https://registry.tom-box.stream/v2/ | head -1   # HTTP/3 401, with a wrong password for the filter check
```

   and on the host, where the filter reads the wrong-password request you just made. It skips a `401` without credentials, because every docker client gets one first:

```bash
sudo fail2ban-regex "$(sudo grep 'HTTP/3.0' caddy/data/access.log | tail -1)" registry-auth | grep Failregex   # Failregex: 1 total
```

Then, in Chrome on `https://hub.tom-box.stream`, DevTools › Security shows `X25519MLKEM768`. In Cloudflare, Speed › Optimization › Protocol shows HTTP/3 on, and `cloudflared`'s log shows its connections registered over `quic`. Keep `cloudflared`'s `--protocol quic` and `--post-quantum`: this link has no HTTP/2 fallback, on purpose.

To close the port again, remove both the OCI rule and the `iptables` rule (`sudo iptables -D INPUT -p udp --dport 443 -m state --state NEW -j ACCEPT && sudo netfilter-persistent save`).

##### Connection limit on UDP 443

- **Purpose:** Limit new HTTP/3 connections from one address, as the guide's rule does for TCP.
- **Where:** OCI host, then workstation
- **When:** Once, after UDP 443 is open

> **Branch: `/usr/local/sbin/registry-ratelimit` does not exist.** Do the guide's **Rate limiting › 1. Connection rate per IP** first.

1. Look at the script. Then add the second rule to its end. `$IF` is the public interface, which the first lines of the script set.

```bash
cd ~/registry
grep -n 'IF=' /usr/local/sbin/registry-ratelimit
ip route show default
```

**Expected:** One line that sets `IF`, to the same name that stands after `dev` in the second line. If the file is missing or has no `IF=` line, stop: the next block would make a script that cannot run.

> **Branch: the two names differ.** The guide's rule watches the wrong card and has never dropped anything. Set `IF` in the script to the name after `dev`. Then run `sudo iptables -L DOCKER-USER --line-numbers -n -v`, and take out the old `limit` line with `sudo iptables -D DOCKER-USER <number>`.

```bash
cd ~/registry
sudo tee -a /usr/local/sbin/registry-ratelimit >/dev/null <<'EOF'

UDP="-i $IF -p udp --dport 443 -m conntrack --ctstate NEW \
  -m hashlimit --hashlimit-name registry-udp --hashlimit-mode srcip \
  --hashlimit-above 30/minute --hashlimit-burst 60 -j DROP"
iptables -C DOCKER-USER $UDP 2>/dev/null || iptables -I DOCKER-USER $UDP
EOF
```

2. Run the script, then read the rules. `registry-ratelimit.service` runs the same script each time Docker starts.

```bash
cd ~/registry
sudo /usr/local/sbin/registry-ratelimit
sudo iptables -L DOCKER-USER -v -n | grep limit
```

**Expected:** Two `DROP` lines, one with `udp dpt:443` and one with `tcp`, both with `limit: above 30/min burst 60`. If you run the script again, there are still two.

3. On the workstation, open 90 connections at the same time. Then make one over HTTP/2.

```bash
cd ~
URL=https://registry.tom-box.stream/
seq 90 | xargs -P 90 -I{} curl --http3-only -m 3 -s -o /dev/null -w '%{http_code}\n' $URL | sort | uniq -c
curl --http2 -sS -o /dev/null -w '%{http_version} %{http_code}\n' $URL
```

**Expected:** About 30 times `404` and about 60 times `000`, then `2 404`. `curl` opens an HTTP/3 connection with two packets, and the rule counts both. If all 90 answer, the rule watches the wrong card: see action 1. Caddy answers `404` outside `/v2/`, and the check needs such an address: Caddy allows only 30 requests a minute to `/v2/` itself and answers the rest with `429`. HTTP/3 from your address works again within a minute or two.

> **Branch: take the rule out.** Delete the lines of action 1 from the script. Then run `sudo iptables -L DOCKER-USER --line-numbers -n`, and `sudo iptables -D DOCKER-USER <number>` with the number of the `udp` line.

#### Phase 8. Multi-factor authentication, tokens and System accounts

**On the host first**

Do the [Token cutover](#token-cutover). Its action 4 deploys the phase 8 `hub-api` and `hub-web` with [step 22](#step-22-start-the-services), which also makes `MFA_ENCRYPT_KEY`. Make that key there, once.

**Check:** This is the design doc's phase 8 check.

| Check | Expected |
| --- | --- |
| Open the hub in a tab that was signed in before the deploy | The sign-in page: the migration ended every session |
| An admin without multi-factor authentication signs in | The admin can open only the setup |
| Sign in with an authenticator code, then with a recovery code | Each one works |
| After the cutover, `docker login` with your password | Refused with the MFA message |
| `docker login` with an access token | Works |
| Push with a read-only token | Refused |
| Push with a System account | Works only inside its pattern |
| Sign in to the hub with a System account | Refused |

##### Token cutover

- **Purpose:** Move the registry from `auth: htpasswd` to `auth: token`, with `hub-api` as its token server.
- **Where:** OCI host, workstation and each machine that uses the registry
- **When:** Once, in phase 8
- **Way back:** [Back from token auth](#back-from-token-auth)

> **CAUTION:** Admins must use multi-factor authentication. After the switch in action 8, their passwords no longer work for `docker`. Before the switch, make an access token for every machine that is logged in as an admin (action 6). Each machine logs in with its token immediately after the switch (action 10), because the registry accepts tokens only then.

**Prepare**

1. **Key pair.** On the host, make the signing key and its certificate.

```bash
cd ~/registry
sudo openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out hub/token.key
sudo openssl req -new -x509 -key hub/token.key -out auth/token.pem -days 3650 -subj "/CN=thomas-hub"
sudo chown 10001:10001 hub/token.key && sudo chmod 600 hub/token.key
```

**Expected:** `hub/token.key` and `auth/token.pem` exist.

2. **Mounts.** In `compose.yaml`, add these lines to `registry` and `hub-api`:

```yaml
services:
  registry:
    volumes:
      - ./auth/token.pem:/etc/distribution/token.pem:ro
  hub-api:
    environment:
      TOKEN_KEY_PATH: /keys/token.key
      TOKEN_CERT_PATH: /auth/token.pem
    volumes:
      - ./hub/token.key:/keys/token.key:ro
```

3. **Route.** In the `Caddyfile`, find the registry site: the block that starts with `registry.tom-box.stream {`. Add the `handle /token` block inside it, directly above its line `reverse_proxy registry:5000`. Do not put it in the global block at the top of the file (`{`), or in the hub site (`http://:8088 {`).

The registry site then looks like this. Each `# …` line stands for lines that you do not change:

```
registry.tom-box.stream {
	# … rate_limit, @notapi, @delete and header

	handle /token {
		rewrite * /api/registry/token?{query}
		reverse_proxy hub-api:8080 {
			header_up X-Real-IP {remote_host}   # direct clients, no Cloudflare on this site
		}
	}

	reverse_proxy registry:5000

	# … log
}
```

The `respond @notapi 404` line above it can stay: Caddy runs `handle` before `respond`. Then [reload Caddy](#reload-caddy), and run this on the workstation:

```bash
curl -s https://registry.tom-box.stream/token; echo
```

**Expected:** `{"code":"not_found","message":"Not found"}`. This answer comes from `hub-api`, which has no token route before action 4. An empty line means that the block is not in the registry site, or that Caddy did not reload.

4. **Deploy.** Deploy the phase 8 `hub-api` and `hub-web` ([step 22](#step-22-deploy-the-new-version)). From here until the switch in action 8, the registry doesn't trust `hub-api`'s own tokens yet: the hub says **Offline** and shows its last sync, and deletes answer `503`. Pushes and pulls with passwords still work. Step 22's health check prints `"registry":"down"` here, and its logs show no `Full sync finished` line: both are expected until action 8, not a reason to go back. In their place, the logs warn `Full sync skipped: the registry doesn't trust hub-api's token: check auth/token.pem`, at the start and every 15 minutes. A push in this time also logs one `Worker failed` with `The registry is unavailable`. Action 8 turns the health check to `up`, and the next full sync, within 15 minutes, catches up. Go on through action 8 without a break.
5. **Token check.** Test a token before the registry trusts it. Your first sign-in after the deploy is a setup session (the check's second row): in Settings › Sign-in, generate the recovery codes and save them first, and set up the authenticator app, which the check uses. This order needs a passkey on your account. Without one, set up the authenticator app first: it ends with the codes. Then, in Settings › Access tokens, make the workstation's token, with **Read and write**. Then run this on the workstation:

```bash
cd ~/Coding/thomas-registry
curl -s -u thomas:<access token> 'https://registry.tom-box.stream/token?service=registry.tom-box.stream&scope=repository:test/alpine:pull' | head -c 60; echo
```

**Expected:** `{"token":"eyJ...`

Then test the request that Docker sends first:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://registry.tom-box.stream/token
```

**Expected:** `405`. Docker then asks again with `GET`.

> **Branch: any other code.** Do not do the switch: `docker pull` and `docker push` can fail after it. After a `403`, the `hub-api` that runs is older than this check. Go to [Back one version](#back-one-version), case B.

6. **Machines.** Find each machine that is logged in as an admin: the workstation (`push-images`), the host itself (root's Docker, logged in at [step 20](#step-20-log-the-host-in-to-its-own-registry) to pull the hub's images), the Jetson devices and any others. For each one but the workstation, which has action 5's token, make an access token with the name of the machine. Select **Read** for a machine that only pulls. Keep each token until action 10: the registry accepts tokens only after the switch.

**Switch**

7. On the host, copy `config.yml`.

```bash
cd ~/registry
sudo cp -a config.yml config.yml.pre-token
```

8. In `config.yml`, replace the `auth:` block with the `token` block of the design doc (step 3):

```yaml
auth:
  token:
    realm: https://registry.tom-box.stream/token
    service: registry.tom-box.stream
    issuer: thomas-hub
    rootcertbundle: /etc/distribution/token.pem
```

Then restart the registry:

```bash
cd ~/registry
sudo docker compose up -d --force-recreate registry
sudo docker compose logs --tail 20 registry
```

**Expected:** The logs show no auth errors. Step 22's health check prints `"registry":"up"`.

> **Branch: the logs show auth errors, or logins fail.** Go to [Back from token auth](#back-from-token-auth).

**Check**

9. On the workstation, log in with your password.

```bash
docker logout registry.tom-box.stream && docker login registry.tom-box.stream -u thomas
```

**Expected:** Refused, with "Multi-factor authentication is on. Use an access token from hub.tom-box.stream".

10. Log in with the workstation's access token, then pull and push.

```bash
docker login registry.tom-box.stream -u thomas
docker pull registry.tom-box.stream/test/alpine:1 && docker push registry.tom-box.stream/test/alpine:1
```

**Expected:** `Login Succeeded`. The pull and the push work. Activity shows them by `thomas`. Then log in the same way on each other machine from action 6, with its own token; on the host, as root: `sudo docker login registry.tom-box.stream -u thomas`. The Last used column in Settings › Access tokens shows each machine that has pulled or pushed.

11. Log in as a member without multi-factor authentication, with the member's password.

**Expected:** The login works.

12. Check a System account. Add `ci-test` with the scope `scratch/* · push`. Run `docker login` with its secret, then push to `scratch/x` and to `test/x`.

**Expected:** The push to `scratch/x` works. The push to `test/x` gets `denied`.

**Tidy up**

> **CAUTION:** Do these actions only after the phase 8 check passes. [Back from token auth](#back-from-token-auth) uses the `thomas-bot` line and `REGISTRY_PASSWORD` that they remove.

13. Remove the `thomas-bot` line from `auth/htpasswd`.

```bash
cd ~/registry
sudo htpasswd -D auth/htpasswd thomas-bot
```

14. Remove `REGISTRY_PASSWORD` from `hub/.env`, then load the file.

```bash
cd ~/registry
sudo docker compose up -d hub-api
```

15. **fail2ban.** Point the `registry-auth` filter at `/token`, where a wrong password now fails (design doc, step 5). The jail does not change. Skip this action if you never made that jail.

On the host, copy the filter and look at it. Continue only if it has no lines other than `failregex` and `datepattern` under `[Definition]`. If it has more, keep those lines when you write the new filter.

```bash
sudo cp -a /etc/fail2ban/filter.d/registry-auth.conf /etc/fail2ban/filter.d/registry-auth.conf.pre-token
sudo cat /etc/fail2ban/filter.d/registry-auth.conf
```

Write the new filter, then restart fail2ban. It counts only a `401` to a request that sent a login, so a machine that is not logged in is not banned.

```bash
sudo tee /etc/fail2ban/filter.d/registry-auth.conf >/dev/null <<'EOF'
[Definition]
failregex = ^.*"client_ip":"<HOST>".*"uri":"/token(\?[^"]*)?".*"Authorization":.*"status":401
datepattern = "ts":{EPOCH}
EOF
sudo fail2ban-client -t && sudo systemctl restart fail2ban
```

**Expected:** The test of the configuration passes, and fail2ban restarts with no error.

On the workstation, log in with a wrong password, one time only. More tries can ban your address.

```bash
docker login registry.tom-box.stream -u thomas
```

Then, on the host, check that the filter finds that login:

```bash
cd ~/registry
sudo fail2ban-regex "$(sudo grep '"uri":"/token' caddy/data/access.log | grep '"status":401' | tail -1)" registry-auth | grep Failregex
```

**Expected:** `Failregex: 1 total`. Then log the workstation in again with its access token.

> **Branch: your address is banned.** On the host, run `sudo fail2ban-client set registry-auth unbanip <ip>`.

#### Phase 9. Retention

**On the host first:** Nothing.

**Check:** Use a scratch repository with 15 tags and a rule of its own. The general rule stays on **Preview only**.

1. On the workstation, make the 15 tags, oldest first: `latest`, `v1`, then `1` to `13`. `hub-api` keeps push times to the second, so the block waits between two tags.

```bash
cd ~
REPO=registry.tom-box.stream/scratch/cleanup
crane copy --platform linux/arm64 mirror.gcr.io/library/busybox:1.36 ${REPO}:latest
for tag in v1 {1..13}; do sleep 1; crane tag ${REPO}:latest $tag; done
crane ls $REPO | wc -l
```

**Expected:** `15`. The repository shows 15 tags in the hub.

2. In the hub, open `scratch/cleanup` › Tag cleanup. Select **Custom**. Type `10` in "Always keep the newest" and clear "Remove the rest after". Keep `latest`, `v*` and **Preview only**. **Save**.

**Expected:** Removed tonight lists exactly `3 tags`: `1`, `2` and `3`. It skips `latest` and `v1`, which are older.

3. Start a run. On any page of the hub, open the browser's DevTools › Console, and run the line below. The page sends your session and the hub's `Origin`, which the route requires. Chrome can ask you to type `allow pasting` first.

```js
(await fetch("/api/system/retention-run", { method: "POST" })).status
```

**Expected:** `202`.

4. On the host, read the result.

```bash
cd ~/registry
sudo docker compose logs --since 5m hub-api | grep 'Retention run'
```

**Expected:** `Retention run finished: 0 tags removed`. The rule is on Preview only, so the repository still has 15 tags.

> **CAUTION:** **On** deletes the listed tags at the next run. Make sure that the general rule in Settings › Tag cleanup is on **Preview only**, and that **On** is set for `scratch/cleanup` alone.

5. In `scratch/cleanup` › Tag cleanup, set the mode to **On**. **Save**. Then do actions 3 and 4 again.

**Expected:** `202`, then a second line, `Retention run finished: 3 tags removed`. The repository shows 12 tags. Activity shows `1`, `2` and `3` as **Cleaned up**, by System, with Custom cleanup as the tool.

6. Remove the scratch data. In Settings › Tag cleanup, press **Use general rule** on `scratch/cleanup`. Then, in `scratch/cleanup` › Tags, delete the image.

**Expected:** Custom rules no longer lists `scratch/cleanup`. After the delete, the hub goes back to **Repositories** with "Repository scratch/cleanup deleted".

#### Phase 10. Scanning

**On the host first:** [Step 24](#step-24-start-trivy-and-its-java-database), before you deploy `hub-api`.

**Check:** This is the design doc's phase 10 check.

1. Wait for the first queue. At its first start, `hub-api` queues every tagged image. In the hub, open Settings › Security checks.

**Expected:** Scanner says **Running** and Security data has a time. The Queue gets shorter, one check at a time, until it says "Nothing waiting". This can take an hour or more. Checked then counts every image, less the failed ones.

2. On the workstation, push two scratch images: an old Alpine, and an image for two platforms with an old JAR and a made-up key in its `ENV`.

```bash
cd ~
REPO=registry.tom-box.stream/scratch
crane copy --platform linux/arm64 mirror.gcr.io/library/alpine:3.10 ${REPO}/alpine:3.10
printf '%s\n' 'FROM alpine:3.22' 'ENV AWS_ACCESS_KEY_ID=AKIA0123456789ABCDEF' \
  'ADD https://repo1.maven.org/maven2/org/apache/logging/log4j/log4j-core/2.14.1/log4j-core-2.14.1.jar /app/' |
  docker buildx build --builder hub --platform linux/amd64,linux/arm64 -t ${REPO}/java:1 --push -
```

**Expected:** Both pushes end without an error. In the hub, both tags say "Not checked yet" at first. A few minutes later they have their counts, and you clicked nothing.

3. Open each image.

| Check | Expected |
| --- | --- |
| `scratch/alpine:3.10` | Issues with a version under "Patched version" |
| `scratch/java:1`, the JAR | `CVE-2021-44228`, Critical, in `org.apache.logging.log4j:log4j-core` 2.14.1, with a patched version. Its details name the JAR in `app/` |
| `scratch/java:1`, the secret | `aws-access-key-id`, Critical, found in `config.json`. The key itself does not show |
| Pull counts | `0` on both tags: no check adds a pull |
| Activity | No row by `thomas-bot`, thus no **Unexpected** badge. A badge "No security check was running" on a check's own pull is a fault |
| **Check now** | A member sees it only on images that they pushed. An admin sees it on every image |

4. In `scratch/java` › Tags, open the platforms of `1` and press **Refresh** on the tag.

**Expected:** The tag and both platform rows turn. Settings › Security checks lists the two platforms, "Asked by thomas". When both checks end, the rows stop.

5. Do the [Phase 10 crash check](#phase-10-crash-check).
6. Remove the scratch data. Delete the image in `scratch/alpine` › Tags and in `scratch/java` › Tags.

**Expected:** Both repositories are gone.

##### Phase 10 crash check

- **Purpose:** Show that a check survives a crash, that a check that stops twice fails, and that your largest image fits in the memory limit.
- **Where:** Browser and OCI host
- **When:** Once, in phase 10, after the deploy

1. In the hub, press **Check now** on an image. Wait until Settings › Security checks shows it as Checking….

> **CAUTION:** The next block kills `hub-api`, as the kernel's out-of-memory killer does. Do not use `docker compose kill` or `stop`. Docker counts those as a manual stop, and does not restart the container.

> **Branch: `1.1.0` or later.** Three replicas run, and only the leader checks images. In place of the line `CID=…`, use the block of [Find the leader](#find-the-leader) and then `CID=$LEADER`. Another replica takes over the check, and finishes it.

2. On the host, kill the process of `hub-api`.

```bash
cd ~/registry
CID=$(sudo docker compose ps -q hub-api)
sudo docker inspect -f '{{.RestartCount}}' "$CID"
sudo kill -9 "$(sudo docker inspect -f '{{.State.Pid}}' "$CID")"
sleep 15; sudo docker inspect -f '{{.RestartCount}} {{.State.Status}}' "$CID"
```

**Expected:** The second number is one more than the first, with `running`. The check shows Waiting, then Checking…, and finishes as usual.

3. Make a check fail. Run the block below: it waits for a Trivy client, kills it, and does the same with the second try. Then press **Check now** on `scratch/java:1` in the hub.

```bash
cd ~/registry
for i in 1 2; do until sudo pkill -9 -f '^trivy image'; do sleep 0.2; done; sleep 0.2; done
```

**Expected:** The block ends by itself. The Image page says "Checks failed · Check stopped with an error". In `scratch/java` › Tags, the row of that platform says "Checks failed", and the tag keeps the counts of the other platform. `hub-api` did not restart. In Settings › Security checks, **Try again** on that row says "Added to the queue", and the new check finishes as usual.

> **Branch: the block does not end.** The second try was faster than the block. Press **Check now** again.

4. Push your largest image, for example a CUDA or TensorRT build, or press **Check now** on it if the registry has it. In the same shell, look at the memory while the hub checks the image.

```bash
sudo docker stats "$CID"
```

**Expected:** `hub-api` stays under its limit (2.5 GB, or 1 GB from `1.1.0`), and the check finishes. `RestartCount` does not change.

#### Version 1.1.0. Three replicas

- **Purpose:** Run three containers of `hub-api` and three of `hub-web`, so that the hub answers while one of them is down.
- **Where:** OCI host
- **When:** Once, with the `1.1.0` deploy

Do Caddy first. Its new names also work with one container, and the first sign-ins on three replicas already need them.

1. Copy both files.

```bash
cd ~/registry
for f in compose.yaml Caddyfile; do sudo cp -a $f $f.pre-replicas; done
```

2. **`Caddyfile`, three edits.** Below the closing `}` of the global block at the top, add the snippet:

```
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
```

In the registry site, change the `handle /token` block to:

```
	handle /token {
		rewrite * /api/registry/token?{query}
		import hub_api client_ip_hash
	}
```

In the hub site, put these three blocks in place of `handle /api/*` and the last `handle`:

```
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
```

3. Validate the file, then load it.

```bash
cd ~/registry
sudo docker compose exec caddy grep -c hub_api /etc/caddy/Caddyfile
sudo docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile
curl -sS https://hub.tom-box.stream/api/system/health
```

**Expected:** `4`, `Valid configuration`, no error from the reload, then `"registry":"up"`. Replicas 2 and 3 do not exist yet, so a request can take a moment longer.

> **Branch: the first command prints `0`.** Your editor wrote a new file, and the container still sees the old one. Recreate Caddy: `sudo docker compose up -d --no-deps --force-recreate caddy`. The registry and the hub are down for a few seconds.

4. **`compose.yaml`, three services:**

| Service | Set |
| --- | --- |
| `hub-api` | `image` with the tag `v1.1.0`, `scale: 3` below it, and `mem_limit: 1g` |
| `hub-web` | `image` with the tag `v1.1.0`, `scale: 3` below it, and `mem_limit: 256m` |
| `trivy` | `image` with the tag `0.77.0`, the client's version in `hub-api`, and `mem_limit: 1536m` |

```bash
cd ~/registry
sudo docker compose config | grep -E 'image: aquasec|scale:|mem_limit:'
```

**Expected:** `aquasec/trivy:0.77.0`. `scale: 3` twice. `mem_limit` three times: `"1073741824"`, `"268435456"` and `"1610612736"`.

5. The build has a new migration: do [step 22, branch A](#step-22-branch-a-the-build-has-a-new-migration). The hub is down from here until action 6.
6. Start all three services.

```bash
cd ~/registry
sudo docker compose up -d trivy hub-api hub-web
sudo docker compose ps --format '{{.Name}} {{.Status}}' trivy hub-api hub-web
sudo docker compose logs hub-api | grep -E 'Applied|leads|Full sync finished|ERROR'
sudo docker compose exec caddy wget -qO- http://hub-api:8080/api/system/health
```

**Expected:** Seven containers, each `Up`. `Applied registry_v7.sql` once. `This replica leads` once, and `Full sync finished` from the same replica. No `ERROR`. The health check prints `"registry":"up"`.

7. Kill the leader, and look at who leads now. Do [Find the leader](#find-the-leader) first, in the same shell.

> **CAUTION:** The next block kills a container's process. Do not use `docker compose kill` or `stop`: Docker does not restart the container after those.

```bash
cd ~/registry
sudo kill -9 "$(sudo docker inspect -f '{{.State.Pid}}' $LEADER)"
for i in $(seq 10); do curl -sS -o /dev/null -w '%{http_code} ' https://hub.tom-box.stream/api/system/health; done; echo
sudo docker compose logs hub-api | grep 'This replica leads'
sudo docker compose ps --format '{{.Name}} {{.Status}}' hub-api
```

**Expected:** Ten times `200`. Two lines `This replica leads`, from two different replicas. All three containers are `Up`, one of them for a few seconds.

8. Look at the memory.

```bash
cd ~/registry
sudo docker stats --no-stream --format '{{.Name}} {{.MemUsage}}'
free -h
```

**Expected:** Each container is well under its limit, and at least 2 GB is available.

> **Branch: go back to one replica.** Set `scale: 1` on both services and run `sudo docker compose up -d hub-api hub-web`. The `Caddyfile` can stay.

##### Find the leader

Run this on the host. The other commands of this runbook that need the leader read `LEADER` from the same shell.

```bash
cd ~/registry
LEADER=registry-$(sudo docker compose logs hub-api | grep 'This replica leads' | sort -k3,4 | tail -1 | cut -d' ' -f1)
echo $LEADER
```

**Expected:** One name, `registry-hub-api-1`, `-2` or `-3`.

### Step 24. Start Trivy and its Java database

- **Purpose:** Start the scanner and download its two databases before `hub-api` uses them.
- **Where:** OCI host
- **When:** Once, in phase 10, before you deploy `hub-api`

1. Start Trivy and follow its log.

```bash
cd ~/registry
sudo docker compose up -d trivy
sudo docker compose logs -f trivy
```

**Expected:** The download of the vulnerability database finishes, and the log says `Listening 0.0.0.0:4954...`. Then stop the log with Ctrl-C.

2. Enable the timer of [step 12](#step-12-create-the-java-database-timer) and run the first download.

```bash
cd ~/registry
sudo systemctl daemon-reload
sudo systemctl enable --now trivy-java-db.timer
sudo systemctl start trivy-java-db.service
sudo ls trivy-java-cache/java-db
sudo docker compose exec hub-api ls /trivy/java-db
```

**Expected:** The two `ls` commands list the same Java database files, on the host and in `hub-api`.

## Part 5. Release 1.0.0

**Phase 11, one time.**

### Step 25. Build and deploy the release

- **Purpose:** Ship `1.0.0`.
- **Where:** Workstation, then OCI host
- **When:** Once

1. Set `version = "1.0.0"` in `hub-be/build.gradle.kts`.
2. Do [step 21](#step-21-build-and-push-the-images).
3. On the host, set both image tags in `compose.yaml` to `v1.0.0`.

> **Branch: the build has a new migration.** Do [step 22, branch A](#step-22-branch-a-the-build-has-a-new-migration) first.

4. Start the release.

```bash
cd ~/registry
sudo docker compose up -d hub-api hub-web
```

**Expected:** Both containers start with the `v1.0.0` tag, and the health check of [step 22](#step-22-start-the-services) prints `"registry":"up"`.

### Step 26. Verify the release

- **Purpose:** Show that the complete system works, with its limits and its backups.
- **Where:** The place in each row
- **When:** Once

**Network**

| Check | Where | Command or action | Expected |
| --- | --- | --- | --- |
| Only Caddy publishes ports | OCI host | `sudo docker ps --format '{{.Names}} {{.Ports}}'` | Only `caddy` with 80, 443 and 443/udp |
| HTTP/3 and post-quantum | Workstation | The `0.7.2` workstation checks in [UDP 443 and h2c](#udp-443-and-h2c) | `HTTP/3 401`, then `X25519MLKEM768` |
| Hub goes through Cloudflare | Workstation | `curl -sI https://hub.tom-box.stream/en/login` | `200`, `server: cloudflare`, a `cf-ray` header |
| No hub on the public IP | Workstation | `curl -sk --resolve hub.tom-box.stream:443:203.0.113.10 https://hub.tom-box.stream/` | TLS error: Caddy has no site for that name on 443 |
| 8088 is not reachable | Workstation | `nc -vz -w 3 203.0.113.10 8088` | Timeout or refused |
| Outside deletes are blocked | Workstation | `crane delete registry.tom-box.stream/test/alpine:1` | `405` |

**Sign-in**

| Check | Where | Command or action | Expected |
| --- | --- | --- | --- |
| Token auth | Workstation | `docker login registry.tom-box.stream -u thomas` with your password, then with an access token | Refused with the MFA message, then `Login Succeeded` |
| Sign-in limits | Workstation | The [phase 2 commands](#phase-2-commands) and the [ban check](#ban-check) | `429` with `rate_limited` on the sixth try. After five wrong passwords from another network, Cloudflare's `403` with error `1006` until you unban the address |

**Activity and scanning**

| Check | Where | Command or action | Expected |
| --- | --- | --- | --- |
| Webhooks arrive | Workstation | Push a test image | It shows in Activity as **Pushed** within seconds |
| Pulls are counted | Workstation | Remove the local copy with `docker image rm`, then pull it | Its tag's pull count goes up by 1 |
| The hub's own pulls are not counted | Browser | Wait for a full sync (15 minutes) | Pull counts unchanged. No `thomas-bot` rows in Activity |
| Scanning works | Workstation | Push `alpine:3.10` | Security issues appear on its Image page within a few minutes |
| Check now by owner | Browser | Sign in as a member, then as an admin | **Check now** shows on images that the member pushed and nowhere else. For an admin, it shows on every image |

**Resources and backup**

| Check | Where | Command or action | Expected |
| --- | --- | --- | --- |
| Memory fits | OCI host | `sudo docker stats --no-stream` | Each service under its limit |
| Backups restore | OCI console | [Backups restore](#backups-restore) | `ok`, then the number of tags |

#### Backups restore

This is the phase 11 check. It tests a backup on a spare instance and does not change the hub.

1. In the OCI console, create a spare instance with an Ubuntu image, in the availability domain of your host. The smallest free shape is enough.
2. Open Boot Volume Backups, select the newest backup and create a boot volume from it, in the same availability domain.

> **CAUTION:** Attach the volume to the spare instance as a second disk, never as its boot disk. If you boot from it, its copy of `cloudflared` joins your tunnel.

3. Open the new boot volume and attach it to the spare instance (Attached Instances), paravirtualized and read/write. SQLite must finish the log that was open when the backup was made, so read-only is not enough.
4. On the spare instance, find the partition and mount it. In place of `<partition>`, write the largest partition of the disk that has no mount point, for example `sdb1`.

```bash
cd ~
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT
sudo mount /dev/<partition> /mnt
sudo ls /mnt/home/thomas/registry
```

**Expected:** The last command lists `compose.yaml`, `hub` and the other files of the host.

> **Branch: a block volume is mounted under `~/registry`.** The list is empty. Restore the backup of that block volume, and attach and mount it in the same way. In action 5, use its own path to `hub/data/hub.db`.

5. Read the database.

```bash
cd ~
sudo apt-get update && sudo apt-get install -y sqlite3
sudo sqlite3 /mnt/home/thomas/registry/hub/data/hub.db 'PRAGMA integrity_check; SELECT count(*) FROM tags'
```

**Expected:** `ok`, then the number of tags on Overview, less any pushed since the backup.

6. Delete the spare instance with its boot volume, then the restored volume. They count against the 200 GB of free storage.

### Step 27. Hand over the hub

- **Purpose:** Give people and machines their own access.
- **Where:** Browser
- **When:** Once, after step 26 passes

1. On the **Users** page, add the people. Send each generated password privately.
2. In **Settings › Sign-in**, enroll your own passkeys and set up multi-factor authentication.
3. Give each machine its own access token or System account.

## Rollback

Find your case in the table, then do only that section.

| Situation | Section | What you lose |
| --- | --- | --- |
| Remove the hub, from any phase, and keep the images | [Back to registry-only](#back-to-registry-only) | The hub |
| The new version has a fault, no migration between the versions | [Back one version, case A](#back-one-version) | Nothing |
| The new version has a fault, with a migration between the versions | [Back one version, case B](#back-one-version) | What the hub recorded since the copy |
| `auth: token` causes problems (phase 8) | [Back from token auth](#back-from-token-auth) | Nothing. Access tokens stop until you switch back |
| Close the HTTP/3 port | [Close UDP 443](#close-udp-443) | HTTP/3 |
| The registry itself is broken | [Full restore](#full-restore) | Everything pushed after the backup |

### Back to registry-only

- **Purpose:** Remove the hub and keep your images, from any phase.
- **Where:** OCI host, then Cloudflare dashboard
- **Needs:** The `.pre-hub` copies from [step 1](#step-1-back-up-the-disk-and-copy-the-files)

> **Branch: the `.pre-hub` copies are gone.** On this host they were deleted on 17 December 2026, so action 1 fails. Use [Full restore](#full-restore), or remove the changes of steps 7, 8, 9 and 11 by hand.

> **CAUTION:** `--remove-orphans` stops and removes the hub containers. Tags and images that were deleted through the hub do not come back. Only a volume backup from before the delete has them.

1. Put the three files and the GC script back, and stop the hub.

```bash
cd ~/registry
for f in config.yml compose.yaml Caddyfile; do sudo cp -a $f.pre-hub $f; done
sudo docker compose up -d --force-recreate --remove-orphans
sudo systemctl disable --now trivy-java-db.timer
sudo rm /etc/fail2ban/jail.d/hub.local && sudo systemctl restart fail2ban
sudo cp -a /usr/local/sbin/registry-gc.pre-hub /usr/local/sbin/registry-gc
```

**Expected:** `sudo docker compose ps` lists only `registry` and `caddy`.

2. In Cloudflare, remove the `hub.tom-box.stream` published application from the tunnel.

`thomas-bot`, the `hub/` folder and the owner of `auth/` can stay. They do nothing without the hub.

### Back one version

- **Purpose:** Run the version before the one that has a fault.
- **Where:** OCI host

> **Branch: GitHub deployed the version that has the fault (from `1.1.2`).** Leave `compose.yaml` as it is. `hub-deploy` deletes the old images after a healthy deploy, so pull them again first, while `hub-api` still answers. Put the version that ran before in place of `vX.Y.Z`. Run this without `sudo`, because the login is in your own store:

```bash
for name in api web; do docker pull registry.tom-box.stream/thomas-hub/${name}:vX.Y.Z; done
```

> In case A, do the next block in place of both actions. In case B, do actions 1 and 2, then the next block. Case B needs a copy that you made yourself ([Hub releases](#hub-releases)): `hub-deploy` deletes its own after a healthy deploy. Without one, only a volume backup can take you back.

```bash
cd ~/registry
for name in api web; do
  sudo docker tag registry.tom-box.stream/thomas-hub/${name}:vX.Y.Z registry.tom-box.stream/thomas-hub/${name}:latest
done
sudo docker compose up -d --no-deps --pull never hub-api hub-web
```

> **Branch: the pull fails, because `hub-api` is down.** The registry lets nobody in without `hub-api`. Build the old version on the workstation and send it over SSH. `scripts/push-images` builds both images, then stops with an error at the first push: that is expected here.

```bash
cd ~/Coding/thomas-registry
git -C hub-be checkout vX.Y.Z
git -C hub-web checkout vX.Y.Z
scripts/push-images
docker save registry.tom-box.stream/thomas-hub/api:vX.Y.Z registry.tom-box.stream/thomas-hub/web:vX.Y.Z | ssh <host> docker load
git submodule update
```

If both versions read the same schema, do case A. To go below `0.7.2`, first take `transport http { versions h2c }` out of the `Caddyfile` and reload Caddy: an older `hub-api` can't answer h2c, so every `/api/*` request would fail. To go back past a migration, stop `hub-api`, as case B shows, and put its data back first.

To go below `1.1.0`, do case A: `registry_v7.sql` only adds a table that `1.0.0` ignores. First set `scale: 1` and `mem_limit: 2560m` on `hub-api`, and the tag `0.76.1` on `trivy`. An older version has no leader, so three replicas would each run every job. The `Caddyfile` can stay.

`0.2.0` cannot follow `0.3.0`, for example. `registry_v2.sql` drops `sessions.last_seen_at`, and the sign-in of `0.2.0` still writes to it. Thus nobody can sign in.

Move `hub-api` and `hub-web` back together: a newer `hub-web` reads fields that an older `hub-api` does not send, and its pages stop with an error. The two tags can differ: before `0.8.0`, `hub-api` ran `v0.7.2` and `hub-web` ran `v0.7.1`. In phases 2 and 3, `hub-web` does not exist yet: leave it out.

**Case A: no migration between the versions**

1. In `compose.yaml`, set the `hub-api` and `hub-web` tags to the versions that they ran before.
2. Start both.

```bash
cd ~/registry
sudo docker compose up -d hub-api hub-web
```

**Case B: a migration between the versions**

> **CAUTION:** You lose everything that the hub recorded since the copy: owners, pull counts and Activity.

1. Stop `hub-api`.

```bash
cd ~/registry
sudo docker compose stop hub-api
```

2. Put `hub/data` back from the copy that [step 22, branch A](#step-22-branch-a-the-build-has-a-new-migration) made before that deploy (`hub/data.pre-vX.Y.Z`).
3. In `compose.yaml`, set the `hub-api` and `hub-web` tags to the versions that they ran before.
4. Start both.

```bash
cd ~/registry
sudo docker compose up -d hub-api hub-web
```

**Expected, in both cases:** The health check of [step 22](#step-22-start-the-services) prints `"registry":"up"`.

### Back from token auth

- **Purpose:** Go back from `auth: token` (phase 8) to `auth: htpasswd`.
- **Where:** OCI host
- **Needs:** `config.yml.pre-token` from the [token cutover](#token-cutover), and the `thomas-bot` line and `REGISTRY_PASSWORD` that its tidy-up removes

> **Branch: `config.yml.pre-token` is gone.** [Old copies on the host](#old-copies-on-the-host) deletes it, so action 2 fails. Use [Full restore](#full-restore).

Before the tidy-up, nothing else is necessary. `registry_v5.sql` only adds tables and a column that `0.7.x` ignores, and deletes the sessions, so everyone signs in again.

1. In `compose.yaml`, set the `hub-api` and `hub-web` tags back to the `v0.7.x` tags that they ran before (`v0.7.2` and `v0.7.1`).
2. Put the `htpasswd` block back and start the three services.

```bash
cd ~/registry
sudo cp -a config.yml.pre-token config.yml
sudo docker compose up -d --force-recreate registry
sudo docker compose up -d hub-api hub-web
```

**Expected:** Every password works for `docker login` again. Access tokens and System account secrets do not work until you switch back.

### Close UDP 443

- **Purpose:** Stop HTTP/3 and close the port.
- **Where:** OCI console and OCI host

To close the port, remove the OCI VNIC rule and the `iptables` rule of [UDP 443 and h2c](#udp-443-and-h2c), then `443:443/udp` from `compose.yaml` and `h3` from the `Caddyfile`'s `protocols` line, and recreate Caddy. This block removes the `iptables` rule:

```bash
cd ~/registry
sudo iptables -D INPUT -p udp --dport 443 -m state --state NEW -j ACCEPT && sudo netfilter-persistent save
```

**Expected:** Browsers and `curl` go back to TCP without more changes.

### Full restore

- **Purpose:** Recover when the registry itself is broken.
- **Where:** OCI console

> **CAUTION:** You lose everything pushed after the backup.

1. Select the volume backup of step 1, or a newer one.
2. Replace the instance's boot volume with one restored from that backup.

> **Branch: a block volume is mounted under `~/registry`.** Replace that volume in the same way.

## After go-live

### Schedule

| Task | When | Section |
| --- | --- | --- |
| Monitoring | Always on | [Monitoring](#monitoring) |
| Backups | Weekly by policy, and by hand before any change | [Backups](#backups) |
| Old copies on the host | After the next version has settled | [Old copies on the host](#old-copies-on-the-host) |
| Base image updates | Monthly | [Base image updates](#base-image-updates) |
| Disk | Monthly | [Disk](#disk) |
| Access tokens and System accounts | Monthly | [Access tokens and System accounts](#access-tokens-and-system-accounts) |
| Storage cleanup (GC) | Monthly by timer, or by hand | [Storage cleanup](#storage-cleanup) |
| Hub releases | Per release | [Hub releases](#hub-releases) |
| Trivy upgrade | With a `hub-api` release | [Trivy upgrade](#trivy-upgrade) |
| GC go-live | Once, after one or two clean dry runs | [GC go-live](#gc-go-live) |
| Tag cleanup go-live | Once, when the preview looks right | [Tag cleanup go-live](#tag-cleanup-go-live) |
| SSH key exchange | Once, after `0.7.2`, and after OS upgrades | [SSH key exchange](#ssh-key-exchange) |
| Rotating secrets | When necessary | [Rotating secrets](#rotating-secrets) |

### Hub releases

- **Purpose:** Ship a new version of the hub.
- **Where:** Workstation, then GitHub

1. If the release needs a change in the `Caddyfile`, in `hub/.env` or in another setting of `compose.yaml`, make that change on the host first.

> **Branch: the release has a migration, and you want to be able to go back later.** `hub-deploy` deletes its copy of `hub.db` as soon as the new version is healthy. Make one of your own before you push the tag. The hub, pushes and pulls stop while it copies:

```bash
cd ~/registry
sudo docker compose stop hub-api && sudo cp -a hub/data hub/data.pre-vX.Y.Z
sudo docker compose start hub-api
```

2. Set the new `version` in `hub-be/build.gradle.kts`. Commit and push `hub-be` and `hub-web`, then the parent folder.
3. Push the tag, with the new version in place of `vX.Y.Z`:

```bash
cd ~/Coding/thomas-registry
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z
```

**Expected:** The **release** run on GitHub is green, and its `deploy` job ends with `Live and healthy:` and the digests of the two images. The hub, pushes and pulls stop for a moment during that job.

> **Branch: the `deploy` job is red.** Go to [Deploys from GitHub](#deploys-from-github).

> **Branch: GitHub is down.** Build and push from the workstation ([step 21](#step-21-build-and-push-the-images)). Then, on the host, run `hub-deploy` yourself, with the passphrase of `pass`:

```bash
printf 'Passphrase: '; read -rs PASSPHRASE; echo
printf '%s\n' "$PASSPHRASE" | sudo hub-deploy
unset PASSPHRASE
```

### Deploys from GitHub

- **Purpose:** Know what lets GitHub deploy, and what to do after a red `deploy` job.
- **Where:** GitHub, then OCI host

The job connects to `deploy.tom-box.stream` with a Cloudflare service token, then to the host as `deploy` with an SSH key. That key can only run `hub-deploy`. The script unlocks `pass` with the passphrase from GitHub, copies `hub.db`, and runs `docker compose up -d` for `hub-api` and `hub-web`, which pulls `latest`. Then it checks the hub. If the check fails, it puts the old version and `hub.db` back. If the hub is healthy, it deletes its copy and the old images. The setup is in [its plan](plans/ci-deploy-2026-12-30.md).

`compose.yaml` names `latest`. To see which version runs, find this digest on the tag's row in the hub:

```bash
sudo docker image inspect -f '{{index .RepoDigests 0}}' registry.tom-box.stream/thomas-hub/api:latest
```

> **CAUTION:** Never press **Re-run all jobs** on an old release. It moves `latest` back to that version and deploys it.

> **CAUTION:** After a red `deploy` job, do not run a plain `docker compose up` for `hub-api` or `hub-web`. `latest` in the registry is already the version that failed, and `pull_policy: always` would fetch it, with no copy of `hub.db`. Add `--no-deps --pull never` until the next release is healthy.

GitHub's log is public, so it never shows the log of `hub-api`. Read that on the host.

| The `deploy` job says | Meaning | Do |
| --- | --- | --- |
| `websocket: bad handshake` | Cloudflare refused the service token, or the tunnel is down | Refresh the token, or start `cloudflared`. Run the job again |
| `Permission denied (publickey)` | The host refused the SSH key | Make a new key pair ([Rotating secrets](#rotating-secrets)) |
| `Host key verification failed` | The host has a new SSH key | If you changed it, update `DEPLOY_HOST_KEY`. If not, find out why first |
| `Bad passphrase` | `PASS_PASSPHRASE` is wrong. The old version runs | Correct it on GitHub. Run the job again |
| `unauthorized` or `denied`, at the pull | The host's login expired or was revoked. The old version runs | Make a new token and log in again ([Rotating secrets](#rotating-secrets)). Run the job again |
| `The new version failed, going back`, then `The old version is back` | The new version did not get healthy. The old one runs | Fix it, and release the next patch |
| `The deploy failed, and nothing was replaced`, with no error from the pull | `latest` already ran, and the hub is not healthy | `sudo docker compose logs --tail 100 hub-api` |
| `The old version is not healthy either` | The hub is down | `sudo docker compose logs --tail 100 hub-api`, then [Back one version](#back-one-version) |
| Nothing more, because the connection broke | The deploy may have stopped halfway | Run the job again. It goes on from where it stopped |

To run the job again, press **Re-run jobs** › **Re-run failed jobs**. It does not build again.

**Update `hub-deploy`.** The script on the host does not follow the repository. After a change to `scripts/hub-deploy`, copy it from the workstation, then install it on the host:

```bash
cd ~/Coding/thomas-registry
scp scripts/hub-deploy <host>:hub-deploy
```

```bash
cd ~
sudo install -m 755 hub-deploy /usr/local/sbin/hub-deploy && rm hub-deploy
```

### Storage cleanup

- **Purpose:** Remove the files that no image uses, and get their disk space back.
- **Where:** OCI host
- **Switch:** `DRY_RUN=1` (the default) only reports. `DRY_RUN=0` deletes

> **CAUTION:** The registry stops during each sweep, in both modes. It starts again when the sweep ends.

1. Do a dry run.

```bash
cd ~/registry
sudo DRY_RUN=1 /usr/local/sbin/registry-gc
sudo cat hub/gc/last-run.json
```

**Expected:** The output lists what a live run deletes. The file shows `"result":"ok"` and `"dryRun":1`.

> **CAUTION:** The next block deletes files permanently. Only a volume backup can bring them back. Make a [backup](#backups), and read the dry run first. If it lists a file that you want to keep, stop here.

2. Do the live run.

```bash
cd ~/registry
sudo DRY_RUN=0 /usr/local/sbin/registry-gc
```

**Expected:** The last line is `GC done: … used`. The Storage cleanup card shows "Removed {count} unused files".

> **Branch: `"result":"failed"`.** The sweep failed, or the registry did not start again. Run `sudo docker compose ps` to see if `registry` runs.

### GC go-live

- **Purpose:** Let the monthly timer delete files. Before this change, it only reports.
- **Where:** OCI host
- **When:** Once, after one or two clean dry runs

> **CAUTION:** After this change, `registry-gc.service` and its timer delete files at each run.

1. Open the guide's drop-in for the service.

```bash
cd ~/registry
sudo systemctl edit registry-gc.service
```

2. Add these lines and save:

```ini
[Service]
Environment=DRY_RUN=0
```

**Expected:** After the next run, the Storage cleanup card shows real removals.

### Tag cleanup go-live

- **Purpose:** Let the general retention rule delete tags. Before this change, it only previews.
- **Where:** Browser, Settings › Tag cleanup
- **When:** Once, when the preview looks right

> **CAUTION:** **On** deletes the tags that the preview lists.

1. Switch the general rule to **On**.

**Expected:** The rule removes the tags at its next run. The next GC frees the space.

### Backups

- **Purpose:** Keep a copy of the complete host. Backups are crash-consistent, so you do not stop a service.
- **Where:** OCI console
- **When:** Weekly by policy, and by hand before any change

**Set the policy, once**

1. Create a custom backup policy on the boot volume.

> **Branch: a block volume is mounted under `~/registry`.** Put both volumes in one volume group, and set the policy on both.

2. Set how many backups the policy keeps. Always Free keeps five volume backups in all. Each volume counts once, and a sixth is refused. The scheduled backups plus one made by hand must fit. For the boot volume alone, use weekly backups and keep them for 3 weeks.

Oracle's Bronze, Silver and Gold policies keep more than five.

**Make one by hand, before a change**

1. Create a backup of the boot volume, or of the volume group.

**Expected:** The backup shows **Available**.

2. After the change has settled, delete the backup that you made by hand.

To test a backup, go to [Backups restore](#backups-restore). To use one, go to [Full restore](#full-restore).

### Old copies on the host

- **Purpose:** Delete the copies of files and data that a deploy made as its way back.
- **Where:** OCI host
- **When:** After the next version has settled

1. List the copies.

```bash
cd ~/registry
sudo sh -c 'ls -ld *.pre-* hub/data.pre-*'
```

**Expected:** One line for each copy. `ls` says `No such file or directory` for a pattern with no copy.

> **CAUTION:** The next block deletes the copies permanently. Without `hub/data.pre-vX.Y.Z` you cannot go back past the migration of that version ([Back one version](#back-one-version), case B). Without `config.yml.pre-token` you cannot do [Back from token auth](#back-from-token-auth). Then only a volume backup can take you back.

2. Delete the copies that you do not need. Write their names from action 1 in place of `<copies>`, with a space between two names. Then list the copies again.

```bash
cd ~/registry
sudo rm -r <copies>
sudo sh -c 'ls -ld *.pre-* hub/data.pre-*'
```

**Expected:** The list shows only the copies that you kept.

### Base image updates

- **Purpose:** Get security patches for every image that you run.
- **Where:** Workstation, then OCI host
- **When:** Monthly

#### The hub's base images

Both Dockerfiles name each base image by tag, such as `alpine:3.22`. `scripts/push-images` always gets the image that the tag has at that time. It then installs the fixes that Alpine published after that image. Thus each release has the newest patches.

1. Bump the patch in `version`.
2. Do [Hub releases](#hub-releases).

#### Caddy and the registry

On the OCI host:

```bash
cd ~/registry
sudo docker compose build --pull caddy && sudo docker compose pull registry && sudo docker compose up -d && sudo docker image prune -f
```

**Expected:** `sudo docker compose ps` shows that all services run.

### Trivy upgrade

- **Purpose:** Keep the Trivy server and the client in `hub-api` on the same version.
- **Where:** Workstation, then OCI host
- **When:** With a `hub-api` release

1. Set the new version for the `trivy` image in `compose.yaml`.
2. Set the same version in the `trivy` stage of `hub-be/Dockerfile`, in two places: the tag in the `ADD` line and `app.ver`.
3. In the `go.mod` file of the new Trivy version, find `golang.org/x/net`. If its version is `v0.64.0` or later, remove the `go get` command from the stage.
4. Ship both in the same release ([Hub releases](#hub-releases)).

### Monitoring

- **Purpose:** Know when the hub or the registry is down.
- **Where:** An external monitoring service
- **When:** Always on

| Check | Expected |
| --- | --- |
| `https://hub.tom-box.stream/api/system/health` | `"registry":"up"` |
| The guide's check for `/v2/` | `401` |
| The guide's check for the certificate | Not near its expiry date |

### Disk

- **Purpose:** Find which folder uses the disk before the disk is full.
- **Where:** OCI host
- **When:** Monthly

```bash
cd ~/registry
df -h /
sudo du -sh trivy-cache trivy-java-cache hub/data data
```

**Expected:** The free space on `/`, then the size of each folder. If `data` is large, do a [Storage cleanup](#storage-cleanup).

### Access tokens and System accounts

- **Purpose:** Remove access that nobody uses.
- **Where:** Browser, Settings › Access tokens and Users › System accounts
- **When:** Monthly

1. Revoke each token and account that was not used.
2. Write down the tokens that expire soon.

### SSH key exchange

- **Purpose:** Make sure that SSH uses a post-quantum key exchange.
- **Where:** OCI host and workstation
- **When:** Once after `0.7.2`, and after OS upgrades

1. On the host and on the workstation, list the supported algorithms.

```bash
ssh -Q kex | grep mlkem
```

2. On the workstation, look at the algorithm of a connection.

```bash
ssh -v <host> 2>&1 | grep 'kex: algorithm'
```

**Expected:** `mlkem768x25519-sha256`, when both ends have OpenSSH 9.9 or later.

> **Branch: both ends support the algorithm, but SSH does not select it by default.** Only then, set `KexAlgorithms` in `/etc/ssh/sshd_config.d/`.

### Rotating secrets

- **Purpose:** Replace a secret that leaked or is old.
- **Where:** OCI host
- **When:** When necessary

1. Find the secret in the table. Read its effect before you change it.
2. Make a new value and write it to each file in the row.
3. Run the command of the row from `~/registry`. `docker compose restart` does not read `hub/.env` or `hub/trivy.env` again, so these commands recreate the containers.

| Secret | New value | Change in | Then run | Effect |
| --- | --- | --- | --- | --- |
| `thomas-bot` password (until phase 8) | [Step 3](#step-3-create-the-thomas-bot-account), action 1 | `htpasswd` and `hub/.env` | `sudo docker compose up -d hub-api` | |
| Registry token key (phase 8) | [Token cutover](#token-cutover), action 1 | `hub/token.key` and `auth/token.pem`, made again together | `sudo docker compose up -d --force-recreate registry hub-api` | Tokens already handed out stop within 5 minutes, and clients ask again |
| `MFA_ENCRYPT_KEY` (phase 8) | `openssl rand -hex 32` | `hub/.env` | `sudo docker compose up -d hub-api` | `hub-api` cannot read the stored authenticator secrets with a new key. Everyone sets up the authenticator app again. Recovery codes and passkeys still work |
| `EVENTS_TOKEN` | `openssl rand -hex 32` | `config.yml` and `hub/.env`, same value | `sudo docker compose up -d --force-recreate registry hub-api` | |
| `SESSION_SIGN_KEY` | `openssl rand -hex 32` | `hub/.env` | `sudo docker compose up -d hub-api` | Everyone signs in again |
| `SESSION_ENCRYPT_KEY` | `openssl rand -hex 16` | `hub/.env` | `sudo docker compose up -d hub-api` | Everyone signs in again |
| `TRIVY_TOKEN` | `openssl rand -hex 32` | `hub/trivy.env` | `sudo docker compose up -d trivy hub-api` | |
| Cloudflare API token | [Step 10](#step-10-create-the-fail2ban-jail), action 1 | `/etc/fail2ban/jail.d/hub.local` | `sudo systemctl restart fail2ban` | |
| Deploy service token | Refresh it before it expires, in Zero Trust › Access controls › Service credentials. After a leak, make a new one and put it in the Access policy | GitHub, environment `production`: `ACCESS_CLIENT_ID` and `ACCESS_CLIENT_SECRET`. A refresh changes neither | Nothing | An expired token stops deploys from GitHub |
| Deploy SSH key | `ssh-keygen -t ecdsa -b 521 -N '' -C github-deploy -f ~/.ssh/hub-deploy` on the workstation | `DEPLOY_SSH_KEY` on GitHub, and the key at the end of the line in `/home/deploy/.ssh/authorized_keys` | Nothing | The old key stops at once |
| Registry login of the host | A new **Read** token of `thomas`, in Settings › Access tokens | `pass` on the host, in your own store: `docker login registry.tom-box.stream -u thomas`, without `sudo`, with the token as the password | Nothing | An expired or revoked token stops deploys at the pull. The hub still runs |
| Passphrase of `pass` | `gpg --edit-key <key>` on the host, without `sudo`, then `passwd` | `PASS_PASSPHRASE` on GitHub, same value | Nothing | A wrong passphrase stops deploys before the pull. The hub still runs |

**Expected:** The health check of [step 22](#step-22-start-the-services) prints `"registry":"up"`.

> **CAUTION:** Change the hostname of the hub only when you must. Passkeys are bound to `hub.tom-box.stream`, so everyone must enroll again.
