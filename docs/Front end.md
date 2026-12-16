# Front-end plan · hub-web

Oct 26, 2026 · @Thomas

hub-web ships the [Thomas' Hub screens](https://claude.ai/artifact/Kg4D6xDxFggdpHVLQz6Ezj) prototype as drawn: every screen, string, colour, size and state in it is the spec. The [design doc](<Thomas' Hub design.md>) fills in only what a picture can't say: stack, routes, data and accessibility.

## Ground rules

**When sources disagree, the higher one wins:**

1. The prototype canvas: look, layout, wording, states and behaviour.
2. The design doc's [UI copy · EN ↔ VI](<UI copy · EN ↔ VI.md>) tab: every string, in both languages. It matches the prototype word for word, singular forms and screen-reader labels included.
3. The design doc's Frontend section: stack, routes, data fetching, interaction rules, accessibility.
4. This plan: folder layout, tooling, code conventions and tests, only where 1–3 say nothing.

**How to read the prototype:**

- Port values from each screen's `.dc.html` source, never by eye. The `.hub` and `.hub.dark` blocks hold every colour; inline styles hold every size, gap, radius and font weight.
- The thirteen base files are the spec: `Login`, `Main` (Overview), `Repositories`, `Repository`, `RepositoryActivity`, `RepositoryCleanup`, `Image`, `Activity`, `Accounts` (Users), `MyAccount` (Settings › Account), `Retention` (Settings › Tag cleanup), `Scanner` (Settings › Security checks) and `Notice` (Only admins, Page not found). The `*Dark`, `*Phone` and `*PhoneDark` files re-render them in dark mode and at 390 px. The state frames show them in other states: `ThemeMenu`, `LoginWrongPassword`, `LoginRateLimited`, `LoginPasskeyFailed`, `LoginBlocked`, `LoginSignedOut`, `MainOffline`, `MainDryRun`, `MainCleanupFailed`, `RepositoriesMore`, `RepositoriesEmpty`, `RepositorySignature`, `RepositoryChanged`, `RepositoryMember` (a member's row menu with only Remove tag), `ImageNotChecked`, `ImageFailed` (took too long), `ImageFailedScanner`, `ImageFailedPull`, `ImageFailedError`, `ImageMember`, `ActivityUnexpected`, `ActivityEmpty`, `RepositoryActivityEmpty`, `AccountsLoading`, `AccountsFailed`, `AccountsTablet` (1024 px), `MyAccountWrongPassword`, `MyAccountConfirmWrong`, `ScannerIdle`, `ScannerDown` and `NotFound`, and `Messages` shows every error toast. Each state frame also has `Dark`, `Phone` and `PhoneDark` versions, except `AccountsTablet`, which has a `Dark` version only (on phones, Users is the card list). All of them are the visual tests.
- Sample data (repository names, sizes, `thomas`, `minh`, dates) is placeholder; real values come from the API.
- Prototype-only scaffolding is not shipped: the toast's **Reset demo** button, the property-panel switches (`theme`, `themesetting`, `thememenu`, `notice`, `viewer`, `rowmenu`, `connection`, `cleanup`, `more`, `content`, `signature`, `dialog`, `security`, `reason`, `layers`, `load`, `password`, `recentSignIn`, `scanner`, `rule`, `kind`, `tip`), the `device` attribute and the `{{sfx}}` link suffix. In the prototype `theme` is the look a frame is drawn in; in the app the look comes from the theme choice (see Theme below).
- Where a control is static in the prototype (the EN language button, Refresh), wire the behaviour from the design doc and keep the look. The one exception: the language button also shows the current language's flag (decided 4 Dec; see App shell and routes › Top bar).

**Changing the design:** a screen that needs to differ from the prototype is changed on the canvas first, then in code. Code never leads the prototype. As of 31 Oct every state the design doc and the copy tab ask for is drawn. A new one goes on the canvas, with its copy-tab key, before it is built.

**One structural difference, same pixels:** below 768 px the prototype restyles each `<table>` into cards with CSS. hub-web renders the same cards from a list component instead, as the design doc requires for screen readers. The cards must look identical to the prototype's: same grid, labels, spacing and corner actions.

## Stack and project setup

Create hub-web as a new Next.js app (TypeScript, App Router, `src/` folder), then run `shadcn init` with the UI kit settings below. This table is the whole stack, and `package.json` pins every version.

| Concern | Choice | Source |
| --- | --- | --- |
| Framework | Next.js 16.4 App Router, React 19.3, TypeScript 5, `output: "standalone"`, `reactCompiler: true`, `agentRules: false` (`next dev` writes no `AGENTS.md`), Cache Components off | `next.config.ts` |
| UI kit | shadcn 4 with style `base-nova` on `@base-ui/react` 1.9, `lucide-react` 1.66, sonner 2, `tw-animate-css`; class merging through shadcn's `cn` package (`src/lib/utils.ts`) | `components.json` |
| CSS | Tailwind 4.3 through `@tailwindcss/turbopack`, a `turbopack.rules` entry in `next.config.ts` with no PostCSS; tokens in `src/app/globals.css` | design doc |
| Server data | TanStack Query 5 | design doc |
| Passkeys | `@simplewebauthn/browser` 14: `startRegistration({ optionsJSON })` and `startAuthentication({ optionsJSON })`, where `optionsJSON` is the options object hub-api's `/options` endpoints return (back-end tab, phase 6) | design doc |
| README | `react-markdown` 10.1 with `remark-gfm` 4.0 (no `rehype-raw`, and `skipHtml`, so raw HTML is dropped), pinned exactly | design doc, Interaction rules › README |
| Authenticator QR code | `qrcode`'s `toDataURL(uri)`, drawn as an `<img>` with a `data:` URL, which the CSP's `img-src 'self' data:` allows; added in phase 8 | design doc, Two-step sign-in |
| UI state | Zustand 5: sidebar sheet open, last-used filters (the theme choice belongs to the app's own `ThemeProvider`) | this plan |
| i18n | next-intl 4, English by default, `localePrefix: "always"`, `/en` and `/vi`; `src/messages/parity.test.ts` keeps both files in step | this plan |
| Charts | None. The one storage chart, Space by repository, is an `<ol>` of links with a CSS wash per row (see Screens). Decided 4 Dec: a list of named rows needs no plotting, and dropping Recharts 3 and its `react-is` peer leaves less code and a real list for screen readers | design doc |
| Fonts | Be Vietnam Pro 400–700 (UI), Inter 500–700 (numbers), JetBrains Mono 400–600 (`font-code`), through `next/font/google`, each with `subsets: ["latin", "vietnamese"]` so Vietnamese diacritics come from the font itself rather than a fallback. Be Vietnam Pro isn't a variable font, so it lists `weight: ["400", "500", "600", "700"]`; Inter and JetBrains Mono are variable and need no weights | prototype `<helmet>` |
| Quality | Biome 2.4, Vitest 5, reading the `@/` alias through Vite 8's own `resolve.tsconfigPaths`, Playwright 1.64 for screenshot parity (Acceptance), MSW 3 for fixture data (Build order), Yarn 4 through corepack (`packageManager` in `package.json`) with the global cache, so an install needs nothing under `.yarn/` (back-end tab, Container images). Vitest 5 and MSW 3 need Node 22 or later, and MSW 3 needs TypeScript 5.9 or later; the repo's TypeScript 5.9 and the image's Node 24 both qualify. MSW 3 is ESM-only, and its handlers no longer see the session cookie through `request.headers.get("cookie")`: a fixture that checks the session reads the resolver's `cookies` argument | this plan |

**Folder layout:**

```text
hub-web/
├── next.config.ts  components.json  biome.json  vitest.config.mts
└── src/
    ├── proxy.ts                 # locale routing, session redirect, nonce CSP
    ├── app/
    │   ├── globals.css          # tokens (next section)
    │   └── [locale]/
    │       ├── layout.tsx       # fonts, providers, theme
    │       ├── (auth)/login/
    │       └── (hub)/           # shell: sidebar + top bar
    │           ├── page.tsx     # Overview
    │           ├── repos/  r/[...path]/  activity/  accounts/
    │           └── settings/{account,retention,scanner}/
    ├── components/{layout,ui}/  # shell pieces; shadcn + hub components
    ├── features/{auth,overview,repos,image,activity,users,account,cleanup,security}/
    │                            # each: api.ts, query hooks, dialogs, tables, tests
    ├── hooks/  i18n/  lib/  mocks/  store/  types/
    └── messages/{en,vi}.json  parity.test.ts
```

- Feature folders hold their own `api.ts`, query keys, dialogs and tests.
- The `(hub)` route group holds every signed-in page, so the hub's routes start at `/[locale]`.
- `lib/api.ts` exports one `api<T>()` wrapper over `fetch` that sends and parses JSON, plus the `ApiError` and `NetworkError` types (see Errors below). There is no token refresh: the hub uses one server-side session cookie. A `401` from any call sends the user to `/[locale]/login`.
- `types/api.ts` holds the API's response types, copied from the design doc's API › Response fields.
- `mocks/` holds the fixtures (`fixtures.ts`, with `FIXTURE_NOW`), their MSW handlers and the browser worker. Under `next dev` the worker answers every `/api/*` call from the fixtures, so hub-web runs without a back end; a production build never loads it. The fixture sign-in takes any username: the password `right` signs in and sets a stand-in `__Host-session` cookie holding the username (so `proxy.ts` lets the hub's pages through; `/api/auth/me` answers as the member `minh` for that username and as the admin `thomas` for any other, the username `offline` gets `registry: "down"` from `/api/system/health` and `stale: true` on every index read, as `MainOffline` draws, `empty` gets no repositories from `/api/repos`, as `RepositoriesEmpty` draws, `more` gets 25, so **Show more** appears, as `RepositoriesMore` draws, `signed` gets `notiguide/backend` with its cosign signature, as `RepositorySignature` draws, `slow` never gets an answer from `/api/accounts`, as `AccountsLoading` draws, `broken` gets a `500` from it, as `AccountsFailed` draws, and the fixture sign-out deletes the cookie), `limited` gets a bare `429`, `blocked` Cloudflare's `403` page, the username `hub-bot` `403 system_account` with any password, as `LoginSystemAccount` draws, `GET /api/readme/{name}` answers `notiguide/backend`'s README for anyone, no README to `minh`, who can't edit it (`RepositoryOverviewEmptyMember`), and no README to `noreadme`, who can (`RepositoryOverviewEmpty`), and its image URL answers an SVG, saving or deleting it answers `204` and changes nothing, an upload takes 1.5 s and answers that image's URL, or `400 image_type` or `image_too_large` by its type and size, or `409 image_quota` to `full`, and anything else `401 wrong_credentials`. `/api/repos/{name}` answers `notiguide/backend` alone, and `404 not_found` for any other name; `/api/images/{name}` answers it for the refs `latest` and `2.3.0`, the tags of the canvas's `Image`. `/api/accounts` answers the four users `Accounts` draws; adding a name it holds answers `409 username_taken`, adding or resetting answers one fixed password, and removing answers `204`. Nothing is stored, so the table doesn't change. `/api/auth/passkeys` answers the passkeys `MyAccount` draws, oldest first: minh's one for `minh`, thomas's three for anyone else. `/api/auth/password` and `/api/auth/confirm` take the password `right` and answer `403 wrong_password` to anything else; `confirm` sets a stand-in `hub-confirmed` cookie for 5 minutes, and without it `/api/auth/passkey/register/options` answers `403 password_required`. Both options endpoints name `localhost` as the relying party, so Chrome's own passkey prompt, or DevTools' virtual authenticator, runs under `next dev`; `/register` answers the nickname "Chrome on Windows", and passkey sign-in signs in as `thomas`. `DELETE /api/tags/{name}` and `/api/images/{name}` answer `204` and change nothing; `minh` gets the rights `RepositoryMember` draws (only `2.2.0` can be removed, no image deleted); `changed` gets `409 tags_changed` with `stable` added to the image's tags until the dialog sends `stable`, as `RepositoryChanged` draws; `dryrun` and `gcfailed` get the Storage cleanup card's dry run and failed sweep, as `MainDryRun` and `MainCleanupFailed` draw. `mocks/contract.test.ts` is the contract check: each fixture against its `contract/<route>.json`.
- **Yarn installs into `node_modules`.** Yarn 4 installs with Plug'n'Play by default and writes no `node_modules` folder. hub-web uses a plain `node_modules` folder instead, so the standalone build, Biome, Vitest and the shadcn CLI need no Plug'n'Play setup. The setting lives in `hub-web/.yarnrc.yml`, committed with `yarn.lock` (the Dockerfile copies both); Git ignores `node_modules` and `.yarn/`:

  ```yaml
  nodeLinker: node-modules   # a plain node_modules folder instead of Plug'n'Play
  enableGlobalCache: true    # Yarn 4's default, written out: packages stay in the global cache, outside the project
  ```
- **Default language is English** (decided 26 Oct): `defaultLocale: "en"`, so `/` goes to `/en`. Vietnamese lives at `/vi`, and the top bar's language button switches between them.
- **Theme follows the system by default** (confirmed 27 Oct): the top bar's theme menu offers Light, Dark and System. `[locale]/layout.tsx` declares `colorScheme: "light dark"` in its `viewport` export, so the browser knows both schemes before any CSS loads, and wraps the app in the app's own `ThemeProvider` (`components/layout/theme-provider.tsx`, no theme package: next-themes 0.4 renders its `<script>` inside a client component, which React 19 reports as a console error under `next dev`), passing the request's CSP nonce as `nonce`. The provider emits its pre-paint `<script>` once per request through Next's `useServerInsertedHTML`, so the tag is only ever rendered on the server, and it suppresses CSS transitions for the frame a choice changes. The nonce is the `x-nonce` header that `proxy.ts` sets, read with `(await headers()).get("x-nonce")`: `headers()` has been async since Next.js 15. Reading it renders every page dynamically, which a per-request nonce needs anyway. That lets its pre-paint script run under the nonce CSP, so the first paint is already in the chosen theme. The same layout wraps the app in Base UI's `CSPProvider` with that `nonce`, for the inline `<script>` some Base UI parts render before hydration (`Tabs.Indicator`, `Slider.Thumb`). `<html>` carries `suppressHydrationWarning`, since the script sets its class before React hydrates. The choice (`light`, `dark` or `system`) stays in that browser's `localStorage` under `theme`; it is not sent to the API and not kept in Zustand. The menu is the only theme control: Settings has no Appearance section. Choosing System removes the stored value. With System, the provider follows `prefers-color-scheme` through `matchMedia` and switches live when the device does; a choice made in another tab arrives through the `storage` event. The `.dark` class on `<html>` swaps the tokens below, as `.hub.dark` does in the prototype.

## Design tokens

`globals.css` defines every prototype variable once under `:root` and again under `.dark`, with these exact values. Light is `.hub`, dark is `.hub.dark` in the prototype source. shadcn names point at them, so `bg-primary` is the cyan fill and the new `text-primary-text` is cyan words, as the design doc's Visual design section says. The four cyan brand tokens (`--primary`, `--primary-hover`, `--primary-text`, `--primary-text-hover`) are Tailwind 4.3.3 palette colours, so they are written as their `oklch()` values, as that section asks (cyan-500 is `oklch(71.5% 0.143 215.221)`); their hex below is for reference.

| Prototype variable | shadcn / Tailwind name | Light | Dark | Used for |
| --- | --- | --- | --- | --- |
| `--fill` | `--primary` | `#00b8db` | `#00d3f2` | Primary buttons, active tab, progress bars, logo tile |
| `--fill-hover` | `--primary-hover` | `#00d3f2` | `#53eafd` | Fill hover |
| `--primary-fg` | `--primary-foreground` | `#053345` | `#04232c` | Text on fills |
| `--primary` | `--primary-text` (new) | `#007595` | `#00d3f2` | Links, active nav icon, tinted badges |
| `--primary-hover` | `--primary-text-hover` | `#005f78` | `#53eafd` | Link hover |
| `--primary-soft` / `--primary-line` | `--primary-soft` / `--primary-line` | `rgba(0,184,219,.08)` / `rgba(0,146,184,.3)` | `rgba(0,211,242,.12)` / `rgba(0,211,242,.35)` | `b-primary` badges, platform chips |
| `--ring` | `--ring` | `rgba(0,146,184,.6)` | `rgba(0,211,242,.5)` | 3 px focus outline, 1 px offset |
| `--fg` | `--foreground` | `#0c1324` | `#f1f8fa` | Body text |
| `--muted-fg` | `--muted-foreground` | `#526075` | `#9db5bf` | Secondary text, labels |
| `--muted` | `--muted` | `#e1edf1` | `#0e3542` | Bar tracks, hover fills |
| `--border` | `--border`, `--input` | `#cfdee5` | `#24525f` | Table rules, inputs |
| `--surface` | `--popover`, `--surface` | `#f6fafb` | `#123845` | Inputs, outline buttons, menus, toasts |
| `--page` | `--background` + body image | `#e8f2f5` + glows 10% top-left, 7% bottom-right | `#021c24` + glows 7%, 6% | Page behind the shell |
| `--auth` | sign-in background | `#e8f2f5` + 16% glow top-centre, 8% bottom-right | `#021c24` + 10% glow | Sign-in page only |
| `--card` / `--card-line` | `--card` / `--card-line` | `rgba(246,250,251,.72)` / `rgba(255,255,255,.7)` | `rgba(14,52,65,.5)` / `rgba(150,225,245,.1)` | Cards, segmented track |
| `--card-shadow` | `--card-shadow` | `0 1px 2px rgba(8,51,68,.05), 0 6px 16px -10px rgba(8,51,68,.16), inset 0 1px 0 rgba(255,255,255,.6)` | `0 1px 2px rgba(0,0,0,.3), inset 0 1px 0 rgba(255,255,255,.04)` | Cards |
| `--blur` | `--blur` | `blur(8px) saturate(140%)` | same | Cards, panels, segmented control, sidebar, top bar, dialogs |
| `--panel` / `--panel-line` | `--panel` / `--panel-line` | `rgba(246,250,251,.6)` / `rgba(255,255,255,.65)` | `rgba(14,52,65,.42)` / `rgba(150,225,245,.08)` | Filter bars, small toggle groups |
| `--side` / `--side-fg` / `--side-edge` | `--sidebar` / `--sidebar-foreground` / `--sidebar-border` | `rgba(242,249,251,.66)` / `#334155` / `rgba(160,196,208,.45)` | `rgba(1,20,27,.62)` / `#cfe0e6` / `rgba(150,225,245,.08)` | Sidebar |
| `--side-hover` / `--side-active` / `--side-active-line` | `--sidebar-accent*` | `rgba(0,146,184,.07)` / `rgba(0,184,219,.12)` / `rgba(0,146,184,.22)` | `rgba(255,255,255,.05)` / `rgba(0,211,242,.12)` / `rgba(0,211,242,.25)` | Nav hover and active item |
| `--sheet` | `--sheet` | `rgba(242,249,251,.97)` | `rgba(3,30,39,.97)` | Phone menu sheet |
| `--topbar` / `--topbar-line` | `--topbar` / `--topbar-line` | `rgba(242,249,251,.55)` / `rgba(160,196,208,.4)` | `rgba(2,28,36,.55)` / `rgba(150,225,245,.08)` | Top bar |
| `--dialog` / `--footer` / `--scrim` | `--dialog` / `--dialog-footer` / `--scrim` | `rgba(246,250,251,.94)` / `rgba(225,237,241,.55)` / `rgba(6,40,52,.35)` | `rgba(6,36,46,.94)` / `rgba(2,24,31,.5)` / `rgba(0,8,12,.6)` | Dialogs and their button bar |
| — | `--sheet-scrim` (new) | `rgba(2,8,23,.45)` | same | The phone sheet's scrim (App shell and routes › Below 768 px) |
| `--success` (+ `-soft`, `-line`) | `--success*` | `#047857`, `rgba(16,185,129,.12)`, `rgba(16,185,129,.35)` | `#34d399`, `rgba(52,211,153,.12)`, `rgba(52,211,153,.35)` | Done, No known issues, On |
| `--warning` (+ `-soft`, `-line`) | `--warning*` | `#b45309`, `rgba(217,119,6,.12)`, `rgba(217,119,6,.38)` | `#fde047`, `rgba(253,224,71,.1)`, `rgba(253,224,71,.35)` | High badges, Cleaned up |
| `--platform-arm` / `--platform-arm-line` (new) | same | `rgba(124,58,237,.10)` / `rgba(124,58,237,.32)` | `rgba(167,139,250,.14)` / `rgba(167,139,250,.38)` | The `arm64` platform chip's fill and border |
| `--platform-arm-text` (new) | same | `#6d28d9` (6.9:1 on the tint) | `#c4b5fd` (8.6:1) | The `arm64` chip's text and the platform picker's dot |
| `--row` in the Tags frame (new) | `--platform-row` | `rgba(225,237,241,.45)` | `rgba(2,24,31,.35)` | Platform rows in the Tags table |
| `--warning` in alerts | `--warning-strong` (new) | `#92400e` | `#fde047` | Warning alerts: Sign in, the Users password step, and the offline notice |
| `--danger` (+ `-soft`, `-line`) | `--destructive-text*` | `#be123c`, `rgba(225,29,72,.09)`, `rgba(225,29,72,.3)` | `#fb7185`, `rgba(251,113,133,.12)`, `rgba(251,113,133,.35)` | Critical, Deleted, Sign out, errors |
| `--danger-fill` / `--danger-fg` | `--destructive` / `--destructive-foreground` | `#e11d48` / `#ffffff` | `#fb7185` / `#0f172a` | Destructive buttons |
| `--info` (+ `-soft`, `-line`) | `--info*` | `#4338ca`, `rgba(79,70,229,.09)`, `rgba(79,70,229,.28)` | `#a5b4fc`, `rgba(129,140,248,.12)`, `rgba(129,140,248,.35)` | Medium severity |
| `--action` (+ `-soft`, `-line`) | `--action*` | `#c2410c`, `rgba(249,115,22,.1)`, `rgba(249,115,22,.35)` | `#fb923c`, `rgba(251,146,60,.12)`, `rgba(251,146,60,.4)` | The `latest` chip only |
| `--chart` | `--chart-accent` | `#4f46e5` | `#818cf8` | Chart accent; `--chart-wash` is its see-through form |
| `--chart-wash` (new) | `--chart-wash` | `rgba(79,70,229,.12)` | `rgba(129,140,248,.24)` | Space by repository's wash. Names on it take `--primary-text-hover` in light, 5.6:1, where `--primary-text` falls to 4.1:1; dark keeps `--primary-text`, 5.8:1 |
| `--code-bg` | `--code-bg` | `rgba(196,221,229,.45)` | `rgba(0,10,14,.35)` | Code pills, command boxes |
| `--row` / `--row-line` | `--row` / `--row-line` | `rgba(255,255,255,.45)` / `rgba(160,196,208,.4)` | `rgba(255,255,255,.03)` / `rgba(150,225,245,.08)` | Passkey rows |
| — | `--scrollbar` / `--scrollbar-hover` (new) | `rgba(8,51,68,.22)` / `rgba(8,51,68,.4)` | `rgba(150,225,245,.24)` / `rgba(150,225,245,.42)` | Scrollbar thumbs: 10 px bar, round thumb inset 2 px, transparent track, no arrow buttons (`::-webkit-scrollbar`; Firefox gets only `scrollbar-color`, at its default width, which also draws a round thumb with no buttons). Each theme block also sets `color-scheme` |
| `--tip-bg` / `--tip-fg` | `--tooltip` / `--tooltip-foreground` | `--primary` / `--primary-foreground` (`#00b8db` / `#053345`, 5.7:1) | `--primary` / `--primary-foreground` (`#00d3f2` / `#04232c`, 9.0:1) | Tooltips |

**Sign-in overrides:** the sign-in card is a little more solid and frosted than other cards: `--card` `rgba(246,250,251,.74)` (dark `.55`), `--blur` 10 px, shadow `0 16px 36px -18px rgba(8,51,68,.22)` in its middle layer, and its error alert uses `--danger-soft` at `.08`.

**Shape and type**

| Element | Value |
| --- | --- |
| Radius | Cards, sidebar links, segmented track, alerts 14 px; panels, menus, passkey rows 12 px; buttons, inputs, segment items, toasts, command boxes 10 px; menu items, tooltips 8 px; code pills 6 px; badges and pills 999 px |
| Heights | Button 36 (small 30, icon 32); input 36; segment item 34 (small 28); badge 22; top bar at least 64. On Sign in, buttons and inputs are 40 |
| Body | Be Vietnam Pro 14 px, line height 1.5 |
| Headings | Page title 24 / 700 / −0.01em; card title 14 / 600 (Overview, Repositories, Repository, Image, Activity) or 16 / 600 (Settings pages, dialogs); sign-in title 22 / 700 |
| Labels | 11 px / 500, uppercase, 0.05em tracking, muted |
| Numbers | Inter with tabular figures; KPI value 28 / 700 / −0.02em |
| Code | JetBrains Mono: pills 12 px, commands 12.5 px, tags and IDs in tables 13 px |
| Layout | Main column padding 24 px (16 below 768 px), filling the column at every width (decided 4 Dec: the prototype's 1240 px cap left wide screens empty on the right and pulled centred cards left of the middle); section gap 24 px on list pages, 20 px on detail and settings pages; settings content max 720 px; sidebar flex basis 224 px |
| Dialog widths | 420 px (Remove tag, passkey dialogs), 440 px (Add user, Reset, Remove user), 460 px (Delete image, Turn on tag cleanup), 480 px (password step); shadow `0 24px 60px -24px rgba(2,8,23,.5)` |
| Breakpoints | 768 px for every screen: below it the sidebar becomes a sheet, tables become cards, segmented controls go full width, and `.hide-sm` items hide. Users alone also uses 1280 px (`xl`): from 768 to 1279 px its Images and Last sign-in columns hide (`AccountsTablet`) |

## Shared components

Build these once in `components/ui` from the prototype's CSS classes, then compose every screen from them. Restyle the shadcn primitives to these specs rather than keeping shadcn's defaults.

| Component | Prototype class | Spec |
| --- | --- | --- |
| `Card` | `.card` | `--card` background, 1 px `--card-line` border, `--card-shadow`, frost, radius 14. Padding 20 (KPI tiles 16 × 20) |
| `Panel` | `.panel` | `--panel` background, `--panel-line` border, frost, radius 14 (12 for small groups). Holds filter bars and small toggle groups |
| `Button` | `.btn` + `-primary`, `-outline`, `-ghost`, `-danger`, `-sm`, `-icon` | Inline-flex, gap 8, 14 px / 600, radius 10, no wrap. Primary: fill with `--primary-fg` text. Outline: `--surface` with border. Ghost: muted text, `--muted` on hover; a ghost button in `--destructive-text` (a row's trash or remove) keeps that colour on hover. Danger: `--danger-fill`. Disabled: opacity 0.4 (0.45 on Settings), `not-allowed` cursor |
| `Badge` | `.badge` + `b-primary`, `-success`, `-warning`, `-danger`, `-info`, `-muted`, `-action`, `-outline` | Height 22, padding 0 9, 12 px / 500, pill. Each variant is its colour, `-soft` background and `-line` border. `b-action` (`latest`) is JetBrains Mono 600 in tables |
| `CodePill` | `.code` | Mono 12 px, `--code-bg`, muted text, radius 6, padding 2 × 8, no wrap, except in Image › Details, where values wrap at every width so long commands, env values and labels stay inside the card: at spaces (`CodeWords`), and inside a word only when it is longer than the line. A digest shows its first 7 hex characters with no `sha256:` prefix (`3f2a9c1`) and is a `<button>`: the tooltip reads "Copy hash", a click copies the full `sha256:…` and the tooltip turns to "Copied" for 2 s, with the shared live region. `aria-label` "Copy digest {short}" |
| `PlatformChip` | `.badge` | A `Badge` coloured by architecture: `amd64` `b-primary`, `arm64` the violet `--platform-arm*` tokens, anything else `b-outline`. Text `arch` in tables, `os/arch` in platform rows and the picker |
| `Markdown` | README card | `react-markdown` + `remark-gfm`, no raw HTML; `#` as an `h2` at 20 px, `##` as an `h3` at 16 px and `###` as an `h4` at 14 px, all 700, each with an id from its text so `#run-it` links land (the canvas draws no visible anchor); paragraphs 14 px, line height 1.6, at most 760 px wide; lists indented 20; inline code mono 12 px on `--code-bg`, radius 6, padding 2 × 6; blocks on `--code-bg` radius 10 padding 12 × 14, scrolling sideways; tables 13 px with a rule under each row and cells padded 8 × 12, headers muted 500; blockquotes with a 3 px `--border` rule; images `max-width: 100%`, radius 8, from the hub or a `data:image/` address; links use the `link` utility and open with `rel="noopener noreferrer nofollow"` |
| `CommandBox` | inline styles | `--code-bg` box, 1 px border, radius 10, padding 4 4 4 12; mono 12.5 px text that ellipsizes; a `CopyButton`. It can show a shorter text than it copies (Image's digest) |
| `CopyButton` | `.btn-ghost.btn-icon` | Ghost icon button that copies its value. On click: copy icon turns into a check for 2 s, and a hidden polite live region says "Copied". `CommandBox` and each table row's copy action use it |
| `SegmentedControl` | `.seg`, `.seg-item` | Track: `--card`, border, shadow, frost, radius 14, padding 4, gap 4. Item: 34 high, padding 0 16, 14 px / 600, muted; active item filled cyan with `--primary-fg` text and shadow `0 1px 2px rgba(8,51,68,.12), 0 6px 14px -8px rgba(0,146,184,.6)`. Variant `full`: below 768 px it spans the width, items share it equally, and each shows its icon and the `.short` label. Variant `sm`: items 28 high, 13 px. Section tabs (Repository, Settings) use `SegmentedNav`: the same track and items as a `nav` of links, the tab whose address is open marked with `aria-current="page"`, as the prototype draws them |
| `ResponsiveOptions` | `.seg.sm` + `.show-sm` select | Desktop: a small segmented control. Below 768 px: one input-styled `<select>` with a muted prefix label ("Sort by", "Show") and the value in 14 px / 600 |
| `<select>` | `.selw` | Every select hides the browser's arrow (`appearance-none`), which sits against the right edge whatever the padding, and draws a 16 px muted `ChevronDown` over its right end, letting clicks through. The arrow sits as far from the right edge as the text does from the left: 6 px in for a 10 px text inset (`pr-7`), 8 px in for 12 px (`pr-8`), since the icon has 4 px of its own space |
| `ToggleGroup` | `.panel` + `.btn-sm` | Small buttons in a panel; the selected one is `btn-primary`, the rest ghost. Used for tag sort, platform picker and Tag cleanup mode |
| `LevelPills` | Image screen | 999 px small buttons with a bold count; on = that level's badge colours, off = outline |
| `DataTable` | `.t` | 14 px; header 500 muted, padding 12 × 16, bottom border; cells padding 12 × 16; no border under the last row; numbers right-aligned in Inter. A table can give its columns percentage widths (under each screen's **Table**), so the spare room spreads evenly instead of pooling in one column; the main column gets the largest share and an actions column takes `1%`, so it shrinks to its buttons at the end of the row. A table's number columns can also sit 40 px in from their right edge (`inset`), so a right-aligned number keeps a clear gap before the text column after it. Columns marked `hide-md` hide between 768 and 1279 px, where the table can also take a smaller minimum width (Users: 760, then 560) |
| `PhoneCardList` | `.t` below 768 px | Same data as a list. Each item: 2-column grid, gaps 10 × 16, padding 14 × 16, divider below. Main cell first, full width (`c-main`); action cell pinned top 12 right 12 (`c-act`, main cell reserves 96 px); wide cells full width (`c-wide`); every other cell shows a 12 px muted label above its value. Columns marked `hide-sm` are dropped |
| `EmptyRow` | `colspan` row | Centred muted text, padding 48 (40 in the Image and Tag cleanup tables) |
| `Dialog`, `AlertDialog` | `role=dialog` / `alertdialog` | Fixed scrim `--scrim`, padding 16. Panel `--dialog`, radius 14, border, frost. Body padding 20, gap 10–16, title 16 / 600. Footer bar padding 14 × 20 on `--footer` with a top border, buttons right-aligned, gap 8: **Cancel** outline, then the confirm button |
| `Toast` (sonner) | `role=status` | Top-right at 16 px; `--surface`, border, radius 10, padding 12 × 14, 14 px, shadow `0 16px 32px -16px rgba(2,8,23,.35)`, success check icon, or `CircleAlert` in `--destructive-text` for errors (all drawn on `Messages`). No **Reset demo** button |
| `Tooltip` | `.tip` | Above, right-aligned, 6 px gap; `--tip-bg` / `--tip-fg`, 12 px / 500, padding 6 × 9, radius 8, max 260 px. Disabled buttons sit inside a wrapper that carries the tooltip |
| `Alert` | `role=alert` blocks | Icon, then 13 px text that fills the row, so an action (Users' **Try again**) sits at its right; 1 px `-line` border, `-soft` background, radius 14, padding 12 × 14 |
| `link` utility | `a` | Text links: `--primary-text`, underlined 3 px below in a transparent colour; on hover `--primary-text-hover` and the underline in the text colour. A utility, not a base rule for `a`, so the sidebar's nav links keep their own colour |
| `SearchField` | `label.input` | Input-styled label, search icon, borderless input, visually hidden label text |
| `Meter` | KPI and Checked tiles | 6 px track on `--muted`, cyan fill, pill ends, `role=img` with a text label |
| `KeyValue` | `.kv` | Grid `minmax(110px,auto) 1fr`, gaps 10 × 16, 13 px, muted terms, values wrap anywhere |
| `RowMenu` | Repository tag row | Opens to the left of the trash button, centred vertically: a horizontal strip on `--surface` with **Remove tag** and **Delete image** (danger) |
| `PatternChips` | Tag cleanup | `b-primary` mono badges with an 18 px × button, plus an input and **Add** |
| `Spinner` | Security checks queue | Rotating icon, 1 s per turn, stopped under `prefers-reduced-motion` |

**Icons** are `lucide-react` 1.66, 16 px with stroke 2 (20 px in the sidebar). Every inline SVG in the prototype was matched against lucide's set: `Container` (logo tile), `LayoutDashboard`, `Package`, `Activity`, `Users`, `User`, `Settings`, `LogOut`, `Menu`, `X`, `Sun`, `Moon`, `Monitor` (the System theme choice), `RefreshCcw`, `RotateCcwClock` (was `History`), `Clock`, `ShieldAlert`, `ScanSearch`, `Search`, `Lock` and `SearchX` (the Notice card), `Copy`, `Check`, `CircleCheck`, `ChevronRight`, `Plus`, `Tag`, `Terminal`, `Trash`, `KeyRound`, `FingerprintPattern` (was `Fingerprint`), `Eye`, `CircleAlert`, `TriangleAlert`, `LoaderCircle`. Use the icon each spot uses in the prototype source. In lucide-react 1.66, `History` and `Fingerprint` are only aliases of the names above. `Trash2` is now an alias of `Trash`, which draws the can with two lines; the plain can no longer exists. So the Repository row's `Trash` and the Users row's `Trash2` render the same icon. Redraw the canvas to match before building those rows (Ground rules › Changing the design).

## App shell and routes

Every signed-in screen sits in one shell from `Main.dc.html`: a frosted sidebar and a column holding the top bar and the page. Sign in has no shell.

**Sidebar** (`components/layout/sidebar.tsx`)

- Flex basis 224 px, padding 20 × 12, gap 24, `--side` background with frost, and a 1 px inset right edge in `--side-edge`.
- Brand row: the 32 px `Container` logo tile (fill background, radius 9, padding 6) and "Thomas' Hub" at 18 / 700. On phones a ghost **Close** (`X`) button sits at its right.
- Nav, gap 4: Overview, Repositories, Activity, Users, Settings. **Users shows only to admins.** Links: padding 10 × 16, radius 14, 14 / 500, opacity 0.85, 20 px icon. Active: `--side-active` fill, `--side-active-line` border, full opacity, 600, icon in `--primary-text`; `aria-current="page"`.
- Bottom, above a `--side-edge` rule: **Sign out** in `--destructive-text`.
- Repository and Image pages keep **Repositories** active.

**Top bar** (`components/layout/topbar.tsx`)

- At least 64 high, padding 10 × 24, `--topbar` background with frost, bottom rule `--topbar-line`; wraps when tight. It sits above the page column (`relative z-30`) so its theme menu opens over the cards.
- Left: the **Menu** burger (phones only), then an 8 px `--success` dot and "Online · last updated {time}" in 13 px muted, hidden on phones. The dot and time come from `GET /api/system/health` (`['health']`), polled every 30 s on every signed-in page; `lastSyncAt` gives the time. Until hub-api's first full sync (`lastSyncAt` is `null`), the dot and text stay hidden, unless the registry is down.
- Right, gap 10: username 14 / 500; role badge (**Admin** `b-primary`, **Member** `b-muted`); ghost small language button (`aria-label` "Language") showing the current language's flag beside its code, gap 8: the Union Jack with **EN**, Vietnam's flag with **VI**. The flags are `public/flags/en.svg` and `public/flags/vi.svg`, 3:2, drawn 18 × 12 through `next/image` with `alt=""`, since the code and the button's label already name the language. They are image files, not lucide icons, and their colours are the flags' own, not tokens; theme menu button; **Sign out** icon button in `--destructive-text`.
- **Offline** (`MainOffline`): when `['health']` reports `registry: "down"`, the dot turns `--warning` and the text reads "Offline". Any page whose data comes back with `stale: true` shows a warning alert, "Showing data from {time}" with `TriangleAlert`, as the first item in the page column. On phones, where the status text is hidden, the alert carries the message.
- **Theme menu** (`ThemeMenu`): a ghost icon button, `aria-label` "Theme", that shows the current choice's icon (`Sun`, `Moon` or `Monitor`). It opens a `DropdownMenu` aligned to its end, 6 px below: min width 176, padding 4, radius 12, `--surface` with a `--border` edge and the row menu's shadow. A `DropdownMenuRadioGroup` holds **Light**, **Dark** and **System**, each a 14 / 500 item (padding 8 × 10, radius 8, 16 px icon, gap 10); the current one has a `--primary-soft` fill and a `Check` in `--primary-text` at the right. Choosing an item calls the provider's `setTheme` and closes the menu: each item sets `closeOnClick`, because Base UI's `Menu.RadioItem` leaves the menu open by default. Sign in has the same button at its top right.

**Below 768 px**

- The sidebar becomes a sheet: fixed to the left, 256 px wide (max 85 vw), `--sheet` background, z-index 70, scrolls on its own.
- A full-screen scrim button at `rgba(2,8,23,.45)`, z-index 65, closes it, as does **Close**. The burger carries `aria-expanded`.
- The page column loses its side padding to 16 px and its gaps to 16 px.

**Routes**, as in the design doc, each mapped to its prototype file:

| Route | Prototype file | Who |
| --- | --- | --- |
| `/[locale]/login` | `Login` | Anyone; signed-in users are sent to `/[locale]` |
| `/[locale]` | `Main` (offline state: `MainOffline`) | Signed in |
| `/[locale]/repos` | `Repositories` (more pages: `RepositoriesMore`) | Signed in |
| `/[locale]/r/<name>` | `RepositoryOverview` (Overview tab; empty: `RepositoryOverviewEmpty`; editing: `RepositoryOverviewEdit`) | Signed in |
| `/[locale]/r/<name>/-/tags` | `Repository` (Tags tab) | Signed in |
| `/[locale]/r/<name>/-/activity` | `RepositoryActivity` | Signed in |
| `/[locale]/r/<name>/-/cleanup` | `RepositoryCleanup` | Admins |
| `/[locale]/r/<name>/-/tags/<tag>` | `Image` (other states: `ImageNotChecked`, `ImageFailed`) | Signed in |
| `/[locale]/r/<name>/-/images/<digest>` | None of its own: it opens the newest tag's `Image` page | Signed in |
| `/[locale]/activity` | `Activity` | Signed in |
| `/[locale]/accounts` | `Accounts` (Users) | Admins |
| `/[locale]/settings` | redirects to `/settings/account` | Signed in |
| `/[locale]/settings/account` | `MyAccount` | Signed in |
| `/[locale]/settings/sign-in` | `MySecurity` (phase 8) | Signed in |
| `/[locale]/settings/tokens` | `MyTokens` (phase 8) | Signed in |
| `/[locale]/settings/retention` | `Retention` (Tag cleanup) | Admins |
| `/[locale]/settings/scanner` | `Scanner` (Security checks) | Admins |
| An admin route opened by a member | `Notice` ("Only admins can see this page") | Members |
| Any unknown route | `NotFound` ("Page not found") | Signed in |

- `<name>` is a catch-all (`r/[...path]`): split at the `-` segment, as the design doc describes.
- `/-/images/<digest>` (`sha256:` and the full hex) is where Activity links a row that has no tag. It reads `['image', name, digest]` and calls `router.replace` with `/-/tags/<tags[0]>`, the digest's newest tag, so the address ends on the usual Image page. A digest that no tag points at any more gets `404` and shows Page not found.
- Members never see admin-only nav items, the Settings › Tag cleanup and Security checks tabs, or the Repository › Tag cleanup tab; the prototype hides them the same way (`viewer: member`). Opening an admin URL renders `Notice` inside the shell.
- Every link to a repository's tags (the Overview's Recently pushed, Activity, Needs attention, the repository's Tags tab, and the Image page's breadcrumb) goes to `/-/tags` or `/-/tags/<tag>`; the Repositories table's tag counts are plain numbers, as the canvas draws them; the Repositories table's name links go to `/r/<name>` (Overview).
- Breadcrumbs: Repository and its tabs show `Repositories › <name>`; Image shows `Repositories › <name> › <tag>`, 13 px, `ChevronRight` separators, current item in `--foreground`, wrapping onto a second line when it doesn't fit, as `Image` draws it.
- `proxy.ts` handles locale prefixes with next-intl (default `/en`), sends requests without a session cookie to the login page and a request with one from the login page to `/[locale]` (unless it carries `?signedOut`), and sets the nonce CSP from the design doc's Security table.
  - Its default export makes a fresh nonce and builds the policy.
  - It then calls next-intl's `createMiddleware(routing)` handler with a request that already carries `x-nonce` and `Content-Security-Policy` (`new NextRequest(request, { headers })`). next-intl copies the request headers into the `NextResponse.next()` or `rewrite()` it returns, so the layout can read the nonce.
  - The same policy is set on that response. The matcher skips `_next`, paths with a dot, and prefetches (`next-router-prefetch`, `purpose: prefetch`).
  - Under `next dev`, `script-src` also gets `'unsafe-eval'`, which React's development build needs. Without it the dev console fills with CSP violations. Production keeps the design doc's policy as written.

## Screen by screen

Each screen lists what its prototype file draws, top to bottom, then its states and the API calls behind it. Wording is the copy tab's; numbers in the prototype are sample data.

### Sign in · `Login`

- **Layout:** full-screen `--auth` background; the language button (flag and **EN**) and the theme menu button at top right (16 px in). Centred `main` card, max 420 px, padding 32, gap 24.
- **Header:** 48 px `Container` tile (radius 14), "Sign in" 22 / 700, "Thomas' Hub" 13 px muted.
- **Form:** Username (`autocomplete="username webauthn"` for passkey autofill, with `webauthn` last as SimpleWebAuthn requires). Autofill offers passkeys only while a conditional request is pending. So on load, when `browserSupportsWebAuthnAutofill()` says the browser can, Sign in fetches `POST /api/auth/passkey/login/options` and calls `startAuthentication({ optionsJSON, useBrowserAutofill: true })`. **Sign in with a passkey** calls `startAuthentication({ optionsJSON })` with fresh options, which cancels the pending request. A request still waiting for its options when a newer one starts never opens its prompt, so the newest request is always the live one; leaving Sign in cancels a pending request. Password with an `Eye` show / hide button ("Show password" / "Hide password"); full-width primary **Sign in**. Buttons and fields are 40 high.
- **Passkey:** an "or" divider, full-width outline **Sign in with a passkey** with `FingerprintPattern`, and the hint "Use your fingerprint, face or screen lock". Nothing below it.
- **States:** danger alert "Wrong username or password" on `401`; warning alert "Too many tries. Wait a minute and try again." on any `429`, from hub-api, Caddy or Cloudflare (error `1015`); danger alert "Too many wrong passwords from your network. Try again in an hour." when Cloudflare answers `403` with error `1006` because fail2ban banned the address (`LoginBlocked`); danger alert "Couldn't sign in with your passkey" when the ceremony fails: a cancelled or refused prompt, or hub-api's `passkey_failed` (`LoginPasskeyFailed`); an autofill request that a newer ceremony cancels shows nothing, and the autofill request never toasts: when it fails on load (no network, hub-api down) the form stays as it was, and **Sign in with a passkey** still toasts its own failures; each alert belongs to the newest attempt, so a passkey picked from autofill after a wrong password replaces "Wrong username or password" with its own result; warning alert "You've been signed out. Sign in again." with `LogOut` when a session ends (`LoginSignedOut`), until another alert takes its place. A System account's sign-in (`403 system_account`) shows the danger alert "System accounts can't sign in to the hub" (`LoginSystemAccount`).
- **Two-step sign-in** (phase 8): a `200 {next: "mfa"}` swaps the card's body for the second step, keeping the header. **Code** (`LoginTwoStep`): "Enter the 6-digit code from your authenticator app", one `inputmode="numeric" autocomplete="one-time-code"` field in mono 20 px with letter spacing, **Verify** (primary), and links "Use a passkey" and "Use a recovery code" for the factors in `methods`. **Passkey** (`LoginTwoStepPasskey`): "Confirm with your passkey" and **Use passkey**, which runs `startAuthentication` with the `mfa/passkey/options`. **Recovery** (`LoginRecovery`): "Enter one of your recovery codes" with a mono `xxxxx-xxxxx` field. A wrong code shows the danger alert "That code didn't work. Try again." (`LoginTwoStepFailed`); after the fifth, or after 5 minutes, the card returns to the password with "Sign in again to continue." **Back** returns to the password at any time.
- **Setup required** (`TwoStepRequired`, phase 8): an admin whose `me` says `mfaSetupRequired` sees, on every page, the shell with only Settings › Sign-in reachable, and a warning alert above it: "Admins need two-step sign-in. Set it up to use the hub.\"
- **API:** `POST /api/auth/login`; `POST /api/auth/passkey/login/options`, then `startAuthentication`, then `/login`. Success goes to `/[locale]`. From phase 8: `POST /api/auth/mfa/totp`, `/recovery`, `/passkey/options` and `/passkey`.

### Overview · `Main`

- **Header:** "Overview" and an outline **Refresh** (`RefreshCcw`) that refetches the page.
- **Totals:** grid `repeat(auto-fit, minmax(170px, 1fr))`, gap 16, five tiles: Repositories, Tags, Images, "Image storage" (`storedBytes`, each blob once) and "Disk free · {total} total" (`diskFreeBytes` of `diskTotalBytes`). The last tile adds a `Meter` of how full the disk is, `(total − free) / total`, which counts more than the registry. The two crisp noun labels distinguish registry image storage from host disk free space (decided 4 Dec: "Space used" and "Free of {total}" didn't say whose space, or that the free space is the whole disk's; refined from "Held by images" / "Free on the {total} disk" to match the noun-phrase style of Repositories, Tags and Images).
- **Space by repository** card (flex `2 1 480px`), title 12 px above the rows: up to 10 repositories, from the overview's `repoSizes`, as an `<ol>` with one link per row, 34 px tall, 4 px apart, radius 8. Each row is a grid `minmax(0, 1fr) 64px`, gap 12, 10 px in on the right. In the first column, a `--chart-wash` block (radius 8, full row height, no track behind it) runs from the left edge to `size ÷ largest` of the column, at least 4 % so the smallest still shows. The name sits on top of it, 10 px in, 13 px, ellipsis when long: `--primary-text-hover` in light and `--primary-text` in dark (Design tokens, `--chart-wash`). The size is right-aligned in muted Inter in the second column. On hover the row takes `--sidebar-hover`, the name underlines and the size turns `--foreground`; focus shows the 3 px ring. Decided 4 Dec: the prototype's bars on full-width tracks read as meters filled against a limit that doesn't exist, and a solid edge at the wash's end crossed the names of small repositories.
- **Right column** (flex `1 1 300px`), two cards:
  - **Storage cleanup** (`Clock` in `--primary-text`): status badge (**Done** success, **Failed** danger), then "Last run": "{date}, {time} · Removed {count} unused files" ("Would remove {count} unused files (dry run)" when gc.dryRun is set, drawn on MainDryRun; after a failed sweep, only "{date}, {time}" beside the Failed badge, drawn on MainCleanupFailed), and "Next run" in 600. Before the first sweep (`gc` is `null`) the card is left out.
  - **Needs attention** (`ShieldAlert` in danger): "{count} images have serious security issues", then each image as a mono link with "{n} critical" (only when above 0) and "{n} high" badges.
- **Recently pushed** card: title, "See all activity" link, table Image (link 600, plus the `latest` chip when that push is also `latest`) · By · When. Five rows, as drawn: the first five of the ten the API returns.
- **Offline** (`MainOffline`): amber dot and "Offline" in the top bar, and the warning alert "Showing data from {time}" above the header; the cards keep showing the last data.
- **API:** `GET /api/overview`, refetched every 30 s while visible.

### Repositories · `Repositories`

- **Header:** "Repositories" and an outline **How to push** (`Terminal`). It toggles a card "Push an image" / "Build it on your computer, then run:" with a three-line block: `docker login <host>`, `docker tag <image>:<tag> <host>/<repo>/<image>:<tag>` and `docker push <host>/<repo>/<image>:<tag>`. `<host>` is `registryHost` from `['me']`; `<repo>`, `<image>` and `<tag>` show as written, for the person to replace.
- **Filter panel:** `SearchField` "Search repositories" (flex `0 1 320px`, min 200) and `ResponsiveOptions` Name · Recently pushed · Size · Most pulled, default Recently pushed; on phones the "Sort by" select. The search and sort stay in `store/repo-filters.ts` (Zustand) until the tab reloads, so coming back from a repository keeps them.
- **Table** (min 720): Name (`Package` icon + link 600) · Tags · Size · Pulls (right, Inter, inset 40) · Last push "{when} by {user}". Widths: Name 34%, Tags 11%, Size 15%, Pulls 12%, Last push 28%, on one line. Last push is left empty for a repository whose tags have no push event yet (`lastPushedAt` is `null`). A search with no hits: "No repositories match "{query}"". An empty registry: "Nothing here yet. Push an image to get started." with the Push an image card open and the filter panel hidden (`RepositoriesEmpty`).
- **More pages** (`RepositoriesMore`): a centred outline **Show more** under the table loads the next page and appends it, as on Activity. It is hidden on the last page. Page size 20.
- **API:** `GET /api/repos?q=&sort=name|pushed|size|pulls&page=&size=20`, answering `{items, total}`; **Show more** asks for the next `page` and hides once `page × 20 ≥ total`.

### Repository › Overview · `RepositoryOverview`

- **Header and tabs:** as on Repository › Tags, with **Overview** active, and without the pull command, which the summary card holds. The tabs are Overview · Tags · Activity · Tag cleanup (short "Cleanup"; admins only). `/r/<name>` opens here.
- **Layout:** the README card (flex `3 1 560px`) and a summary card (flex `1 1 280px`) side by side, stacked on phones with the README first.
- **README card:** the Markdown rendered by `components/ui/markdown.tsx` (`react-markdown` + `remark-gfm`; raw HTML dropped; links `rel="noopener noreferrer nofollow"`; headings with ids for anchor links; code in `font-code` on `--code-bg`, no highlighting; tables as the `Markdown` component draws them; images `max-width: 100%`). Under it, "Updated {time} by {user}" in 12 px muted. An outline **Edit** (`Pencil`) at the card's top right when `canEdit`.
- **Summary card:** `CommandBox` with `docker pull <host>/<name>` and its context line, then a `KeyValue` of Tags, Size, Pulls and Last push ("{when} by {user}").
- **Empty** (`RepositoryOverviewEmpty`): `FileText` in a 48 px `--muted` tile, "No README yet", "Write what this repository is for, how to run it and what each tag means.", and for `canEdit` an outline **Upload .md** (`Upload`) and a primary **Write README**. Without `canEdit`, only the first two lines, and no drop. With it, a file held over the card shows the drop box with "Drop a .md file" (`RepositoryOverviewEmptyDrop`), and a dropped `.md` opens the editor with its text; any other file toasts "Use a .md file."
- **Editing** (`RepositoryOverviewEdit`): the card turns into the editor. A small `SegmentedControl` **Write** · **Preview**; Write is a `font-code` 13 px `textarea`, at least 360 px tall, growing with its text; Preview renders it as above. A toolbar row above it: **Add image** (`ImagePlus`, ghost), **Upload .md** (`Upload`, ghost). Footer: the hint about images from other sites when any are found, "Unsaved changes", **Cancel**, **Save** (primary; toast "README saved"), disabled with nothing changed or while an image uploads; a save with no text sends `DELETE`. Leaving with unsaved changes asks "Leave without saving?" / "Your changes to the README will be lost." / **Stay**, **Leave** (danger): on any link and on every button marked `data-leaves` (**Cancel**, the language button, both **Sign out**), and the browser's own prompt on closing or reloading the tab. The browser's Back button isn't caught.
- **Upload .md:** a hidden file input (`.md,.markdown,text/markdown`) reads the file with `File.text()` and replaces the editor's text; over 1,000,000 bytes toasts "That file is too big. A README can be up to 1 MB." and changes nothing. A `.md` or `.markdown` file dropped on the text area or pasted into it does the same, and images that come with it are ignored.
- **Images:** **Add image**, a drop on the text area (while a file is over it, the drop box covers the area: a dashed `--primary-line` outline on `--primary-soft` over `--surface`, with `Upload` and "Drop an image or a .md file") or a paste uploads each image with `POST /api/readme-images/{name}` and inserts `![{file name}](/api/readme-images/{id})` at the cursor, with `![Uploading {file name}…]()` while it uploads. Errors toast: `image_type` "Use a PNG, JPEG, GIF or WebP image.", `image_too_large` "That image is too big. Images can be up to 2 MB.", `image_quota` "This repository's README images are full (20 MB). Remove some first."
- **The hint:** under the editor, warning-tinted 12 px with `TriangleAlert`: "{count, plural, one {# image links} other {# images link}} to other sites and won't show. Add them with Add image." It counts image links that are neither `/api/readme-images/…` nor `data:`, relative links included.
- **API:** `GET` / `PUT` / `DELETE /api/readme/{name}`, `POST /api/readme-images/{name}`; images load from `GET /api/readme-images/{id}`.

### Repository › Tags · `Repository`

- **Header:** breadcrumb; name as h1; "{tags} tags · {size} · {pulls} pulls"; `CommandBox` with `docker pull <host>/<name>`.
- **Tabs:** full `SegmentedControl` Overview · Tags · Activity · Tag cleanup (short "Cleanup"; admins only), with **Tags** active.
- **Toolbar:** `SearchField` "Filter tags" (flex `0 1 260px`, at least 180 px), a **Platform** select ("All platforms", then each `os/arch` in the repository), a **Pushed by** select ("Anyone", each pusher, then "Unknown"), and a `ToggleGroup` **Newest** · **Tag** · **Pulls** · **Size**, at every width, as the canvas draws it. All belong to the page, not to Zustand: each repository opens unfiltered, on Newest, which is the API's order. Tag sorts by name, Pulls most first, Size largest first; artifact tags stay after image tags under every sort. A tag matches the Platform filter when any of its platforms does, and its expanded rows show only the matching ones.
- **Tags table** (min 980): Tag (`latest` as an action badge link, others mono 13 / 600 links) · ID (`CodePill`: 7 hex characters, click to copy; no "same as" line) · Runs on (`PlatformChip`s: `amd64` cyan, `arm64` violet, others outline) · Size · Pulls · Security (badges linking to the image, from the tag's `vulns`: "{n} critical" and "{n} high" for whichever is above 0; otherwise **Checks failed** in danger when a platform's last check failed, **Not checked yet** when one has never finished a check, or **No known issues**; a queued or running check changes nothing. The `2.1.4` row draws **Failed**) · Pushed ("{when}", then "by {user}" 12 px muted; the time alone when `pushedBy` is `null`) · actions. Artifact tags such as cosign signatures come after image tags: the tag in mono with a muted **Artifact** badge, and "—" under Runs on and Security (`RepositorySignature`).
- **Platform rows:** a tag with two or more platforms starts with a 28 px ghost chevron (`ChevronRight`, turning to `ChevronDown`, `aria-expanded`, label "Show platforms for {tag}"). Expanded, one row per platform sits under it on `--platform-row`, indented 34 px (12 px on phones): `PlatformChip` `linux/arm64` in the Tag column, its own ID, an empty Runs on, its size, an empty Pulls, its Security badges with Refresh, an empty Pushed, and a copy button for `docker pull --platform linux/arm64 <host>/<name>@<platform digest>`. `Repository` draws `2.3.0` expanded. On phones (`PhoneCardList`) the chevron stays before the tag, with "{count} platforms" in 12 px muted after it, and each opened platform is a card of its own on `--platform-row`, as `RepositoryPhone` draws it.
- **Refresh** (phase 10, drawn now): a ghost `icon-sm` `RefreshCw` beside each Security cell where `canCheck`, `aria-label` "Check {tag} again" (a platform row: "Check {platform} again"). Pressed, it shows the `Spinner` until the check finishes, and the badges keep the last result (`RepositoryChecking`).
- **Pushed:** "{when}" with "by {user}" below; a System account's name has the 14 px `Bot` icon before it; an approximate time keeps its `~` and the tooltip "First seen by the hub. Pushed before the hub could record it."
- **Copy tooltip:** the row's copy button has a `Tooltip` reading "Copy pull command"; after the click, "Copied. Run docker login {host} once first" for 2 s (`RepositoryCopyTip`). The header's `CommandBox` shows "Runs on {platform} only" or "Docker picks the platform for your machine" under it in 12 px muted.
- **Row actions:** copy pull command; `Trash` in danger opens the `RowMenu` with **Remove tag** and **Delete image**. The trash button shows when `canRemoveTag` or `canDeleteImage` is true, and the menu lists only what is allowed: **Remove tag** with `canRemoveTag`, **Delete image** with `canDeleteImage`. `RepositoryMember` draws a member's view: minh's `2.2.0` shares its image with thomas's `2.2.1`, so its menu holds only **Remove tag**, and the rows minh didn't push have no trash button.
- **Dialogs:** "Remove {tag}?" / "The image stays if another tag uses it." / **Cancel**, **Remove tag** (danger). "Delete this image?" / "These tags will be removed too:" with a badge per tag (`latest` in action colours) / **Cancel**, **Delete image and {n} tags** (danger).
- **States:** toasts "Removed {tag}" and "Image deleted". A `409 tags_changed` keeps Delete open with the tag list from its body and a warning alert "The list just changed. Check it again." above it (`RepositoryChanged`). Empty filter: "No tags match".
- **API:** `GET /api/repos/{name}`, `DELETE /api/tags/{name}?tag=`, `DELETE /api/images/{name}?digest=&expect=`.

### Repository › Activity · `RepositoryActivity`

- **Header and tabs:** as on Repository, with **Activity** active.
- **Filter panel:** `ResponsiveOptions` All · Pushes · Pulls · Deletes · Cleanup (phones: the "Show" select). No repository search, since the page is one repository.
- **Table** (min 760): Time · Action badge · Tag (mono 600; a link while the row's tagExists is true, muted plain text once it was deleted or cleaned up; a pull by digest shows its short ID, `3f2a9c1`, in muted mono) · By (members see "Hidden" on pulls, and admins the **Unexpected** badge, as on Activity) · Tool. **Show more** below. Empty: "Nothing matches these filters", or "No activity yet" with no filter set (`RepositoryActivityEmpty`).
- **API:** `GET /api/activity?repo=<name>&action=&before=`, answering `{items, next}` (50 rows a page); **Show more** sends `next` back as `before` and hides when it is `null`. The filter sets `action`: All empty, Pushes `push`, Pulls `pull`, Deletes `delete`, Cleanup `cleanup`.

### Repository › Tag cleanup · `RepositoryCleanup` (admins)

- **Header and tabs:** as on Repository, with **Tag cleanup** active, then "Old tags are removed every night at 02:30."
- **Rule card** (flex `1 1 420px`): "Rule for this repository" and a `ToggleGroup` **General** · **Custom**.
  - General: "Uses the rule for all repositories." and a read-only `KeyValue` of the general rule (keep, remove after, never remove, mode).
  - Custom: the general rule's fields, plus a Mode `ToggleGroup` **Preview only** · **On**.
- **Footer:** with nothing changed under General, an "Edit the general rule" link to Settings › Tag cleanup; otherwise "Unsaved changes", **Discard**, **Save** (toast "Saved"). Saving General deletes the repository's custom rule.
- **Removed tonight** card (flex `1 1 340px`): count badge; table Tag · Pushed · Rule, re-run on every edit; "Nothing to remove tonight" when empty.
- **API:** `GET /api/retention`, `PUT` / `DELETE /api/retention/{name}`, `POST /api/retention-preview/{name}`.

### Image · `Image`

- **Header:** breadcrumb; h1 `repo` + muted `:` + tag in mono 22 px; "also tagged" + action badges for other tags on the digest; "Pushed {time} by {user} · {pulls} pulls" from `pushedAt` (with `~` when `approximate`), `pushedBy` and `pullCount`, or "Pushed {time} · {pulls} pulls" when `pushedBy` is `null`; `CommandBox` (fit-content width) copying `docker pull --platform <os/arch> <host>/<name>@<platform digest>` for the platform selected below. The box shows the digest's first 7 hex characters, `@sha256:3f2a9c1…`, and the copy holds all 64, which Docker needs. Under the box, 12 px muted: "Runs on {platform} only".
- **Platform:** a `ToggleGroup` of `linux/amd64`, `linux/arm64`, then a muted "{count} attestations" badge when the image has build attestations; everything below follows the selected platform, and so does the header's pull command. Each reads `os/arch`, and the first in the API's order starts selected. Each button carries its platform's colour as a 8 px dot before the label (cyan `amd64`, violet `arm64`, `--border` for any other); the selected button's dot takes the button's text colour, since cyan wouldn't show on the cyan fill.
- **Details** card (flex `3 1 460px`), `KeyValue`: Start command, Runs as, Working folder, Ports, Environment and Labels (one `CodePill` per line). A value the image doesn't set reads "—"; the start command is written as `["java", "-jar", "/app/app.jar"]`. Pills wrap at every width (`whitespace-normal wrap-anywhere max-w-full`), so a long value never widens the card, and break at spaces, so `-Dspring.profiles.active=…` keeps its dash. A wrapped pill ends 8 px after its longest line, not at the card's edge. **Environment:** a variable whose name matches `/(PASS|SECRET|TOKEN|KEY|CREDENTIAL|AUTH|PRIVATE|CERT)/i` shows `NAME=••••••••` with a 28 px ghost `Eye` button ("Show value", then `EyeOff` "Hide value"); the row's term has a `CircleHelp` button ("About hidden values") with the tooltip "Hidden so it isn't read over your shoulder. Anyone who can pull this image can read it." and, when anything is hidden, a ghost **Show all** / **Hide all** after the list.
- **Platform** card (flex `2 1 300px`): Runs on (badge), Size (600, Inter), ID (`CodePill`), Created ("25 Oct 2026, 15:12" format).
- **Build steps** table (min 720): # (dropped on phones) · Step (mono, wraps at spaces, as Details does) · Size · Compression badge (`zstd` in `b-primary`, `gzip` in `b-muted`).
- **Security issues** card (phase 10, drawn on `Image`): header row with the title, the status line ("Checked {time} · security data from {date}", or Not checked yet, Waiting, Checking…, Checks failed · {reason} in danger) and outline **Check now** (owners and admins) that becomes "Checking soon". Then four severity chips (Critical, High, Medium, Low, each a `LevelPills` pill with its count; Critical and High start on), a **Has a fix** toggle and a `SearchField` "Filter by package". Table (min 900): chevron · Issue (mono link to `url`) · Level badge (Critical danger, High warning, Medium info, Low muted) · Package (mono) · Installed → Fixed ("No fix yet" muted) · Title (wraps). Sorted by level, then fix first, then package. A row opens (`ImageSecurityOpen`) to a `KeyValue` on `--row`: Description (the text, wrapping), Score ("{score} · {vector}" mono, or "—"), Published (date), Fix status ("Fixed in {version}", "Affected", "Won't be fixed", or the raw status), Found in (one mono line per path; "OS package" when `paths` is empty). **Check now** and **Try again** show to the image's owner and to admins; other members don't see them (`ImageMember`). Empty filter: "No issues at these levels"; a clean check: "No known issues" with `ShieldCheck`.
- **Other states:** never checked (`ImageNotChecked`, drawn with gzip build steps): the line reads "Not checked yet", the button **Check now**, and the pills and table are hidden. Failed (`ImageFailed`): the line reads "Checks failed · Took too long" in danger (the reason follows the check's error code: "Took too long", "Scanner wasn't running", "Couldn't read the image" or "Check stopped with an error"; each has its own frame: ImageFailed, ImageFailedScanner, ImageFailedPull and ImageFailedError), the button **Try again**, pills and table hidden.
- **API:** `GET /api/images/{name}?ref=`, `GET` and `POST /api/scans/{name}?digest=`. Each finding is one Security issues row; its `paths` show in the opened row, and `description`, `cvssScore`, `cvssVector`, `publishedAt` and `fixStatus` with them; all stay in the type and the fixtures, which the contract check compares with hub-api's. A platform that was never checked answers `200` with `status: "none"` and draws `ImageNotChecked`; only an unknown repository or digest gets `404` (Page not found). While `status` is `queued` or `running`, the line and button read **Checking soon**.

### Activity · `Activity`

- **Filter panel:** `ResponsiveOptions` All · Pushes · Pulls · Deletes · Cleanup (phones: the "Show" select) and `SearchField` "Filter by repository".
- **Table** (min 820): Time (muted, no wrap) · Action badge (Pushed `b-primary`, Pulled `b-muted`, Deleted `b-danger`, Cleaned up `b-warning`) · Image (mono link 600; a row with no tag, a pull by digest or a deleted image, shows `repo@3f2a9c1`, linking to `/-/images/<digest>` while its `tagExists` is true and in plain muted mono after that) · By (a System account with the `Bot` icon) · Tool (13 px muted).
- **By column:** members see "Hidden" (muted italic, tooltip "Only admins can see who pulled") on pulls; cleanup rows say "Automatic" in muted.
- **Unexpected** (`ActivityUnexpected`, admins only): a hub-bot pull the hub didn't make shows `hub-bot` with a warning **Unexpected** badge (`TriangleAlert`). Its tooltip gives the reason from `unexpected`: "Came from outside the hub" (`address`), "Made by a tool the hub doesn't use" (`client`), "A request the hub never makes" (`request`) or "No security check was running" (`timing`).
- **Tool column:** from each row's `client`: the tool's `label`, "Thomas' Hub" for `hub`, "General rule" or "Custom rule" for `rule`.
- **Paging:** centred outline **Show more**. Empty: "Nothing matches these filters", or "No activity yet" with no filter set (`ActivityEmpty`).
- **API:** `GET /api/activity?q=&action=&before=`, answering `{items, next}` (50 rows a page). The search sets `q` (any part of a repository name), the filter sets `action` (All empty, Pushes `push`, Pulls `pull`, Deletes `delete`, Cleanup `cleanup`), and **Show more** sends `next` back as `before`, hiding when it is `null`.

### Users · `Accounts`

- **Header:** "Users"; a 36 px outline **Refresh** icon button and a primary **Add user**.
- **Table** (min 760): Username (600, plus a `b-outline` "You" badge) · Role (Admin `b-primary`, Member `b-outline`, System `b-muted`) · Passkeys · Images · Last sign-in (muted; "Never") · actions. Passkeys and Images are right-aligned and inset 40. Widths: Username 30%, Role 20%, Passkeys 14%, Images 11%, Last sign-in 24%, actions 1%. Admins first, then members by name, then `hub-bot`; no paging. Between 768 and 1279 px, Images and Last sign-in hide (`AccountsTablet`).
- **From phase 8, two cards.** **People** holds this table with a **Two-step** column after Passkeys (On `b-success`, Off `b-outline`, Required `b-warning` for an admin who hasn't set it up) and, for admins on another person's row, a `ShieldOff` **Reset two-step sign-in** action before reset (tooltip "Remove their authenticator app and recovery codes"). It opens `AccountsResetTwoStep`: "Reset {username}'s two-step sign-in?" / "They'll be signed out and can set it up again at their next sign-in." / checkbox "Also remove their passkeys", on / **Cancel**, **Reset** (primary); toast "Two-step sign-in reset".
- **System accounts card** (drawn on `Accounts`), below People: header "System accounts", the line "Accounts for CI and other machines. They push and pull with a secret and can't sign in to the hub.", and a primary **Add system account** (`Bot`) at the card header's right. Table (min 760): Name (`Bot` 16 px + mono 600; `hub-bot` with a `b-muted` "Built in" badge) · Scopes (mono `b-outline` chips "aibox/* · push"; hub-bot: "Used by the hub itself" muted) · Last used (relative, or "Never") · Created by · actions: `Pencil` Edit scopes, `RotateCcwKey` Rotate secret, `Trash` Remove (danger); hub-bot's are disabled with the tooltip "Used by the hub itself". On phones both cards are card lists, each with its button in its own header.
- **Add system account** (`AccountsSystemAdd`, 520 px `Dialog`): Name (mono, the username rules, live validation, "That name is taken" for a person or a System account), Description (optional, 120 characters), then **Scopes**: rows of a mono pattern input ("aibox/*", hint "Use * to match anything") and a `ToggleGroup` **Pull** · **Push**, a ghost `X` per row, and **Add scope**. **Add** (primary) is enabled with a valid name and at least one complete row. It ends on the secret step (`AccountsSystemSecret`): "{name}'s secret", the warning "You won't see this again. Copy it into your CI settings now.", the `thub_sys_…` secret in a read-only `CommandBox`, a copyable `docker login <host> -u {name}`, checkbox "I've copied it", **Done** enabled once ticked; Escape, outside clicks and the close button off, as the password step.
- **Edit scopes** (`AccountsSystemEdit`): the same dialog titled "Edit {name}" without the Name field, **Save** (toast "Saved"). **Rotate secret** asks "Make a new secret for {name}?" / "The old secret stops working right away. Update your CI settings with the new one." / **Cancel**, **Make new secret**, then shows the secret step. **Remove** asks "Remove {name}?" / "Anything using its secret stops working right away. Its images stay." / **Remove** (danger).
- **Loading and errors:** 3 skeleton rows while loading; a failed load shows the destructive alert "Something went wrong. Try again." with an outline **Try again** (`AccountsLoading`, `AccountsFailed`).
- **Row actions:** `KeyRound` reset and `Trash` remove (danger; the prototype's `Trash2`, see Icons), disabled with tooltips exactly as the design doc's Users screen table says; an enabled reset's tooltip is "Sign {username} out and give them a new password".
- **Dialogs:** Add user (mono username field, live validation, note box on `--muted`) → password step. Reset (the passkey checkbox appears only when they have passkeys, on by default) → password step. Remove (**Remove**, danger). Password step: warning alert, password `CommandBox`, "Sign in to Docker" `CommandBox`, "I've copied the password" checkbox, **Done** disabled until ticked; focus starts on the copy button; Escape, outside clicks and a close button are all off.
- **States:** toasts "Added {username}", "Password reset", "Removed {username}". The password never leaves the dialog's state.
- **API:** `GET` / `POST /api/accounts`, `POST /api/accounts/{username}/password`, `DELETE /api/accounts/{username}`. From phase 8: `POST /api/accounts/{username}/mfa-reset`, `POST` / `PUT` / `DELETE /api/system-accounts/{username}` and `POST /api/system-accounts/{username}/secret`; the reset dialog adds "Also remove their access tokens", on by default.

### Settings › Account · `MyAccount`

- **Header:** "Settings"; full `SegmentedControl` Account · Tag cleanup ("Cleanup") · Security checks ("Security"), the last two for admins only. Content column max 720 px, gap 20. `settings/layout.tsx` draws the header above all three Settings pages. From phase 8: Account · Sign-in · Access tokens ("Tokens") · Tag cleanup · Security checks, so five on wide screens and five icon segments with short labels on phones.
- **Account card:** 40 px round initial on the fill; username 15 / 600; "You can delete any image" or "You can delete images you pushed"; role badge at the right. Then "Sign in to Docker" (13 / 500) and a `CommandBox` with `docker login <host> -u {username}`.
- **Change password card:** hint "Other devices will be signed out. Use the new password with Docker too."; Current password; then New password ("12–72 characters, no accents"; a character outside printable ASCII, or a 73rd character, turns the hint and the field border danger) and Confirm new password side by side (`minmax(220px, 1fr)`). A mismatch turns the field border danger and shows "Passwords don't match". **Change password** stays disabled until all three are valid; a wrong current password shows "Current password is wrong" under it (`MyAccountWrongPassword`).
- **Passkeys card:** hint, outline **Add passkey**, then rows on `--row` (radius 12, padding 12 × 14): 36 px key tile on `--primary-soft`, name 600 + success badge when backed up: "Synced with {provider}" from the passkey's `provider`, or "Synced" when it is `null`, "Added {date} · last used {time}", or "Added {date} · never used" before its first sign-in, then the rename (`Pencil`) and remove (`Trash`) icon buttons side by side, which wrap together on a phone. Empty: "No passkeys yet". Nothing shows below the header until the list arrives. From phase 8 this card moves, as it is, to Settings › Sign-in.
- **Add flow:** **Add passkey** opens the browser's passkey prompt (`startRegistration`) at once if you entered your password in the last 5 minutes. Otherwise the API answers `403 password_required`, and "Enter your password" / "Confirm it's you before adding a passkey." / **Continue** comes first: it sends `POST /api/auth/confirm`, and a wrong password shows "Current password is wrong" under the field (`MyAccountConfirmWrong`). After the prompt, `/register` answers `{id, nickname}` and "Name this passkey" opens (success icon, Name pre-filled with that nickname, **Save**). **Save** sends `PATCH /api/auth/passkeys/{id}`; closing the step keeps the suggested name.
- **Rename flow:** a row's rename button opens the same dialog as "Rename passkey", with no success icon and Name pre-filled with the current name. It needs no password. **Save** sends `PATCH /api/auth/passkeys/{id}` and toasts "Passkey renamed"; closing it keeps the old name.
- **States:** toasts "Password changed", "Passkey added", "Passkey renamed", "Passkey removed", "Passkey wasn't added". "Passkey added" shows as soon as hub-api stores the passkey, before the name step; "Passkey wasn't added" follows a cancelled or refused prompt or `passkey_failed`. Remove asks "Remove this passkey?" / "You won't be able to sign in with it anymore." A failed **Save** in the name step or Rename toasts its error and keeps the dialog open, so **Save** can be pressed again.
- **API:** `GET /api/auth/me`, `POST /api/auth/password`, `POST /api/auth/confirm`, `POST /api/auth/passkey/register/options` and `/register`, `GET /api/auth/passkeys`, `PATCH /api/auth/passkeys/{id}`, `DELETE /api/auth/passkeys/{id}`. Change password sends `{currentPassword, newPassword}`. The fifth wrong password in one session, here or in "Enter your password", ends that session: its `401` opens Sign in with "You've been signed out. Sign in again."

### Settings › Sign-in · `MySecurity` (phase 8)

- **Header:** as Account, with **Sign-in** active. Content column max 720 px, gap 20.
- **Summary card:** `ShieldCheck` (on, success) or `ShieldAlert` (off, warning) 20 px; "Two-step sign-in is on" / "Two-step sign-in is off"; the line "After your password, the hub asks for a code from your authenticator app or a passkey." For a member with it on, an outline **Turn off** at the right ("Turn off two-step sign-in?" / "Your password alone will open the hub and work with docker login again." / **Turn off**, danger). For an admin, "Required for admins" in 12 px muted instead.
- **Passkeys card:** Account's card, unchanged.
- **Authenticator app card:** `Smartphone` tile; "Not set up" with a primary **Set up**, or "Set up {date}" with an outline **Remove** ("Remove the authenticator app?"; refused with `mfa_required` for an admin's last factor, toast "Admins need two-step sign-in. Add a passkey first.").
- **Set up** (`MySecurityTotp`, 480 px `Dialog`): step 1 "Scan this code with your authenticator app" with a 184 px QR code drawn in the browser from `uri`, "Can't scan it? Enter this key:" and the secret in a `CommandBox` grouped by 4; step 2 a 6-digit field "Enter the code it shows" and **Turn on**. A wrong code: "That code didn't work" under the field.
- **Recovery codes card:** "{count} of 10 left" (warning badge and the alert "You have only {count} recovery codes left. Make new ones." at 3 or fewer, `MySecurityLow`) and an outline **Generate new codes** ("Make new recovery codes?" / "Your old codes will stop working." / **Make new codes**).
- **Codes step** (`MySecurityCodes`): after the first setup, or new codes: "Save your recovery codes", "Each code works once. Keep them somewhere safe, away from this device.", the 10 codes in a two-column mono grid on `--code-bg`, **Copy** and **Download .txt** (outline), checkbox "I've saved them", **Done** once ticked; Escape, outside clicks and the close button off. The codes live only in the dialog's state.
- **Password first:** every change asks "Enter your password" first when it is older than 5 minutes, as **Add passkey** does.
- **API:** `GET /api/auth/mfa` (`['mfa']`), `POST /api/auth/mfa/totp/setup` and `/enable`, `DELETE /api/auth/mfa/totp`, `POST /api/auth/mfa/recovery-codes`, `DELETE /api/auth/mfa`, plus Account's passkey and confirm calls.

### Settings › Access tokens · `MyTokens` (phase 8)

- **Header:** as Account, with **Access tokens** active; then "Use a token as your password with docker login. Each one works until it expires or you revoke it." and a primary **New token** (`Plus`) at the right.
- **Alert:** with two-step sign-in on, the info alert "Your password no longer works with docker login. Use a token instead."
- **Table** in a card (min 720): Name (600) · Access (`b-primary` "Read" or "Read and write") · Created (relative) · Expires (relative, "Never", a `b-warning` **Expires soon** within 7 days, a `b-danger` **Expired** after; expired rows at 0.6 opacity) · Last used (relative with the address in its tooltip, or "Never") · `Trash` Revoke (danger). Widths: Name 28%, Access 16%, Created 16%, Expires 18%, Last used 21%, actions 1%. Newest first. Phones: card list.
- **States:** 3 skeleton rows; the failed alert with **Try again**; empty (`MyTokensEmpty`): "No tokens yet" with the header's line and **New token**. `MyTokensExpired` draws an expiring and an expired row.
- **New token** (`MyTokensNew`, 480 px `Dialog`): Name ("Workstation", "Jetson Orin"; 1–64 characters; "You already have a token with this name"), Access as two radio cards **Read** ("Pull images") and **Read and write** ("Pull and push images", default), Expires select 30 days · 90 days (default) · 365 days · No expiry, with the warning line "A token with no expiry works until you revoke it." for No expiry. **Create** (primary). A `403 password_required` shows "Enter your password" first.
- **Token step** (`MyTokensCreated`): "{name} is ready", the warning "You won't see this token again. Copy it now.", the token in a `CommandBox`, "Sign in to Docker" with a `CommandBox` `docker login <host> -u {username}` and "Paste the token when Docker asks for a password.", checkbox "I've copied the token", **Done** once ticked; Escape, outside clicks and the close button off. The token lives only in the dialog's state.
- **Revoke** (`MyTokensRevoke`): "Revoke {name}?" / "Anything signed in with this token stops working right away." / **Cancel**, **Revoke** (danger); toast "Token revoked".
- **API:** `GET` / `POST /api/tokens` (`['tokens']`), `DELETE /api/tokens/{id}`.

### Settings › Tag cleanup · `Retention`

- **Header:** as Account, then "Old tags are removed every night at 02:30."
- **Rule card** (flex `1 1 420px`): "Rule for all repositories" and a Mode `ToggleGroup` **Preview only** · **On**. Fields: "Always keep the newest" \[96 px number\] "tags"; "Remove the rest after" \[number\] "days"; "Never remove" as `PatternChips` with "Add a name, e.g. release-\*" and "Use \* to match anything". Footer: "Unsaved changes", **Discard**, **Save**, the buttons disabled when nothing changed.
- **Removed tonight** card (flex `1 1 380px`, polite live region): count badge ("{n} tags" warning, success at 0); table Repository · Tag · Pushed (`~` and tooltip "Approximate time" when approximate) · Rule (General `b-primary`, Custom `b-muted`). Empty: "Nothing to remove tonight". Re-runs on every edit.
- **Custom rules** card: **Add custom rule**; table Repository · Keep · Remove after · Never remove (code pills) · Mode badge (On success, Preview only muted) · **Edit** and **Use general rule** (danger). Empty: "No custom rules".
- **Custom rule dialog** (480 px): **Add custom rule** opens it titled "Add custom rule" with a Repository select of repositories without a custom rule; **Edit** opens it titled "Rule for {repo}" without the select. Fields as the general rule plus a Mode `ToggleGroup`, then a muted strip "Removed tonight" with the count badge. **Cancel**, **Save** (toast "Saved").
- **Use general rule** asks "Use the general rule for {repo}?" / "Its custom rule will be deleted." / **Cancel**, **Use general rule** (danger), then toasts "Saved".
- **Turn on dialog:** "Turn on tag cleanup?" / "Tonight's run will remove {count} tags." with a muted mono badge per `repo:tag` / **Not now**, **Turn on**. Toasts "Tag cleanup is on", "Back to preview only", "Saved".
- **API:** `GET /api/retention`, `PUT` / `DELETE /api/retention/{name}` (`_default` for the general rule), `POST /api/retention-preview/{name}`.

### Settings › Security checks · `Scanner`

- **Header:** as Account, then "New images are checked after each push, and every image is checked again each night."
- **Status tiles** (`minmax(210px, 1fr)`): Scanner (**Running** success, or **Not running** danger with Security data "—" and every check waiting: `ScannerDown`), Security data ("Updated {time}", 600), Checked ("{checked} of {total} images" in Inter 700 20 px, plus a `Meter`).
- **Queue** table (min 640): Image (mono 600) · Runs on `PlatformChip` · Reason ("New push", "Nightly check", "Asked by {user}") · Status (`Spinner` + "Checking…" in `--primary-text`, or a "Waiting" muted badge). Empty: "Nothing waiting" (`ScannerIdle`).
- **Recent checks** table (min 760): Image link · Runs on · Result badges (counts, **No known issues**, or **Checks failed** with a 12 px danger line giving the reason, as on Image (such as "Took too long")) · Took · Finished · **Try again** on failed rows, which toasts "Added to the queue".
- **API:** `GET /api/scans` (admins): `{scanner, dbUpdatedAt, images: {checked, total}, queue, recent}`; **Try again** sends `POST /api/scans/{name}?digest=`.

### Only admins and Page not found · `Notice`

- **Layout:** the normal shell (for Only admins, the member view without **Users**) and a centred card, max 440 px, padding 32 × 24, gap 16.
- **Content:** a 48 px `--muted` tile holding `Lock` (Only admins) or `SearchX` (Page not found) in muted colour; title 18 / 600, "Only admins can see this page" or "Page not found"; primary **Go to Overview**.
- **When:** a member opens an admin route, or a page load gets `403 not_admin`; any unknown route, or a repository or tag that no longer exists (`NotFound`).

## Data, errors and copy

**Server data (TanStack Query 5)**

| Query key | Endpoint | Refresh |
| --- | --- | --- |
| `['me']` | `GET /api/auth/me` | On focus; drives role badge, nav, who sees **Check now**, and the host in every command (`registryHost`) |
| `['health']` | `GET /api/system/health` | Every 30 s on every signed-in page; drives the top bar's dot, time and Offline state |
| `['overview']` | `GET /api/overview` | Every 30 s while visible, and **Refresh** |
| `['repos', q, sort]` | `GET /api/repos` | Infinite query on `page` (**Show more**), ending once `page × 20 ≥ total`; on focus; search debounced 250 ms |
| `['repo', name]` | `GET /api/repos/{name}` | On focus; invalidated after any delete |
| `['image', name, ref]` | `GET /api/images/{name}` | On focus |
| `['readme', name]` | `GET /api/readme/{name}` | On focus; set from the `PUT`'s text after a save |
| `['scan', name, digest]` | `GET /api/scans/{name}` | Polls every 5 s while `status` is `queued` or `running`; `none` means never checked, not a missing image |
| `['activity', filters]` | `GET /api/activity` | Infinite query: each page's `next` goes back as `before` (**Show more**), and `null` ends it |
| `['accounts']` | `GET /api/accounts` | On focus, **Refresh**, and after add, reset or remove |
| `['passkeys']` | `GET /api/auth/passkeys` | After add, rename or remove |
| `['mfa']` | `GET /api/auth/mfa` (phase 8) | After any Sign-in change; drives the Recovery codes count |
| `['tokens']` | `GET /api/tokens` (phase 8) | On focus and after create or revoke |
| `['retention']`, `['retention-preview', scope, rule]` | `GET /api/retention`, `POST /api/retention-preview/{name}` | Preview re-runs 300 ms after each edit |
| `['scans']` | `GET /api/scans` | Every 5 s while the Security checks page is open |

- A delete invalidates `repo`, `repos`, `overview` and `activity`.
- **Generated passwords, access tokens, System account secrets, recovery codes and authenticator secrets never enter the query cache.** Call `api()` directly from the dialog for add and reset (or `useMutation` with `gcTime: 0`, reset on close), keep the result in component state, and clear it when the dialog closes.

**Errors.** `lib/api.ts` throws `ApiError {status, code, message, data}`, `data` being the parsed JSON body (the `409 tags_changed`'s current `tags`), or `NetworkError`. It reads `code` only from a JSON body: Caddy and Cloudflare answer their own limits and blocks with pages of their own, so those are told apart by status: an error with no JSON body has an empty `code` and `message`, except a `429`, whose `code` is `rate_limited`. The UI shows copy-tab strings by `code`, never the API's English message. `lib/errors.ts` maps a thrown error to its `error.*` key for the toasts and alerts below; a code that a form shows under its own field is read by that form:

| API result | Shown as |
| --- | --- |
| `401` anywhere but sign-in (`not_signed_in`) | A full page load of `/[locale]/login?signedOut`, which shows the warning alert "You've been signed out. Sign in again." (`LoginSignedOut`) |
| `401` / `429` on sign-in | The sign-in alerts |
| `not_admin`, `protected_account` | Toast "You don't have permission to do this" |
| `not_owner` | After a delete, toast "You can only delete images you pushed"; after a README save, an image upload or **Check now**, toast "You don't have permission to do this" |
| `tags_changed` (`409`) | Delete dialog stays open with the `409`'s tags and "The list just changed. Check it again." above them |
| `wrong_password` (`403`) | "Current password is wrong" under the password field |
| `password_invalid` (`400`) | "12–72 characters, no accents" under New password, in the danger colour (the button already waits for a valid password, so only a bypassed form sees it) |
| `password_required` (`403`) | Opens "Enter your password" before the passkey prompt |
| `passkey_failed` (`401` on Sign in, `400` on Add passkey) | On Sign in, the alert "Couldn't sign in with your passkey" (`LoginPasskeyFailed`); on Account, toast "Passkey wasn't added" |
| `not_found` (`404`) | The Page not found screen: the page calls Next's `notFound()` when its read fails with `not_found`. Queries never retry a `not_found` |
| `registry_unavailable` (`503`) | Toast "The registry is busy. Try again in a moment." |
| `rate_limited` | Toast "Too many requests. Wait a minute." |
| `429` with no JSON body: Cloudflare's rate-limiting rule (error `1015`) or Caddy's limit | Treated as `rate_limited` |
| `403` with no JSON body: Cloudflare blocking the address (error `1006` after a fail2ban ban, `1020` for another edge rule) | On sign-in, the blocked alert "Too many wrong passwords from your network. Try again in an hour."; elsewhere "Something went wrong. Try again." The ban covers the whole site, so the next page load shows Cloudflare's own block page |
| `username_taken`, `invalid_username` | Under the Add user field, or the Add system account field |
| `system_account` (`403`) | On Sign in, the alert "System accounts can't sign in to the hub" (`LoginSystemAccount`) |
| `readme_too_large` (`400`) | Toast "The README is too long. It can be up to 1 MB." |
| `image_type`, `image_too_large` (`400`), `image_quota` (`409`) | The README editor's toasts (Repository › Overview) |
| `mfa_failed` (`401` on Sign in, `400` in setup) | "That code didn't work. Try again." on Sign in; "That code didn't work" under the setup field |
| `mfa_setup_required` (`403`) | The shell sends the page to Settings › Sign-in with the setup alert (`TwoStepRequired`) |
| `mfa_required` (`403`) | Toast "Admins need two-step sign-in. Add a passkey first." |
| `token_name_invalid`, `token_name_taken`, `scope_invalid` (`400`) | Under the New token Name field, or under the scope rows |
| `stale: true` on a read | Warning alert "Showing data from {time}" above the page content |
| Network failure | "Can't connect. Check your internet and try again." |
| Anything else | "Something went wrong. Try again." |

**Copy**

- `messages/en.json` and `vi.json` are generated from the design doc's **UI copy · EN ↔ VI** tab, with the same keys (`nav.users`, `repo.deleteImage.confirm`, `settings.cleanup.short`…), nested at each dot. `yarn messages` writes both files from the copy tab; they are never edited by hand. The parity test fails on any key missing from either file.
- **Plurals:** English strings that hold a number are ICU plural messages, as the copy tab writes them (`{count, plural, one {# tag} other {# tags}}`), and next-intl picks the form. Vietnamese keeps one form.
- **Screen-reader labels:** every `aria-label` and hidden column header comes from the copy tab's Screen-reader labels keys, or from a visible string's key, so screen readers hear Vietnamese too.
- A string drawn in the prototype but missing from the copy tab goes into the copy tab first, then into the JSON files.
- **Times.** Every time shows in the hub's time zone, `Asia/Ho_Chi_Minh`, set as next-intl's `timeZone` in `i18n/request.ts`. The copy's schedules ("every night at 02:30") are in that zone, and without it hub-web's container would render UTC on the server. `lib/format.ts` formats every time with next-intl's `createFormatter`: with the locale `en-GB` for English, because plain `en` writes US order ("Oct 25, 2026"), and `vi` for Vietnamese. One exception is "today" and "yesterday". next-intl 4's `format.relativeTime` formats with `numeric: "always"` for every unit but seconds, so it writes "1 day ago" and "0 days ago", never "yesterday" or "today". Wherever a form below reads "today" or "yesterday", `lib/format.ts` takes the whole-day difference in `Asia/Ho_Chi_Minh` and formats it with `new Intl.RelativeTimeFormat(locale, { numeric: "auto" })`; everything else goes through next-intl. The forms, as drawn:
  - **Relative**, in tables, "Pushed {time}", "Updated {time}" and Last sign-in: "3 hours ago", "yesterday", "2 months ago", with the exact time in a tooltip. Under a minute it reads "just now" (`time.justNow`), which Intl doesn't write. Approximate push times get a leading `~`.
  - **In days**, for a passkey's "last used {time}": "today", "yesterday", "2 days ago" (`unit: "day"`). Its "Added {date}" reads "today" on the day it was added, then the date, "12 Oct 2026".
  - **Finished**, on Security checks: relative under 3 hours ("2 hours ago"), then the time and its day ("04:12 today", "23:40 yesterday"), then the date and time.
  - **Date and time**, on Image › Created and in tooltips: "25 Oct 2026, 15:12" (`day: "numeric", month: "short", year: "numeric", hour: "2-digit", minute: "2-digit", hourCycle: "h23"`).
  - **Clock**, in "Showing data from {time}": the time alone, "03:00", when the data is from today, and the date and time before that.
  - **Schedule**, for Storage cleanup's Last run and Next run: "Sun 4 Oct, 03:00" (the same options with `weekday: "short"` and no `year`).
  - **Took**, on Security checks: "48 s" under a minute, then whole minutes, "10 min" (`time.seconds`, `time.minutes`).
  - Vietnamese takes the same options: `vi` writes "15:12 25 thg 10, 2026" and "10 phút". Intl capitalises the relative words "Hôm qua" and "Hôm nay"; inside a sentence they are lower-cased.
  - `lib/format.test.ts` pins every string above in both languages, against the screenshot tests' `FIXTURE_NOW`: 26 Oct 2026, 16:30 in `Asia/Ho_Chi_Minh` (`2026-10-26T16:30:00+07:00`).
  - **Which form when.** Relative reads "just now" under a minute; next-intl's relative time under 24 hours and from 7 days on ("3 hours ago", "2 weeks ago"); and between them the whole-day difference ("yesterday", "2 days ago"). Finished shows the time and its day when the check ended today or yesterday, and the date and time before that. Took rounds to the nearest second or minute. Sizes run from kB to TB and move up a unit at 1,000. In Vietnamese, Intl writes two days ago as "hôm kia" and decimals with a comma ("3,4 MB").
- **Sizes:** decimal units (MB, GB) with one decimal under 10.
- **IDs:** the first 7 hex characters with no prefix (`3f2a9c1`), as GitHub shows commits; the full `sha256:…` in the tooltip and in the copy action. `shortDigest` in `lib/format.ts` writes it.
- **Hosts:** the host in every command (pull, push, `docker login`) is `registryHost` from `['me']`; hub-web has no settings of its own.

## Build order

Nine front-end phases inside the design doc's delivery phases 4–11; the design phase is in brackets. Each ends with a check, and the next starts only when it passes. Until the back end has an endpoint, a phase runs against fixture data that copies the prototype's sample data, served by MSW; a contract test on every commit checks each fixture against the `contract/<route>.json` files hub-api's route tests save, field names and JSON types both ways (back-end tab, Testing; G22). From design phase 4 on, each design phase also ships a hub-web pre-release tag to the host (runbook Part 4).

1. **Scaffold and kit** (design phase 4). Create the app as Stack and project setup says, `globals.css` tokens, fonts, providers, i18n with the copy-tab keys, every shared component, and hub-web's Dockerfile and .dockerignore (back-end tab). Add a dev-only `/[locale]/kit` page showing each component in light and dark. *Check:* each kit component matches its prototype class side by side in both themes, and the error toasts match `Messages`.
2. **Shell and Sign in** (4). Sidebar, top bar with the theme menu, phone sheet, `proxy.ts`, `ThemeProvider`, password sign-in, `Notice` and `NotFound`. *Check:* `Login*`, `ThemeMenu*`, `Notice*` and `NotFound*` match; the sheet opens and closes at 390 px; a wrong password shows the alert; with **System** chosen, switching the device (or DevTools' `prefers-color-scheme` emulation) between light and dark switches the page without a reload; a reload in each of the three choices shows no flash of the other theme, and the console shows no CSP violation.
3. **Overview and Repositories** (4). Includes `MainOffline` and `RepositoriesMore`. *Check:* `Main*` and `Repositories*` frames match with fixture data; then the same pages read live data through the tunnel, and the Acceptance checks below pass for both pages in light, dark and Vietnamese.
4. **Repository and Image, read only** (5). Tags table, image details, build steps, copy actions. *Check:* every copied command runs as pasted; `Repository*` and `Image*` frames match.
5. **Users and Settings › Account** (6). Users page and dialogs, password change, passkey enroll and sign-in, the passkey button on Sign in. *Check:* `Accounts*` and `MyAccount*` match; the design doc's phase 6 check passes (Windows Hello, Google Password Manager, Samsung Pass).
6. **Deletes, fixes and Activity** (7), in three parts: the row menu and deletes (done on Day 21); then the 10 Dec fixes and the README (`RepositoryOverview*`, short IDs, platform rows, `PlatformChip`, the copy tooltip, "Checks failed", the Tags filters and sorts, Image's wrapped and masked environment, `LoginSystemAccount`, and the `/-/tags` route with every link to it); then Activity. Row menu, both delete dialogs, the `409` path, Activity and Repository › Activity with **Show more**, the `/-/images/<digest>` route, the Unexpected badge, the Storage cleanup card. *Check:* `Activity*`, `ActivityUnexpected*`, `RepositoryActivity*`, `RepositoryChanged*` and `RepositoryMember*` match; a member gets "You can only delete images you pushed" on your image, and sees only Remove tag on a tag they pushed to an image someone else also tagged; a hub-bot pull from your workstation shows as Unexpected. The fixes add to the check: `RepositoryOverview*`, `RepositoryOverviewEmpty*`, `RepositoryOverviewEdit*`, `RepositoryCopyTip*`, `Repository*` (with platform rows), `Image*` and `LoginSystemAccount*` match; an SVG upload is refused with its toast; a copied `--platform` pull command runs as pasted.
7. **Two-step sign-in, access tokens and System accounts** (8). Sign in's second step and `TwoStepRequired`, Settings › Sign-in with the authenticator app, recovery codes and the moved Passkeys card, Settings › Access tokens, Users' People and System accounts cards with their dialogs. *Check:* `LoginTwoStep*`, `LoginTwoStepPasskey*`, `LoginRecovery*`, `LoginTwoStepFailed*`, `TwoStepRequired*`, `MySecurity*`, `MyTokens*`, `Accounts*` (with the System accounts card), `AccountsSystemAdd*`, `AccountsSystemSecret*`, `AccountsSystemEdit*` and `AccountsResetTwoStep*` match; the design doc's phase 8 check passes; a token and a System account secret are never in the query cache, a toast, the URL or browser storage.
8. **Tag cleanup** (9). General rule, live preview, custom rules and the custom rule dialog, Repository › Tag cleanup, Turn on dialog. *Check:* `Retention*` and `RepositoryCleanup*` match; the preview lists exactly what the design doc's phase 9 check expects.
9. **Security checks and hardening** (10–11). Security issues on Image with `Image`'s card and `ImageSecurityOpen`, `ImageNotChecked` and `ImageFailed`, Refresh in the Tags table (`RepositoryChecking`), Security checks page, nonce CSP (the theme's pre-paint script included), accessibility and Vietnamese passes, base image pinned by digest for `1.0.0`. *Check:* `Scanner*`, `ImageNotChecked*`, `ImageFailed*` and `ImageMember*` match; a member sees **Check now** only on images they pushed, and an admin on every image; the Acceptance section below passes in full.

A name ending in `*` means that frame's `Dark`, `Phone` and `PhoneDark` versions too, and the state frames named after it: `Login*` takes `LoginWrongPassword*`, `LoginRateLimited*`, `LoginPasskeyFailed*`, `LoginBlocked*` and `LoginSignedOut*`; `Repositories*` takes `RepositoriesEmpty*` and `RepositoriesMore*`; `Accounts*` and `MyAccount*` their loading, failed, 1024 px and wrong-password frames; `Activity*` and `RepositoryActivity*` their empty frames; `Scanner*` takes `ScannerIdle*` and `ScannerDown*`; `ImageFailed*` takes `ImageFailedScanner*`, `ImageFailedPull*` and `ImageFailedError*`. In step 3, `Main*` means the Main frames and `MainOffline*`; `MainDryRun*` and `MainCleanupFailed*` belong to step 6, when the Storage cleanup card gets its data. In step 4, `Repository*` means the Tags frames and `RepositorySignature*`; `RepositoryChanged*` and `RepositoryMember*` belong to step 6, and `ThemeMenu*` to step 2. The 10 Dec frames follow the same rule: `RepositoryOverview*` takes `RepositoryOverviewEmpty*` and `RepositoryOverviewEdit*`; `Login*` also takes `LoginSystemAccount*` and the two-step frames; `MySecurity*` takes `MySecurityTotp*`, `MySecurityCodes*` and `MySecurityLow*`; `MyTokens*` takes `MyTokensEmpty*`, `MyTokensNew*`, `MyTokensCreated*`, `MyTokensRevoke*` and `MyTokensExpired*`; `Accounts*` also takes `AccountsSystemAdd*`, `AccountsSystemSecret*`, `AccountsSystemEdit*` and `AccountsResetTwoStep*`; `Image*` takes `ImageSecurityOpen*`; `RepositoryOverviewEmpty` has a member's frame, `RepositoryOverviewEmptyMember`, and `RepositoryCopyTip*` a `RepositoryCopyTipCopied` frame (light and dark).

## Acceptance

A screen is done when it passes all of these against every prototype frame drawn for it (light, dark, phone, phone dark, and any state frames).

- [ ] **Screenshot parity.** Playwright renders the screen with the prototype's sample data at the frame's size: 1280 × frame height on desktop, 390 wide on phones. It is compared with a PNG of the matching canvas frame, exported from the canvas at the frame's size and kept in hub-web/tests/visual/baseline/ under the frame's name (RepositoryChangedPhoneDark.png); a frame changed on the canvas is exported again in the same commit as the code change; differences above 1% of pixels, after anti-aliasing tolerance, are reviewed by eye and fixed. The prototype's times are fixed text ("3 hours ago"), so the fixtures store each time as an offset from one `FIXTURE_NOW`, and every screenshot test first freezes the browser clock there with `page.clock.setFixedTime(FIXTURE_NOW)`.
- [ ] **Token check.** For the page background, a card, the primary button, the active nav item, a badge of each variant and the focus ring, `getComputedStyle` returns the token values in the Design tokens table (the cyan brand tokens as their `oklch()` values).
- [ ] **Copy check.** Every visible string matches its copy-tab entry in both languages; no string is hard-coded.
- [ ] **States.** Every dialog, toast, empty state, error alert and disabled-with-tooltip control drawn in the prototype can be reached and matches.
- [ ] **State frames.** Every frame under the canvas's States titles matches in light, dark, phone and phone dark, from `ThemeMenu` to `LoginPasskeyFailed` (`AccountsTablet` at 1024 px, light and dark only). That includes a frame for each Sign-in notice: `LoginWrongPassword`, `LoginRateLimited`, `LoginPasskeyFailed`, `LoginBlocked` and `LoginSignedOut`.
- [ ] **Phone.** At 360 and 390 px there is no horizontal scroll (`scrollWidth ≤ innerWidth`), tables render as cards, platform rows open inside their tag's card, long values in Image › Details wrap inside their pills (at every width), and segmented tabs fit on one line in Vietnamese.
- [ ] **Theme.** Light, Dark and System each apply at once and survive a reload; System follows the device while the page is open; the first paint is already in the chosen theme; the menu works by keyboard (arrow keys move, Enter picks, Esc closes) and screen readers hear the current choice as checked.
- [ ] **Keyboard and screen reader.** Everything is reachable by Tab, with the 3 px focus ring; dialogs trap focus; axe-core reports no violations; the spinner stops under reduced motion.

The back end and the host changes are in [Back end and deployment](<Back end and deployment.md>) and the [OCI host runbook](<OCI host runbook.md>).
