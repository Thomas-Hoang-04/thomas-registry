# Livelier READMEs · Thu 31 Dec 2026

After this plan the hub draws a README nearly as GitHub does: HTML, badges and pictures from three named sites, alerts and Mermaid diagrams. It ships as `1.2.0`. This plan stands on its own.

| Track | Design-doc sections | Done when |
| --- | --- | --- |
| hub-web | Interaction rules › README; Security | `yarn vitest run src` passes with 116 tests, `yarn acceptance` with 312, and a badge, an alert and a diagram show on a repository of yours |
| Release | Delivery plan, `1.2.0` | The **release** run on GitHub is green, and the hub runs `v1.2.0` |

**Where it starts.**

- **The code** is at `1.1.2`, committed, on GitHub and on the host. hub-web has 112 unit tests in 29 files, 310 browser tests and 594 message keys.
- **The docs already say what this plan builds:** the design doc, `Front end.md` and the copy tab. The copy tab has six new rows, `readme.alert.*` and `readme.diagram`. Their words are mine, in both languages: reword them there before Task 1 if you like.
- **hub-api doesn't change,** apart from the version number. It finds a README's uploaded images by their ID anywhere in the text, so an `<img>` counts too. There is no migration and no new setting.

**Earlier work that changes.**

- Task 1 changes `package.json` and `yarn.lock`.
- Task 2 changes `src/proxy.ts` (last changed on Day 44), and `external-images.ts` and its test (Day 25).
- Task 3 changes `src/components/layout/theme-provider.tsx` (last changed on Day 10) and `biome.json` (Days 24 and 46).
- Task 4 changes `markdown.tsx` (Day 24, last changed on Day 46) and `markdown.test.ts`.
- Task 5 changes `src/mocks/fixtures.ts`.
- Task 6 changes what Task 3 typed, and `src/app/globals.css`.

**Decisions.** Each is yours to overrule before you type it.

- **Images come from three named sites:** `img.shields.io`, `github.com` and `raw.githubusercontent.com`. One list serves the security policy and the editor's warning. A fourth site is one more line there.
- **HTML follows GitHub's own rules,** from `rehype-sanitize`. Two things differ. `<style>` goes with its content, which would otherwise show as text. The `name` attribute goes too, since a name such as `body` could shadow the page's own objects.
- **A diagram is an image, not part of the page.** Mermaid has had holes that let a diagram run scripts, and a browser runs nothing inside an `<img>`. The price: text in a diagram can't be selected, links in it don't work, and it uses the device's sans-serif font.
- **A diagram wider than the card shrinks,** but never below 480 px. On a phone it then scrolls sideways, and its text stays readable.
- **Diagrams look like Zed's previews,** which you asked for after Tasks 1 to 5: a colour for each node, curved lines, on a panel. Zed uses another library, merman, which a browser would load as 8 MB. Mermaid with Zed's colours and curves comes close to it, so the library stays. Task 6 makes the change.
- **Colours that a diagram sets itself are kept.** Only nodes in Mermaid's plain colour get one of the eight.
- **The node colours lean on Mermaid's own class names.** If a later Mermaid renames them, nodes go back to one quiet colour, and nothing breaks. Look at a diagram after each Mermaid update.
- **Mermaid loads only when a README has a diagram,** about 180 KB compressed for a flowchart.
- **HTML support** adds about 65 KB to the repository page.
- **The warning's wording stays.** It counts only the images that won't show, so your sentence is still true.
- **Footnotes work now.** Their links led nowhere before, because the list items had lost their IDs.
- **Two limits.** `<picture>` follows the device's theme, not the hub's theme menu. A picture dragged into a GitHub comment (`github.com/user-attachments/…`) redirects to a fourth site and won't show.

**What was run before this plan was written.** The whole change, Task 6 included, was built in a copy of the repository, and every code block here is taken from that copy. `yarn lint`, `yarn tsc --noEmit`, `yarn build`, all 116 unit tests and all 312 browser tests passed, before Task 6 and again after it. Fourteen diagrams of thirteen kinds were drawn in both themes. The production build drew the sample diagram under its own security policy. Not run: the release, and the hub behind Cloudflare.

If a check fails, compare what you typed against the block. If the two match, bring the step's output back before you change the block.

## Tracker

