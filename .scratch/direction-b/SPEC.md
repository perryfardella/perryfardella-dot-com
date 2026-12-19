# Direction B redesign — spec

Temporary planning file. It lives on `claude/hopeful-ptolemy-n2bfwr` and is deleted before the branch merges to `main`.

## Goal

Rebuild perryfardella.com to match the finished "Direction B" canvas design. The stack stays the same (Next.js 16 App Router, TypeScript, Tailwind v4, MDX, pnpm).

## Source of truth

- **Design canvas:** the Claude artifact "perryfardella.com redesign" (slug `fae4f50a-55e0-42f6-97b9-22308c095466`).
  - Read boards with the artifacts tools: `list_files`, then `read_file` with `paths: ["project/<Board>.dc.html"]`.
  - The boards: Warm (home), Work, CasePractice, CaseFinance, Writing, Post, About, NotFound, States (stress tests and empty states), Marks (header mark; option B, the photo, is chosen).
  - Each board has `<Board>Phone` (390), `<Board>Tablet` (834) and `<Board>Wide` (2560) wrappers. The base board is 1440 wide.
  - **Ignore the Ledger and Main boards.** They are old directions.
- **Copy:** take all text verbatim from the boards, except for the placeholders that are hidden (see Content rules).
- **Images:** referenced on the boards as `/_blob/<id>`. Download them with the artifacts asset tools (`list_assets`, `read_asset`).

## Hard rules

1. **Branch:** push code to `claude/hopeful-ptolemy-n2bfwr` freely. **Do not open a PR** until Perry says the branch is ready to merge.
2. **Photos and screenshots — the repo is PUBLIC.** Never push an image without Perry's explicit yes for that batch. Before asking:
   - strip EXIF and GPS data;
   - resize to the largest size actually rendered ×2;
   - show Perry the exact file list.

   Until he says yes, keep images out of git: list them in `.gitignore` or leave them unstaged, and commit the code that references them.
3. **Clients stay anonymous:**
   - no practice name or logo;
   - no client names;
   - no prices of Perry's anywhere.
4. **No biography beyond the boards.** Use only the career and personal details already on the canvas boards; add nothing else.
5. **Fictional data only** in screenshots, fixtures, tests and examples. Phone numbers come from the 0491 570 xxx range.
6. **No blurred faces.** The About gallery is final at six photos: lowrider (car visible), ribs, Brașov, futsal, Japan curry, sunset park.
7. **pnpm only.**
8. **No dark mode.** Hover transitions are the only motion, and `prefers-reduced-motion` is respected.

## Design system

### Fonts

Load both with `next/font/google`.

| Use | Font | Weights | Notes |
| --- | --- | --- | --- |
| Display | Bricolage Grotesque | 500, 600, 700 | `opsz` axis, 12–96 |
| Body | Figtree | 400–700 | |
| Code | `ui-monospace, 'SF Mono', Menlo, monospace` | | |

### Tokens (`@theme` in `app/globals.css`)

| Token | Value |
| --- | --- |
| bg | #FBF6EC |
| ink | #2A2620 |
| muted | #4E473D |
| soft | #6B6255 |
| band | #F3EBDC |
| card | #FFFDF8 |
| line | #EADFCB |
| chip | #F1E7D4 |
| chip-ink | #5C4A32 |
| mint | #E3EDE6 |
| terra | #C4673F |
| clay | #F5E2D7 |
| quote | #F7F0E2 |
| accent | #2F5D46 |

### Layout at 1440

| Property | Value |
| --- | --- |
| Body text | 18px, line-height 1.6 |
| Max width | 1200px |
| Gutter | 40px |
| Section padding | 112px |
| Radius | 28px (cards 24px) |
| Narrow column | 760px |

### Responsive steps

These come from the canvas's container queries. Implement them as Tailwind breakpoints on the viewport.

