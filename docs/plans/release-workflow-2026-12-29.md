# Release workflow · Tue 29 Dec 2026

From today, pushing a `v*` tag on `thomas-registry` releases the hub. GitHub checks the version, runs both projects' tests, builds `api` and `web` from the submodule commits that the tag records, and pushes both to `registry.tom-box.stream/thomas-hub`. Your workstation is no longer needed for a release, but `scripts/push-images` still works from it. Deploying to the host stays manual, and Task 4 has the steps.

This plan stands on its own: every command, setting and screen it needs is written here. It is tooling, so it is not one of the day plans.

| Track | Done when |
| --- | --- |
| Script | `scripts/push-images` builds and checks both images before it pushes either |
| Workflow | `release.yml` is on GitHub and listens for `v*` tags |
| Access | GitHub can push to `thomas-hub/api` and `thomas-hub/web`, and nowhere else |
| Release | `v1.1.2` is built by GitHub, is in the hub with zstd layers, and runs on the host |

**Where it starts.**

- **The code** is at `v1.1.1` in all three repositories, with everything committed.
- **`scripts/push-images`** builds and pushes `api`, then builds and pushes `web`. A failed `web` build leaves `api` already pushed.
- **There is no workflow yet.** All three repositories are public, so GitHub's arm64 machines are free and need no token to read hub-be and hub-web.
- **This workstation** has the `hub` Buildx builder, the arm64 emulator, and a Docker login to `registry.tom-box.stream`.

**How a run goes.**

```text
tag v1.1.2 pushed
 └─ version          the tag is "v" plus the version in hub-be/build.gradle.kts, or stop
     ├─ hub-be       lint and tests, one of them against a real registry:3
     └─ hub-web      lint and tests
         └─ images   only when both passed: build both, check both, then push both
```

**Decisions.** Each is yours to overrule before you type it.

- **The workflow calls `scripts/push-images`** and doesn't describe the build a second time.
- **zstd is checked, not assumed.** After each build the script reads the image's manifest from Docker and stops unless every layer is zstd. It also stops when Docker uses its classic image store, which turns zstd layers into gzip during a push. The Docker on GitHub's machines uses that store, so the workflow installs a current one with the containerd store.
- **`latest` moves last,** when both `vX.Y.Z` images are in the registry.
- **The Playwright tests stay on your workstation.** Run `yarn acceptance` before you tag when hub-web changed.
- **Actions are named by major version** (`actions/checkout@v7`), like the base images in the Dockerfiles.

## Tracker

