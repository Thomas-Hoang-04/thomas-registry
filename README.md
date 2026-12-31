# Thomas' Hub

[![Release](https://github.com/Thomas-Hoang-04/thomas-registry/actions/workflows/release.yml/badge.svg)](https://github.com/Thomas-Hoang-04/thomas-registry/actions/workflows/release.yml)
[![Version](https://img.shields.io/github/v/tag/Thomas-Hoang-04/thomas-registry?label=version)](https://github.com/Thomas-Hoang-04/thomas-registry/tags)
[![SemVer 2.0.0](https://img.shields.io/badge/semver-2.0.0-blue)](https://semver.org/spec/v2.0.0.html)

Thomas' Hub is a web UI for a private Docker registry. Use it to browse repositories, see who pushed each image, check images for known vulnerabilities, and remove old tags. It runs beside a standard `registry:3`, so `docker push` and `docker pull` work as usual.

The hub is for one person or a small team, and it runs on one small arm64 server. A Kotlin API keeps an index of the registry in a SQLite file, and a Next.js app shows it in English and Vietnamese. Each runs as three replicas behind Caddy, so the hub still answers when one of them stops.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/overview-dark.webp">
  <img alt="The Overview page: totals, space by repository, storage cleanup, and images that need attention" src="docs/images/overview-light.webp">
</picture>

## Tech stack

<p>
  <a href="https://kotlinlang.org/"><img alt="Kotlin" src="https://img.shields.io/badge/-Kotlin-7F52FF?logo=kotlin&logoColor=white"></a>
  <a href="https://ktor.io/"><img alt="Ktor" src="https://img.shields.io/badge/-Ktor-087CFA?logo=ktor&logoColor=white"></a>
  <a href="https://www.sqlite.org/"><img alt="SQLite" src="https://img.shields.io/badge/-SQLite-003B57?logo=sqlite&logoColor=white"></a>
  <a href="https://nextjs.org/"><img alt="Next.js 16" src="https://img.shields.io/badge/-Next.js%2016-000000?logo=nextdotjs&logoColor=white"></a>
  <a href="https://react.dev/"><img alt="React 19" src="https://img.shields.io/badge/-React%2019-61DAFB?logo=react&logoColor=black"></a>
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white"></a>
  <a href="https://tailwindcss.com/"><img alt="Tailwind CSS 4" src="https://img.shields.io/badge/-Tailwind%20CSS%204-06B6D4?logo=tailwindcss&logoColor=white"></a>
  <a href="https://trivy.dev/"><img alt="Trivy" src="https://img.shields.io/badge/-Trivy-1904DA?logo=trivy&logoColor=white"></a>
  <a href="https://caddyserver.com/"><img alt="Caddy" src="https://img.shields.io/badge/-Caddy-1F88C0?logo=caddy&logoColor=white"></a>
  <a href="https://www.cloudflare.com/"><img alt="Cloudflare" src="https://img.shields.io/badge/-Cloudflare-F38020?logo=cloudflare&logoColor=white"></a>
  <a href="https://www.docker.com/"><img alt="Docker" src="https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white"></a>
</p>

## What you can do

- **Browse the registry.** See every repository, tag, platform, and build step, with sizes and pull counts.
- **Sign in with a password or a passkey.** Admins must also set up multi-factor authentication (MFA).
- **Give machines access.** Create access tokens for `docker login`, and System accounts that reach only the repositories you choose.
- **Check for vulnerabilities.** Trivy checks each new image and repeats the checks every night. You can export a report as HTML, PDF, CSV, or JSON.
- **Remove what you do not need.** Delete a tag or an image, or write a rule that removes old tags. Each rule starts as a preview.
- **See what happened.** The activity log lists pushes, pulls, deletes, and cleanups.

## How it works

```mermaid
flowchart LR
    Browser(["Browser"]) -->|"Cloudflare Tunnel"| Caddy
    Docker(["docker push · pull"]) -->|"direct HTTPS"| Caddy

    subgraph Host["One arm64 host · Docker Compose"]
        Caddy --> Web["hub-web ×3<br/>Next.js"]
        Caddy -->|"/api · /token"| Api["hub-api ×3<br/>Kotlin · Ktor"]
        Caddy -->|"/v2"| Registry["registry:3"]
        Api --> DB[("SQLite<br/>hub.db")]
        Api -->|"reads · deletes"| Registry
        Registry -.->|"push and pull events"| Api
        Api -->|"checks"| Trivy["Trivy server"]
    end
```

The registry holds the images, and `hub-api` keeps an index of them. The registry reports each push and pull to `hub-api`, which updates the index. `hub-web` has no access to the registry and gets all its data from `hub-api`.

## Repositories and images

Each part of the hub has its own repository, service, and image:

| Part | Repository | Folder | Service | Image |
| --- | --- | --- | --- | --- |
| API | [thomas-registry-be](https://github.com/Thomas-Hoang-04/thomas-registry-be) | `hub-be/` | `hub-api` | `thomas-hub/api` |
| Web | [thomas-registry-web](https://github.com/Thomas-Hoang-04/thomas-registry-web) | `hub-web/` | `hub-web` | `thomas-hub/web` |

The images are in a private registry, so you need an account there to pull them. To run them, read the [API image](docs/hub-readmes/api.md) and [web image](docs/hub-readmes/web.md) instructions.

## Try the web UI

You can use the whole web UI with sample data. You do not need a registry or the API.

You need Git and Node.js 24.

1. Clone this repository with its submodules:

   ```bash
   git clone --recurse-submodules https://github.com/Thomas-Hoang-04/thomas-registry.git
   ```

2. Start the web UI:

   ```bash
   cd thomas-registry/hub-web
   corepack enable
   yarn install
   yarn dev
   ```

3. Open <http://localhost:3000>. Sign in with any username and the password `right`.

The Overview page opens with sample repositories.

## Release a new version

Both images take their version from `hub-be/build.gradle.kts`.

1. Set `version` in `hub-be/build.gradle.kts`.
2. Commit and push `hub-be` and `hub-web`, then this repository.
3. In the root folder of this repository, create a tag and push it. Replace `vX.Y.Z` with the new version:

   ```bash
   git tag -a vX.Y.Z -m "vX.Y.Z"
   git push origin vX.Y.Z
   ```

The [release workflow](.github/workflows/release.yml) then runs five jobs:

| Job | What it does | If it fails |
| --- | --- | --- |
| `version` | Compares the tag with `version` | The release stops |
| `hub-be`, `hub-web` | Lint and test each project | The release stops |
| `images` | Builds both arm64 images and pushes them to the registry | The release stops, and the server keeps the old version |
| `deploy` | Backs up the database and starts the new images on the server | If the new version is not healthy, the server goes back to the old version and the old database |

## Repository layout

```text
thomas-registry/
├── .github/workflows/  # the release workflow
├── contract/           # API responses that both projects test against
├── docs/               # design, plans, runbook, and image READMEs
├── hub-be/             # the API, a submodule
├── hub-web/            # the web UI, a submodule
└── scripts/            # build, push, and deploy the images
```

## Documentation

| Document | What it covers |
| --- | --- |
| [Design](<docs/Thomas' Hub design.md>) | Architecture, API, data model, security, and the reason for each choice |
| [Back end and deployment](<docs/Back end and deployment.md>) | How `hub-api` is built, configured, and tested |
| [Front end](<docs/Front end.md>) | Screens, components, design tokens, and acceptance checks |
| [OCI host runbook](<docs/OCI host runbook.md>) | Server setup, releases, rollback, and backups |
| [Repo setup](<docs/Repo setup.md>) | Tools and IDE setup for development |
| [UI copy](<docs/UI copy · EN ↔ VI.md>) | Every string in English and Vietnamese |

---

_**Created by Minh Hai Hoang. December 2026**_
