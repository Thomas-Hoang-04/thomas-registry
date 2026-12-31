# thomas-hub/api

This image is the API of Thomas' Hub. It keeps an index of the registry, signs people in, and issues registry tokens. It runs beside `thomas-hub/web`, `registry:3`, and a Trivy server, on `linux/arm64` only.

[![Version](https://img.shields.io/github/v/tag/Thomas-Hoang-04/thomas-registry?label=version)](https://github.com/Thomas-Hoang-04/thomas-registry/tags) ![Kotlin](https://img.shields.io/badge/-Kotlin-7F52FF?logo=kotlin&logoColor=white) ![Ktor](https://img.shields.io/badge/-Ktor-087CFA?logo=ktor&logoColor=white) ![SQLite](https://img.shields.io/badge/-SQLite-003B57?logo=sqlite&logoColor=white)

## Run it

Add this service to the `compose.yaml` file of your registry. Replace the `example.com` names and the time zone with your own.

```yaml
services:
  hub-api:
    image: registry.tom-box.stream/thomas-hub/api:latest
    scale: 3
    restart: unless-stopped
    env_file:
      - ./hub/.env
      - ./hub/trivy.env
    environment:
      REGISTRY_URL: http://registry:5000
      REGISTRY_PUBLIC_HOST: registry.example.com
      HUB_ORIGIN: https://hub.example.com
      TRIVY_SERVER: http://trivy:4954
      HTPASSWD_PATH: /auth/htpasswd
      DB_PATH: /data/hub.db
      GC_STATE_DIR: /gc
      REGISTRY_DATA_DIR: /registry-data
      TOKEN_KEY_PATH: /keys/token.key
      TOKEN_CERT_PATH: /auth/token.pem
      TZ: Asia/Ho_Chi_Minh
    volumes:
      - ./hub/data:/data
      - ./hub/gc:/gc:ro
      - ./auth:/auth
      - ./data:/registry-data:ro
      - ./hub/trivy-client:/trivy
      - ./trivy-java-cache/java-db:/trivy/java-db
      - ./hub/token.key:/keys/token.key:ro
    networks:
      - backend
      - hub
    read_only: true
    tmpfs:
      - /tmp
      - "/native:exec,size=16m,uid=10001,gid=10001"
    mem_limit: 1g
    security_opt:
      - "no-new-privileges:true"
```

The `backend` network connects the API to the registry. The `hub` network connects it to the web UI, the reverse proxy, and Trivy.

Put `BACKEND_SUBNET`, `HUB_ADMINS`, `REGISTRY_USER`, and the secrets in the two `env_file` files, and set the mode of both files to `600`. The next section describes each variable.

## Settings

Every setting is an environment variable, and all of them are required. If one is missing, the container stops, and its log shows `Missing env var` and the name.

### Addresses and paths

| Variable | What it is |
| --- | --- |
| `REGISTRY_URL` | The address of the registry inside Docker |
| `REGISTRY_PUBLIC_HOST` | The host name that people use in `docker login` |
| `HUB_ORIGIN` | The public address of the hub. Passkeys belong to this host name |
| `TRIVY_SERVER` | The address of the Trivy server |
| `BACKEND_SUBNET` | The IPv4 range of the network that the API shares with the registry, such as `172.19.0.0/16` |
| `HTPASSWD_PATH` | The file with the names and password hashes of all people |
| `DB_PATH` | The SQLite file of the hub |
| `GC_STATE_DIR` | The folder with the result of the last storage cleanup. The folder can be empty |
| `REGISTRY_DATA_DIR` | The data folder of the registry. The API reads only its disk usage |
| `TOKEN_KEY_PATH` | The private key that signs registry tokens |
| `TOKEN_CERT_PATH` | The certificate of that key. The registry must trust it |

### People and time

| Variable | What it is |
| --- | --- |
| `HUB_ADMINS` | The usernames of the admins, separated by commas without spaces |
| `REGISTRY_USER` | The name of the account that the API uses for the registry, such as `hub-bot`. Nobody can sign in with it |
| `TZ` | The time zone for the nightly jobs. Tag cleanup starts at 02:30, and security checks start at 04:00 |

### Secrets

| Variable | File | How to make it |
| --- | --- | --- |
| `EVENTS_TOKEN` | `hub/.env` | `openssl rand -hex 32`. Use the same value in the registry configuration |
| `SESSION_SIGN_KEY` | `hub/.env` | `openssl rand -hex 32` |
| `SESSION_ENCRYPT_KEY` | `hub/.env` | `openssl rand -hex 16` |
| `MFA_ENCRYPT_KEY` | `hub/.env` | `openssl rand -hex 32` |
| `TRIVY_TOKEN` | `hub/trivy.env` | `openssl rand -hex 32`. The Trivy server reads the same file |

Make the key and its certificate with these commands:

```bash
sudo openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out hub/token.key
sudo openssl req -new -x509 -key hub/token.key -out auth/token.pem -days 3650 -subj "/CN=thomas-hub"
sudo chown 10001:10001 hub/token.key
sudo chmod 600 hub/token.key
```

## Volumes

The container runs as user `10001`. That user must own every folder that the API writes to.

| Path | What it contains | API access |
| --- | --- | --- |
| `/data` | The database and the lock files | Read and write |
| `/auth` | `htpasswd` and `token.pem` | Read and write |
| `/trivy` | The cache of the Trivy client | Read and write |
| `/trivy/java-db` | The Java vulnerability database | Read and write |
| `/gc` | The result of the last storage cleanup | Read |
| `/registry-data` | The data of the registry | Read |
| `/keys/token.key` | The private key for registry tokens | Read |

## Ports

| Port | Use |
| --- | --- |
| `8080` | The API. Your reverse proxy sends `/api` and `/token` to it |
| `8081` | Events from the registry |

Do not publish these ports. Only containers on the same Docker networks need them.

## Tags

| Tag | Meaning |
| --- | --- |
| `latest` | The newest release |
| `vX.Y.Z` | One release. This tag never changes |

## Check it

```bash
docker compose exec hub-api wget -qO- http://127.0.0.1:8080/api/system/health
```

The answer contains `"registry":"up"`. If it contains `"registry":"down"`, the API cannot sign in to the registry or reach it.

## How it fits in

```mermaid
flowchart LR
    Caddy -->|"/api · /token"| Api["hub-api"]
    Api -->|"reads · deletes"| Registry["registry:3"]
    Registry -.->|"events"| Api
    Api --> DB[("hub.db")]
    Api -->|"checks"| Trivy["Trivy server"]
```

## Before you deploy

> [!WARNING]
> A new version can change the database, and an older version cannot always read the result. Copy `hub.db` before you update.

- **Configure the registry.** It must send its events to `http://hub-api:8081/events` and accept tokens from the hub. Copy the `notifications` and `auth` blocks from [Registry webhooks](https://github.com/Thomas-Hoang-04/thomas-registry/blob/main/docs/Thomas'%20Hub%20design.md#3-registry-webhooks-configyml), and use your own host names.
- **Keep the `/native` line.** SQLite loads its native library from there. Without `exec` on that line, the container stops when it starts.
- **Use one Trivy version.** The Trivy server must have the same version as the client in this image. To see the client version, run `docker compose exec hub-api trivy --version`.
- **Update both images together.** Each web image needs the API image of the same release.

## Source

- Code: [thomas-registry-be](https://github.com/Thomas-Hoang-04/thomas-registry-be)
- Documentation and releases: [thomas-registry](https://github.com/Thomas-Hoang-04/thomas-registry)
