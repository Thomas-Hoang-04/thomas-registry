# Repo setup · IntelliJ IDEA and WebStorm

One Git repository, `thomas-registry`, holds both projects side by side, as the
plans expect. hub-be's route tests write the contract files into the folder that
holds both projects, and the runbook builds the images from it. IntelliJ IDEA
opens `hub-be/`, and WebStorm opens `hub-web/`. This guide ends with both
projects generated, building and open in their IDEs. The code itself starts with
the back-end plan's phase 2 and the front-end plan's step 1.

```text
thomas-registry/
├── .gitattributes  .gitignore
├── docs/          # design doc, plans, runbook, UI copy, this guide
├── contract/      # written by hub-be's route tests from phase 3, read by hub-web's contract check
├── hub-be/       # Kotlin + Ktor, opened in IntelliJ IDEA
└── hub-web/       # Next.js, opened in WebStorm
```

## 1. Install once

| Tool          | Version                                                                                  | Why                                                                                                      |
| ------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| JDK           | Eclipse Temurin 21                                                                       | hub-be's runtime; IntelliJ can download it in step 3                                                     |
| Node.js       | 24 LTS, through nvm                                                                      | Matches the `node:24` images in hub-web's Dockerfile, and ships Corepack                                 |
| Docker Engine | Current `docker-ce` with the Buildx and Compose plugins, from Docker's Fedora repository | Testcontainers tests against a real `registry:3`, and `buildx` for the arm64 images                      |
| Git           | Current                                                                                  |                                                                                                          |
| IntelliJ IDEA | Ultimate                                                                                 | Its Ktor wizard is bundled. With Community, use the web generator at start.ktor.io with the same choices |
| WebStorm      | Current                                                                                  |                                                                                                          |

Then, once, in a terminal. Corepack writes its `yarn` shim into Node's install
folder, which nvm keeps under your home folder, so it needs no `sudo`:

```bash
sudo systemctl enable --now docker   # installing docker-ce doesn't start the daemon
sudo usermod -aG docker "$USER"      # docker and Testcontainers without sudo; log out and back in
corepack enable
```

## 2. Prepare the repository

Do this before generating anything, so every file is committed with the right
line endings from the start.

1. **Commit the docs** as the baseline the plans start from:

   ```bash
   cd ~/Coding/thomas-registry
   git add docs
   git commit -m "Add design doc, plans, runbook and UI copy"
   ```

2. **Add `.gitattributes`** at the repository root. The Docker builds run
   `./gradlew` and shell scripts on Linux. Fedora already checks files out with
   LF, but these rules keep it that way for any clone on Windows, where a
   `gradlew` with CRLF endings fails in the build with
   `/bin/sh^M: bad interpreter`:

   ```text
   * text=auto eol=lf
   *.bat text eol=crlf
   *.cmd text eol=crlf
   *.jar binary
   *.png binary
   *.jpg binary
   *.woff2 binary
   ```

3. **Add a root `.gitignore`** for what neither project's own `.gitignore`
   covers. Both generators write their own:

   ```text
   # IDEs
   .idea/
   *.iml
   # OS
   Thumbs.db
   .DS_Store
   # secrets
   .env
   .env.*
   ```

## 3. hub-be in IntelliJ IDEA

### 3.1 Create the project

**File › New › Project › Ktor**, then:

| Field                           | Value                      | Why                                                                              |
| ------------------------------- | -------------------------- | -------------------------------------------------------------------------------- |
| Name                            | `hub-be`                   | The folder the plans and Dockerfile use                                          |
| Location                        | `~/Coding/thomas-registry` | Check that the line under it ends in `thomas-registry/hub-be`                    |
| Website                         | `hub`                      | Makes the package `hub`, the design's `src/main/kotlin/hub/`                     |
| Artifact                        | Leave what it fills in     |                                                                                  |
| Engine                          | Netty                      | Design: Ktor on Netty                                                            |
| Include samples                 | Off                        | The design's layout replaces the sample code anyway                              |
| Advanced › Build System         | Gradle Kotlin              | Gradle Kotlin DSL with a version catalog                                         |
| Advanced › Ktor version         | Newest 3.6.x               | Design: Ktor 3.6                                                                 |
| Advanced › Configuration        | Code                       | `Config.kt` reads environment variables, and `Main.kt` starts both ports in code |
| JDK, if shown                   | Eclipse Temurin 21         | **Download JDK…** › Eclipse Temurin › 21                                         |
| Create Git repository, if shown | Off                        | The repository already exists                                                    |

### 3.2 Plugins to select

Click **Next**, search for each plugin by name and add it. Take the plugins
published by Ktor (JetBrains), not third-party ones with the same name.

