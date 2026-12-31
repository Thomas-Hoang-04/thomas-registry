# README design

Dec 31, 2026 · Approved and written

Five READMEs: three on GitHub, two in the hub on the image repositories' Overview tabs. This file fixes their order, content, look and wording. The openings quoted here are the first drafts: the READMEs hold the final wording, edited for short sentences and US English.

## The set

| README | File | Shown at | Reader, and what they came for | Length |
| --- | --- | --- | --- | --- |
| Hub | `README.md` | GitHub, `thomas-registry` | A visitor: what this is, how it fits together, where the code is | ~130 lines |
| API | `hub-be/README.md` | GitHub, `thomas-registry-be` | A developer: how the service is built, how to build and test it | ~130 lines |
| Web | `hub-web/README.md` | GitHub, `thomas-registry-web` | A developer: what it looks like, how to run it on sample data | ~120 lines |
| API image | `docs/hub-readmes/api.md` | The hub, `thomas-hub/api` | Someone deploying it: settings, volumes, ports, tags | ~90 lines |
| Web image | `docs/hub-readmes/web.md` | The hub, `thomas-hub/web` | Someone deploying it: how to run it, and what it needs beside it | ~45 lines |

`hub-be/README.md` and `hub-web/README.md` replace the Ktor and Next.js generator texts. The two image files are the sources. You put them in the hub with **Upload .md**, since writing a README needs a signed-in person, which CI is not.

## What comes from where

| From | Taken | Left out |
| --- | --- | --- |
| notiguide | Two-paragraph opening, technology badges, the system table with **(this repo)**, one Mermaid drawing, the commented folder tree, the signature line | "Coming soon" photo boxes; Features and Technical Highlights as two lists that overlap |
| antigravity-rpm, termius-rpm | Status badges under the title, commands with the result to expect, Path/Purpose tables, a Releasing section that says what fails and why, plain limits stated openly | The same install written twice, for curl and wget |

## Approaches

1. **One frame for GitHub, another for the hub (chosen).** The three GitHub READMEs share a skeleton. The two image READMEs share a shorter one, for a reader who came to deploy. The cost is two frames to know.
2. **One template for all five.** Easier to remember, but someone deploying an image would scroll past a project's introduction to find its settings.
3. **One long README in `thomas-registry`, with the others as links.** The least to maintain, but someone who lands on `-be` or `-web` learns nothing, and the hub's Overview tabs stay useless.

## Two renderers

From `1.2.0` the hub draws nearly all that GitHub does (`docs/plans/readme-renderer-2026-12-31.md`). Upload the two image READMEs after that release.

| Element | GitHub | Hub |
| --- | --- | --- |
| Badges from shields.io and GitHub | Yes | Yes |
| Mermaid | Yes | Yes |
| `> [!NOTE]` alerts | Yes | Yes |
| HTML (`<p align>`, `<details>`, `<kbd>`) | Yes | Yes |
| `<picture>` for light and dark | Yes | Follows the device, not the hub's theme menu, so avoid it |
| Relative links | Yes | No: they resolve against the hub. Use full `https://` links |
| Images | From the repository | Through **Add image** (PNG, JPEG, GIF or WebP, 2 MB each), or by a full link to `raw.githubusercontent.com` |
| Tables, task lists, fenced code | Yes | Yes, code without colours |

The hub also shows `docker pull`, the tag count, size, pulls and last push beside the README. The image READMEs never repeat those.

## Names

One service has four names today, and nothing explains it. This table goes in the hub README, and every README uses the names this way.

| | Repository | Folder here | Service | Image |
| --- | --- | --- | --- | --- |
| API | `thomas-registry-be` | `hub-be/` | `hub-api` | `thomas-hub/api` |
| Web | `thomas-registry-web` | `hub-web/` | `hub-web` | `thomas-hub/web` |