- [x] [Task 1 · push-images: build both, check both, then push](#task-1--push-images-build-both-check-both-then-push) (~20 min)
- [x] [Task 2 · The release workflow](#task-2--the-release-workflow) (~15 min)
- [x] [Task 3 · By hand: the System account and the GitHub secret](#task-3--by-hand-the-system-account-and-the-github-secret) (~5 min)
- [x] [Task 4 · Finishing: release and deploy 1.1.2](#task-4--finishing-release-and-deploy-112) (~40 min)

---

## Task 1 · push-images: build both, check both, then push

**File:** `scripts/push-images`

**Step 1. Write the script. Do not run it yet:** it pushes, and step 3 runs it without the pushes first. Replace the whole file with:

```bash
#!/usr/bin/env bash
set -euo pipefail

REGISTRY=registry.tom-box.stream/thomas-hub
PLATFORM=linux/arm64
IMAGES="api:hub-be web:hub-web"
ONLY=${1:-}

VERSION=v$(sed -n 's/^version = "\(.*\)"$/\1/p' hub-be/build.gradle.kts)
names=()

for image in $IMAGES; do
  [[ -z $ONLY || ${image%%:*} == "$ONLY" ]] || continue
  name=$REGISTRY/${image%%:*}
  docker buildx build --pull --no-cache-filter run --platform $PLATFORM \
    --output type=docker,name=$name:$VERSION,oci-mediatypes=true,compression=zstd,compression-level=9,force-compression=true \
    ./${image#*:}
  docker image inspect --format 'Platform: {{.Os}}/{{.Architecture}}' $name:$VERSION
  digest=$(docker image inspect --format '{{.Descriptor.Digest}}' $name:$VERSION)
  echo "All layers zstd:"
  docker save $name:$VERSION | tar -xO blobs/${digest/://} | jq -e 'all(.layers[]; .mediaType | endswith("+zstd"))'
  names+=($name)
done

for name in ${names[@]}; do
  docker push $name:$VERSION
done

for name in ${names[@]}; do
  docker tag $name:$VERSION $name:latest
  docker push $name:latest
done
```

The first loop builds and checks, and pushes nothing. The second pushes `vX.Y.Z` of each image, and the third `latest`. `set -euo pipefail` ends the script at the first command that fails, in any of the three.

The zstd check has three parts. `docker image inspect` gives the digest of the image's manifest; the classic store has none, so the script stops there. `docker save` and `tar` read that manifest. `jq -e` prints `true` when every layer's type ends in `+zstd`; otherwise it prints `false` and fails. Nothing is read from the registry, so the hub counts no pull.

**Step 2. Start Docker and check its image store.**

```bash
cd ~/Coding/thomas-registry
sudo systemctl start docker
docker info -f '{{.DriverStatus}}'
docker buildx ls
```

Expected: `[[driver-type io.containerd.snapshotter.v1]]`, then a list with `hub*` and `linux/arm64` among its platforms.

**Step 3. Run it without the pushes.** `sed` swaps each `docker push` for an `echo`, so both images are really built and checked, and the pushes are only printed.

```bash
cd ~/Coding/thomas-registry
bash <(sed 's/docker push/echo push/' scripts/push-images)
```

Expected, below each build's own output: `Platform: linux/arm64`, `All layers zstd:` and `true`. Then, at the end:

```text
push registry.tom-box.stream/thomas-hub/api:v1.1.1
push registry.tom-box.stream/thomas-hub/web:v1.1.1
push registry.tom-box.stream/thomas-hub/api:latest
push registry.tom-box.stream/thomas-hub/web:latest
```

This is the first time the zstd check meets a real image. If it prints `false`, or `tar` or `jq` reports an error, stop here: every release would stop at the same place. The local `v1.1.1` images on this workstation are now new builds. The ones in the registry are untouched.

## Task 2 · The release workflow

**File:** `.github/workflows/release.yml`, new, in `thomas-registry` itself and not in hub-be or hub-web

**Step 1. Write the workflow.**

```yaml
name: release

on:
  push:
    tags:
      - v*

permissions:
  contents: read

jobs:
  version:
    runs-on: ubuntu-24.04-arm
    steps:
      - uses: actions/checkout@v7
        with:
          submodules: true
      - run: grep -Fx "version = \"${GITHUB_REF_NAME#v}\"" hub-be/build.gradle.kts

  hub-be:
    needs: version
    runs-on: ubuntu-24.04-arm
    steps:
      - uses: actions/checkout@v7
        with:
          submodules: true
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: 21
      - run: ./gradlew lintKotlin test
        working-directory: hub-be

  hub-web:
    needs: version
    runs-on: ubuntu-24.04-arm
    defaults:
      run:
        working-directory: hub-web
    steps:
      - uses: actions/checkout@v7
        with:
          submodules: true
      - uses: actions/setup-node@v7
        with:
          node-version: 24
      - run: corepack enable
      - run: yarn install --immutable
      - run: yarn lint
      - run: yarn vitest run

  images:
    needs:
      - hub-be
      - hub-web
    runs-on: ubuntu-24.04-arm
    steps:
      - uses: actions/checkout@v7
        with:
          submodules: true
      - uses: docker/setup-docker-action@v5
        with:
          daemon-config: |
            {
              "features": {
                "containerd-snapshotter": true
              }
            }
      - uses: docker/setup-buildx-action@v4
      - uses: docker/login-action@v4
        with:
          registry: registry.tom-box.stream
          username: github-release
          password: ${{ secrets.REGISTRY_SECRET }}
      - run: scripts/push-images
```

- `submodules: true` checks out hub-be and hub-web at the commits the tag records, not at their newest.
- `${GITHUB_REF_NAME#v}` is the tag without its `v`. `grep -Fx` fails unless a whole line of `build.gradle.kts` is `version = "1.1.2"`.
- `needs` holds `images` back until both test jobs have passed. If one fails, `images` is skipped.
- The machines are arm64, like the host, so the images build without the emulator.

**Step 2. Commit and push.** Nothing runs yet: the workflow listens to tags only.

```bash
cd ~/Coding/thomas-registry
git add .github scripts/push-images docs/plans/release-workflow-2026-12-29.md
git commit -m "ci: build and push the images when a version tag is pushed"
git push origin main
```

Expected: `main -> main`.

If GitHub answers `refusing to allow a Personal Access Token to create or update workflow`, your saved token may not change workflows. On GitHub, open your picture › **Settings** › **Developer settings** › **Personal access tokens** and open the token that `git` uses. On a classic token, tick **workflow**. On a fine-grained one, set **Workflows** to **Read and write**. Save, then push again.

## Task 3 · By hand: the System account and the GitHub secret

The secret is shown once. Open both pages before you start: the hub in one tab, GitHub in another.

**Step 1. Open GitHub's form.** Go to `https://github.com/Thomas-Hoang-04/thomas-registry`, then **Settings** › **Secrets and variables** › **Actions** › the **Secrets** tab › **New repository secret**. In **Name**, type `REGISTRY_SECRET`. Leave the tab open.

**Step 2. Add the System account.** In the hub, signed in as an admin, open **Users**. On the **System accounts** card, press **Add system account** and fill in:

| Field | Value |
| --- | --- |
| Name | `github-release` |
| Description | `GitHub release workflow` |
| Scopes, first row | `thomas-hub/api`, with **Push** |
| Scopes, second row (press **Add scope**) | `thomas-hub/web`, with **Push** |

Press **Add**.

Expected: the dialog "github-release's secret", with a secret that starts with `thub_sys_`.

**Step 3. Move the secret to GitHub.** In the hub, press the copy button beside the secret. In the GitHub tab, paste it into **Secret** and press **Add secret**.

Expected: `REGISTRY_SECRET` under **Repository secrets**. GitHub never shows its value again.

**Step 4. Close the hub's dialog.** Tick **I've copied it** and press **Done**.

Expected: `github-release` on the card, with `thomas-hub/api · push` and `thomas-hub/web · push`, and **Never** under **Last used**.

If the secret is lost or leaks, press **Make a new secret for github-release** on its row. The old one stops at once. Then open `REGISTRY_SECRET` on the same GitHub page and paste the new one.

## Task 4 · Finishing: release and deploy 1.1.2

`1.1.2` holds the same code as `1.1.1`, rebuilt with today's Alpine patches. There is no migration, no new setting and no change to the contract.

**Step 1. Set the version.** In `hub-be/build.gradle.kts`, change

```kotlin
version = "1.1.1"
```

to

```kotlin
version = "1.1.2"
```

**Step 2. Commit and push: hub-be first, then the parent.** GitHub can only check out a hub-be commit that is on GitHub. `--recurse-submodules=check` refuses the parent's push while a submodule commit is missing there.

```bash
cd ~/Coding/thomas-registry/hub-be
git add build.gradle.kts
git commit -m "chore: version 1.1.2"
git push origin main
cd ~/Coding/thomas-registry
git add hub-be
git commit -m "chore: release 1.1.2"
git push --recurse-submodules=check origin main
```

Expected: `main -> main` twice.

**Step 3. Release: push the tag.** This starts the real run, which pushes to your registry when it passes.

```bash
cd ~/Coding/thomas-registry
git tag -a v1.1.2 -m "v1.1.2"
git push origin v1.1.2
```

Push release tags one at a time: GitHub starts nothing when more than three arrive together. Tags inside hub-be and hub-web start nothing either, so make those as you like.

**Step 4. Read the run.** Open `https://github.com/Thomas-Hoang-04/thomas-registry/actions` and the **release** run for `v1.1.2`. This is the one full run, and nothing after it rebuilds anything. If no run is listed, check that `release.yml` is on GitHub under `.github/workflows/`.

| Job | Expected in its log |
| --- | --- |
| `version` | `version = "1.1.2"` |
| `hub-be` | `BUILD SUCCESSFUL` |
| `hub-web` | `No fixes applied.`, then `Test Files  29 passed (29)` and `Tests  112 passed (112)` |
| `images` | `Login Succeeded!`. For each image `Platform: linux/arm64`, `All layers zstd:` and `true`. Then four pushes, each ending in `digest: sha256:…`, with the same digest for a version and its `latest` |

If a job is red:

| What failed | What is in the registry | Do |
| --- | --- | --- |
| `version`, `hub-be` or `hub-web` | Nothing new | Fix it, commit and push as in step 2, then move the tag with the block below |
| `images`, at the login | Nothing new | Make a new secret (end of Task 3), then press **Re-run jobs** › **Re-run failed jobs** |
| `images`, at a build or the zstd check | Nothing new: both are built and checked before the first push | Read the last lines of the log, fix, and move the tag |
| `images`, at a push | Perhaps `api:v1.1.2` without `web:v1.1.2`. The host still runs its old version | **Re-run failed jobs**. It builds both again and replaces what was pushed |

To move a tag that has pushed nothing:

```bash
cd ~/Coding/thomas-registry
git push origin --delete v1.1.2
git tag -d v1.1.2
git tag -a v1.1.2 -m "v1.1.2"
git push origin v1.1.2
```

Once a version is in the registry and on the host, never reuse its tag: a fix is `1.1.3`.

**Step 5. Check the hub.**

1. **Overview › Recently pushed** shows `thomas-hub/api` and `thomas-hub/web` at `v1.1.2`, pushed by `github-release`.
2. On the Image page of each, the platform is `linux/arm64`, and every row of **Build steps** says `zstd` under **Compression**.
3. **Users › System accounts** shows a time under **Last used** for `github-release`.

**Step 6. Deploy on the host.** In `~/registry/compose.yaml`, change two lines. First write down the tags that stand there now: they are the way back.

```yaml
services:
  hub-api:
    image: registry.tom-box.stream/thomas-hub/api:v1.1.2
  hub-web:
    image: registry.tom-box.stream/thomas-hub/web:v1.1.2
```

Then start the new version. The hub, pushes and pulls stop for a moment while the containers are replaced.

```bash
cd ~/registry
sudo docker compose up -d hub-api hub-web
sudo docker compose ps --format '{{.Name}} {{.Image}} {{.Status}}' hub-api hub-web
sudo docker compose logs hub-api | grep -E 'leads|Full sync finished|ERROR'
sudo docker compose exec caddy wget -qO- http://hub-api:8080/api/system/health
```

Expected: six containers on `v1.1.2`, each `Up`. `This replica leads` once, `Full sync finished` from the same replica, and no `ERROR`. The last line has `"registry":"up"`. If `Full sync finished` is missing, wait a minute and run the third command again.

**The way back:** put the two old tags back in `compose.yaml` and run `sudo docker compose up -d hub-api hub-web`. There is no data to restore, because `1.1.2` has no migration.

**Step 7. Manual checks.** Only you can judge these.

1. Sign in at `https://hub.tom-box.stream`, and open a repository and an Image page.
2. From the workstation, pull any image and push a small tag of your own. Both work as before.

If something is wrong, go the way back, and fix it as `1.1.3`.

---

## Every release after this one

1. Commit and push hub-be and hub-web. Run `yarn acceptance` first when hub-web changed.
2. Set the new `version` in `hub-be/build.gradle.kts`, also when only hub-web changed: both images take their version from it.
3. Commit hub-be, then the parent, and push both (Task 4, step 2).
4. Tag the parent `vX.Y.Z` and push that one tag (step 3). Read the run (step 4).
5. If the release has a new `registry_vN.sql`, stop `hub-api` on the host and copy its data before the deploy: `cd ~/registry && sudo docker compose stop hub-api && sudo cp -a hub/data hub/data.pre-vX.Y.Z`. The hub, pushes and pulls are down until the next step. To go back past a migration, stop `hub-api` and put that copy back first.
6. Change the two tags in `compose.yaml` and start (step 6).

**When GitHub is down,** `scripts/push-images` on the workstation does the `images` job. It runs no tests, so run `./gradlew lintKotlin test`, `yarn lint` and `yarn vitest run` first.