| Plugin in the wizard  | What it adds                                                                 | What the design uses it for                                                                           |
| --------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Content Negotiation   | `ktor-server-content-negotiation`                                            | JSON request and response bodies                                                                      |
| kotlinx.serialization | `ktor-serialization-kotlinx-json` and the Kotlin serialization Gradle plugin | The DTOs in each feature folder                                                                       |
| Status Pages          | `ktor-server-status-pages`                                                   | `{code, message}` errors                                                                              |
| Sessions              | `ktor-server-sessions`                                                       | The `__Host-session` cookie                                                                           |
| Authentication        | `ktor-server-auth`                                                           | Session-based auth on routes. Add only this one, none of its Basic, Form, JWT, LDAP or OAuth variants |
| Forwarded Headers     | `ktor-server-forwarded-header`                                               | `XForwardedHeaders`, so hub-be sees HTTPS from `X-Forwarded-Proto` (G27)                              |
| Call Logging          | `ktor-server-call-logging`, with Logback                                     | Request logs                                                                                          |

Routing has no entry of its own: it comes with Ktor Server (`ktor-server-core`),
which every project gets along with a `Routing.kt` that answers `/`. That makes
7 plugins to add. Leave everything else off, in particular:

| Leave off                                                                       | Why                                                                                                                                                                   |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rate Limiting                                                                   | The entry with that name may be the third-party `io.github.flaxoos` plugin. The design uses Ktor's own RateLimit (`ktor-server-rate-limit`), added by hand in phase 2 |
| Exposed, H2, PostgreSQL                                                         | The Exposed entry brings H2 and sample tables. Exposed 1.6 and SQLite are added by hand in phase 2                                                                    |
| Dependency Injection, Koin                                                      | The design has no DI framework: `Main.kt` wires everything by constructor                                                                                             |
| CORS, CSRF, Default Headers, Compression, HSTS, HTTPS Redirect, Caching Headers | The hub is same-origin, Caddy and Cloudflare handle TLS and headers, and the `Origin` check is a few lines in `http/`                                                 |
| Authentication Basic, JWT, OAuth, LDAP                                          | Sign-in checks the password against the registry and keeps a server-side session                                                                                      |
| Resources, Swagger/OpenAPI, Micrometer, WebSockets, Static Content, templating  | Not in the design                                                                                                                                                     |

Click **Create** and wait for the Gradle sync to finish.

### 3.3 After it generates

1. **Kotlin 2.4.21.** In `gradle/libs.versions.toml`, set `kotlin = "2.4.21"`
   and check that `ktor-version` (the name may differ) is 3.6.x. Then reload
   Gradle (the elephant icon, or **Gradle › Reload All Gradle Projects**).
2. **Gradle on JDK 21.** Under **Settings › Build, Execution, Deployment › Build
   Tools › Gradle**, set **Gradle JVM** to Project SDK (temurin-21).
3. **Only `XForwardedHeaders`.** If the generated code installs
   `ForwardedHeaders`, delete that line and keep `install(XForwardedHeaders)`.
   `ForwardedHeaders` reads only the RFC 7239 `Forwarded` header, which would
   make every request look like plain HTTP and block the `Secure` cookie (G27).
4. **`gradlew` executable.** Git records the executable bit from the file, and
   the Docker build runs `./gradlew`. In case the generator dropped it:

   ```bash
   chmod +x hub-be/gradlew
   ```

5. **Check:** in the Gradle tool window, run **hub-be › Tasks › build › build**;
   it should end with `BUILD SUCCESSFUL`. Then run the generated `main`
   function: the log shows `Responding at http://0.0.0.0:8080`, and
   http://localhost:8080 answers "Hello, World!".

Don't tidy the generated `Application.kt` and plugin files. Phase 2 reshapes
them into the design's `Main.kt`, `Config.kt` and feature folders.

### 3.4 Libraries added later, by hand

The wizard doesn't offer these. They go into `gradle/libs.versions.toml` in the
phase that first needs them.

