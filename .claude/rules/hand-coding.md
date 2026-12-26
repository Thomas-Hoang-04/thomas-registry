# Hand-coding convention · thomas-registry

I type the code myself from your plans. This applies to all new code and plans in hub-be (the hub-api service) and hub-web unless I say otherwise. Minimal code is easier to read, check and refactor. Settings live in config files and named constants (see Settings below), so stripping the code never strips them.

By default, give me a plan or a snippet to type, not edits to files under `hub-be/` or `hub-web/`. Code you write when I ask for it follows the same rules.

**Where this sits.** The design doc and its plan tabs in `docs/` say *what* to build. This file says *how* the code and the plans look. Where they overlap, the design doc wins. Any check it specifies counts as asked for: `Config.kt` failing fast, the `Origin` check, the username, password and nickname rules. Anything the design doc doesn't cover goes into the design doc first, as its ground rules say.

## Code

- Strip every non-essential line: no comments, no KDoc or TSDoc on short functions, no comment blocks. kotlinter (`./gradlew lintKotlin`) and Biome (`yarn lint`) still pass.
- A Kotlin string that holds a literal `$` takes an interpolation prefix, never escapes: `$$"thomas:$2y$10$old\n"`, not `"thomas:\$2y\$10\$old\n"` or `${'$'}`. Under the prefix, interpolation uses as many `$` as the prefix (`$$name`, `$${user.name}`). Text with quotes, such as JSON, goes in a raw string with the same prefix: `$$"""{"cost":"$5","user":"$$name"}"""`.
- Use `try`/`catch` (or `runCatching`) only where a failure is expected and recoverable: the registry being down (`stale`), the Trivy server going away, a killed scan subprocess. Everything else throws:
  - hub-api: throw, and StatusPages maps it to `{code, message}`. Routes don't catch errors and respond themselves.
  - hub-web: `api()` throws `ApiError` or `NetworkError`, and TanStack Query plus the front-end plan's error table handle them. Components don't wrap calls in `try`.
- No defensive `if`/`else` chains, and no input checks or fallbacks beyond what the design doc specifies.
- Small files, one job each, inside the layout the design doc already gives. Each hub-api feature package has `Routes.kt` (HTTP only), `Service.kt` (logic) and `Dto.kt`. Each hub-web feature folder has `api.ts`, query hooks, and one component per dialog or table. When a file takes on a second job, split it inside its folder.
- Don't rewrite existing code into this style while doing other work. Leave generated scaffold untidied until the phase that reshapes it.

## Settings

| Value | Lives in | Read by |
| --- | --- | --- |
| Anything that differs between deployments: URLs, paths, hosts, secrets, admins, `TZ` | An env var in `compose.yaml`, with secrets in `hub/.env` or `hub/trivy.env`, listed in the back-end plan's hub-api environment table | Only `Config.kt`. `Main.kt` passes the values on by constructor, and nothing else calls `System.getenv` |
| A limit, schedule, timeout or page size that the design doc fixes (5 sign-ins a minute, 02:30, a 10-minute scan, pages of 50) | A named `const val` (Kotlin) or `const` (TS) at the top of the one file that uses it | That file. The logic never contains the bare number |
| Every UI string | `messages/en.json` and `vi.json`, added to the copy tab first | next-intl |
| Every colour, size and radius | Tokens in `globals.css` | Tailwind |
| Build and tool settings | `build.gradle.kts`, `libs.versions.toml`, `next.config.ts`, `biome.json`, `.yarnrc.yml` | The tool |

- hub-web has no runtime settings of its own (design doc), so it gets no new `process.env` reads.
- A new env var goes into the design doc first. Then add it to `Config.kt`, `compose.yaml` and the environment table, all in one change.
- Comments in config files (`compose.yaml`, `.env`, `.yarnrc.yml`, Dockerfiles, Caddyfile) stay short. Allowed: a value's unit and meaning, a one-line warning, a bare formula, or which keys are tied together (`# same value as config.yml`). History, reasoning and results go in `docs/` or git.