The product is **Thomas' Hub**. Titles: `Thomas' Hub`, `Thomas' Hub — API`, `Thomas' Hub — Web`, `thomas-hub/api`, `thomas-hub/web`.

## GitHub frame

1. **Title.**
2. **Status badges,** plain Markdown, one per line.
   - Hub: Release workflow, version, SemVer.
   - API and Web: version, SemVer. They have no workflow of their own.
   - The version badge reads the tag (`img.shields.io/github/v/tag/…`). There are no GitHub Releases, so a release badge would say "no releases".
3. **Opening:** two paragraphs. What it is and who it is for, then what makes it worth a look.
4. **Screenshot** (Hub and Web).
5. **Tech stack:** notiguide's badges, same style and colours, in one `<p>`. No version numbers except the major in "Next.js 16", "React 19", "Tailwind CSS 4" and "Java 21".
6. **The README's own sections,** below.
7. **Signature:** `_**Created by Minh Hai Hoang. December 2026**_` under a rule.

### Hub: `README.md`

Opening:

> Thomas' Hub is a web UI for a private Docker registry: browse repositories and tags, see who pushed what, check images for known vulnerabilities, and clean up old ones. It runs beside a stock `registry:3`, and `docker push` and `docker pull` keep working as they always did.
>
> It is built for one person or a small team, on one small arm64 server. A Kotlin API keeps an index of the registry in a single SQLite file, a Next.js front end draws it in English and Vietnamese, and both run as three replicas behind Caddy, so one can stop and the hub still answers.

| Section | Content |
| --- | --- |
| **What it does** | Six bullets: browse; sign-in with passkeys and MFA; access tokens and System accounts for `docker login`; Trivy checks and reports; deletes, tag cleanup and storage cleanup; activity |
| **How it works** | The Mermaid drawing below, then three sentences: the registry is the source of truth; its webhooks refresh the index; only `hub-api` can reach the registry |
| **Repositories and images** | The Names table, with links |
| **Get started** | Clone with `--recurse-submodules`, then `yarn install` and `yarn dev` in `hub-web`: the whole UI on sample data, no registry needed. Any username, password `right` |
| **Releasing** | Set `version` in `hub-be/build.gradle.kts`, push a `vX.Y.Z` tag, and the workflow's five jobs: version check, both test suites, images, deploy. What stops a release: a tag that differs from `version`, a failed test. A deploy that isn't healthy goes back to the version before by itself |
| **Repository layout** | The folder tree |
| **Documentation** | A table of the six files in `docs/`, one line each |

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

### API: `hub-be/README.md`

Opening:

> The API behind Thomas' Hub: a small Ktor service that indexes a private Docker registry, signs people in, issues the registry's tokens and does the nightly work.
>
> There is no DI framework and no database server. `Main.kt` builds every object by constructor, so the whole wiring is visible in one file, and SQLite holds the index. Three replicas share that file: one leads and does the background work, and another takes over when it stops.

| Section | Content |
| --- | --- |
| **The system** | One sentence, then notiguide's table of the three repositories, this one in bold |
| **How it is built** | Five bullets: index from webhooks and a full sync every 15 minutes; one leader by file lock; token server for `docker login`; Trivy as a subprocess; route tests that write the contract files |
| **API** | One table, Area / Routes / What for, by group and not by endpoint. Links to the design doc's API section for the rest |
| **Get started** | JDK 21 and Docker (Testcontainers runs a real `registry:3`). `./gradlew lintKotlin test`, `./gradlew clean build`, each with `BUILD SUCCESSFUL`. Note: the route tests write `../contract`, so clone the parent repository |
| **Settings** | Two sentences: every setting is an environment variable read by `Config.kt`, and a missing one stops the start with `Missing env var …`. Links to `docs/hub-readmes/api.md`, the only list |
| **Project structure** | The tree of `src/main/kotlin/hub/`, one line per package |

### Web: `hub-web/README.md`

Opening:

> The front end of Thomas' Hub: every screen for browsing, checking and cleaning up a private Docker registry, on a phone or a desktop, in light or dark.
>
> It runs without a back end. `yarn dev` answers every API call from sample data that is checked against the real API's responses, so you can click through the whole hub a minute after cloning. English and Vietnamese are both written by hand, not translated.

| Section | Content |
| --- | --- |
| **The system** | The same table, this repository in bold |
| **Screens** | Three pictures: a repository's tags, an image's security issues, and the Overview on a phone in Vietnamese and dark |
| **Get started** | Node.js 24 with Corepack. `yarn install`, `yarn dev`, open `http://localhost:3000`, any username with the password `right`. A short table of sample users worth trying: `minh` (a member), `empty`, `offline` |
| **Commands** | `yarn lint`, `yarn test`, `yarn build`, `yarn acceptance` (needs Chrome), one line each |
| **How it is built** | Five bullets: features by folder; TanStack Query for server data; shadcn on Base UI; no settings of its own; a nonce CSP in `proxy.ts` |
| **Project structure** | The tree of `src/` |

