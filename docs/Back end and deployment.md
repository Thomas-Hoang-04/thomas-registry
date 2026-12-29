# Back-end and deployment plan · hub-api

hub-api is built exactly as the [design doc](<Thomas' Hub design.md>) specifies: every version, path, port, table, endpoint, limit and schedule in it ships as written. Where the prototype needs data the doc doesn't define, the doc is amended first and the code follows.

## Ground rules

- **The design doc wins.** Its Backend, API, Data model, Security, Passkey sign-in, Changes to the registry host and Delivery plan sections are the spec. Nothing is renamed, re-versioned or re-scheduled in code.
- **The front end only reads the API.** hub-web never talks to the registry, Trivy or the filesystem.
- **New needs go into the design doc first.** The additions the screens, the first deploy and the 28 Oct, 31 Oct, 1 Nov, 11 Nov and 10 Dec reviews needed (G1–G54) are now in the design doc. The table records where each one is specified and the phase that builds it; anything new follows the same path.

| # | Addition | Needed by | Where in the design doc | Phase |
| --- | --- | --- | --- | --- |
| G1 | `GET /api/scans` (admins): `{scanner, dbUpdatedAt, images: {checked, total}, queue, recent}`. `scanner` comes from the Trivy server's `GET /version` with a 3-second timeout and `dbUpdatedAt` from its `VulnerabilityDB.UpdatedAt`; `queue` is `[{ref, platform, reason, requestedBy, status}]`, oldest first; `recent` is the last 20 `[{ref, platform, counts, tookMs, finishedAt, error}]` | Settings › Security checks | Vulnerability scanning › Security checks page; API | 10 |
| G2 | `scans.reason` (`push`, `nightly`, `manual`) and `requested_by`, written when a check is queued; `started_at`, written when it starts | Queue Reason, Recent Took | Vulnerability scanning; Data model | 10 |
| G3 | `last-run.json` carries `"result":"ok"\|"failed"` from the GC script's single `EXIT` trap; a registry that fails to restart also counts as failed. The second number in `summary` becomes `removedFiles` | Storage cleanup **Done** / **Failed** | Changes to the registry host › 6. GC status file | 7 |
| G4 | A `sign_in` row in `activity` on every password or passkey sign-in; Last sign-in is the newest one since the account was last added | Users · Last sign-in | Data model | 2 |
| G5 | `POST /api/auth/confirm` `{password}` → `204` and sets `sessions.password_at`, or `403 wrong_password`; passkey registration answers `403 password_required` when the password was entered more than 5 minutes ago | "Enter your password" before adding a passkey | API; Passkey sign-in | 6 |
| G6 | `pullCount` on `GET /api/images`: the pull counts of this repository's tags on the digest, added up, plus its pulls by digest (G17) | Image · "{pulls} pulls" | API | 3 |
| G7 | `client` on every `/api/activity` row: `{type: "tool", label}` from the user agent (`docker 27.3 · linux/arm64`, `crane 0.22`), `{type: "hub"}` for deletes made in the hub, `{type: "rule", rule: "general"\|"custom"}` for tag cleanup | Activity · Tool | API › Activity's Tool column | 7 |
| G8 | `POST /api/retention-preview/{name...}` returns `[{repo, tag, pushedAt, approximate, rule}]`; for `_default` it covers every repository, judging those without their own rule by the body (`"general"`) and the rest by their saved rule (`"custom"`) | Tag cleanup · Removed tonight | API | 9 |
| G9 | `org.springframework.security:spring-security-crypto` 7.1.2, `$2y$` hashes at cost 12 (the format `htpasswd -B` writes) | Writing htpasswd | Backend › Stack | 6 |
| G10 | `HUB_ORIGIN=https://hub.tom-box.stream` (relying party ID = its host) and `TZ=Asia/Ho_Chi_Minh` | `Origin` check, WebAuthn relying party, schedules | Changes to the registry host › 4. compose.yaml | 2 |
| G11 | A read of an unknown repository, tag or digest returns `404 not_found`; the front end shows Page not found | Page not found | API | 3 |
| G12 | `error` on `GET /api/scans/{name...}` and on each `recent` row: `timeout`, `scanner_down`, `pull_failed` or `scan_error`, stored in `scans.error` | Image · "Failed · {reason}"; Security checks · Recent checks | Vulnerability scanning; API | 10 |
| G13 | `tagExists` on every `/api/activity` row: true while that tag is still in the repository | Repository › Activity · Tag link | API | 7 |
| G14 | Overview GC status as `{finishedAt, dryRun, result, removedFiles, nextRun}`; with `dryRun` set, the card reads "Would remove {count} unused files (dry run)" | Storage cleanup after a dry run | Changes to the registry host › 6. GC status file; API | 7 |
| G15 | `hub-api` keeps `/tmp` `noexec` and mounts `/native` as a 16 MB tmpfs with `exec`, owned by uid 10001; the image sets `-Dorg.sqlite.tmpdir=/native` and `-XX:MaxRAMPercentage=40` under `mem_limit: 2560m` (2.5 GB since G25) | hub-api starting at all (sqlite-jdbc's native library; a root-owned `/native` fails with `AccessDeniedException`), and room for a Trivy client run | Changes to the registry host › 4. compose.yaml; Backend › Stack | 2 |
| G16 | `registryHost` on `GET /api/auth/me`: `REGISTRY_PUBLIC_HOST`, the host in every command the UI shows | How to push, pull commands, `docker login` on Account and the password step | API; Frontend › Interaction rules | 2 |
| G17 | Counting pulls: a tag event starts a pull, and digest events from the same address and user agent for that image within 30 seconds join it; a pull by digest alone counts in `repo_images.pull_count` (`repo, digest`; the table was `digest_pulls` until G24); one `activity` row per pull | Pulls columns, Image "{pulls} pulls", Activity | Backend › Counting pulls; Data model; API | 3 |
| G18 | `canRemoveTag` and `canDeleteImage` on each tag row in place of `canDelete`, and `canDeleteImage` on `GET /api/images` | Repository › Tags row menu | API; Frontend › Interaction rules | 3 |
| G19 | `pushedAt` and `approximate` on `GET /api/images`, from `repo_images.pushed_at` (G24), set once with `pushed_by`; for an image from before the hub, its tags' earliest first-seen time | Image · "Pushed {time} by {user}" | API; Data model | 3 |
| G20 | `POST /api/auth/passkey/register` answers `201 {id, nickname}`; `PATCH /api/auth/passkeys/{id}` `{nickname}` (1–64 characters) → `204` | Settings › Account · "Name this passkey" | Passkey sign-in; API | 6 |
| G21 | `repoSizes` on `GET /api/overview`: the 10 largest repositories as `[{name, sizeBytes}]`; the top bar polls `GET /api/system/health` every 30 seconds on every signed-in page | Overview · Space by repository; top bar status | API; Frontend › Interaction rules | 3 |
| G22 | Contract files: route tests save each response they assert on as `contract/<route>.json` in the folder that holds both projects; hub-web's check compares every MSW fixture with them | Every screen built on fixtures | Backend › Stack; Frontend › Stack | 3 |
| G23 | `scan_findings` keyed by `digest, vuln_id, pkg_name, installed, pkg_path` and written with `INSERT … ON CONFLICT DO NOTHING`; counts per severity count each vulnerability, package and version once; each finding on `GET /api/scans/{name...}` gains `paths` | Checks of images holding two copies of one package (nested `node_modules`, repeated JARs) | Vulnerability scanning; Data model; API | 10 |
| G24 | `repo_images` (`repo, digest`: `pushed_by`, `pushed_at`, `pull_count`) replaces `digest_pulls`, so an image's owner and first push are per repository; `images` keeps only content columns and is insert-only | Delete rights, **Check now** and "Pushed by" for a digest pushed to two repositories | Who can delete; Counting pulls; Data model; API | 3 |
| G25 | `hub-api` `mem_limit: 2560m` (2.5 GB). Checks resume after a crash: at startup `running` checks go back to `queued` in their place; a killed client or a lost server re-queues; `scans.attempts` fails a check interrupted twice; the queue waits while the Trivy server is down; a missed 04:00 run is queued at startup | Checks of multi-GB images, and checks surviving a crash or redeploy | Changes to the registry host › 4. compose.yaml; Vulnerability scanning › When a check is interrupted; Data model | 2 (limit), 10 (recovery) |
| G26 | `GET /api/repos` answers `{items, total}`; `GET /api/activity` answers `{items, next}` in pages of 50 with an opaque `before` cursor, takes `q` (part of a repository name) beside `repo` (an exact name) and `tag` (an exact tag, with `repo`), and `action` is `push`, `pull`, `delete` or `cleanup` | Pages on Repositories and Activity; Activity's search and filters | API | 3 (repos), 7 (activity) |
| G27 | `XForwardedHeaders` in place of `ForwardedHeaders` (which reads only the RFC 7239 `Forwarded` header), and `header_up X-Forwarded-Proto https` on Caddy's `/api/*` route; nothing reads `origin.remoteHost`, which `XForwardedHeaders` fills from the forgeable first `X-Forwarded-For` | The scheme `hub-api` sees: without them every request looks like plain HTTP. Sign-in doesn't depend on it, because Ktor 3.6 sends the `Secure` cookie on any scheme | Changes to the registry host › Caddyfile (Scheme); Backend › Stack | 1–2 |
| G28 | `status` on `GET /api/scans/{name...}` is `none`, `queued`, `running`, `done` or `failed`; a platform never checked answers `200` with `status: "none"`, and only an unknown repository or digest gets `404`. `vulns` on each tag row is `{status, critical, high}` from each platform's last finished check | Image · Not checked yet; Tags · Security column (counts, **Failed**, **Not checked yet**, **No known issues**) | API; Frontend › Interaction rules | 10 |
| G29 | `POST /api/auth/password` takes `{currentPassword, newPassword}`: `403 wrong_password`, `400 password_invalid` (not 12–72 printable ASCII characters), `429 rate_limited` (the sign-in limiter, shared with `/api/auth/confirm`); `sessions.wrong_passwords` ends a session at the fifth wrong password on either endpoint | Settings › Account · Change password; a stolen session can't guess the registry password | API; Security; Data model | 6 |
| G30 | The Cloudflare rate-limiting rule matches only the paths `/api/auth/login` and `/api/auth/passkey/login`, as Caddy's `hub_login` zone does | `/api/auth/me`, refetched on every tab focus, never trips it | Cloudflare, step 4; Security | 1 (runbook Part 2, step 14) |
| G31 | Images by digest: `tags` on `GET /api/images/{name...}` lists the digest's tags, newest push first, and a digest that no tag points at answers `404 not_found`. An Activity row with no tag (a pull by digest, a deleted image) names the image's digest, the index's for a multi-arch image, and its `tagExists` is true while a tag in the repository still points at it | Activity links such rows to `/-/images/<digest>`, which opens the newest tag's Image page | Frontend › Routes; API; Counting pulls | 3 (images), 7 (activity) |
| G32 | Response fields: every field of `/api/overview`, `/api/repos/{name...}`, `/api/images/{name...}` (`tags`, `attestations`, `config`), `/api/activity` rows, `/api/accounts`, `/api/auth/passkeys` and `/api/retention`, plus the scans' `counts` and `platform`; `null` for a field that doesn't apply; `stale` on every read built from the index; Trivy's UNKNOWN severity counts as low | Field names for every screen's fixtures and types | API › Response fields | 3 (catalog), 6 (accounts, passkeys), 7 (activity), 9 (retention), 10 (scans) |
| G33 | hub-api's image is `alpine:3.22` with a `jlink` runtime of eight JDK modules, in place of `eclipse-temurin:21-jre`, and its fat jar leaves out the native libraries it can't load (sqlite-jdbc's for 18 other platforms and Netty's HTTP/3 ones). Measured on 11 Nov: 174 MB compressed becomes about 85 MB, and 565 MB on disk becomes about 265 MB | Less of the registry's own disk for each release, and less to pull on each deploy | Backend › Stack | 2 (image), 6 (modules checked again) |
| G34 | `push-images`, a script in `scripts/` of the folder that holds both projects, builds each image on its `IMAGES` line for `linux/arm64` into the workstation's Docker, then pushes it with `docker push`, as a separate command, under two tags: `v` and the `version` in `hub-be/build.gradle.kts` (`v0.2.0`), and `latest`. `compose.yaml` still pins the version tag | One command for each deploy. Both tags match the default tag-cleanup rule's Protect patterns (`latest`, `v*`), so the hub never removes its own images | Delivery plan | 2 |
| G35 | `BACKEND_SUBNET`: the `backend` network's IPv4 range, written into the host's `hub/.env` from `docker network inspect` before the phase 3 deploy starts `hub-api` | The `address` rule: telling `hub-api`'s own pulls from a pull made with a leaked `hub-bot` password | Backend › Pulls by `hub-bot`; Changes to the registry host › 2. Service account | 3 |
| G36 | One queue for every index change: each event, repository sync and full sync is a job, run one at a time in arrival order. A push event with no tag is dropped | A push that arrives during a full sync keeps its tag's owner | Backend › How the index stays current | 3 |
| G37 | The first push event for an image in a repository sets its owner even when a full sync indexed the image first; the 30 seconds of a pull run on event timestamps; a pull by digest of an untagged image moves no count | A push that a full sync saw before its event keeps its image's owner | Who can delete; Counting pulls; Data model | 3 |
| G38 | `images` keeps each image's `os`, `arch`, `variant` and `config` from its config blob (`registry_v3.sql`) | Repository · Runs on for a single-platform image; Image · Details | Data model; Reading images | 3 |
| G39 | `GET /api/repos` sorts by `pushed` by default, with repositories that have no push event last; a bad `page`, `size` or `sort` is `400 bad_request`; until phase 10, every image tag's `vulns` is `{status: "none", critical: 0, high: 0}`; the route tests write `contract/repos.json` and `contract/repo.json` | Repositories · default order; Repository · Security | API | 3 |
| G40 | The account endpoints' statuses: `400 invalid_username`, `409 username_taken`, `403 protected_account`, `403 not_admin`, `404 not_found`; account rows in `activity` keep the admin in `actor` and the account in `target` | Users · Add user and the row actions; Last sign-in after a name is added again | API; Data model | 6 |
| G41 | `POST /api/auth/password` checks the new password before the current one, so a `password_invalid` never counts as a wrong password; the fifth wrong password on `/api/auth/password` or `/api/auth/confirm` answers `401 not_signed_in` | Settings › Account · Change password and "Enter your password"; Sign in's signed-out alert after the fifth | API | 6 |
| G42 | Passkeys: the user handle is the username's UTF-8 bytes; `password_required` is checked when the creation options are asked for; `401 passkey_failed` on passkey sign-in and `400 passkey_failed` on enrollment; `400 nickname_invalid`; `404 not_found` for another account's passkey; nicknames from four known `aaguid`s, else "{browser} on {OS}", else "Passkey"; each passkey's `provider` in `GET /api/auth/passkeys`, the short name of the same four ("iCloud", "Google"), else `null` | Sign in's passkey button and autofill; Settings › Account · Add passkey and its name step | Passkey sign-in; API | 6 |
| G43 | Deletes: `404 not_found` for an unknown tag or digest, then `409 tags_changed` answering `{code, message, tags}` (the digest's current tags, newest push first), then `403 not_owner`, then the registry; the tags are re-read from the index under one lock every delete holds until its rows are written; a hub delete removes the tag rows it took away in the transaction that writes its `activity` row | Repository › Remove tag and Delete image, and the `409` that reopens the dialog | Who can delete; How the index stays current; API | 7 |
| G44 | Activity: `actor` is `null` for an event with no account; a bad `action` or `before` is `400 bad_request`; `next` encodes the last row's `at` and `id`; a `cleanup` row's rule is its `target`. `POST /api/system/sync` queues the full sync on the index queue and writes a `sync` row. GC status: an empty `summary` gives `removedFiles: null` | Activity's By and Tool columns, and its pages; Storage cleanup after a failed sweep | API; Activity's Tool column; Changes to the registry host › 6. GC status file | 7 |

| G45 | The 10 Dec review: `GET /api/repos/{name...}` gives each platform its own `digest`, `sizeBytes`, `vulns` and `canCheck`, and each tag `canCheck` | Repository › Tags, platform rows and Refresh | API, Response fields | 7 (Refresh used in 10) |
| G46 | System accounts never sign in: `403 system_account` on sign-in (before the password is checked) and passkey sign-in; a System account's session counts as none, so passkey enrollment and confirm answer `401 not_signed_in` | Sign in · `LoginSystemAccount` | Security › Login flow, API | 7 |
| G47 | The README: `readmes` and `readme_images`, `GET`/`PUT`/`DELETE /api/readme/{name...}` (1,000,000 bytes, `readme_too_large`, `canEdit`), `POST`/`GET /api/readme-images` (PNG, JPEG, GIF, WebP by first bytes; 2 MB each, 20 MB per repository; `image_type`, `image_too_large`, `image_quota`; the serving headers), cleanup on save and delete, `edit_readme` rows | Repository › Overview | API, Data model, Interaction rules › README | 7 |
| G48 | The pre-hub owner backfill: `scripts/hub-backfill-owners` with `DRY_RUN`, owner `thomas`, push times from the registry's tag `link` files | Repository › Tags, Pushed column | Reading images | 7 (host) |
| G49 | HTTP/2 cleartext on the `:8080` engine (`enableHttp2`, `enableH2c`); Caddy `versions h2c` | Caddy → hub-api | Protocols and post-quantum key exchange | `0.7.2` |
| G50 | Multi-factor authentication: `mfa_totp`, `mfa_recovery_codes`, `sessions.mfa_setup`, the `/api/auth/mfa…` endpoints, `200 {next, methods}` and the `__Host-mfa` pending sign-in, `mfa_failed`, `mfa_setup_required`, `mfa_required`, `MFA_ENCRYPT_KEY`, `reset_mfa` | Sign in, Settings › Sign-in, Users | Multi-factor authentication, API, Data model | 8 |
| G51 | The token server: `auth: token`, `GET /api/registry/token`, ES256 tokens from `TOKEN_KEY_PATH`, the accepted secrets and grants, the 5-minute credential cache, the `registry-token` limiter; `RegistryClient` signs its own `hub-bot` tokens, and `REGISTRY_PASSWORD` goes; sign-in checks bcrypt against htpasswd | `docker login`, every registry call | Registry tokens and access tokens, Changes to the host §2–§5 | 8 |
| G52 | Personal access tokens: `access_tokens`, `GET`/`POST`/`DELETE /api/tokens`, `token_name_invalid`, `token_name_taken`, an expiry of 1–365 days or none, `removeTokens` on an admin reset | Settings › Access tokens | Registry tokens and access tokens, API | 8 |
| G53 | System accounts: `system_accounts`, `/api/system-accounts…`, scopes, `thub_sys_` secrets, `scope_invalid`, the account list's System rows and `twoStep` column, the activity actions | Users | Accounts › System accounts, API, Data model | 8 |
| G54 | Scanning additions: `POST /api/scans/{name...}?tag=`, `--registry-token` in place of `TRIVY_USERNAME`/`TRIVY_PASSWORD`, `--image-config-scanners secret`, and the finding fields `description`, `cvss_score`, `cvss_vector`, `published_at`, `status` | Repository › Refresh, Image › Security issues | Vulnerability scanning, API | 10 |
| G55 | Day 22's details: a System account's session counts as none (confirm and passkey enrollment `401`); an artifact tag's `canCheck` is `false`; the README's JSON body is read up to 2,000,000 bytes before it is parsed; every README endpoint answers `404 not_found` for a repository with no tags; the backfill needs `sqlite3` on the host | Sign in; Repository › Tags, Refresh; Repository › Overview | Security › Login flow; API; Response fields; runbook Part 4 › Owner backfill | 7 |
| G56 | Protocols' details: `h3` in Caddy's global `protocols` line; `hub-api` deployed before Caddy's h2c line; the `registry-auth` ban on every protocol, in `DOCKER-USER`; `ktor-client-okhttp` for the h2c test | Registry site, Caddy → hub-api | Changes to the registry host › 5. Caddyfile; Protocols and post-quantum key exchange; Backend › Stack | `0.7.2` |
| G57 | A check is not a pull: a `HEAD` counts nothing, and the `GET` after it counts for the tag it looked up; a `hub-bot` lookup that breaks a rule still counts. `scripts/hub-drop-checks` removes the checks recorded before `0.7.2`. Changes G17 | Pulls columns, Activity | Backend › Counting pulls | `0.7.2` |
| G58 | Day 28's details: `totpSince` in place of `totp`; multi-factor authentication stays on when the last recovery code is used; the codes go with the last factor, and an admin's last passkey is refused like the app (`mfa_required`); an unfinished setup lives in memory | Settings › Sign-in; Users | Multi-factor authentication; API; Response fields | 8 |
| G59 | Day 29's details: the setup endpoints by name; a setup session opens up once multi-factor authentication is on; a passkey sign-in can start one; a recovery code in any case, with or without its hyphen; `recovery` in `methods` only while an unused code is left; `me`'s `twoStep` is a boolean | Sign in; Settings › Sign-in | Multi-factor authentication; API; Response fields | 8 |
| G60 | Day 30's details: the certificate in `x5c` from `TOKEN_CERT_PATH` instead of a `kid`; the `registry-token` limit is hub-api's own counter, with `429 TOOMANYREQUESTS`; a changed password works for `docker login` until its cache entry ends; the cutover makes the key first, the hub can't read the registry from the deploy to the switch, and machines log in with their tokens after the switch; the phase 8 migration deletes every session, so a session from before the deploy can't skip an admin's setup | `docker login`, every registry call; Sign in | Changes to the registry host §2–§4; Registry tokens and access tokens; API; Multi-factor authentication (Who); Data model (`sessions`) | 8 |
| G61 | Day 31's details: `POST /api/tokens` checks the name before the password, so the New token dialog shows a name error first; another `scope`, or an `expiresInDays` outside 1–365, is `400 bad_request` | Settings › Access tokens | Registry tokens and access tokens; API | 8 |
| G62 | Day 32's details: a scope pattern takes lowercase letters, digits, `.`, `_`, `-`, `/` and `*`, and another `access` is `400 bad_request`; a name is taken when htpasswd, a System account or `REGISTRY_USER` holds it, on both add endpoints; `hub-bot`'s row comes from `REGISTRY_USER`; `canReset` and `canRemove` are true on every System row but `hub-bot`'s; no secret is saved as a contract file | Users | Accounts › System accounts; API; Response fields | 8 |
| G63 | Day 34's details: a default MFA method, the app or a passkey, kept with the app as `mfa_totp.passkey_first`; `GET /api/auth/mfa` adds `defaultMethod`, `PUT /api/auth/mfa/default` sets it without a fresh password, and `methods` lists it first | Sign in; Settings › Sign-in | Multi-factor authentication; API; Response fields; Data model | 8 |
| G64 | Day 36's details: `me` adds `systemAccounts`, every System account's name (`REGISTRY_USER` first, then by name), so the UI draws the bot icon by a pusher without `/api/accounts`, which members can't read; `POST` and `PUT /api/system-accounts…` store a scope given twice once, so the scope chips have one key each | Activity's By, Recently pushed, Repository › Tags' Pushed | Accounts › System accounts (Ownership); API; Response fields | 8 |
| G65 | Day 38's details: the preview ignores `mode`, judges a repository's own preview by the body as `custom`, and lists repositories by name with each one's tags oldest first; `keepNewest` counts image tags, protected ones included, and a repository with no artifact tag keeps its newest; `400 bad_request` for another `mode`, a negative `keepNewest` or an `olderThanDays` below 1; `_default` is never deleted | Tag cleanup · Removed tonight, the Turn on dialog | Retention rules; API | 9 |
| G66 | Day 35's details: confirming it's you takes a passkey as well as the password. `POST /api/auth/confirm/passkey/options` and `/api/auth/confirm/passkey` set `sessions.password_at` as `/api/auth/confirm` does, under the same sign-in limiter; `403 passkey_failed` for a passkey that isn't verified or isn't yours, which doesn't count as a wrong password | "Confirm it's you" before adding a passkey, changing multi-factor authentication or creating a token | API; Interaction rules; Data model | 8 |
| G67 | Day 39's details: a run removes what the general preview lists for the rules that are `live`, on the index queue; it uses the rules as they stood when it started, skips a tag pushed again or removed since the list was made, and holds the delete lock for each removal; a registry failure ends the run and the next takes the rest; a missed night isn't made up, and a pause over 02:30 makes one run late; `POST /api/system/retention-run` writes no row of its own; the activity prune runs at 02:30 too | Activity's Cleaned up rows | Retention rules; API; Data model | 9 |
| G68 | Day 42's details: the Trivy command takes `--scanners vuln,secret` with `/app/trivy.yaml`, since `vuln` alone leaves the config's secrets out of the report, and `--timeout 660s`, since Trivy stops after 5 minutes by default; its pull token lasts 10 minutes; a new image is one with no `scans` row after a sync; an image that waits or runs isn't queued again; an image never checked counts as a missed night; a failed check deletes the older findings; a Go binary and a config secret get a path of their own | Every check | Vulnerability scanning | 10 |
| G69 | Day 43's details: `queue` and `recent` rows carry `digest`, for **Try again**; `recent` leaves out a check that waits or runs again; **Check now** on an image that waits or runs changes nothing and answers `202`; findings come sorted; a digest no tag in the repository points at is `404`, and so is an artifact's tag; `needsAttention` has one row per image and repository, its worst platform's counts, no limit; an interrupted check keeps its `timing` window open; asking with both `digest` and `tag` is `400`; an index entry without a platform is neither shown nor checked. Changes G1 | Settings › Security checks; Image; Repository › Tags; Overview; Activity's Unexpected | Counting pulls; Vulnerability scanning; API | 10 |
| G70 | Day 44's details: `dbUpdatedAt` on `GET /api/scans/{name...}`, stored as `scans.db_updated_at` from the server state read before the check, `null` after a failed one | Image · "Checked {time} · security data from {date}" | API; Data model | 10 |
| G71 | Day 50's details: three replicas of `hub-api` and `hub-web`; one leader on a lock file; shared locks for index jobs, deletes and htpasswd; writes that begin with the write lock; `sync_state`; `/api/auth/*` and `/token` by the visitor's address; 1 GB, 256 MB and 1.5 GB as the limits of `hub-api`, `hub-web` and `trivy`. Changes G15 and G25 | The hub answering while one container is down | Backend › Three replicas; Changes to the registry host; Data model | `1.1.0` |
| G72 | Day 50's images: `hub-web` on `node:24-alpine` without npm and Yarn; `apk upgrade` in the last stage of both Dockerfiles, which `push-images` never takes from its cache; Trivy 0.77.0 on both sides | No known issue with a fix in the hub's own images, on the day they are built | Backend › Stack; Changes to the registry host › 4. compose.yaml | `1.1.0` |
| G73 | The Trivy client is Trivy 0.77.0 compiled in `hub-be/Dockerfile` with the newest Go 1.27 and `x/net` 0.64.0, until a Trivy release has both fixes. The server stays on `aquasec/trivy:0.77.0`. Changes G72 | The 8 known issues in Trivy's own build of 0.77.0, which it shipped with Go 1.27.4 and `x/net` 0.62.0 | Changes to the registry host › 4. compose.yaml | `1.1.1` |

The front-end plan lists the screens that use them.

## Project setup

One Gradle module, in the folder `hub-be/`. The service, its container and its image keep the name `hub-api` (`hub/api` in the registry). Kotlin and every non-Ktor library are pinned in `gradle/libs.versions.toml`; Ktor's artifacts and Gradle plugin come from Ktor's own catalog, `io.ktor:ktor-version-catalog:3.6.1`, imported as `ktorLibs` in `settings.gradle.kts`.

| Concern | Pinned choice (design doc) |
| --- | --- |
| Language and runtime | Kotlin 2.4.21, JDK 21 (Eclipse Temurin, arm64) |
| HTTP server | Ktor 3.6 on Netty with ContentNegotiation (kotlinx.serialization), StatusPages, Sessions, Auth, RateLimit, XForwardedHeaders, CallLogging; DoubleReceive on `/api/auth/login` (see phase 2, step 3) |
| Registry client | Ktor client 3.6 (CIO) with `HttpTimeout` |
| Database | `org.xerial:sqlite-jdbc` 3.53, Exposed 1.6 DSL |
| Migrations | Numbered SQL files in `resources/db/migration`, applied at startup by a \~40-line runner and a `schema_version` table |
| Caching | None beyond SQLite: digests are immutable, so the `images` table is the cache |
| Passkeys | `com.yubico:webauthn-server-core` 2.10.1 |
| Password hashing | `org.springframework.security:spring-security-crypto` 7.1.2, `$2y$` hashes at cost 12 |
| Tests | JUnit 5, Ktor `testApplication`, `MockEngine` (`ktor-client-mock`), the OkHttp engine (`ktor-client-okhttp`) for the h2c test, because CIO has no HTTP/2, Testcontainers 2 (`testcontainers-junit-jupiter`) with `registry:3`; route tests save the responses they assert on to `contract/` (G22). `build.gradle.kts` sets `tasks.test { useJUnitPlatform() }`: that is what makes `kotlin("test")` resolve `kotlin-test-junit5`. Without it, as the generated project stands, tests run on JUnit 4 |
| Build and lint | Gradle Kotlin DSL, version catalog, Ktor plugin `buildFatJar` with the native-library filter under Container images (G33), kotlinter 5 (ktlint 1.8). `.editorconfig` turns off ktlint's `filename` rule, which would rename each `Service.kt` and `Dto.kt` that holds a single class after that class |
| Image | `alpine:3.22` with a `jlink` runtime of eight JDK modules, linked from `eclipse-temurin:21-jdk-alpine` (G33); uid 10001, `-Xmx256m` with the serial collector (G71), `-Dorg.sqlite.tmpdir=/native` (G15) |
| Scanner client | Trivy 0.77.0, compiled in the image build with patched Go and `x/net` (G73) |

**Layout** is the design doc's tree: `Main.kt`, `Config.kt`, and the feature packages `http`, `auth`, `accounts`, `registry`, `sync`, `catalog`, `deletion`, `retention`, `scanning`, `events`, `system`, `db`. Each feature package holds `Routes.kt` (HTTP only), `Service.kt` (logic, tested without a server) and `Dto.kt`.

**Wiring.** `Main.kt` builds everything by constructor in about 40 lines (no DI framework) and starts two Netty engines, each an `embeddedServer(Netty, port = …)`:

- `:8080` for `/api/*`, reached only through Caddy.
- `:8081` for `POST /events`, reached only by the registry on the `backend` network, and open only on the leader, which closes it before another replica can lead (G71).

So `Main.kt`'s class is the build's `application.mainClass`, which `buildFatJar` writes into the jar's manifest. It replaces the Ktor generator's `io.ktor.server.netty.EngineMain`, and with it the `application.yaml` module list, which can only start one engine.

**Background workers**, each a coroutine on one supervisor scope. The leader runs them all, and each replica also runs its own session prune (G71). "Startup" in the table is the moment a replica becomes the leader:

| Worker | When | Notes |
| --- | --- | --- |
| Full sync | Startup, then every 15 min | Sets `stale` while the registry is unreachable. Its `HEAD`s reach the webhook as hub-bot pulls, which are dropped, so counts never move |
| Repository sync | Webhook push or delete | Debounced 2 s per repository |
| Retention runner | Daily 02:30 Asia/Ho\_Chi\_Minh | Live rules only; 100 removals per repository per run; queued with the syncs, so it never overlaps one (G67) |
| Scan queue | Push of a new digest, nightly 04:00, **Check now** (image owner or admin) | One at a time, 10-minute timeout, looking for work every 30 seconds (G68). The queue is the `scans` table: at startup `running` checks go back to `queued` and run first; a check interrupted twice fails; the queue waits while the Trivy server is down; a missed 04:00 run is queued at startup (G25) |
| Activity prune | Daily 02:30 Asia/Ho\_Chi\_Minh | Deletes registry rows in `activity` older than 90 days; hub rows stay, and counts stay in `tags` and `repo_images` |
| Session prune | Hourly | Deletes expired sessions; the same job drops expired passkey challenges from memory |

All SQLite writes go through one single-threaded dispatcher; reads use a pool of 4 threads. The connection runs `journal_mode=WAL`, `busy_timeout=5000` and `jdbc.explicit_readonly=true`. With the last one, sqlite-jdbc begins each transaction with `BEGIN IMMEDIATE` unless it is marked `readOnly`, as `Db.read` marks its own (G71). In Exposed 1.6 a write is `withContext(writeDispatcher) { transaction { … } }`, or `suspendTransaction` inside that `withContext`. `newSuspendedTransaction`, which took the dispatcher as an argument, has been deprecated since Exposed 1.0. Exposed's SQLite guide sets `TransactionManager.manager.defaultIsolationLevel` to `Connection.TRANSACTION_SERIALIZABLE`.

## Build order

Steps in dependency order, grouped by the design doc's eleven delivery phases. Each lists what to build, the tests that must pass, and when it's done. A phase ends with its build deployed to the host (runbook Part 4) and the design doc's check passing there; the next phase starts only then.

**Phase 1 · Host preparation**

1. **Runbook Parts 1–3.** `hub-bot`, the two secret files, directories, `tunnel`, the `notifications` block, Caddy's `DELETE` rule and the hub placeholder, the `hub-auth` jail, the GC status file and the Java database timer units. *Done when* the design doc's phase 1 check passes (runbook step 18).

**Phase 2 · API skeleton**

1. **Config, database, HTTP plumbing.**
   - `Config.kt` reads every env var from the Compose section and exits on the first one missing.
   - Migration runner applies `registry_v1.sql` (and later files) inside a transaction and records `schema_version`. It lands now because sessions live in SQLite.
   - StatusPages maps exceptions to `{code, message}`. ContentNegotiation, CallLogging, and `XForwardedHeaders` for the scheme: Caddy sets `X-Forwarded-Proto: https` (G27). Not `ForwardedHeaders`, which reads only the RFC 7239 `Forwarded` header and would leave every request looking like plain HTTP. The visitor's address comes only from `X-Real-IP`, which Caddy sets from `{client_ip}`. The first `X-Forwarded-For` value can be forged through Cloudflare, and `XForwardedHeaders` copies it into `origin.remoteHost`, so nothing reads `origin.remoteHost`.
   - Rejects any non-GET request whose `Origin` isn't `HUB_ORIGIN`, with `403`. From phase 8, not on `/api/registry/token` (step 2 there).
   - *Tests:* config fails fast; migrations are idempotent; Origin check. *Done when* `GET /api/system/health` answers `{registry, lastSyncAt}`.
2. **Registry client.** The design doc's `RegistryClient`: all four manifest types in `Accept`, `Link`-header paging, at most 8 requests at once, `HttpTimeout`, `hub-bot` Basic auth, and `User-Agent: thomas-hub/<version>` on every request. *Tests:* `MockEngine` for paging, index vs single manifest, `404` and `502` handling.
3. **Password sign-in and sessions.**
   - `POST /api/auth/login` sends `GET http://registry:5000/v2/` with the user's Basic credentials: `200` means a session, `401` means `401`.
   - Session row with a random 256-bit ID (only its hash stored), `__Host-session` cookie (`HttpOnly`, `Secure`, `SameSite=Strict`, `Path=/`), 8-hour absolute lifetime. A password sign-in sets `password_at`; every sign-in writes a `sign_in` row to `activity` (G4).
   - `admin` = username in `HUB_ADMINS`, checked on every request and never stored in the session. Ktor RateLimit: 5 per minute per visitor address (`X-Real-IP`) and username, counting every try whether the password is right or wrong, shared with `/api/auth/confirm` and `/api/auth/password` from phase 6. All three routes sit under one `rateLimit(RateLimitName("sign-in"))` block whose limiter is `rateLimiter(limit = 5, refillPeriod = 60.seconds)`. On `/api/auth/login` its `requestKey` has to read the username from the JSON body, so that route installs `DoubleReceive` (`ktor-server-double-receive`); without it the handler's own `call.receive` throws `RequestAlreadyConsumedException`. On the other two routes the username comes from the session. RateLimit answers `429` with no body, so StatusPages adds a `status(HttpStatusCode.TooManyRequests)` handler that writes `{code: "rate_limited", message}`.
   - Also `logout` (deletes the session row) and `me` (`{username, admin, passkeyCount, registryHost}`, G16).
   - *Tests:* `MockEngine` for `200` and `401`; five tries in a minute pass and the sixth gets `429` (`rate_limited`), right password or wrong, and a forged `X-Forwarded-For` doesn't reset the count. Only wrong passwords log the `401`s that fail2ban counts. A sign-in gets its `__Host-session` cookie marked `Secure`, with or without `X-Forwarded-Proto` (G27).
4. **First deploy.** hub-api's Dockerfile and .dockerignore and the jar's native-library filter (Container images, G33), `push-images` (G34) and tag `v0.2.0`, with the `/native` tmpfs in compose (G15); runbook Part 4 opens `/api/*` on the hub site. *Done when* the design doc's phase 2 check passes.

**Phase 3 · Indexer and read model**

1. **Indexer and webhooks.**
   - Full sync: list repositories and tags, `HEAD` each tag, fetch only unknown digests (manifest, platform manifests, config blobs); replace each repository's tags in one transaction; drop the tag rows of vanished repositories (a repository is any name with at least one tag).
   - `:8081/events` checks the bearer token in constant time and accepts manifest `push`, `pull`, `delete`, keeping each event's `actor`, `user_agent`, `method` and `source_addr` (`request.addr` with any port removed).
   - A push sets `pushed_at` / `pushed_by` on the tag (and `repo_images.pushed_by` and `repo_images.pushed_at` on a digest's first push to that repository, G19, G24) and queues a debounced repository sync. Tags seen before the hub existed keep their first-seen time, marked approximate, and have no owner; the full sync gives their images an ownerless `repo_images` row.
   - **Pulls by hub-bot.** A hub-bot pull is expected when it comes from inside the `backend` network, with the agent `thomas-hub/<version>` or `trivy/<version>` (read from `trivy --version` at startup), as a `HEAD` for a tag or digest or a `GET` for a digest. Expected pulls are dropped on arrival. One that breaks a rule is stored as an ordinary pull with `unexpected` set to the first rule it broke: `address`, `client` or `request` (`timing` joins in phase 10).
   - Every other pull is counted as the design doc's Counting pulls says (G17, G57): a `GET` starts a pull, a `HEAD` alone counts nothing, and digest events from the same address and user agent for that image within 30 seconds join it. Each pull writes one `activity` row and adds 1 to the tag, or to `repo_images.pull_count` for a pull by digest alone. A delete event by `hub-bot` is dropped too: the hub has already written its own row, naming who asked.
   - `stale: true` on reads while the registry is down.
   - `Main.kt` starts the supervisor scope here, with its first two workers from the table above: the full sync, and the hourly session prune. A run that throws is logged, and the next run still starts.
   - *Tests:* fixture manifests (multi-arch with attestations, cosign `.sig` tags); webhook envelope parsing; debounce; each hub-bot rule, kept and broken; pull counting (tag then digests, digest only, platform only, two clients at once, the same tag twice); ownership per repository (one digest pushed to two repositories by two accounts: each owns it in their own, and deleting it in one leaves the other).
2. **Catalog reads.**
   - `GET /api/overview`, `/api/repos?q=&sort=name|pushed|size|pulls&page=&size=` (answering `{items, total}`, G26), `/api/repos/{name...}`, `/api/images/{name...}?ref=`. Disk total and free via `statvfs` on `/registry-data`; the overview's GC and findings fields fill in at phases 7 and 9.
   - Sizes come from SQL over distinct `blob_digest`s.
   - Field names, and `null` for a field that doesn't apply, follow the design doc's API › Response fields (G32), the shapes hub-web's fixtures copy. `images.tags` comes newest push first, and a digest no tag points at answers `404` (G31).
   - Attestations are hidden from platforms and counted; artifact tags such as cosign's `.sig` are `kind: artifact` and listed after image tags.
   - Each layer is paired with its non-empty `history` entry for the build command, and its compression comes from the media type.
   - `pullCount` per image: its tags' counts on the digest plus its pulls by digest (G6, G17); `pushedAt` and `approximate` per image (G19); `repoSizes` on the overview (G21); `canRemoveTag` and `canDeleteImage` from the Who can delete table (G18); an unknown repository, tag or digest returns `404 not_found` (G11).
   - *Done when* the design doc's phase 3 check passes: owners and platforms match `crane ls`, `crane manifest` and the push log, a `docker pull` raises the count by exactly 1, a full sync leaves every count unchanged, and an image another account pushes to a second repository is theirs there and stays yours in the first.

**Phases 4–5 · Front-end shell, repository and image pages**

1. **No new back-end work.** The front-end plan builds these on the phase 3 API; hub-api ships only fixes, as patch tags.

**Phase 6 · Accounts and passkeys**

1. **Accounts.**
   - htpasswd reader and writer: parse lines; write a temp file with mode 600 next to the original, then rename, so the file never becomes world-readable. Usernames are 3–32 lowercase letters, digits, `-` or `_` (`invalid_username`, `username_taken`). New passwords are 24 random characters, hashed with bcrypt cost 12 (G9).
   - Endpoints `GET` / `POST /api/accounts` (role, passkey count, images pushed, last sign-in, `canReset` / `canRemove`), `POST /api/accounts/{username}/password` (removes passkeys unless the body says not to; returns the password once), `DELETE /api/accounts/{username}` (deletes the line, sessions and passkeys).
   - `POST /api/auth/password` `{currentPassword, newPassword}` (G29): checks the current password against the registry, as sign-in does, then writes the new hash and ends your other sessions. Errors: `403 wrong_password`, `400 password_invalid` unless the new password is 12–72 printable ASCII characters, `429 rate_limited` from the shared limiter. Each wrong password here or on `/api/auth/confirm` adds 1 to `sessions.wrong_passwords`, and the fifth deletes the session (`401 not_signed_in`). The new password is checked first, so a `password_invalid` costs no wrong password (G41).
   - `hub-bot` and admins are protected (`protected_account`). Every change writes a hub row to `activity`.
   - *Tests:* a real temp htpasswd file; the registry accepts the new hash in the Testcontainers test; a wrong current password gets `403 wrong_password` and a new one that is under 12 characters, over 72 or not ASCII gets `400 password_invalid`; the fifth wrong password on one session, mixing `/api/auth/password` and `/api/auth/confirm`, ends it.
2. **Passkeys.**
   - Yubico `RelyingParty` with ID = `HUB_ORIGIN` host and origin = `HUB_ORIGIN`; discoverable credentials (`residentKey(ResidentKeyRequirement.REQUIRED)`), user verification required (`UserVerificationRequirement.REQUIRED`), attestation `none` (`AttestationConveyancePreference.NONE`). Passkey sign-in calls `startAssertion` with no username.
   - **Browser JSON.** `toCredentialsCreateJson()` and `toCredentialsGetJson()` wrap the options in `{"publicKey": …}`. The two `/options` endpoints answer with the inner object, because that is what `@simplewebauthn/browser` 14 takes as `optionsJSON`. Its responses go into `PublicKeyCredential.parseRegistrationResponseJson` / `parseAssertionResponseJson` unchanged: in 2.10.1 these accept the extra `publicKey`, `publicKeyAlgorithm`, `authenticatorData` and `authenticatorAttachment` fields.
   - The **Synced** badge stores the backup-state bit (BS, `0x10`) of the authenticator data's flags at registration, and refreshes it on each sign-in. 2.10.1 marks every getter for that bit `@Deprecated`, its EXPERIMENTAL label: `RegistrationResult.isBackedUp()`, `AssertionResult.isBackedUp()` and `AuthenticatorDataFlags.BS`. So the service tests the bit in `AuthenticatorDataFlags.value` on the parsed response's `parsedAuthenticatorData`, and the code needs no `@Suppress("DEPRECATION")`. Implement the stable `CredentialRepository`; `CredentialRepositoryV2` and `RelyingPartyV2` are experimental.
   - Challenges: 32 bytes, 5 minutes, single use, kept in an in-memory map, never in SQLite (a restart only cancels ceremonies in progress). `CredentialRepository` over `passkeys`.
   - Endpoints: `POST /api/auth/passkey/register/options` and `/register` (answers `201 {id, nickname}`), `POST /api/auth/passkey/login/options` and `/login`, `GET /api/auth/passkeys`, `PATCH /api/auth/passkeys/{id}` to rename (1–64 characters, G20), `DELETE /api/auth/passkeys/{id}`.
   - `POST /api/auth/confirm` (G5) sets `password_at` or answers `403 wrong_password`. Registration answers `403 password_required` unless `password_at` is under 5 minutes old.
   - Sign-in re-checks that the username is still in htpasswd, then writes a `sign_in` row to `activity`.
   - Nickname comes from the `aaguid` (Samsung Pass `53414d53-554e-4700-0000-000000000000`), else from browser and OS.
   - `GET /api/auth/passkeys` adds each passkey's `provider`: the same table of four providers, looked up from the stored `aaguid` as the list is read (`null` for any other), so the **Synced** badge can name it. It sends a short name: "Google" for Google Password Manager and "iCloud" for iCloud Keychain; the other two keep theirs. Nicknames keep the full names. Nothing new is stored.
   - **Image modules (G33).** webauthn-server-core and spring-security-crypto are the first libraries added since the Dockerfile's `jlink` module list was set. Run the `jdeps` line under Container images on the new jar, and add any module it newly names to the Dockerfile in the same change.
   - *Done when* the design doc's phase 6 check passes.

**Phase 7 · Deletes, activity, GC card**

1. **Deletion.**
   - `DELETE /api/tags/{name...}?tag=` and `/api/images/{name...}?digest=&expect=` with the ownership table from Who can delete.
   - Before an image delete, re-read the tags on the digest, then check ownership inside the same guard: `409 tags_changed` with the current tags if they differ from `expect`, `403 not_owner` if the caller may not delete.
   - `503 registry_unavailable` while the registry is down; a hub row in `activity` with the signed-in user for everything.
2. **Activity and system.**
   - `GET /api/activity?q=&repo=&tag=&action=&before=` reads `activity`, newest first by `at` then `id`, in pages of 50 answered as `{items, next}`, returning registry rows plus `remove_tag`, `delete_image` and `cleanup`. `action` is `push`, `pull`, `delete` (`remove_tag` and `delete_image`) or `cleanup`; `repo` is an exact name and `q` part of one, ignoring case; `tag` is an exact tag, matching its own rows and the rows with no tag on the digest it points at now; `next` is an opaque cursor over `at` and `id`, `null` on the last page (G26). Puller names only for admins; for them an exotic `hub-bot` pull also carries `unexpected` with its reason. Every row carries `client` (G7) and `tagExists` (G13); a row with no tag (a pull by digest, a deleted image) names the image's digest, and its `tagExists` is true while a tag still points at that digest (G17, G31).
   - GC status from `/gc/last-run.json` (G3): `result` gives Done or Failed, the second `summary` number gives `removedFiles`; dryRun passes through, so the card can say "Would remove" after a dry run (G14); no file means no sweep since install. `finishedAt` and `nextRun` are ISO 8601 with an offset, read as `OffsetDateTime`; an empty `nextRun` becomes `null`.
   - `POST /api/system/sync` (admin).
   - *Done when* the design doc's phase 7 check passes, including a `docker pull` with hub-bot's password from your workstation showing as Unexpected.
3. **Repository and Image fixes (10 Dec, before the Activity screens; G45–G48).**
   - `GET /api/repos/{name...}`: each platform gets `digest`, `sizeBytes`, `vulns` (that platform's last finished check) and `canCheck`; each tag gets `canCheck` (owner or admin, from Who can delete › Check now). The route test rewrites `contract/repo.json`.
   - **System accounts at sign-in.** `AuthService` takes the System account names by constructor from `Main.kt` (now `REGISTRY_USER`; from phase 8 also `system_accounts`). `POST /api/auth/login` answers `403 system_account` before the registry is asked; passkey sign-in does the same, through `startSession`; passkey enrollment and `/api/auth/confirm` need a session, which a System account never has; `AuthService.user` treats a System account's session as none, so a `hub-bot` session from before the deploy ends with `401 not_signed_in`.
   - **README.** A new `readme/` package (`Routes.kt`, `Service.kt`, `Dto.kt`) and the next migration file with `readmes` and `readme_images`. `GET`/`PUT`/`DELETE /api/readme/{name...}` and `POST /api/readme-images/{name...}`, `GET /api/readme-images/{id}`, with the limits as named constants in the service (`README_MAX_BYTES = 1_000_000`, `README_BODY_MAX_BYTES = 2_000_000`, `IMAGE_MAX_BYTES = 2_000_000`, `REPO_IMAGES_MAX_BYTES = 20_000_000`, `UNUSED_IMAGE_HOURS = 24`). The service reads each body up to its limit (the README's JSON up to `README_BODY_MAX_BYTES`, room for its escapes), so a larger request is refused before it is parsed, and a body it can't parse is `400 bad_request`. An image's type comes from its first bytes only (PNG `89 50 4E 47`, JPEG `FF D8 FF`, GIF `47 49 46 38`, WebP `RIFF….WEBP`); anything else, SVG included, is `400 image_type`. `canEdit` is admin, or owner of a tag in the repository. A save removes the repository's images its Markdown no longer mentions that are older than 24 hours; a delete removes them all. Each save and delete writes an `edit_readme` hub row. The route tests write `contract/readme.json` and `contract/readme-image.json`.
   - *Tests:* `system_account` for `hub-bot` with a right and a wrong password, before any registry call; a `hub-bot` session ends; the README limits (exactly 1,000,000 bytes saves, one more is refused); an SVG and a PNG renamed `.svg` sent as `image/svg+xml` (refused, then accepted by its bytes); the quota; a member without a tag gets `403 not_owner`; the cleanup keeps an unmentioned image younger than 24 hours; the serving headers.
   - **Backfill (host).** `scripts/hub-backfill-owners`, a throwaway Bash script in the folder that holds both projects, run on the host from `~/registry`, as runbook Part 4 has it (the phase 7 row): `DRY_RUN=1` by default. It reads each pre-hub tag's `link` file time under `data/docker/registry/v2/repositories`, prints repository, tag, owner and time, and with `DRY_RUN=0` writes one `sqlite3` transaction while `hub-api` is stopped. Only rows with an empty `pushed_by` change.

**After phase 7 · Protocols (`0.7.2`)**

1. **h2c (G49).** `h2cConnector` in `http/Engine.kt` sets `enableHttp2 = true` and `enableH2c = true`, and `Main.kt` configures the `:8080` engine with it; `:8081` is unchanged. *Tests:* a route test that sends an HTTP/2 prior-knowledge request to `:8080` with the Ktor client and gets `200` from `/api/system/health`, and an HTTP/1.1 request that still works. *Done when* the design doc's Protocols checks pass on the host (runbook Part 4, the `0.7.2` row).

**Phase 8 · Multi-factor authentication, access tokens and System accounts**

1. **Multi-factor authentication (G50).**
   - The next migration file: `mfa_totp`, `mfa_recovery_codes`, `access_tokens`, `system_accounts`, and `sessions.mfa_setup`. It also deletes every session, so no admin keeps a session from before the deploy that skips the setup.
   - TOTP as the design doc gives it (RFC 6238, SHA-1, 6 digits, 30 s, ±1 step, `last_step` against replay), written with the JDK's `Mac` (`HmacSHA1`), no new library. Secrets sealed with AES-256-GCM under `MFA_ENCRYPT_KEY`, a new value in `Config.kt`, `compose.yaml` (through `hub/.env`) and the environment table in one change.
   - Recovery codes: 10 of `xxxxx-xxxxx` in Crockford base32 from `SecureRandom`, stored as SHA-256, single use.
   - `POST /api/auth/login` answers `200 {next: "mfa", methods}` and sets `__Host-mfa` (`HttpOnly`, `Secure`, `SameSite=Strict`, `Path=/`, 5 minutes) when the account has multi-factor authentication; pending sign-ins live in memory, single use, like passkey challenges. The four `/api/auth/mfa/…` sign-in endpoints share the `sign-in` limiter; the fifth wrong code drops the pending sign-in.
   - The passkey second step reuses the `RelyingParty` with `allowCredentials` set to the account's passkeys (`residentKey` not required), user verification required.
   - An admin without multi-factor authentication gets `mfa_setup = 1`; the `session` auth provider answers it `403 mfa_setup_required`, and `me`, logout and the setup endpoints use a second provider, `setup`, that lets it through. `me` adds `mfaSetupRequired` and `twoStep`.
   - Setup endpoints, `DELETE` endpoints and `POST /api/accounts/{username}/mfa-reset` as the API table gives them, each behind the 5-minute `password_at` rule where it says so. `mfa_recovery_used` and `reset_mfa` rows.
   - The default method (G63): `mfa_totp.passkey_first` in the same migration file, `PUT /api/auth/mfa/default`, `defaultMethod` on `GET /api/auth/mfa`, and `methods` with it first. *Tests:* a method the account lacks refused; the order at sign-in; no fresh password needed; the choice gone with the app.
   - Confirming with a passkey (G66): `POST /api/auth/confirm/passkey/options` and `/api/auth/confirm/passkey` in `PasskeyService`, the options limited to the account's passkeys, setting `password_at` as `/api/auth/confirm` does, under the `sign-in` limiter. *Tests:* a confirmed passkey opens the 5 minutes; another account's passkey gets `403 passkey_failed` and leaves `password_at` as it was.
   - *Tests:* RFC 6238's test vectors; a replayed code; ±1 step; a wrong code five times; a recovery code twice; an admin's `mfa_setup` session refused elsewhere; `mfa_required` for an admin turning it off; a passkey sign-in from the start skipping the second step. The route tests write `contract/mfa.json` and `contract/mfa-login.json`, and rewrite `contract/me.json`; responses that carry a secret or codes are never saved.
2. **The token server (G51).**
   - `tokens/` package: `GET /api/registry/token`, ES256 JWTs signed with the key at `TOKEN_KEY_PATH` (a new value, same one-change rule), 300-second lifetime, `iss` `thomas-hub`, `aud` the service, `access` trimmed to what the secret grants. The token's header carries the certificate at `TOKEN_CERT_PATH` (a new value, same rule) in `x5c`, which every `registry:3` verifies against its `rootcertbundle`.
   - Basic credentials resolve in this order: a `thub_sys_` secret, a `thub_` token, then a password (bcrypt against htpasswd, refused with the MFA message when the account has it). Verified passwords are cached 5 minutes by SHA-256. Failures `401` in the registry's error shape; the `registry-token` limit, 30 failures a minute per `X-Real-IP`, is a counter in the service (Ktor's RateLimit counts every request), and the 31st answers `429 TOOMANYREQUESTS`.
   - `RegistryClient` drops Basic auth and signs a 5-minute `hub-bot` token per request scope; `REGISTRY_PASSWORD` leaves `Config.kt`; the environment table marks it as read by `0.7.x` only, and the cutover's tidy-up takes it out of `hub/.env`, since the way back runs `0.7.x`. Health uses a minted token. A `401` from the registry to any of these requests throws `RegistryUnavailable`, as a `5xx` does, with the reason that the full sync's warning prints.
   - The `Origin` check leaves `/api/registry/token` out, so the `POST` that Docker's containerd image store sends first gets `405`, and it goes on with `GET`.
   - Sign-in (`POST /api/auth/login`, `/api/auth/password`, `/api/auth/confirm`) checks bcrypt against htpasswd instead of calling the registry.
   - *Tests:* each secret kind and grant; a read-only token asking for `push` gets a token without it; an expired and a revoked token; the MFA refusal; `delete` only for `hub-bot`; the cache; a `POST` with no `Origin` answers `405`; a refused `hub-bot` token is `RegistryUnavailable` on a list, a tag's digest and a delete; the live test (below) against `registry:3` with `auth: token`.
3. **Access tokens (G52).** `GET`/`POST`/`DELETE /api/tokens`; `thub_` + 40 base62 from `SecureRandom`, SHA-256 stored; `last_used_at` and `last_used_addr` written by the token server; `removeTokens` on an admin reset; account removal removes tokens. *Tests:* the name rules, checked before `password_required` (G61); an expiry of 1–365 days, with 0 and 366 refused; an expired token listed and refused; another account's token `404`; and in the live test, a token push and a read-only token's refused push. The route tests write `contract/tokens.json`.
4. **System accounts (G53).** `/api/system-accounts…` in `accounts/`; scopes as `{pattern, access}` with `*` globs matched against the repository name; `scope_invalid`; `thub_sys_` secrets; the account list adds `twoStep`, and the System rows with `hub-bot` first; the four activity actions; `AuthService` now also refuses every `system_accounts` name. *Tests:* a scope matching `aibox/*` and not `aiboxer/x`; a scope given twice stored once (G64); `hub-bot` protected; a name taken by a person. The route tests rewrite `contract/accounts.json`; the `{username, secret}` answers are never saved, like every other secret (G62). `me` adds `systemAccounts` (G64), so the route tests also rewrite `contract/me.json`.
5. **Cutover.** Runbook Part 4, the phase 8 row: the key pair, a token per machine, the `auth: token` switch and its checks, with the rollback ready. *Done when* the design doc's phase 8 check passes.

**Phase 9 · Retention**

1. **Rules and runner.**
   - `GET /api/retention`, `PUT` / `DELETE /api/retention/{name...}` (`_default` is the general rule), `POST /api/retention-preview/{name...}` (G8), `POST /api/system/retention-run`.
   - The runner skips artifact tags and a repository's last tag, ranks by `pushed_at`, flags approximate times, stops at 100 removals, and writes a `cleanup` row to `activity` as `retention`, with the rule that caused it.
   - `retention/Selection.kt` picks one repository's tags for the preview and the runner alike (G65). *Tests:* the newest kept with protected names among them, the age limit, artifact tags, the last tag, the 100 cap. The route tests write `contract/retention.json` and `contract/retention-preview.json`.
   - `retention/Runner.kt` runs the live rules at 02:30 and on `POST /api/system/retention-run`, and `events/ActivityPrune.kt` prunes at 02:30, both through `nightly` in `Workers.kt` (G67). *Tests:* live rules remove and preview rules don't, for a custom and the general rule; a tag pushed again mid-run stays; a registry that is down changes nothing; the nightly loop before and after 02:30; registry rows past 90 days go, hub rows stay.
   - *Done when* the design doc's phase 9 check passes.

**Phase 10 · Scanning**

1. **Scan queue and Trivy.**
   - Enqueue on a push that brings a new digest (`push`), nightly at 04:00 for every tagged image (`nightly`), and on `POST /api/scans/{name...}?digest=` from the image's owner, for their own images, or an admin, for any image in the registry (`manual`, with `requested_by`; others get `403 not_owner`). One scan per platform manifest, attestations skipped.
   - Run the design doc's exact `trivy image` command as a subprocess, with a 10-minute timeout and `--format json`.
   - In `scanning/`: `Report.kt` reads Trivy's JSON into findings, `TrivyClient.kt` runs the subprocess and says how it ended, `TrivyServer.kt` asks `GET /version`, `ScanQueue.kt` holds every write of `scans` and `scan_findings`, `ScanWorker.kt` is the loop, and `Sql.kt` holds the queries that `Service.kt`, the catalog, the Overview and the `timing` rule read them with.
   - **From phase 8's token server (G54):** the client gets `--registry-token` with a 10-minute `hub-bot` pull token for that repository, never a username or password, and `--scanners vuln,secret --image-config-scanners secret` with `trivy.yaml` (G68). `POST /api/scans/{name...}?tag=` queues every platform of the tag. Each finding row also keeps `description`, `cvss_score`, `cvss_vector` (the highest score Trivy reports), `published_at` and `status`, in phase 10's migration file, and `GET /api/scans/{name...}?digest=` returns them; the route test writes `contract/scan.json` with them.
   - Store each check's status, times, reason and requester in `scans` (`queued_at`, `started_at`, `scanned_at`, `reason`, `requested_by`, G2) and its rows in `scan_findings`, replaced on rescan and keyed by `digest, vuln_id, pkg_name, installed, pkg_path`, with `pkg_path` empty for OS packages. Rows go in with `INSERT … ON CONFLICT DO NOTHING`; counts per severity count each vulnerability, package and version once, and the API groups rows into findings with `paths` (G23). A failed check stores one error code instead of findings: `timeout`, `scanner_down`, `pull_failed` or `scan_error` (G12).
   - Add the `timing` rule: a Trivy pull is expected only during a check of that digest, from `started_at` to `scanned_at` plus one minute. It goes by the time in the event. *Tests:* a pull before, during and after a check, between its two tries, and of another digest.
   - **Recovery** (G25), as the design doc's When a check is interrupted says. At startup, before the worker runs, set every `running` check back to `queued`, keeping `queued_at` and `started_at`. Treat a client that ends on `SIGKILL` (exit 137) or a server that stops answering mid-check the same way, without a restart. `attempts` goes up on each start and back to 0 when a check is queued for a new reason; a check interrupted on its second attempt fails with `scanner_down` or `scan_error`, and a `timeout` is never retried. Before each start, call the server's `GET /version` (3-second timeout); while it fails, leave the queue waiting and try again every 30 seconds. At startup, also queue as `nightly` every tagged platform image whose last check was queued before the latest 04:00, or that was never checked. *Tests:* startup recovery keeps a check's place; a killed client re-queues once, then fails; a lost server pauses the queue, which resumes on its own; the missed-night query picks only images not queued since 04:00; a fixture report with the same CVE in two copies of one package stores every row and counts each version once.
2. **Scanner status.** `GET /api/scans` (G1) and `GET /api/scans/{name...}?digest=`, whose `status` is `none` for a platform never checked, never `404`; `vulns` on each tag row as the design doc's API table defines it (G28); the Overview's `needsAttention` (G69). *Tests:* a platform never checked, checked, failed and queued again; each issue once, with its places; the owner, an admin and another member asking for a check; a tag's worst platform. The route tests write `contract/scan.json` and `contract/scans.json`, and rewrite `contract/overview.json`. *Done when* the design doc's phase 10 check passes: `alpine:3.10` and an old-JAR Java image report CVEs with patched versions, a new push is checked without a click, no check adds a pull, a check survives `hub-api` being killed mid-run (runbook, Phase 10 crash check), and your largest image is checked without `hub-api` restarting.

**Phase 11 · Packaging**

1. **Release.** Tag `v1.0.0`, and deploy with runbook Part 5. *Done when* a disk restored from an OCI volume backup holds an intact `hub.db` (runbook, Backups restore).

## Database

`registry_v1.sql` creates the design doc's first twelve tables in `/data/hub.db`, with the keys and columns exactly as its Data model table lists them. It ships in phase 2, because sessions live in SQLite; any later schema change is a new numbered file. Passkey challenges are not stored: they live in memory for their 5 minutes.

| File | Contents |
| --- | --- |
| `registry_v1.sql` | `tags`, `images` (with `kind`; content only), `repo_images` (owner, first push and pulls by digest, per repository, G24), `image_platforms`, `manifest_blobs`, `activity` (with `source`, `user_agent`, `source_addr`, `method`, `unexpected`), `sessions` (with `password_at` and `wrong_passwords`, G29), `passkeys`, `retention_rules`, `scans` (with `reason`, `requested_by`, `queued_at`, `started_at`, `error`, `attempts`), `scan_findings` (keyed with `installed` and `pkg_path`, G23), `schema_version`; seeds the `_default` rule (keep 10, 30 days, protect `latest` and `v*`, `preview`) |
| `registry_v2.sql` | Drops `sessions.last_seen_at`. Nothing read or refreshed it: a session has one 8-hour lifetime, counted from sign-in |
| `registry_v3.sql` | Adds `os`, `arch`, `variant` and `config` to `images`, filled by the indexer from each image's config blob. It ships before the first image is indexed on the host (`0.3.0`): `images` is insert-only, so a row written without them never gets them |
| `registry_v4.sql` (phase 7) | `readmes` (`repo` key, `markdown`, `updated_by`, `updated_at`) and `readme_images` (`id` key, `repo`, `media_type`, `bytes` BLOB, `size_bytes`, `uploaded_by`, `uploaded_at`), with the `readme_images(repo)` index |
| `registry_v5.sql` (phase 8) | `mfa_totp` (with `passkey_first`, default 0), `mfa_recovery_codes`, `access_tokens`, `system_accounts` and `sessions.mfa_setup` (default 0), with the `access_tokens(token_hash)` and `system_accounts(secret_hash)` indexes; it deletes every session |
| `registry_v6.sql` (phase 10) | `description`, `cvss_score`, `cvss_vector`, `published_at` and `status` on `scan_findings`, and `db_updated_at` on `scans` (G70). If a migration lands first in between, each of these takes the next free number |
| `registry_v7.sql` (`1.1.0`) | `sync_state`, one row with `last_sync_at` and `stale` (G71). `1.0.0` runs on it unchanged |

**Indexes** beyond the primary keys:

- `tags(digest)`, for image deletes and ownership checks.
- `readme_images(repo)`, for the quota and the cleanup; `access_tokens(token_hash)` and `system_accounts(secret_hash)`, for the token server's lookups (phase 8).
- `activity(repo, at)` and `activity(action, at)`, for Activity, and `activity(actor, action, at)`, for Last sign-in.
- `scan_findings(digest)`, for the image page and the counts per severity.

**Write rules**

- `images`, `image_platforms` and `manifest_blobs` are insert-only: a digest's content never changes.
- `repo_images.pushed_by` and `repo_images.pushed_at` are set once per repository, from the first push event there (`INSERT … ON CONFLICT DO UPDATE … WHERE pushed_at IS NULL`, so an ownerless row the full sync wrote first doesn't block it); `tags.pushed_by` follows the latest push.
- Every `INSERT … ON CONFLICT DO NOTHING` here is written as that SQL, through `exec()` or a custom statement like the one in Exposed's 1.0 migration guide. Exposed's `insertIgnore` won't do: on SQLite it writes `INSERT OR IGNORE`, which also silently drops rows that break `NOT NULL` or `CHECK`, not only duplicates.
- Expected `hub-bot` pulls and `hub-bot` deletes are never written; an exotic pull is an ordinary registry row in `activity` with `unexpected` set.
- `tags.pull_count` and `repo_images.pull_count` rise by 1 per counted pull (G17); the full sync drops a `repo_images` row once no tag in that repository points at its digest, and adds an ownerless one for an image from before the hub.
- `sessions` stores only the hash of the random ID, and no admin flag. Rows go on logout, password reset, MFA reset, account removal and expiry.
- `readmes` keeps its row when the repository loses its last tag. A README save deletes the repository's `readme_images` rows its Markdown no longer mentions that are older than 24 hours, in the same transaction; a README delete deletes them all.
- `access_tokens.token_hash`, `system_accounts.secret_hash` and `mfa_recovery_codes.code_hash` are SHA-256 of high-entropy secrets, never the secrets; `mfa_totp.secret_enc` is AES-256-GCM sealed. `last_used_at` and `last_used_addr` are written by the token server.
- `scan_findings` for a digest is replaced as a whole on every rescan, its rows inserted with `ON CONFLICT DO NOTHING` on the five-column key (G23).
- `scans` is the queue: a check's row is written when it is queued and updated as it starts and ends, so a restart loses nothing; `attempts` resets to 0 when a check is queued for a new reason (G25).
- Sizes, a repository's last push, an account's last sign-in and a check's counts per severity are always computed in SQL, never stored.

The file lives under `~/registry/hub/data` on the instance's disk, which OCI volume backups copy whole (runbook, After go-live), so `hub-api` has no backup code.

## Container images

Both images are built on your workstation for `linux/arm64` and pushed to your own registry; the OCI host never builds. hub-api's Dockerfile is written in phase 2 and hub-web's in phase 4, so every phase can be checked on the host; phase 11 ships `1.0.0`.

**`hub-be/Dockerfile`**

```dockerfile
# syntax=docker/dockerfile:1
ARG BUILDPLATFORM
# The jar is platform-neutral, so the build stage runs natively on the workstation.
FROM --platform=$BUILDPLATFORM eclipse-temurin:21-jdk AS build
WORKDIR /src
COPY . .
RUN ./gradlew --no-daemon buildFatJar

# jlink copies the JVM of the platform it runs on, so this stage runs as arm64
FROM eclipse-temurin:21-jdk-alpine AS jre
RUN jlink --add-modules java.base,java.management,java.naming,java.sql,java.logging,jdk.crypto.ec,jdk.jfr,jdk.unsupported \
    --strip-java-debug-attributes --no-man-pages --no-header-files --output /jre

# Trivy's own release still has the old Go and x/net
FROM --platform=$BUILDPLATFORM golang:1.27-alpine AS trivy
ARG TARGETARCH
ADD https://github.com/aquasecurity/trivy.git#v0.77.0 /src
WORKDIR /src
RUN go get golang.org/x/net@v0.64.0 \
 && CGO_ENABLED=0 GOARCH=$TARGETARCH go build -o /trivy \
    -ldflags "-s -w -X github.com/aquasecurity/trivy/pkg/version/app.ver=0.77.0" ./cmd/trivy

FROM alpine:3.22 AS run
RUN apk upgrade --no-cache
COPY --from=trivy /trivy /usr/local/bin/trivy
COPY --from=jre /jre /opt/java
RUN adduser -D -H -u 10001 -s /sbin/nologin hub \
 && install -d -o 10001 -g 10001 /native
COPY --from=build /src/build/libs/*-all.jar /app/hub-api.jar
COPY trivy.yaml /app/
USER 10001
# /tmp is noexec, so sqlite-jdbc and Jansi unpack their native libraries into /native (a tmpfs with exec in compose)
ENV JAVA_TOOL_OPTIONS="-Xmx256m -XX:+UseSerialGC -XX:+ExitOnOutOfMemoryError -Dorg.sqlite.tmpdir=/native -Djansi.tmpdir=/native"
EXPOSE 8080 8081
ENTRYPOINT ["/opt/java/bin/java", "-jar", "/app/hub-api.jar"]
```

**What hub-api's image holds (G33).** Alpine, the Trivy client, a `jlink` runtime and the fat jar: about 85 MB compressed, against 174 MB on `eclipse-temurin:21-jre`. The Trivy client is 40 MB of it.

- **Runtime modules.** The eight on the `jlink` line. `jdeps` names seven of them:

  ```bash
  cd ~/Coding/thomas-registry/hub-be
  ./gradlew buildFatJar
  jdeps --ignore-missing-deps --multi-release 21 --print-module-deps build/libs/hub-be-all.jar
  ```

  It also prints `java.desktop` and `java.instrument`, which stay out: only Typesafe Config's bean mapper and the coroutines debug agent use them, and hub-api uses neither. It can't see `jdk.crypto.ec`, the elliptic-curve provider that TLS and passkey signatures load by name, so that one is on the line by hand.
- **When a dependency is added,** run those lines again and compare with the Dockerfile. A module the image lacks shows only in the running container, as a `NoClassDefFoundError`. No test catches it, because tests run on the full JDK.
- **No `--compress` on `jlink`.** The push compresses the layer with zstd, which does better on a runtime `jlink` left alone: about a third smaller in a trial, for about 20 MB more on the host's disk.
- **The `jre` stage runs under the arm64 emulator** that runbook step 19 installs. It reads nothing from the project, so Docker builds it once and reuses it until its base image changes.
- **Jar contents.** These lines end `hub-be/build.gradle.kts`:

  ```kotlin
  val sqliteNatives = listOf("Linux-Musl/aarch64", "Linux/x86_64")

  configurations.runtimeClasspath {
      exclude(group = "io.netty", module = "netty-codec-native-quic")
  }

  tasks.shadowJar {
      exclude { f -> f.path.startsWith("org/sqlite/native/") && sqliteNatives.none { f.path.contains("/$it/") } }
  }
  ```

  `sqliteNatives` names the two sqlite-jdbc libraries that stay, of 20: the image's, and the one a workstation needs to run the built jar. hub-api serves plain HTTP behind Caddy, so Netty's HTTP/3 library is never loaded. Together they take the jar from 48 MB to 25 MB. Tests and `./gradlew run` use the whole sqlite-jdbc jar and don't change.

**`hub-web/Dockerfile`**

```dockerfile
# syntax=docker/dockerfile:1
# Built on the target platform, so native modules traced into the standalone output match arm64.
FROM node:24-alpine AS build
WORKDIR /app
RUN corepack enable
# Only files every checkout has: Yarn 4 comes from corepack (packageManager); .yarnrc.yml sets nodeLinker: node-modules and the global cache
COPY package.json yarn.lock .yarnrc.yml ./
RUN yarn install --immutable
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
RUN yarn build && mkdir -p public   # public/ is optional in Next.js; the runtime stage copies it

FROM node:24-alpine AS run
# The server runs without npm and Yarn
RUN apk upgrade --no-cache && rm -r /usr/local/lib/node_modules /opt/yarn-*
WORKDIR /app
ENV NODE_ENV=production NEXT_TELEMETRY_DISABLED=1 PORT=3000 HOSTNAME=0.0.0.0
COPY --from=build --chown=1001:1001 /app/.next/standalone ./
COPY --from=build --chown=1001:1001 /app/.next/static ./.next/static
COPY --from=build --chown=1001:1001 /app/public ./public
USER 1001
EXPOSE 3000
CMD ["node", "server.js"]
```

- The base images are named by tag, without a digest. `push-images` builds with `--pull`, so each release takes what the tags hold that day. A tag can be weeks behind Alpine's own fixes, so the last stage of both, `run`, installs those with `apk upgrade`. `--no-cache-filter run` builds that stage anew each time: from the cache it would keep the fixes of an earlier release. The `trivy` stage compiles the client from the tag of the server's version, 0.77.0, and stamps that version into it: the `hub-bot` rules read it (G73). `golang:1.27-alpine` brings the newest Go 1.27.
- Both containers run with a read-only root filesystem. hub-api writes only to `/data`, `/auth`, `/trivy`, `/tmp` and `/native`; hub-web only to `/tmp` and `/app/.next/cache`.

**`.dockerignore`**, one in each project, so `COPY . .` never brings in your workstation's own build output. Without it, hub-web's local `node_modules` would overwrite the arm64 install from `yarn install`. hub-web installs with Yarn 4 through corepack and the global cache, so an install needs nothing under `.yarn/` and the folder stays out. Its `.yarnrc.yml` sets `nodeLinker: node-modules` (front-end plan, Stack and project setup): without it, Yarn 4 installs with Plug'n'Play and writes no `node_modules`, the folder the standalone build copies its dependencies from. If hub-web ever adds `yarnPath`, plugins or patches, copy those paths before `yarn install`.

```text
# hub-web/.dockerignore
node_modules
.next
.git
.env*
coverage
playwright-report
test-results
.yarn

# hub-be/.dockerignore
build
.gradle
.kotlin
.git
.idea
```

**Build and push** is one script, `scripts/push-images`, in the folder that holds `hub-be/` and `hub-web/` (G34). It runs from that folder, where it reads `hub-be/build.gradle.kts`, and uses the compression the design doc recommends:

```bash
#!/usr/bin/env bash
set -euo pipefail

REGISTRY=registry.tom-box.stream/thomas-hub
PLATFORM=linux/arm64
IMAGES="api:hub-be"
ONLY=${1:-}

VERSION=v$(sed -n 's/^version = "\(.*\)"$/\1/p' hub-be/build.gradle.kts)

for image in $IMAGES; do
  [[ -z $ONLY || ${image%%:*} == "$ONLY" ]] || continue
  name=$REGISTRY/${image%%:*}
  docker buildx build --pull --no-cache-filter run --platform $PLATFORM \
    --output type=docker,name=$name:$VERSION,oci-mediatypes=true,compression=zstd,compression-level=9,force-compression=true \
    ./${image#*:}
  docker tag $name:$VERSION $name:latest
  docker push $name:$VERSION
  docker push $name:latest
  docker image inspect --format 'Platform: {{.Os}}/{{.Architecture}}' $name:$VERSION
done
```

```bash
cd ~/Coding/thomas-registry
scripts/push-images
```

- `IMAGES` holds `image:folder` pairs. Phase 4 adds `web:hub-web`, once hub-web has its Dockerfile.
- With no argument it builds every image. An image name builds only that one: `scripts/push-images api` or `scripts/push-images web`.
- `VERSION` is `v` and the `version` line of `hub-be/build.gradle.kts`, for both images. hub-web's `package.json` version isn't read.
- The build only stores the image in the workstation's Docker, with zstd layers. `docker tag` adds `latest`, and `docker push` uploads each tag. Both tags name the same digest, so the registry stores it once. Both tags also stay in the workstation's Docker.
- `docker push` sends the layers as Docker stores them. Only the containerd image store keeps them as zstd; the classic store recompresses them to gzip. Runbook step 19 checks which store is in use.
- The last line prints `Platform: linux/arm64`, read from the workstation's Docker. Reading it from the registry would download the manifest, which counts as a pull.

**Versioning.** Each push carries two tags: `vX.Y.Z`, a semantic version that is never overwritten, and `latest`, which moves to the newest push. Phases 2–10 ship pre-release versions named for the phase (`v0.2.0` … `v0.10.0`; a fix within a phase bumps the patch, `v0.3.1`, and the protocols work after phase 7 ships as `v0.7.2`), and phase 11 ships `v1.0.0`. `compose.yaml` pins the version tag, never `latest`, so a deploy is a tag bump plus `docker compose up -d hub-api hub-web`, and going back is the tag before it.

## Compose and configuration

The three new services join the existing `~/registry` Compose project exactly as the design doc's `compose.yaml` step writes them; the OCI host runbook tab has the full edit. In summary, with the phase 11 image tags (earlier phases run their pre-release tags):

| Service | Image | Networks | Volumes | Limits and hardening |
| --- | --- | --- | --- | --- |
| `hub-api` | `registry.tom-box.stream/thomas-hub/api:v1.0.0` | `backend`, `hub` | `./hub/data:/data`, `./hub/gc:/gc:ro`, `./auth:/auth`, `./data:/registry-data:ro`, `./hub/trivy-client:/trivy`, `./trivy-java-cache/java-db:/trivy/java-db` | `scale: 3`, `mem_limit: 1g` each (G71), read-only root, `tmpfs: [/tmp, /native:exec,uid=10001,gid=10001]`, `no-new-privileges` |
| `hub-web` | `registry.tom-box.stream/thomas-hub/web:v1.0.0` | `hub` | none | `scale: 3`, `mem_limit: 256m` each (G71), read-only root, `tmpfs: [/tmp, /app/.next/cache]`, `no-new-privileges` |
| `trivy` | `aquasec/trivy:0.77.0`, `server --listen 0.0.0.0:4954 --cache-dir /cache` | `edge`, `hub` | `./trivy-cache:/cache`, `./trivy-java-cache:/java-cache` | `mem_limit: 1536m`, `no-new-privileges` |
| `caddy` (changed) | your `registry.tom-box.stream/thomas-hub/caddy:latest` build | adds `hub`, `tunnel` | unchanged | unchanged; publishes `443/udp` too from `0.7.2` (HTTP/3) |
| `registry` (changed in phase 8) | unchanged | unchanged | adds `./auth/token.pem:/etc/distribution/token.pem:ro` | unchanged |

Networks: `hub` is `internal: true`; `tunnel` is `external: true`, shared with `cloudflared`. No new service publishes a port; Caddy's `443/udp` is the registry site's HTTP/3, opened in both the OCI VNIC security rules and the instance's `iptables`. From phase 8 hub-api also mounts `./hub/token.key:/keys/token.key:ro`.

**hub-api environment**

| Variable | Value | From |
| --- | --- | --- |
| `REGISTRY_URL` | `http://registry:5000` | compose |
| `REGISTRY_PUBLIC_HOST` | `registry.tom-box.stream` | compose |
| `HTPASSWD_PATH` | `/auth/htpasswd` | compose |
| `DB_PATH` | `/data/hub.db` | compose |
| `GC_STATE_DIR` | `/gc` | compose |
| `REGISTRY_DATA_DIR` | `/registry-data` | compose |
| `TRIVY_SERVER` | `http://trivy:4954` | compose |
| `HUB_ORIGIN` | `https://hub.tom-box.stream`: the `Origin` check, and its host is the passkey relying party ID | compose |
| `TZ` | `Asia/Ho_Chi_Minh`: retention at 02:30, scans at 04:00 | compose |
| `REGISTRY_USER` | The built-in System account's name: `thomas-bot` on this host, `hub-bot` in these docs and the code | `hub/.env` |
| `REGISTRY_PASSWORD` | `hub-bot`'s password, read by `0.7.x` only: from `0.8.0` hub-api signs `hub-bot`'s tokens itself, and the token cutover's tidy-up removes it | `hub/.env` (until phase 8) |
| `TOKEN_KEY_PATH` | `/keys/token.key`, the ES256 key that signs registry tokens (phase 8) | compose |
| `TOKEN_CERT_PATH` | `/auth/token.pem`, the certificate of that key: the registry's `rootcertbundle`, sent in each token's `x5c` header (phase 8) | compose |
| `MFA_ENCRYPT_KEY` | `openssl rand -hex 32`: AES-256-GCM key for authenticator app secrets (phase 8) | `hub/.env` |
| `EVENTS_TOKEN` | `openssl rand -hex 32` | `hub/.env`, same value in `config.yml` |
| `SESSION_SIGN_KEY` | `openssl rand -hex 32` | `hub/.env` |
| `SESSION_ENCRYPT_KEY` | `openssl rand -hex 16` | `hub/.env` |
| `HUB_ADMINS` | your username, comma-separated if more | `hub/.env` |
| `BACKEND_SUBNET` | The `backend` network's IPv4 range, such as `172.19.0.0/16`: a `hub-bot` pull is expected only from inside it | `hub/.env` |
| `TRIVY_TOKEN` | `openssl rand -hex 32` | `hub/trivy.env`, also read by `trivy` |

**hub-web** needs no settings: the browser calls `/api/*` on its own origin, and Caddy routes it to hub-api. The registry host in its commands comes from `/api/auth/me` (G16).

**Caddy** routes `hub.tom-box.stream` traffic on `:8088`: `/api/*` to `hub-api:8080`, everything else to `hub-web:3000`. The `/api/*` route sets `X-Real-IP` from `{client_ip}`, the address hub-api's sign-in limit keys on, and from `0.7.2` talks h2c to hub-api (`transport http { versions h2c }`). From phase 8 the registry site also routes `/token` to `hub-api:8080` as `/api/registry/token`, with `X-Real-IP` from the connection. Port 8081 is never proxied. From `1.1.0` Caddy names the three replicas of each service, through one `hub_api` snippet for its three routes (design doc, 5. Caddyfile). Until phase 2 the hub site answers a placeholder; `/api/*` opens in phase 2 and hub-web in phase 4.

## Testing and acceptance

| Level | What | Runs |
| --- | --- | --- |
| Unit | Services without a server: ownership rules (per repository), retention planner, htpasswd writer, size SQL, user-agent → `client` label, hub-bot pull rules, pull counting, GC summary and time parser, findings with a package found twice, scan recovery (re-queue, attempts, paused queue, missed night) | Every commit |
| Route | Ktor `testApplication` per route with `MockEngine` registry responses: status codes, `{code, message}` errors, `canRemoveTag` / `canDeleteImage` / `canReset` / `canRemove`, member vs admin views, `{items, total}` and `{items, next}` paging, `canCheck`, `canEdit`, `system_account`, the README and image limits; an h2c request to `:8080` (from `0.7.2`); the MFA, token and System account routes (phase 8) | Every commit |
| Integration | One Testcontainers test against real `registry:3` with the design doc's `notifications` block: push a multi-arch image with an attestation, sign in, index it, check owners and pull counts, run a full sync and check no count moved, remove a tag, delete an image, `409` on a changed tag set, add a user and sign in with its generated password. Phase 3 builds the first part: sign-in, the push, owners, one counted pull, a full sync that moves nothing and a tag delete's event; each later part joins with the phase that builds it. From phase 8 the test runs `registry:3` with `auth: token` and a test key pair: a password push for an account without multi-factor authentication, a refused password for one with it, a token push, a read-only token's refused push, and a System account limited to its pattern (the last three join with steps 3 and 4). From phase 9 a live rule's run removes a tag from the registry | Every commit (needs Docker) |
| Scanner | Trivy server and client 0.76.1 against `alpine:3.10`, a Java image with an old JAR and a Node image with nested `node_modules`; the check's own pull is dropped as expected; a client killed mid-check resumes and finishes | Before each release |
| Contract | Route tests save each response they assert on as `contract/<route>.json` in the folder that holds both projects, committed with the change (G22). hub-web's check loads every MSW fixture and compares it with that file both ways: a field missing on either side, or a different JSON type, fails. `null` and an empty list, which a route test holds for a field hub-api doesn't fill yet (`gc` before phase 7, `needsAttention` before phase 10), match any value, and a list is compared by its first item on each side. `labels`, whose keys are each image's own, is compared only as an object. Fixtures keep the prototype's sample values. | Every commit |

**Acceptance** is the design doc's delivery checks, run on the host as each phase is deployed (runbook Part 3 for phase 1, Part 4 for phases 2–10 and `0.7.2`, Part 5 for phase 11):

- [ ] **Phase 1:** a `docker push` shows a push event at a temporary listener on port 8081; `https://hub.tom-box.stream` serves the placeholder through Cloudflare; `crane delete` against `registry.tom-box.stream` gets `405`.
- [ ] **Phase 2:** your account signs in as admin; a wrong password gets `401`; the sixth sign-in try in a minute, right password or wrong, gets `429` (`rate_limited`) from hub-api; after five wrong passwords from one address, fail2ban bans it at Cloudflare, which answers its next request with `403` and error `1006`. The `__Host-session` cookie that comes back through the tunnel is marked `Secure`.
- [ ] **Phase 3:** tags, digests, platforms and owners match `crane ls`, `crane manifest` and the push log for three images, one multi-arch; a `docker pull` raises the tag's pull count by exactly 1, while a full sync leaves every count unchanged; an image another account pushes to a second repository is theirs there and stays yours in the first.
- [ ] **Phase 4** (front-end plan): the front-end plan's Acceptance checks pass for these screens in light, dark and Vietnamese, through the tunnel, and with the theme set to System the hub follows the device as it switches between light and dark.
- [ ] **Phase 5** (front-end plan): every copied command works as pasted.
- [ ] **Phase 6:** a new member signs in with the generated password, enrolls Windows Hello and an Android passkey (Google Password Manager, plus Samsung Pass on a Galaxy phone) and signs in with each; after removal, their next passkey sign-in fails. In Settings, a wrong current password shows "Current password is wrong", and the fifth wrong try signs that session out.
- [ ] **`0.7.2`:** HTTP/3 answers on the registry site after the UDP rule is in both the OCI VNIC rules and `iptables`, with TCP still working before; `X25519MLKEM768` completes; Caddy reaches hub-api over HTTP/2.
- [ ] **Phase 7:** on `aibox/app` every pre-hub tag shows `thomas` and its real push time with no `~`; a README with an uploaded image renders, and an SVG upload is refused; `hub-bot`'s password at Sign in gets `403 system_account`; a member deletes their own scratch image but gets `403` on yours; you delete both; both show in Activity; a dry-run GC lists them, and a live run frees the space; a `docker pull` with hub-bot's password from your workstation shows in Activity as Unexpected.
- [ ] **Phase 8:** an admin without multi-factor authentication can only reach setup; an authenticator code and a recovery code each complete a sign-in, and a used recovery code is refused the second time; after the cutover `docker login` with `thomas`'s password is refused with the MFA message and works with an access token; a read-only token pulls but can't push; a System account scoped to `scratch/* · push` pushes there and nowhere else and can't sign in to the hub; a revoked token stops at once; Activity still shows pushes and pulls with their owners.
- [ ] **Phase 9:** on a scratch repository with 15 tags, "keep newest 10, no age limit" in Preview lists exactly the tags beyond the newest 10, skipping `latest` and `v*`; in Live they disappear and show in Activity as `retention` (Cleaned up).
- [ ] **Phase 10:** `alpine:3.10` and a Java image with an outdated JAR report CVEs with patched versions; a new push is checked without a click; no check adds a pull; a check survives hub-api being killed mid-run; your largest image is checked without hub-api restarting; a new image shows Not checked yet (`status: "none"`, not `404`) until its first check ends, and a failed check shows **Failed** in its tag row.
- [ ] **Phase 11:** a disk restored from an OCI volume backup holds an intact `hub.db`.