- [x] [Task 1 · The libraries and the new messages](#task-1--the-libraries-and-the-new-messages) (~5 min)
- [x] [Task 2 · Change Day 25's image check and the security policy: three image sites](#task-2--change-day-25s-image-check-and-the-security-policy-three-image-sites) (~10 min)
- [x] [Task 3 · Diagrams, with a change to Day 10's theme provider](#task-3--diagrams-with-a-change-to-day-10s-theme-provider) (~15 min)
- [x] [Task 4 · Change Day 24's renderer: HTML, alerts and diagrams](#task-4--change-day-24s-renderer-html-alerts-and-diagrams) (~35 min)
- [x] [Task 5 · The sample README and a browser test](#task-5--the-sample-readme-and-a-browser-test) (~10 min)
- [x] [Task 6 · Change Task 3: diagrams in the look of Zed](#task-6--change-task-3-diagrams-in-the-look-of-zed) (~15 min)
- [x] [Task 7 · Finishing: test, the full run, release 1.2.0, manual checks](#task-7--finishing-test-the-full-run-release-120-manual-checks) (~40 min)

---

## Task 1 · The libraries and the new messages

Front-end plan, Stack and project setup.

**Step 1. Add the three libraries.** `--exact` pins them, like the Markdown libraries that are there.

```bash
cd ~/Coding/thomas-registry/hub-web
yarn add --exact mermaid@13.0.0 rehype-raw@7.0.0 rehype-sanitize@6.0.0
```

Expected: it ends with `Done`. `package.json` has three new lines under `dependencies`.

**Step 2. Take the new words from the copy tab.**

```bash
cd ~/Coding/thomas-registry/hub-web
yarn messages
git diff --stat src/messages
```

Expected: `600 keys`, and both files changed, with only new lines.

---

## Task 2 · Change Day 25's image check and the security policy: three image sites

Design doc, Interaction rules › README and Security. Until now only the hub's own images could show. This changes `external-images.ts` from Day 25 and the policy in `proxy.ts`.

**Step 1. Create `hub-web/src/lib/image-sites.ts`.** Do not run it yet: the next steps use it.

```ts
export const IMAGE_SITES = [
  "https://img.shields.io",
  "https://github.com",
  "https://raw.githubusercontent.com",
];
```

**Step 2. Allow them in `hub-web/src/proxy.ts`.** Do not run it yet: Task 5's browser test covers it. Below the import of `routing`, add

```ts
import { IMAGE_SITES } from "./lib/image-sites";
```

In `contentSecurityPolicy`, change

```text
img-src 'self' data:; frame-ancestors
```

to

```text
img-src 'self' data: ${IMAGE_SITES.join(" ")}; frame-ancestors
```

**Step 3. Replace `hub-web/src/features/readme/external-images.ts`.** It now also reads `<img>`, and lets the three sites through. The slash after each site matters: without it, `https://github.com.example.org` would pass.

```ts
import { IMAGE_SITES } from "@/lib/image-sites";

const IMAGE_LINK = /!\[[^\]]*]\(([^)\s]+)|<img\b[^>]*?\ssrc=["']?([^"'\s>]+)/gi;
const SHOWN = [
  "/api/readme-images/",
  "data:",
  ...IMAGE_SITES.map((site) => `${site}/`),
];

export function externalImages(markdown: string) {
  return [...markdown.matchAll(IMAGE_LINK)].filter(
    ([, link, tag]) => !SHOWN.some((start) => (link ?? tag).startsWith(start)),
  ).length;
}
```

**Step 4. Replace `hub-web/src/features/readme/external-images.test.ts`,** then run it.

```ts
import { expect, test } from "vitest";
import { readme } from "@/mocks/fixtures";
import { externalImages } from "./external-images";

test("images from sites that aren't listed and relative links count", () => {
  expect(
    externalImages(
      [
        "![Architecture](https://example.org/diagram.png)",
        "![Shot](./docs/shot.png)",
        "[![CI](https://example.org/ci.svg)](https://example.org/ci)",
        '<img alt="Logo" src="https://img.shields.io.example.org/logo.svg">',
      ].join("\n"),
    ),
  ).toBe(4);
});

test("badges and pictures from the three listed sites don't", () => {
  expect(
    externalImages(
      [
        "[![CI](https://github.com/me/app/actions/workflows/ci.yml/badge.svg)](https://github.com/me/app)",
        '<img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF">',
        "![Shot](https://raw.githubusercontent.com/me/app/main/shot.png)",
      ].join("\n"),
    ),
  ).toBe(0);
});

test("the hub's images, data: images, uploads in progress and links don't", () => {
  expect(externalImages(readme.markdown ?? "")).toBe(0);
  expect(
    externalImages(
      "![Dot](data:image/png;base64,iVBORw0=) ![Uploading a.png…]() [Docs](https://example.org)",
    ),
  ).toBe(0);
});
```

```bash
cd ~/Coding/thomas-registry/hub-web
yarn vitest run src/features/readme/external-images.test.ts
```

Expected: `Tests  3 passed (3)`.

---

## Task 3 · Diagrams, with a change to Day 10's theme provider

Front-end plan, the component table, `Diagram`.

**Step 1. Tell a component which theme is painted, in `hub-web/src/components/layout/theme-provider.tsx`.** Do not run it yet: step 2 uses it. `useTheme` answers `system` for people who never chose, and a diagram needs to know light or dark. Below `useTheme`, add

```tsx
function painted() {
  return document.documentElement.classList.contains("dark");
}

export function useDark() {
  return useSyncExternalStore(subscribe, painted, () => false);
}
```

**Step 2. Create `hub-web/src/components/ui/diagram.tsx`.** Do not run it yet: nothing shows it before Task 4.

```tsx
import { useQuery } from "@tanstack/react-query";
import { useTranslations } from "next-intl";
import type { ReactNode } from "react";
import { useDark } from "@/components/layout/theme-provider";

const FONT = "sans-serif";
const WIDTH = /viewBox="\S+ \S+ (\S+) \S+"/;
const COLORS = {
  primaryColor: "--muted",
  primaryTextColor: "--foreground",
  primaryBorderColor: "--border",
  secondaryColor: "--surface",
  tertiaryColor: "--surface",
  lineColor: "--muted-foreground",
  textColor: "--foreground",
  pie1: "--info",
  pie2: "--success",
  pie3: "--warning",
  pie4: "--destructive-text",
  pieSectionTextColor: "--surface",
};

async function draw(code: string, darkMode: boolean) {
  const { default: mermaid } = await import("mermaid");
  const tokens = getComputedStyle(document.documentElement);
  const colors = Object.entries(COLORS).map(([name, token]) => [
    name,
    tokens.getPropertyValue(token).trim(),
  ]);
  mermaid.initialize({
    startOnLoad: false,
    securityLevel: "strict",
    theme: "base",
    themeVariables: { ...Object.fromEntries(colors), darkMode },
    fontFamily: FONT,
    output: { cssVariables: false },
  });
  const { svg } = await mermaid.render("diagram", code);
  return {
    src: `data:image/svg+xml,${encodeURIComponent(svg)}`,
    width: WIDTH.exec(svg)?.[1],
  };
}

type DiagramProps = {
  code: string;
  source: ReactNode;
};

export function Diagram({ code, source }: DiagramProps) {
  const t = useTranslations("readme");
  const dark = useDark();
  const { data, isPending } = useQuery({
    queryKey: ["diagram", code, dark],
    queryFn: () => draw(code, dark),
    retry: false,
    staleTime: Number.POSITIVE_INFINITY,
  });
  if (isPending)
    return <div aria-hidden className="mb-2.5 h-40 rounded-lg bg-muted" />;
  if (!data) return source;
  return (
    <div tabIndex={0} className="mb-3 max-w-full overflow-x-auto">
      <img {...data} alt={t("diagram")} className="max-w-[max(100%,30rem)]" />
    </div>
  );
}
```

- `useQuery` keeps each drawing, so the same diagram isn't drawn twice. The theme is part of its key, so a theme change draws it again.
- `retry: false`, because a diagram with a mistake fails the same way each time. The code block stands in its place.
- Mermaid can't read `var(--muted)`, so `draw` reads the tokens' values from the page.
- Mermaid writes no width of its own, so `WIDTH` takes it from the drawing's `viewBox`.

**Step 3. Allow both in `hub-web/biome.json`.** `<img>` and a scrolling box with `tabIndex` are right here for the same reasons as in `markdown.tsx`. Replace the whole `overrides` list with:

```json
  "overrides": [
    {
      "includes": [
        "src/components/ui/diagram.tsx",
        "src/components/ui/markdown.tsx",
        "src/features/repos/push-card.tsx"
      ],
      "linter": {
        "rules": {
          "a11y": {
            "noLabelWithoutControl": "off",
            "noNoninteractiveTabindex": "off"
          }
        }
      }
    },
    {
      "includes": [
        "src/components/ui/diagram.tsx",
        "src/components/ui/markdown.tsx"
      ],
      "linter": {
        "rules": {
          "performance": {
            "noImgElement": "off"
          }
        }
      }
    }
  ]
```

```bash
cd ~/Coding/thomas-registry/hub-web
yarn lint
```

Expected: `No fixes applied.`

---

## Task 4 · Change Day 24's renderer: HTML, alerts and diagrams

Design doc, Interaction rules › README; front-end plan, the component table, `Markdown`.

**Step 1. Replace `hub-web/src/components/ui/markdown.tsx`.** Do not run it yet: step 2 has its tests.

```tsx
import type { Element, Root } from "hast";
import {
  Info,
  Lightbulb,
  MessageSquareWarning,
  OctagonAlert,
  TriangleAlert,
} from "lucide-react";
import { useTranslations } from "next-intl";
import { isValidElement, type ReactNode } from "react";
import ReactMarkdown, {
  type Components,
  defaultUrlTransform,
  type Options,
} from "react-markdown";
import rehypeRaw from "rehype-raw";
import rehypeSanitize, { defaultSchema } from "rehype-sanitize";
import remarkGfm from "remark-gfm";
import { Diagram } from "@/components/ui/diagram";
import { cn } from "@/lib/utils";

const TASK_LIST = "contains-task-list";
const TASK_ITEM = "task-list-item";
const PLUGINS = [remarkGfm];
const IMAGE_DATA = "data:image/";
const HUB_IMAGE = "/api/readme-images/";
const MERMAID = "language-mermaid";
const ALERT = /^\[!(NOTE|TIP|IMPORTANT|WARNING|CAUTION)]\s*/;
const ALERTS = {
  note: { icon: Info, line: "border-info-line", title: "text-info" },
  tip: { icon: Lightbulb, line: "border-success-line", title: "text-success" },
  important: {
    icon: MessageSquareWarning,
    line: "border-primary-line",
    title: "text-primary-text",
  },
  warning: {
    icon: TriangleAlert,
    line: "border-warning-line",
    title: "text-warning-strong",
  },
  caution: {
    icon: OctagonAlert,
    line: "border-destructive-line",
    title: "text-destructive-text",
  },
};

const SCHEMA = {
  ...defaultSchema,
  attributes: {
    ...defaultSchema.attributes,
    "*": defaultSchema.attributes?.["*"]?.filter((name) => name !== "name"),
  },
  clobber: [],
  protocols: { ...defaultSchema.protocols, src: ["https", "data"] },
  strip: ["script", "style"],
};

export function rehypeAlerts() {
  return ({ children }: Root) => {
    for (const quote of children) {
      if (quote.type !== "element" || quote.tagName !== "blockquote") continue;
      const first = quote.children.find((child) => child.type === "element");
      const text = first?.children[0];
      const kind = text?.type === "text" && ALERT.exec(text.value)?.[1];
      if (!kind) continue;
      text.value = text.value.replace(ALERT, "");
      quote.properties.dataAlert = kind.toLowerCase();
    }
  };
}

export const HTML_PLUGINS: Options["rehypePlugins"] = [
  rehypeRaw,
  [rehypeSanitize, SCHEMA],
  rehypeAlerts,
];

export function textOf(children: ReactNode): string {
  if (typeof children === "string" || typeof children === "number")
    return String(children);
  if (Array.isArray(children)) return children.map(textOf).join("");
  if (isValidElement<{ children?: ReactNode }>(children))
    return textOf(children.props.children);
  return "";
}

export function slug(text: string) {
  return text
    .toLowerCase()
    .trim()
    .replace(/[^\p{L}\p{N}\s-]/gu, "")
    .replace(/\s+/g, "-");
}

export function safeUrl(url: string, key: string) {
  return key === "src" && url.startsWith(IMAGE_DATA)
    ? url
    : defaultUrlTransform(url);
}

function mermaid(pre?: Element) {
  const code = pre?.children[0];
  if (code?.type !== "element") return undefined;
  const { className } = code.properties;
  const [text] = code.children;
  return Array.isArray(className) &&
    className.includes(MERMAID) &&
    text?.type === "text"
    ? text.value
    : undefined;
}

type QuoteProps = {
  "data-alert"?: keyof typeof ALERTS;
  children?: ReactNode;
};

function Quote({ "data-alert": kind, children }: QuoteProps) {
  const t = useTranslations("readme.alert");
  if (!kind)
    return (
      <blockquote className="mt-0 mb-2.5 border-border border-l-3 pl-3 text-muted-foreground">
        {children}
      </blockquote>
    );
  const { icon: Icon, line, title } = ALERTS[kind];
  return (
    <blockquote className={cn("mt-0 mb-2.5 border-l-3 pl-3", line)}>
      <p className={cn("mb-1 flex items-center gap-1.5 font-medium", title)}>
        <Icon aria-hidden className="size-4 shrink-0" />
        {t(kind)}
      </p>
      {children}
    </blockquote>
  );
}

const COMPONENTS: Components = {
  h1: ({ node, children, ...props }) => (
    <h2
      {...props}
      id={slug(textOf(children))}
      className="mt-0 mb-2 font-bold text-xl"
    >
      {children}
    </h2>
  ),
  h2: ({ node, children, ...props }) => (
    <h3
      {...props}
      id={slug(textOf(children))}
      className="mt-5 mb-1.5 font-bold text-base"
    >
      {children}
    </h3>
  ),
  h3: ({ node, children, ...props }) => (
    <h4
      {...props}
      id={slug(textOf(children))}
      className="mt-4 mb-1.5 font-bold text-sm"
    >
      {children}
    </h4>
  ),
  p: ({ node, ...props }) => <p {...props} className="mt-0 mb-2.5" />,
  a: ({ node, ...props }) => (
    <a {...props} rel="noopener noreferrer nofollow" className="link" />
  ),
  ul: ({ className, children }) => (
    <ul
      className={cn(
        "mt-0 mb-2.5 list-disc pl-5",
        className?.includes(TASK_LIST) && "list-none pl-1",
      )}
    >
      {children}
    </ul>
  ),
  ol: ({ children }) => (
    <ol className="mt-0 mb-2.5 list-decimal pl-5">{children}</ol>
  ),
  li: ({ node, className, children, ...props }) => (
    <li {...props}>
      {className?.includes(TASK_ITEM) ? (
        <label className="flex items-center gap-2">{children}</label>
      ) : (
        children
      )}
    </li>
  ),
  code: ({ children }) => (
    <code className="rounded-sm bg-code-bg px-1.5 py-0.5 font-code text-xs">
      {children}
    </code>
  ),
  pre: ({ node, children }) => {
    const code = mermaid(node);
    const block = (
      <pre
        tabIndex={0}
        className="mt-0 mb-2.5 overflow-x-auto rounded-lg bg-code-bg px-3.5 py-3 [&>code]:bg-transparent [&>code]:p-0 [&>code]:text-[12.5px]"
      >
        {children}
      </pre>
    );
    return code ? <Diagram code={code} source={block} /> : block;
  },
  blockquote: Quote,
  details: ({ node, ...props }) => (
    <details {...props} className="mt-0 mb-2.5" />
  ),
  summary: ({ children }) => (
    <summary className="mb-1.5 cursor-pointer font-medium">{children}</summary>
  ),
  kbd: ({ children }) => (
    <kbd className="rounded-sm border bg-code-bg px-1.5 py-0.5 font-code text-xs">
      {children}
    </kbd>
  ),
  table: ({ children }) => (
    <div tabIndex={0} className="mb-3 max-w-full overflow-x-auto">
      <table className="border-collapse text-[13px]">{children}</table>
    </div>
  ),
  th: ({ node, ...props }) => (
    <th
      {...props}
      className="border-b px-3 py-2 text-left font-medium text-muted-foreground"
    />
  ),
  td: ({ node, ...props }) => (
    <td {...props} className="border-b px-3 py-2 text-left" />
  ),
  img: ({ src, alt, width }) => (
    <img
      src={src || undefined}
      alt={alt}
      width={width}
      className={cn(
        "inline-block max-w-full align-middle",
        typeof src === "string" &&
          src.startsWith(HUB_IMAGE) &&
          "mt-2 mb-3 rounded-md",
      )}
    />
  ),
};

export function Markdown({ children }: { children: string }) {
  return (
    <div className="max-w-190 text-sm leading-[1.6]">
      <ReactMarkdown
        remarkPlugins={PLUGINS}
        rehypePlugins={HTML_PLUGINS}
        components={COMPONENTS}
        urlTransform={safeUrl}
      >
        {children}
      </ReactMarkdown>
    </div>
  );
}
```

- **The order of `HTML_PLUGINS` matters.** `rehypeRaw` reads the HTML, `rehypeSanitize` cleans it, and only then does `rehypeAlerts` mark the alerts. So a README can't set `data-alert` itself.
- **`clobber: []`** keeps IDs as they are written. The default puts `user-content-` in front of them, which breaks footnote links.
- **`{ node, ...props }`** passes on what the HTML brings, such as `align`, `colspan` or an ID. `node` is the parsed element, and must not reach the page.
- **Images now stand in the line of text,** so badges sit side by side. Only the hub's own images keep the round corners and the space around them.

**Step 2. Extend `hub-web/src/components/ui/markdown.test.ts`.** Replace its three import lines with the lines below. The two constants keep attributes that the tests need on purpose out of WebStorm's HTML warnings.

```ts
import { createElement } from "react";
import { renderToStaticMarkup } from "react-dom/server";
import ReactMarkdown from "react-markdown";
import { expect, test } from "vitest";
import { HTML_PLUGINS, safeUrl, slug, textOf } from "./markdown";

const CENTER = 'align="center"';
const UNSAFE = 'onerror="alert(1)" style="top:0" name="body"';
```

and add at the end of the file

```ts
function html(markdown: string) {
  return renderToStaticMarkup(
    createElement(
      ReactMarkdown,
      { rehypePlugins: HTML_PLUGINS, urlTransform: safeUrl },
      markdown,
    ),
  );
}

test("the HTML that GitHub allows is kept", () => {
  expect(html(`<p ${CENTER}><kbd>Ctrl</kbd></p>`)).toBe(
    `<p ${CENTER}><kbd>Ctrl</kbd></p>`,
  );
  expect(html("<details><summary>More</summary>Text</details>")).toBe(
    "<details><summary>More</summary>Text</details>",
  );
  expect(
    html('<img src="https://img.shields.io/a" alt="A" width="80">'),
  ).toContain('<img src="https://img.shields.io/a" alt="A" width="80"/>');
});

test("HTML that runs, looks or asks for something is dropped", () => {
  expect(html("<script>alert(1)</script><style>p{color:red}</style>")).toBe("");
  expect(
    html(`<img src="https://img.shields.io/a" alt="A" ${UNSAFE}>`),
  ).toContain('<img src="https://img.shields.io/a" alt="A"/>');
  expect(html('<a href="javascript:alert(1)">Go</a>')).toBe("<p><a>Go</a></p>");
  expect(html('<iframe src="https://example.org"></iframe>')).toBe("");
  expect(html("<form><button>Sign in</button></form>")).toBe("Sign in");
});

test("a quote that opens with a kind is an alert, and any other isn't", () => {
  expect(html("> [!TIP]\n> Pin the tag.")).toContain(
    '<blockquote data-alert="tip">',
  );
  expect(html("> [!TIP]\n> Pin the tag.")).not.toContain("[!TIP]");
  expect(html("> Pin the tag.")).not.toContain("data-alert");
  expect(html('<blockquote data-alert="tip">Hi</blockquote>')).not.toContain(
    "data-alert",
  );
});
```

```bash
cd ~/Coding/thomas-registry/hub-web
yarn vitest run src/components/ui/markdown.test.ts
```

Expected: `Tests  6 passed (6)`.

---

## Task 5 · The sample README and a browser test

Front-end plan, Acceptance.

**Step 1. Put a diagram and an alert in the sample, in `hub-web/src/mocks/fixtures.ts`.** Do not run it yet: step 2 has the test. In `readme`, replace the two lines

```ts
    "## Before you deploy",
    "",
```

with

```ts
    "## How it fits together",
    "",
    "```mermaid",
    "flowchart LR",
    "  Admin([Admin]) --> API[backend]",
    "  API --> DB[(Postgres)]",
    "  API -->|email| SMTP[Mail server]",
    "```",
    "",
    "## Before you deploy",
    "",
    "> [!WARNING]",
    "> `2.3.0` changes the database. Back it up first.",
    "",
```

**Step 2. Create `hub-web/tests/acceptance/readme.spec.ts`.** It types a README into the editor and reads the preview, in light and dark. The badge is answered by the test itself, so the test needs no internet.

```ts
import { expect, test } from "@playwright/test";
import { violations } from "./axe";
import { open, SCREENS, signIn } from "./hub";

const BADGE = "https://img.shields.io/badge/Kotlin-7F52FF";
const OTHER = "https://example.org/pixel.png";
const CENTER = 'align="center"';
const SVG =
  '<svg xmlns="http://www.w3.org/2000/svg" width="60" height="20"><rect width="60" height="20"/></svg>';
const README = `
<p ${CENTER}><img alt="Kotlin" src="${BADGE}"></p>

![Pixel](${OTHER})

<details><summary>More</summary>

Hidden **text**

</details>

> [!CAUTION]
> Mind the gap.

\`\`\`mermaid
flowchart LR
  A["<svg onload=window.ran=1>"] --> B
\`\`\`

\`\`\`mermaid
flowchart LR
  Broken -->
\`\`\`

<script>window.ran = 2</script>
`;

for (const colorScheme of ["light", "dark"] as const)
  test.describe(colorScheme, () => {
    test.use({ colorScheme });

    test("HTML, a badge, an alert and diagrams in a README", async ({
      page,
    }) => {
      await page
        .context()
        .route(BADGE, (route) =>
          route.fulfill({ contentType: "image/svg+xml", body: SVG }),
        );
      await signIn(page);
      await open(page, `/en${SCREENS["repository overview"]}`);
      await page.getByRole("button", { name: "Edit", exact: true }).click();
      await page.getByLabel("README text").fill(README);
      await page.getByRole("button", { name: "Preview" }).click();

      const badge = page.getByRole("img", { name: "Kotlin" });
      await expect(badge).toHaveJSProperty("naturalWidth", 60);
      await expect(
        page.getByText("1 image links to other sites"),
      ).toBeVisible();
      const diagram = page.getByRole("img", { name: "Diagram" });
      await expect(diagram).toHaveCount(1);
      await expect(diagram).not.toHaveJSProperty("naturalWidth", 0);
      await expect(
        page.getByText("flowchart LR Broken -->", { exact: true }),
      ).toBeVisible();
      await expect(page.getByText("Caution", { exact: true })).toBeVisible();
      await expect(page.getByText("Hidden text")).toBeHidden();
      await page.getByText("More", { exact: true }).click();
      await expect(page.getByText("Hidden text")).toBeVisible();
      expect(await page.evaluate(() => "ran" in window)).toBe(false);
      expect(await violations(page)).toEqual([]);
    });
  });
```

```bash
cd ~/Coding/thomas-registry/hub-web
yarn tsc --noEmit
yarn playwright test acceptance/readme
```

Expected: nothing from the first command, then `2 passed`. If the first says `Cannot find name 'PageProps'`, run `yarn next typegen` once and repeat it.

---

## Task 6 · Change Task 3: diagrams in the look of Zed

Design doc, Interaction rules › README; front-end plan, Design tokens and the component table, `Diagram`. This moves the drawing out of Task 3's component into a file of its own, and gives it Zed's colours and curves. It also mends a fault of Task 3: in the dark theme, line labels stood on white.

**Step 1. Add the colours, in `hub-web/src/app/globals.css`.** Do not run it yet: step 2 uses them. The eight are the accents of Zed's Ayu Light and Ayu Dark, and `--diagram-ink` is the text on them in both themes. In `:root`, below `--code-bg`, add

```css
  --diagram-1: #3b9ee5;
  --diagram-2: #55b4d3;
  --diagram-3: #f98d3f;
  --diagram-4: #a37acc;
  --diagram-5: #4dbf99;
  --diagram-6: #ef7271;
  --diagram-7: #f1ad49;
  --diagram-8: #85b304;
  --diagram-ink: #0f172a;
```

and in `.dark`, below its `--code-bg`, add

```css
  --diagram-1: #5ac1fe;
  --diagram-2: #39bae5;
  --diagram-3: #fe8f40;
  --diagram-4: #d2a6fe;
  --diagram-5: #95e5cb;
  --diagram-6: #ef7177;
  --diagram-7: #feb454;
  --diagram-8: #aad84c;
```

**Step 2. Create `hub-web/src/lib/draw-diagram.ts`.** Do not run it yet: step 3 uses it.

```ts
const FONT = "system-ui, sans-serif";
const WIDTH = /viewBox="\S+ \S+ (\S+) \S+"/;
const LABELS = { padding: 16, wrappingWidth: 200, minNodeWidth: 0 };
const NODE = ":is(.mermaid-flowchart,.mermaid-state,.mermaid-block) .node";
const ACCENTS = [1, 2, 3, 4, 5, 6, 7, 8];
const FILLS = ["cScale", "git"];
const INKS = ["cScaleLabel", "gitBranchLabel"];
const COLORS = {
  background: "--background",
  edgeLabelBackground: "--background",
  primaryColor: "--surface",
  primaryTextColor: "--foreground",
  primaryBorderColor: "--border",
  secondaryColor: "--muted",
  tertiaryColor: "--muted",
  clusterBkg: "--muted",
  clusterBorder: "--border",
  lineColor: "--muted-foreground",
  textColor: "--foreground",
  pieSectionTextColor: "--diagram-ink",
  pieStrokeColor: "--background",
};

function color(token: string) {
  return getComputedStyle(document.documentElement)
    .getPropertyValue(token)
    .trim();
}

function themeOf(accents: string[], ink: string) {
  const colors = Object.entries(COLORS).map(([name, token]) => [
    name,
    color(token),
  ]);
  const series = accents.flatMap((accent, index) => [
    [`pie${index + 1}`, accent],
    ...FILLS.map((name) => [`${name}${index}`, accent]),
    ...INKS.map((name) => [`${name}${index}`, ink]),
  ]);
  return Object.fromEntries([...colors, ...series]);
}

function nodeStyles(accents: string[], ink: string) {
  const plain = `[fill="${color(COLORS.primaryColor)}"]`;
  const fills = accents.map(
    (accent, index) =>
      `${NODE}:nth-child(${accents.length}n+${index + 1})>${plain}{fill:${accent}}`,
  );
  const text = `${NODE}:has(>${plain}) text{fill:${ink}}`;
  return `<style>${fills.join("")}${text}.edgeLabel>rect{stroke:none}</style>`;
}

export async function drawDiagram(code: string, darkMode: boolean) {
  const { default: mermaid } = await import("mermaid");
  const accents = ACCENTS.map((accent) => color(`--diagram-${accent}`));
  const ink = color("--diagram-ink");
  mermaid.initialize({
    startOnLoad: false,
    securityLevel: "strict",
    theme: "base",
    themeVariables: { ...themeOf(accents, ink), pieOpacity: "1", darkMode },
    fontFamily: FONT,
    flowchart: { ...LABELS, curve: "basis" },
    state: LABELS,
    output: { cssVariables: false },
  });
  const drawn = await mermaid.render("diagram", code);
  const svg = drawn.svg.replace("</svg>", `${nodeStyles(accents, ink)}</svg>`);
  return {
    src: `data:image/svg+xml,${encodeURIComponent(svg)}`,
    width: WIDTH.exec(svg)?.[1],
  };
}
```

- `themeOf` hands Mermaid the hub's colours. Pie slices, timelines, mindmaps and Git branches take the eight through Mermaid's own settings.
- Mermaid has no such setting for nodes, so `nodeStyles` adds a small style sheet to the drawing. `plain` matches only nodes in Mermaid's plain colour, which leaves a node with a colour of its own alone.
- The style sheet is inside the image, so it can't reach the page.
- `curve: "basis"` draws the S-curves, and `LABELS` has the paddings and widths Zed uses.

**Step 3. Replace `hub-web/src/components/ui/diagram.tsx`.** What is left is the component, and a panel around the drawing.

```tsx
import { useQuery } from "@tanstack/react-query";
import { useTranslations } from "next-intl";
import type { ReactNode } from "react";
import { useDark } from "@/components/layout/theme-provider";
import { drawDiagram } from "@/lib/draw-diagram";

type DiagramProps = {
  code: string;
  source: ReactNode;
};

export function Diagram({ code, source }: DiagramProps) {
  const t = useTranslations("readme");
  const dark = useDark();
  const { data, isPending } = useQuery({
    queryKey: ["diagram", code, dark],
    queryFn: () => drawDiagram(code, dark),
    retry: false,
    staleTime: Number.POSITIVE_INFINITY,
  });
  if (isPending)
    return <div aria-hidden className="mb-2.5 h-40 rounded-lg bg-muted" />;
  if (!data) return source;
  return (
    <div
      tabIndex={0}
      className="mb-3 overflow-x-auto rounded-lg border bg-background p-3"
    >
      <img {...data} alt={t("diagram")} className="max-w-[max(100%,30rem)]" />
    </div>
  );
}
```

```bash
cd ~/Coding/thomas-registry/hub-web
yarn lint
yarn tsc --noEmit
yarn playwright test acceptance/readme
```

Expected: `No fixes applied.`, nothing from the second command, then `2 passed`.

---

## Task 7 · Finishing: test, the full run, release 1.2.0, manual checks

**Step 1. Set the version, in `hub-be/build.gradle.kts`.** Both images take it from there. Change `version = "1.1.2"` to

```kotlin
version = "1.2.0"
```

**Step 2. Lint and unit tests.** Stop here if anything fails.

```bash
cd ~/Coding/thomas-registry/hub-web
yarn lint
yarn vitest run src
```

Expected: `No fixes applied.`, then `Test Files  29 passed (29)` and `Tests  116 passed (116)`.

**Step 3. The full run.** Stop `yarn dev` first if it is running: the build and the browser tests each need a few GB of memory.

```bash
cd ~/Coding/thomas-registry/hub-web
yarn build
yarn acceptance
```

Expected: the build ends with the list of routes, then `312 passed`. If memory gets short, run `yarn acceptance --workers=2` instead: the same tests, only slower.

**Step 4. Look at it on the sample data.** Run `yarn dev`, sign in at `http://localhost:3000` with any username and the password `right`, and open `notiguide/backend`. Compare it with the canvas frames `RepositoryOverview`, `RepositoryOverviewDark`, `RepositoryOverviewPhone` and `RepositoryOverviewPhoneDark`:

1. The diagram has a colour for each node and curved lines, and changes when you switch the theme in the top bar.
2. On a phone the diagram scrolls sideways, and the page doesn't.
3. In Vietnamese the alert's title is "Cảnh báo", or your own word for it.

Stop `yarn dev` when you are done.

**Step 5. Commit and push.** The two projects first, then the parent, which records both.

```bash
cd ~/Coding/thomas-registry/hub-web
git add -A
git commit -m "feat: HTML, badges, alerts and Mermaid diagrams in READMEs"
git push
cd ~/Coding/thomas-registry/hub-be
git add build.gradle.kts README.md
git commit -m "feat: update version"
git push
cd ~/Coding/thomas-registry
git add README.md hub-be hub-web docs
git commit -m "feat: livelier READMEs, version 1.2.0"
git push
```

**Step 6. Release.** This deploys by itself, and the hub, pushes and pulls stop for a moment. The tags on hub-web and hub-be start nothing: they are for the version badges of the new READMEs.

```bash
cd ~/Coding/thomas-registry
for repo in hub-web hub-be .; do
  git -C $repo tag -a v1.2.0 -m "v1.2.0"
  git -C $repo push origin v1.2.0
done
```

Expected: the **release** run on GitHub is green, and its `deploy` job ends with `Live and healthy:` and two digests. If a job is red, go to [Deploys from GitHub](<../OCI host runbook.md#deploys-from-github>). A fix is `1.2.1`.

**Step 7. Manual checks.** Only you can judge these, at `https://hub.tom-box.stream`. On a repository of yours, press **Edit**, paste this below what is there, and press **Preview**:

````markdown
[![Release](https://github.com/Thomas-Hoang-04/thomas-registry/actions/workflows/release.yml/badge.svg)](https://github.com/Thomas-Hoang-04/thomas-registry/actions/workflows/release.yml)

![Not listed](https://www.google.com/favicon.ico)

> [!TIP]
> Pin the version tag.

```mermaid
flowchart LR
  Push --> Hub --> Pull
```
````

1. The badge, the alert and the diagram show. The favicon doesn't, and the warning under the editor counts one image.
2. The same in dark, and on your phone.
3. Press **Cancel**, then **Leave**, or keep it and press **Save**.
4. On `thomas-hub/api` and `thomas-hub/web`, press **Upload .md**, pick `docs/hub-readmes/api.md` and `docs/hub-readmes/web.md`, and press **Save**. The badges, the drawing and the picture show, with no warning under the editor.

If something is wrong, it is fixed as `1.2.1`.