| Library                              | Coordinates                                                                                                                                                                                                                                                                          | Version    | Phase |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | ----- |
| Rate limiting                        | `io.ktor:ktor-server-rate-limit`                                                                                                                                                                                                                                                     | Ktor's     | 2     |
| Body read twice (sign-in rate limit) | `io.ktor:ktor-server-double-receive`                                                                                                                                                                                                                                                 | Ktor's     | 2     |
| Registry client                      | `io.ktor:ktor-client-core`, `io.ktor:ktor-client-cio`                                                                                                                                                                                                                                | Ktor's     | 2     |
| Client mock (test)                   | `io.ktor:ktor-client-mock`                                                                                                                                                                                                                                                           | Ktor's     | 2     |
| Server tests (test)                  | `io.ktor:ktor-server-test-host`, already added by the wizard                                                                                                                                                                                                                         | Ktor's     | 2     |
| JUnit 5 (test)                       | `org.junit:junit-bom`, `org.junit.jupiter:junit-jupiter`, and `org.junit.platform:junit-platform-launcher`, which Gradle 9 no longer adds. The wizard's `kotlin("test")` stays: with `useJUnitPlatform()` it resolves `kotlin-test-junit5` in place of JUnit 4's `kotlin-test-junit` | Newest 5.x | 2     |
| Database                             | `org.jetbrains.exposed:exposed-core`, `exposed-jdbc`, `exposed-java-time`                                                                                                                                                                                                            | 1.6.x      | 2     |
| SQLite driver                        | `org.xerial:sqlite-jdbc`                                                                                                                                                                                                                                                             | 3.53.x     | 2     |
| Lint                                 | Gradle plugin `org.jmailen.kotlinter`                                                                                                                                                                                                                                                | Newest     | 2     |
| Integration tests (test)             | `org.testcontainers:testcontainers`, `org.testcontainers:testcontainers-junit-jupiter`                                                                                                                                                                                               | 2.0.x      | 3     |
| Password hashing                     | `at.favre.lib:bcrypt`                                                                                                                                                                                                                                                                | 0.10.2     | 6     |
| Passkeys                             | `com.yubico:webauthn-server-core`                                                                                                                                                                                                                                                    | 2.10.1     | 6     |

The Trivy client isn't a library: the Dockerfile copies it from the
`aquasec/trivy:0.76.1` image.

## 4. hub-web in WebStorm

### 4.1 Create the app

Use a terminal rather than WebStorm's **New Project › Next.js**. The command
below names every choice, so the result depends neither on the wizard nor on
preferences `create-next-app` saved from an earlier run. In
`~/Coding/thomas-registry`:

```bash
npx create-next-app@16.4 hub-web \
  --ts --biome --react-compiler --tailwind --src-dir --app \
  --no-cache-components --import-alias "@/*" \
  --no-agents-md --no-agent-feedback \
  --skip-install --disable-git
```

`@16.4` installs the newest 16.4.x, the plan's Next.js 16.4. Keep `hub-web`
first, so the CLI reads it as the project folder.

Since 16.4, `create-next-app` asks nothing once the command has any option.
Every choice not given as a flag silently takes the recommended default, which
would mean ESLint, no React Compiler, no `src/`, Cache Components and
`AGENTS.md`. So the command names every choice, including those that match a
default:

