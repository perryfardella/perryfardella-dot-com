# 10 — SEO, social images, favicon, analytics

**Blocked by:** 05, 06, 07.

## Do
1. Per-page `metadata`: title template "%s · Perry Fardella", descriptions taken from page copy, and canonical URLs. The site URL is `https://perryfardella.com`.
2. `app/sitemap.ts`, covering every static route plus case studies, topics and non-draft posts. Also `app/robots.ts`.
3. **RSS:** a pure `buildRss(posts, siteUrl)`, written test-first. Serve it from `app/writing/rss.xml/route.ts`, link it in the `<head>` with `rel="alternate"`, and leave drafts out.
4. **Social images:**
   - **First**, mock the post image and the default image (1200×630, see the SPEC) as a new board on the canvas, and get Perry's approval.
   - **Then** build them with `next/og`: `app/opengraph-image.tsx` and `app/writing/[slug]/opengraph-image.tsx`, loading Bricolage for `ImageResponse`.
5. **Favicon:** a terracotta "PF" monogram as `app/icon.svg`, plus `app/apple-icon.png` generated from it. Delete `public/favicon.svg` if it's replaced.
6. **Analytics:** `pnpm add @vercel/analytics`, then add `<Analytics />` in the root layout.

## Done when
- [ ] Tests cover `buildRss`.
- [ ] The sitemap, robots and RSS output validate (check them by eye and with `xmllint` if it's available).
- [ ] Perry has approved the social image mock-ups before they're built.
- [ ] Pushed.
