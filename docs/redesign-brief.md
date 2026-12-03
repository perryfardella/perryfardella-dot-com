# perryfardella.com redesign brief

Input for the redesign in Claude Design: three visual directions, one site structure, one voice. The facts below were confirmed with Perry in discovery (December 2026). Copy in quotes is draft and can be rewritten.

## 1. What the site is for

A personal site first, consultancy second. It is Perry's personal brand (story, work, writing, socials) with a clear "work with me" call to action running through it. There is no separate consultancy brand: Perry trades under his own name.

Traffic expectations are modest. The site is a credibility check people land on after a referral or a LinkedIn click, not a lead-generation funnel.

## 2. Who it's for

**Non-technical business owners** whose operations run on something they've outgrown: a rostering spreadsheet, a DIY Power Apps / SharePoint system, a pile of Excel files. They're often nervous about software projects and have usually been burned by, or are wary of, developers they couldn't talk to.

What Perry does for them:

1. **Modernise**: take the outdated workflow (spreadsheet, DIY app) and understand it properly, rules and edge cases included.
2. **Build to spec**: custom web apps (and mobile-friendly PWAs) built around how the business actually works.
3. **Migrate and teach**: move their existing data across safely and train the team to use the new system.

Outcome language over tech language: time saved, fewer errors, room to grow, staff who actually like the system. The tech stack is a footnote at most.

Location line: **"Based in Perth, working with businesses across Australia."** International work happens (one current client is in Canada) but the copy leans local.

## 3. Voice and personality

The schtick: **the accountant and software engineer who actually has social skills** (and doesn't live in his mum's basement). The site must have personality.

- Plain English, warm, a bit cheeky, confident without being salesy. No jargon, no swearing.
- Humour that reassures the nervous owner: this person will pick up the phone and explain things like a human.
- Human details belong on the About page: Perth, BJJ, football, travel (recent work trip to Japan).

Draft lines to riff on:

- "I speak fluent accountant and fluent developer. More importantly, I speak fluent human."
- "Your systems, built by someone who'll actually pick up the phone."
- "Yes, an accountant. No, not boring."

## 4. The story (About page)

The thread: **turning messy real-world rules into software people trust**, and doing it for small businesses since well before it was the job title.

| Years | Role | The bit worth telling |
| --- | --- | --- |
| 2013–2019 | **Tax Accountant**, Parker Crofts & Co. (Perth) | Ran the firm's IT on the side. Converted its hardcopy SMSF audit process to fully paperless. Tax compliance for individuals, companies, trusts, partnerships and SMSFs. |
| 2019–2020 | **Tax Consultant**, PwC Australia | Built Alteryx workflows and Excel automations to kill repetitive spreadsheet work. Internal "champion" for the firm's CRM rollout. |
| 2019–2021 | **BSc Computer Science**, Murdoch University | GPA 4.0 / 4.0. One of 50 selected for the inaugural Chevron hackathon in Perth (2019). |
| Nov 2020 – Feb 2021 | **Software Engineer (vacation)**, Fortescue Metals Group | Mining data cataloguing app; React, TypeScript, MongoDB, C#. |
| 2021–2022 | **Software Engineer**, Hatchd (Perth agency) | React / Next.js / TypeScript front ends, Node / Express APIs, headless CMS builds. |
| 2022–2026 | **Senior Software Engineer**, Summ (crypto and stocks tax platform) | Core engineer and **tax calculation lead** on the stocks launch, the company's first product beyond crypto, built in Australia by a team of three. Owned the tax mechanics: corporate actions, AMIT cost-base adjustments for ETFs, AMMA statement ingestion, dividend substitution share plans. The only CPA on the engineering team and the final review point for Australian tax correctness. Kept production healthy across 3,500+ exchange and wallet integrations, a million-plus cryptocurrencies and 20+ tax jurisdictions. |
| Sep 2026 – now | **Independent**, Perry Fardella | Custom software for small businesses. |

Credentials: **CPA** (CPA Australia, member since 2019), **BCom** Curtin University (Accounting and Taxation double major, 2013–2015), **BSc Computer Science** Murdoch University.

Framing rules:

- Tell the move to independence as "after four years at Summ, went independent in 2026". Don't mention a layoff.
- Leave off: part-time AI contracting work, the expired AWS cert, the hospitality certificate.
- Format: a short narrative plus a compact timeline (role, company, years, one line). No downloadable CV; link LinkedIn for the long version.

## 5. Work (case studies)

Client work leads. Both clients stay **anonymous**: no names, logos or real data anywhere. No prices.

### Allied health practice: practice management system rebuild

- **Before**: a multi-therapist allied health practice (NDIS and Support at Home funded clients) ran on a DIY Power Apps / SharePoint app that had grown beyond what it could handle.
- **What Perry built**: a full rebuild as a modern web app. Clients, organisations and contacts; funding agreements with hours used and left; services and a calendar; invoicing with an export to Xero; admin and therapist roles with an audit log; travel tracking; staff certification expiry alerts; NDIS agreement generation; referral form import; phone-friendly layouts for therapists on the road.
- **How**: mapped every rule in the old system (a decision log that ran to 200+ entries), migrated all of the practice's data and documents with dry runs before cutover, and walked the team through it at handover.
- **Status**: live, in daily use.
- **Outcome**: the practice owner regularly mentions how easy it is to use and how much time it saves. Use as paraphrase until a real quote arrives; don't invent numbers.