| Flag                    | What it sets                                                                                                                               | Why                                                                                                                                                                                     |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--ts`                  | TypeScript                                                                                                                                 |                                                                                                                                                                                         |
| `--biome`               | Biome 2.4, with `lint` and `format` scripts                                                                                                | The plan's linter, no ESLint. The default is ESLint                                                                                                                                     |
| `--react-compiler`      | `reactCompiler: true` and `babel-plugin-react-compiler`                                                                                    | Off by default                                                                                                                                                                          |
| `--tailwind`            | Tailwind 4 as a Turbopack loader: `@tailwindcss/turbopack` and a `turbopack.rules` entry in `next.config.ts`, with no `postcss.config.mjs` | Turbopack is the default bundler, and with it the generator no longer uses PostCSS. shadcn in step 4.4 needs only `tailwindcss` 4 and the `@import "tailwindcss"` line in `globals.css` |
| `--src-dir`             | Code under `src/`, with `@/*` pointing at `./src/*`                                                                                        | The plan's `src/` layout. Off by default                                                                                                                                                |
| `--app`                 | App Router                                                                                                                                 |                                                                                                                                                                                         |
| `--no-cache-components` | No `cacheComponents` or `partialPrefetching` in `next.config.ts`                                                                           | On by default. The plan is written without it: its `next.config.ts` has no `cacheComponents`, and turning it on changes how pages must handle uncached data                             |
| `--import-alias "@/*"`  | The `@/*` import alias                                                                                                                     | shadcn's aliases use it                                                                                                                                                                 |
| `--no-agents-md`        | No `AGENTS.md`                                                                                                                             | Not part of the plan; it can be added later without touching the build                                                                                                                  |
| `--no-agent-feedback`   | No `experimental.agentFeedback` in `next.config.ts`                                                                                        | New in 16.4 and on with the recommended defaults: coding agents prepare anonymized feedback for Next.js. Not part of the plan                                                           |
| `--skip-install`        | No install                                                                                                                                 | Yarn does the first install in step 4.2                                                                                                                                                 |
| `--disable-git`         | No `git init`                                                                                                                              | `thomas-registry` is already the repository                                                                                                                                             |

The output has no **Using defaults for unprovided options** list. If one
appears, a flag was mistyped: the CLI ignores flags it doesn't know, and the
list shows the default it used instead. Delete `hub-web` and run the command
again.

### 4.2 Switch to Yarn 4

In `hub-web`, create `.yarnrc.yml` (the front-end plan's Stack and project
setup):

```yaml
nodeLinker: node-modules # a plain node_modules folder instead of Plug'n'Play
enableGlobalCache: true # Yarn 4's default, written out: packages stay in the global cache, outside the project
```

Then:

```bash
cd hub-web
corepack use yarn@4
```

This writes `"packageManager": "yarn@4.x.y"` into `package.json` and runs the
first install, which creates `node_modules` and `yarn.lock`.

### 4.3 Standalone output

The generated `next.config.ts` has `reactCompiler: true` and the Tailwind rule
for Turbopack. Add `output: "standalone"` in place of the
`/* config options here */` comment:

```ts
const nextConfig: NextConfig = {
  output: "standalone",
  reactCompiler: true,
  turbopack: {
    rules: {
      "*.css": {
        loaders: ["@tailwindcss/turbopack"],
        as: "*.css",
      },
    },
  },
};
```

If it also has `cacheComponents`, `partialPrefetching` or `experimental`, a flag
was missing in step 4.1: delete those entries.

### 4.4 shadcn on Base UI

```bash
yarn dlx shadcn@4 init --base base --preset nova
```

Answer No to monorepo and RTL, and pick any base colour: step 1 of the front-end
plan replaces the theme variables with the prototype's tokens. Afterwards,
`components.json` should say `"style": "base-nova"` and
`"iconLibrary": "lucide"`. The command also adds `@base-ui/react`,
`lucide-react`, `tw-animate-css`, `class-variance-authority`, `clsx`,
`tailwind-merge` and `src/lib/utils.ts`.

### 4.5 Open it in WebStorm

1. **File › Open › `hub-web`**, and trust the project.
2. **Node and Yarn:** under **Settings › Languages & Frameworks › Node.js**,
   pick nvm's Node 24 (`~/.nvm/versions/node/v24.…/bin/node`, not Fedora's
   `/usr/bin/node`, which is Node 22 without Corepack) as the interpreter and
   `yarn` as the package manager. WebStorm takes the Yarn version from
   `packageManager` through Corepack.
3. **Biome:** under **Settings › Plugins › Marketplace**, install **Biome**
   (from Biomejs). Then under **Settings › Languages & Frameworks › Biome**,
   choose automatic configuration and tick format on save and apply safe fixes
   on save.
4. **ESLint and Prettier off:** under **Settings › Languages & Frameworks ›
   JavaScript › Code Quality Tools**, set ESLint to disabled and leave Prettier
   off.
5. **`.next/` excluded:** WebStorm usually does this on its own. If not,
   right-click the folder › **Mark Directory as › Excluded**.
6. **Git root:** WebStorm finds `thomas-registry` as the repository. If it asks,
   add it under **Settings › Version Control › Directory Mappings**. The same
   applies in IntelliJ.

### 4.6 Check

```bash
yarn dev      # http://localhost:3000 shows the Next.js starter page
yarn build    # passes and writes .next/standalone
yarn lint     # Biome reports no errors
```

Check that `package.json` has Next.js 16.4.x, React 19.3.x, TypeScript 5,
Tailwind 4.3 or later (`tailwindcss` and `@tailwindcss/turbopack`) and Biome 2.4
or later. Bump anything lower with `yarn up <package>@<version>`.

### 4.7 Libraries added later

The front-end plan's step 1 (scaffold and kit) adds them:

| Concern | Package | Version |
| --- | --- | --- |
| Server data | `@tanstack/react-query` | 5 |
| UI state | `zustand` | 5 |
| i18n | `next-intl` | 4 |
| Theme | `next-themes` | 0.4 |
| Toasts | `sonner` | 2 |
| Charts | `recharts`, with its peer `react-is` | 3; `react-is` the same as `react` |
| Passkeys | `@simplewebauthn/browser` | 14 |
| Unit tests | `vitest`, with its peer `vite`, and `vite-tsconfig-paths` | 5, 8, 6 |
| Fixture data | `msw` | 3 |
| Screenshot and accessibility tests | `@playwright/test`, and `@axe-core/playwright` with its peer `playwright-core` | 1.64, 4.14, `playwright-core` the same as `@playwright/test` |
| Node types | `@types/node`, in place of the generator's 20 | 24, the Node version hub-web runs on. Vitest 5 and Vite 8 need 22 or later |

## 5. Commit the scaffold

```bash
cd ~/Coding/thomas-registry
git add .gitattributes .gitignore hub-be hub-web
git commit -m "Scaffold hub-be (Ktor) and hub-web (Next.js)"
git ls-files -s hub-be/gradlew       # mode 100755
git ls-files --eol hub-be/gradlew    # i/lf
```

With both checks passing, the setup is done. Next come the back-end plan's phase
2 and the front-end plan's step 1.