## Hub frame

Same order as the sample README on the canvas: what it is, **Run it**, **Tags**, then what to know before a deploy. Under the first paragraph stands one row of badges: the version, and the two or three technologies the image is built on. No signature: the hub shows who saved it and when.

### API image: `docs/hub-readmes/api.md`

| Section | Content |
| --- | --- |
| `# thomas-hub/api` | "The API of Thomas' Hub: it indexes the registry, signs people in and issues registry tokens. Built for `linux/arm64` only. It runs beside `thomas-hub/web`, `registry:3` and a Trivy server." |
| **Run it** | The `hub-api` service from the design doc's `compose.yaml`, without the comments |
| **Settings** | Three tables, Variable / What it is: addresses and paths; people and time (`HUB_ADMINS`, `TZ`); secrets, with the `openssl rand` command that makes each. All are required. No values from the host |
| **Volumes** | Path / What it holds / Read-only |
| **Ports** | `8080` the API, `8081` registry events. Never publish either: Caddy proxies the first, the registry calls the second |
| **Tags** | `latest`: the release the host runs. `vX.Y.Z`: a release, never overwritten |
| **Check it** | `GET /api/system/health` answers `"registry":"up"` |
| **How it fits in** | A small Mermaid drawing: Caddy, `hub-api`, the registry, Trivy and `hub.db` |
| **Before you deploy** | A `[!WARNING]` alert, then bullets: `/native` must be a tmpfs with `exec`, or it stops at start; a new version can change the database, so copy `hub.db` first; Trivy's server and client stay on one version |
| **Source** | Full links to `thomas-registry-be` and `thomas-registry` |

### Web image: `docs/hub-readmes/web.md`

| Section | Content |
| --- | --- |
| `# thomas-hub/web` | "The front end of Thomas' Hub. Built for `linux/arm64` only. It has no settings: it needs `thomas-hub/api` on the same address, under `/api`." |
| Picture | The Overview in light, by its full `raw.githubusercontent.com` link |
| **Run it** | The `hub-web` service from `compose.yaml` |
| **In front of it** | Two lines on routing: `/api/*` to `hub-api:8080`, everything else to `hub-web:3000` |
| **Tags** | The same two rows. Every release builds both images with the same version |
| **Check it** | `/en/login` answers `200` |
| **Source** | Full links to `thomas-registry-web` and `thomas-registry` |

## Pictures

- **Real, or not there.** No "coming soon" boxes.
- **From `yarn dev`'s sample data,** never the live hub, so no real image, person or address shows beyond what the fixtures already hold.
- **Five WebP files** in `docs/images/`, each under 500 KB: the Overview in light and in dark, a repository's tags, an image's security issues, and the phone. GitHub swaps light and dark with `<picture>`.
- **One home.** `hub-web/README.md` uses the same files through full `raw.githubusercontent.com` links. So does the web image's README in the hub.

## Wording

- Plain, short sentences. Say what it does, then how. No "blazing", "seamless" or "robust".
- Sentence case for headings. No emoji.
- One home for each fact: settings in the API image README, host steps in the runbook, endpoints in the design doc. Everything else links there.
- Nothing that goes stale by itself: no test counts, patch versions, image sizes or memory figures.
- Every command shows the folder it runs in and the result to expect.
- English only. The hub's UI is bilingual, but its READMEs aren't.

## Not included

- **A licence.** None of the three repositories has one, which means nobody may reuse the code. The READMEs stay silent about it until you pick one.
- **Uploading to the hub and pushing to GitHub.** Both are yours.

## Done when

- The three GitHub READMEs show every badge, drawing and picture on github.com, light and dark, and every link resolves.
- The two image READMEs look right in the hub's **Preview**, with no image warning in the editor, on a desktop and a phone.
- Each command was run as written, apart from those that need the host.
- Every variable in the API image README is in `Config.kt`, and the other way round.