## Canvas

The design canvas (the "Thomas' Hub screens" artifact and its `.dc.html` frames) is yours to change, never mine.

- Make every canvas change the moment it comes up: a design decision, a frame that must lead the code (front-end plan Ground rules › Changing the design), or a canvas edit a plan would otherwise ask for. Don't wait for a day's plan, and don't leave it for me.
- Canvas changes are out of band. Day plans have no canvas tasks or steps and leave no trace of a canvas change. Their checks compare against the canvas as it stands.

## Throwaway scripts

Keep them dead simple: constants at the top, one loop, `echo` or `print`. No argument parsing, no `try`, no safeguards. Use Bash with `curl` to poke the API, like the runbook's `login` function, or a plain `.mjs` file run with `node` for hub-web logic. Keep them out of `src/`. Offer extras as separate snippets below the script, never folded into it.

## Plans

- Plans are written one per day and saved as `docs/plans/day-NN-YYYY-MM-DD.md` (`day-01-2026-11-02.md`). A day can hold tasks from several tracks (OCI box, hub-be, hub-web). Each task names the build-order step it belongs to and the design-doc sections it builds. Work that doesn't fit the day moves to the next day's plan.
- A day plan opens with a tracker: one checkbox per task, with a rough time. Steps inside tasks have no checkboxes. I don't tick it myself: when I say a day is done, you acknowledge it and tick every box as that plan's last edit (see Self-contained days).
- Every task in the tracker links to its own heading in the same file, with the time outside the link: `- [ ] [Task 1 · Host: the first morning](#task-1--host-the-first-morning) (~5 min)`. The anchor is the GitHub one: lowercase, punctuation dropped, each space a hyphen, so ` · ` gives `--`. Every anchor must resolve, so a renamed heading changes its link in the same edit. This holds for every plan, finished ones included.
- For runbook work, a plan gives the runbook's step numbers, with each step's action and the result to expect, instead of copying its commands. That keeps the runbook the single source of those commands.
- A plan's runbook steps go in one table, `Runbook step | Do | Expect`, with one row per runbook section in the order to do them:
  - **Runbook step** links to the section by its current heading, then names the actions when the row covers only some of them: `[Step 23, Owner backfill](<../OCI host runbook.md#owner-backfill>), actions 1–3: preview`. Every anchor must resolve.
  - A step with branches gets a row for each branch that applies, in its place: `Step 22, action 1`, `Step 22, branch A`, `Step 22, start the services`. A branch to skip is named in the row before it would come, with the reason.
  - **Do** gives the day's own values (versions, copy names) and the `DRY_RUN` switch. **Expect** gives the result to see before the next row.
  - Day 26's `0.7.0` deploy table is the model. Finished plans keep their older format.
- Each step is one action: the file to create or change (path from the repo root), the exact code to type, the command to run, and the output to expect (`BUILD SUCCESSFUL`, `Test Files  3 passed`, a status code from `curl`).
- Every command block starts with the folder it runs in (`cd ~/Coding/thomas-registry/hub-be`), because commands run in two projects and at the repo root.
- Explanations go in the text around the code blocks, never as comments inside them, so the blocks stay copy-pasteable.
- Write steps as clear, complete instructions to the person coding, with no shortcuts. Never "I will…", never an agent's task list. Where the superpowers `writing-plans` template differs, this convention wins: no agent header, no checkboxes on steps, no sub-skill directions.
- A step that only writes code says so in its title ("Do not run it yet") and gives the reason, such as "`Routes.kt` isn't wired into `Main.kt` until step 5".

### Self-contained days