### Healthcare professional's corporation: finance tracker

- **Before**: a Canadian healthcare professional operating through her own corporation was tracking money between herself and her company, plus a rental property, by hand.
- **What Perry built**: a mobile-first app (installable on iPhone) to log personal, business and rental transactions; a running shareholder loan balance that shows who owes whom; dividends tracked from declared to paid; tax payments and refunds; receipt capture; exports for the accountant.
- **Why it's a good story**: the accountant-engineer overlap in one project. Shareholder loan accounting is exactly the kind of rule set most developers would get wrong.
- **Status**: in daily use.

### Side projects

A light "things I've built for fun" strip or list, below client work. Contents to be picked later from Perry's GitHub. Keep it small.

### Case study media

- Short, muted, looping **MP4/WebM screen recordings** (not GIFs) of each app clicking through key screens, shown with a still poster frame and play-on-click or play-in-view. Recorded later with Playwright against demo data. In the designs, use framed screenshot placeholders.
- Anonymised screenshots only.

## 6. Site map

- **Home**
  - Hero: who Perry helps and what changes for them, in one line, plus the main photo.
  - "What I do": the three services (modernise / build to spec / migrate and teach).
  - Featured work: the two case studies.
  - About teaser: the accountant-turned-engineer hook.
  - Latest writing (hidden while there are no posts).
  - Contact section.
- **/work**: case-study index. **/work/[slug]**: one page per case study (before → approach → what was built → outcome, with the demo video).
- **/about**: story, timeline, credentials, human details and photos.
- **/blog**, **/blog/[slug]**: existing MDX blog, kept.
- **Contact**: a closing section on every page, not a separate page.
- Footer: GitHub, LinkedIn, X, email.

## 7. Contact

- A short form: name, business, email, and "What's slowing you down?". Submitted through **Web3Forms** (no backend; one public access key). A honeypot field for spam, no captcha.
- The email address me@perryfardella.com as a visible fallback.
- No booking link: Perry won't monitor a calendar tool.

## 8. Photos

Professional photos from a recent work trip to Japan are in [`design-input/photos/`](../design-input/photos/). People other than Perry are kept out or out of focus. The Summ logo is softly blurred on the two hoodie shots that show it.

| File | Use |
| --- | --- |
| `hero-laughing-booth.jpg` | **Main portrait / hero.** Laughing at the camera, warm light. |
| `portrait-smirk.jpg` | Personality alternative; About header or a cheeky "Yes, an accountant" moment. |
| `explaining-gesture.jpg` | "Explains it in plain English": the how-I-work / training section. |
| `silhouette-window-bw.jpg` | Made for direction A (monochrome). |
| `silhouette-window-colour.jpg` | The same shot for directions B and C. |
| `working-smiling-screen.jpg`, `working-thinking.jpg`, `working-profile-warm.jpg`, `working-smile-mouse.jpg`, `working-desk-window.jpg` | At work. |
| `listening-arms-crossed.jpg`, `listening-white-tee.jpg` | Listening to people. |
| `relaxed-green-tee.jpg` | Relaxed portrait. |
| `life-beer-curry-japan.jpg`, `life-football.jpg` | About page: has a life. |

## 9. Three design directions

Same content and site map in each; only the visual system changes. Each should show Home, a case study page and About, at desktop and phone widths, with light and dark themes.

### A. Editorial monochrome (refine the current site)

- Playfair Display (headings) and Source Sans 3 (body), as now.
- Mostly black on off-white, generous whitespace, strong type hierarchy, print/magazine feel.
- **One restrained accent colour** used only for calls to action and links.
- Black-and-white photography (start from `silhouette-window-bw.jpg` and the hero shot graded to mono).
- No animation beyond the case-study videos.

### B. Warm and approachable

- Cream / warm-white background, one earthy accent (deep green or terracotta).
- A friendly, rounded sans (e.g. General Sans or Inter Display) for headings; comfortable body type.
- Full-colour photography used generously (the Japan photos' warm light suits this). Soft cards for case studies.
- Aimed squarely at the nervous clinic owner: "this person is easy to work with".

### C. Ledger and precision

- Swiss-style grid, fine rules, a monospaced face for numbers, labels and dates.
- A subtle nod to accounting ledgers and spreadsheets (column rules, tabular figures, line numbers), never kitsch.
- Says "accountant who engineers" and "I take your spreadsheet seriously". The most distinctive of the three.

## 10. Technical constraints for the build

- Stays on the current stack: Next.js (App Router), Tailwind CSS v4, shadcn/ui, MDX blog, `next-themes` dark mode, pnpm.
- Blog: replace the two placeholder draft posts with a `content/blog/_template.mdx` reference file showing every supported MDX feature; `lib/posts.ts` skips files starting with `_`.
- Web3Forms access key in an environment variable.
- Optimise photos (`next/image`) before shipping; the files in `design-input/` are source copies.

## 11. Still to come

- Client quotes (Perry will ask both clients).
- Confirmation that Perry can use the Japan work-trip photos commercially (they were taken on a Summ trip).
- Demo data and screen recordings for both case studies.
- Side projects shortlist.