| Width | Gutter | Section | Body | h1 | h1-sm | h2 | h3 | Other |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ≤639px | 20 | 72 | 17px | 42 | 38 | 32 | 22 | Radius 22. Nav links and button hidden; menu button shown. Buttons full width. |
| ≤900px | | | | | | | | Split layouts and the case grid go to one column. |
| ≤1099px | 32 | 88 | | 56 | 48 | 38 | | Service cards stack into rows. 3- and 4-column grids go to 2 columns. |
| Base | 40 | 112 | 18px | 72 | 60 | 48 | 24 | h4 20 |
| ≥1800px | 64 | 152 | 20px | 100 | 80 | 62 | 28 | Max 1560px, radius 36, narrow column 880px, h4 23, lede 24px |

- h1 and h1-sm have letter-spacing −0.028em.
- Titles use `overflow-wrap: anywhere` (see the States board).

### Header

- Sticky, background `rgba(251,246,236,.84)` with `backdrop-filter: saturate(1.4) blur(14px)`.
- Photo mark B, 48px at ≥1800.

### Motion

- **Hover only**, and only under `(hover:hover) and (pointer:fine)`. Transitions are 300ms ease-out.
- **Link cards** lift −4px (the canvas uses −2px plus a shadow `0 18px 40px -12px rgba(42,38,32,.18)`; follow the handoff's −4px).
- **Cards holding screenshot stacks** don't lift. On hover their first shot moves −6px on x and their last shot +6px.
- **Reduced motion:** all transforms are off under `prefers-reduced-motion: reduce`.

### Screenshot stacks

All shots are absolutely positioned inside the stack.

**`.shots-spread`** (practice app): aspect-ratio 100/60, `width: min(100%, 760px)`.

| Shot | left | top | width | Other |
| --- | --- | --- | --- | --- |
| sp-1 (desktop) | 0 | 4% | 50% | |
| sp-2 (dialog) | 26% | 27% | 42% | |
| sp-tab | 63% | 3% | 24% | radius 14, 5px #1F1C18 border |
| sp-phone | right 0 | bottom 7% | 14% | radius 14, 4px #1F1C18 border |

**`.shots-row`** (finance app, four light-mode phones): aspect-ratio 100/62, `width: min(100%, 720px)`. Each shot is 26.5% wide with radius 18 and a 5px #1F1C18 border.

| Shot | left | top |
| --- | --- | --- |
| rw-1 | 0 | 0 |
| rw-2 | 24.5% | 8% |
| rw-3 | 49% | 0 |
| rw-4 | 73.5% | 8% |

For anything not covered here, read the board's `<style>` block directly.

## URLs

| Route | Notes |
| --- | --- |
| `/` | Home (Warm) |
| `/work` | Work |
| `/work/[slug]` | Two case studies, statically generated. Slugs: `practice-system`, `finance-tracker`. |
| `/writing` | All posts |
| `/writing/topic/[topic]` | One static page per topic, from the topic list |
| `/writing/[slug]` | Post |
| `/about` | About |
| `/#contact` | Contact section anchor |
| 404 | `app/not-found.tsx` (NotFound board) |
| `/blog/:slug` | 308 redirect to `/writing/:slug` |

## Modules (deep modules in `lib/`, components stay presentational)

### `lib/topics.ts` — topic definitions

```ts
type TopicSlug = "small-business" | "tax-money" | "case-notes" | "personal"
type Topic = { slug: TopicSlug; label: string; showsCta: boolean }
export const TOPICS: readonly Topic[]
export function getTopic(slug: string): Topic | undefined
export function isTopicSlug(value: unknown): value is TopicSlug
```

| Slug | Label | Shows the call to action |
| --- | --- | --- |
| small-business | Small business | yes |
| tax-money | Tax & money | yes |
| case-notes | Case notes | yes |
| personal | Personal | no |

"All" is `/writing` itself, not a topic.

### `lib/posts.ts` — the only module that knows about MDX files

```ts
type Post = { slug; title; date; updated?; description; topic: TopicSlug; readingTime: string; content: string; draft: boolean }
type PostSource = { dir?: string; includeDrafts?: boolean }   // defaults: content/writing; drafts included unless NODE_ENV === "production"
export function getPosts(opts?: PostSource & { topic?: TopicSlug; limit?: number }): Post[]   // newest first
export function getPost(slug: string, opts?: PostSource): Post | undefined
export function getRelatedPosts(slug: string, n: number, opts?: PostSource): Post[]
```

- **The options are the whole interface.** Tests pass a fixture `dir` and an explicit `includeDrafts`, so they cross the same seam the pages use. Parsing and validation stay private: there's no exported `parsePost`.
- **Errors:** any invalid post makes `getPosts` and `getPost` throw `InvalidPostError`, naming the file and every bad field, so the build fails.
- **`getRelatedPosts`:** other posts from the same topic first, newest first, then the newest posts from other topics to fill up to `n`. It never includes the post itself and returns fewer than `n` (or none) when there aren't enough.
- **Page usage:**
  - home "Recent posts" uses `getPosts({ limit: 3 })`
  - the Writing page uses `getPosts({ topic })` and splits it into the first post (featured) and the rest
  - "Keep reading" uses `getRelatedPosts(slug, 2)`

**Frontmatter rules:**
- **Required:** `title`, `date` (YYYY-MM-DD), `description`, `topic` (a `TopicSlug`).
- **Optional:** `updated` (YYYY-MM-DD), `draft` (boolean).
- Any other problem fails the build.
- Reading time is words ÷ 200, rounded up, shown as "N min read".

### Redirects

Put the one redirect directly in `next.config.ts`: `/blog/:slug` → `/writing/:slug`, `permanent: true`. No module and no unit test: a `curl` against `pnpm start` checks it.

### `lib/work.ts` — typed case-study data and the career timeline

```ts
type CaseStudy = { slug; sector; status; title; summary; homeLine?; facts: Fact[]; replaced; scope; features: Feature[]; sections...; shots: ShotSet; quote?: Quote; ctaHeading; ctaIntro }
export const CASE_STUDIES: readonly CaseStudy[]
export function getCaseStudy(slug: string): CaseStudy | undefined
export function getNextCaseStudy(slug: string): CaseStudy   // wraps around
export const CAREER: readonly CareerEntry[]   // used by Work ("Before I went independent") and About (Timeline)
```

The case pages are TSX built from shared section components that read this data. They are not MDX.

### `lib/contact.ts` — one function, no React, every dependency passed in

```ts
type ContactInput = { name; business; email; message; botcheck: string }
type ContactDeps = { renderedAt: number; now: number; accessKey: string | undefined; fetch: typeof fetch }
type ContactOutcome =
  | { kind: "sent"; firstName: string }
  | { kind: "invalid"; errors: Partial<Record<"name"|"email"|"message", string>> }
  | { kind: "failed" }
export async function submitContact(input: ContactInput, deps: ContactDeps): Promise<ContactOutcome>
```

- **The form never sees spam.** When the honeypot is filled, or the form is submitted less than 3000ms after it rendered, the function returns `sent` and calls no fetch, so bots learn nothing.
- **`failed`** covers a missing `accessKey`, a fetch that throws, a non-2xx response and `success: false` in the body.
- **The form's job** is to pass `process.env.NEXT_PUBLIC_WEB3FORMS_KEY`, `Date.now()` and `fetch`, then map the outcome to a UI state.
- **Validation:**
  - name, email and message are required;
  - email needs a basic `x@y.z` shape;
  - business is optional;
  - trim everything.
- **Payload sent to Web3Forms:**
  - `access_key`: `deps.accessKey`
  - `subject`: "New enquiry from {name} · {business}". Leave out " · {business}" when business is empty.
  - `from_name`: "perryfardella.com"
  - `replyto`: the submitted email
  - plus name, business, email and message.
- **Endpoint:** POST to `https://api.web3forms.com/submit` from the browser. The free plan disallows server-side sends, and the key is public by design.

## Components

| Group | Components |
| --- | --- |
| Shell | `SiteHeader`, `MobileMenu` (client; States board "sheet"; no animation), `SiteFooter` (Pages, Elsewhere: LinkedIn `https://linkedin.com/in/perry-fardella` and GitHub `https://github.com/perryfardella`, Say hello) |
| Primitives | `Section` (`band` and `narrow` variants), `Card` (with a `lift` flag), `Chip`, `Button` (primary, ghost, light, link) |
| Home | `Hero`, `ServiceCards`, `CaseCard`, `ProcessSteps`, `AboutTeaser`, `PostList` |
| Work | `ShotsSpread`, `ShotsRow`, `ProjectFacts`, `FeatureGrid`, `CaseQuote` (renders nothing without a quote), `NextCase`, `CareerTimeline`, `SideProjects`, `ProcessFigure` (inline SVG, the practice case's "How we got there" figure) |
| Writing | `TopicFilter` (nav of links, current topic marked with `aria-current`), `FeaturedPost`, `PostRow`, `EmptyState` ("Nothing here yet"), `PostCta` ("Sound familiar?"; shown when `topic.showsCta`) |
| About | `PhotoGallery` (named-area grid of six `next/image`s) |
| Contact | `ContactSection` (heading and intro come from each page, see the boards), `ContactForm` (client: idle, error and sent states, per Warm and States) |

## Content rules

- **Side projects:** show only the "This website" card.
- **Quotes:** no client quote until Perry supplies one. `CaseQuote` stays hidden.
- **Home practice card:** "The owner constantly mentions how easy it is and how much time it saves." stays, as Perry's own words in plain text, not styled as a quote.
- **Posts:** no fictional posts. Migrate only the two real ones:
  - `automating-your-tax-workflow` → `tax-money`
  - `why-i-chose-next-js-for-my-site` → `personal`

  Both currently have `draft: true`. Keep that until Perry says otherwise, so production shows the empty states.
- **Writing page:** the newest post is featured and the rest go under "All posts". With no posts, show `EmptyState`.
- **Home "Recent posts":** up to three posts. The section is hidden when there are none.

## SEO and analytics

- Per-page `metadata`.
- `app/sitemap.ts` and `app/robots.ts`.
- An RSS feed at `/writing/rss.xml`, built by a pure `buildRss(posts, siteUrl)` with tests.
- **Social images (`next/og`):** 1200×630.
  - Post images: cream background, Bricolage 700 title, topic chip, terracotta "PF" mark and "perryfardella.com".
  - One shared image for every other page: the site name and the hero line.
  - **Mock both on the canvas and get Perry's approval before building them.**
- **Favicon:** a terracotta "PF" monogram SVG (`app/icon.svg`) plus `app/apple-icon`.
- **Analytics:** `@vercel/analytics` `<Analytics />` in the root layout. Perry enables it in Vercel.

## Testing

- Vitest, unit tests only, added with pnpm.
- Work test-first with the `tdd` skill: one red-green slice at a time, testing through each module's interface.
- **What to test:** `topics`, `posts` (through `getPosts`, `getPost` and `getRelatedPosts` against fixture dirs), `submitContact` (with a fake fetch) and `buildRss`. Every test goes through the module's interface.
- No component tests.

## Visual check, required to finish any page

1. Run `pnpm build && pnpm start`.
2. Take Playwright screenshots at 390, 834, 1440 and 2560 wide, with full page and `deviceScaleFactor: 1`. Use the preinstalled Chromium: `require('playwright')`, and never run `playwright install`.
3. Compare them side by side with the matching canvas board renders. Use the `artifact-emulator` skill, or render the board HTML.
4. Fix any differences in spacing, type or layout.
5. Use the script at `.scratch/direction-b/tools/shoot.mjs`. Create it in ticket 01 if it doesn't exist yet.

## What Perry does himself

- Creates the Web3Forms access key and sets `NEXT_PUBLIC_WEB3FORMS_KEY` in Vercel and `.env.local`.
- Enables Vercel Web Analytics.
- Approves each photo batch, the social image mock-ups and the final merge.
- Will supply side projects, a client quote and real posts later.