- Each day's plan is self-contained. It starts from the state the earlier days delivered (the code, docs and host as their plans left them) and says so in its opening. Everything it asks for is inside that day's file: carrying it out never means opening an earlier plan to edit it.
- A day's plan is finished when I say it is done. You acknowledge that, and ticking its tracker is the last edit the file ever gets.
- A finished plan is immutable history. Its file is never changed again: no rewritten steps, renumbered tasks or swapped code blocks. It stays the record of what was typed and run. The one exception is a tracker link that is missing or broken, which gets fixed without touching the text around it.
- A change to something an earlier day built is a task in the current day's plan, titled as a change: `Task 2 · Change Day 4's BACKEND_SUBNET: hub/.env, not compose.yaml`. It names the day and task it changes and why, then gives the full steps like any other task: the design doc first, then each file, the exact code, the command and the output to expect. A change asked for after a day's plan is finished goes into the next day's plan this way.
- No regression: a plan never undoes, contradicts or works around earlier work except through such a change task.
- No tangles: a plan may refer back ("Day 4's `IndexQueue`"), but it never asks for edits inside another day's plan, and one change is never split across days. Items carried in the previous plan's Notes are picked up by name.

## Finishing (the last task of every plan)

End every plan with a task that takes the work from "code typed" to "done and checked": the exact steps, in order, with the commands and the output to expect. On a day with several tracks, this task covers each code track; runbook work ends with the runbook's own check.

1. **Wire it in.**
   - hub-api: where `Main.kt` builds the new service and what it passes the service to; which engine serves the routes (`:8080` for `/api/*`, `:8081` for `/events`). A background worker joins the supervisor scope in `Main.kt`. A schema change is a new `registry_vN.sql` (`registry_v1.sql`, then `registry_v2.sql`), never an edit to a shipped migration. For new env vars, see Settings.
   - hub-web: the route under `app/[locale]/(hub)/`, its query key, the copy keys in both message files, the MSW fixture and the type in `types/api.ts`.
2. **Run the feature's tests before anything slow, and stop if they fail.**
   - hub-be: `./gradlew lintKotlin test --tests 'hub.<feature>.*'` → `BUILD SUCCESSFUL`.
   - hub-web: `yarn lint`, then `yarn vitest run src/features/<feature>` → all files passed.
3. **One full, clean run, here and nowhere else.** hub-be: `./gradlew clean build`, which runs lint, every test (the Testcontainers one needs Docker) and the fat jar. hub-web: `yarn build`, then `yarn acceptance`, the browser tests (from Day 46). A plan that closes a delivery phase continues straight into runbook Part 4, steps 21–22, with the phase's tag (a fix bumps the patch, and a tag is never overwritten). Say which output proves the run worked: `BUILD SUCCESSFUL`, the startup lines in `docker compose logs hub-api`, `"registry":"up"` from the health check.
4. **Checks read the output of that run; they never rebuild or rerun anything.** That output is the logs, API responses through the tunnel, `git diff contract/` for the shapes the route tests wrote, `hub-be/build/reports/tests/test/index.html`, and the Playwright report.
5. **Anything destructive is a switch I can see before the run**, as the repo already does it: `DRY_RUN=1` or `DRY_RUN=0` for GC, **Preview only** or **On** for tag cleanup. This covers deleting tags or images, GC sweeps, retention removals, and editing `hub.db` or htpasswd on the host. It is never hidden inside a command.
6. **Add new checks to the entry points that already exist**: a Gradle task hooked into `check`, a `package.json` script, or a step in runbook Part 4. Never write a new runner script.
7. **Manual checks come last, as their own step**, not "done". They are the design doc's check for the phase, plus what only a person can judge: the screen beside its canvas frame in light, dark, phone and Vietnamese; passkeys on real devices; copied commands run as pasted; the cookie arriving `Secure` through the tunnel.

Because this task does the full run, trim the earlier steps:

- Each step that builds something keeps one run block: its build plus quick checks, such as `./gradlew test --tests 'hub.<feature>.<Class>'` or `yarn vitest run <file>`.
- Steps that only assemble or check get no run step.
- Delete steps that only print numbers the final run already shows.
- End the last code-only step with one cheap compile check: `./gradlew compileTestKotlin` → `BUILD SUCCESSFUL`, or `yarn tsc --noEmit` (no output means it passed).
