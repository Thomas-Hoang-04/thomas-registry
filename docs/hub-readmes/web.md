# thomas-hub/web

This image is the web UI of Thomas' Hub, for `linux/arm64` only. It has no settings. It needs `thomas-hub/api` at the same address, under `/api`.

[![Version](https://img.shields.io/github/v/tag/Thomas-Hoang-04/thomas-registry?label=version)](https://github.com/Thomas-Hoang-04/thomas-registry/tags) ![Next.js 16](https://img.shields.io/badge/-Next.js%2016-000000?logo=nextdotjs&logoColor=white) ![React 19](https://img.shields.io/badge/-React%2019-61DAFB?logo=react&logoColor=black)

![The Overview page of the hub](https://raw.githubusercontent.com/Thomas-Hoang-04/thomas-registry/main/docs/images/overview-light.webp)

## Run it

Add this service to the `compose.yaml` file that runs `hub-api`:

```yaml
services:
  hub-web:
    image: registry.tom-box.stream/thomas-hub/web:latest
    scale: 3
    restart: unless-stopped
    networks:
      - hub
    read_only: true
    tmpfs:
      - /tmp
      - /app/.next/cache
    mem_limit: 256m
    security_opt:
      - "no-new-privileges:true"
```

## Put a proxy in front

The browser must reach the web UI and the API at one HTTPS address. Send the requests like this:

| Path | Send to |
| --- | --- |
| `/api/*` | `hub-api:8080` |
| Everything else | `hub-web:3000` |

The [Caddyfile in the design document](https://github.com/Thomas-Hoang-04/thomas-registry/blob/main/docs/Thomas'%20Hub%20design.md#5-caddyfile) does this for three replicas of each service.

## Tags

| Tag | Meaning |
| --- | --- |
| `latest` | The newest release |
| `vX.Y.Z` | One release. This tag never changes |

Each release has an API image and a web image with the same version. Update both together.

## Check it

```bash
docker compose exec hub-web wget -qO /dev/null http://127.0.0.1:3000/en/login && echo ok
```

The command prints `ok` when the sign-in page opens.

## Source

- Code: [thomas-registry-web](https://github.com/Thomas-Hoang-04/thomas-registry-web)
- Documentation and releases: [thomas-registry](https://github.com/Thomas-Hoang-04/thomas-registry)
