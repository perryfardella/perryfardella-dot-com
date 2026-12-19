# 02 — Content core: topics, posts, redirects (TDD)

**Blocked by:** 01.

Use the `tdd` skill throughout. The interfaces are specified in `../SPEC.md` under Modules.

## Do
1. **`lib/topics.ts`**, test-first: `TOPICS`, `getTopic` and `isTopicSlug`.
2. **`lib/posts.ts`**, rewritten test-first.
   - The pure `parsePost(filename, raw)` throws `InvalidPostError`. The message names the file and every bad field: missing required field, bad date format, unknown topic, non-boolean draft.
   - `getPosts({ topic? })` returns newest first. Drafts are included only when `NODE_ENV !== "production"`.
   - `getPost(slug)`.
   - Reading time is ceil(words / 200), shown as "N min read".
   - Fixtures go in `lib/__fixtures__/posts/`, with fictional content only.
3. **Content folder:** move `content/blog/*.mdx` to `content/writing/`.
   - Add `topic: tax-money` to `automating-your-tax-workflow`.
   - Add `topic: personal` to `why-i-chose-next-js-for-my-site`.
   - **Keep `draft: true` on both.**
   - Note for Perry: the tax post says "fifteen years as a CPA", but the canvas says 13 years across tax and software. Flag this in the ticket's report and don't change the post.
4. **`lib/redirects.ts`**, test-first: `/blog/:slug` → `/writing/:slug`, permanent. Wire it into `next.config.ts`.
5. Delete `app/blog/` (ticket 07 builds the new post route).
6. Point any remaining imports at the new API.

## Done when
- [ ] Tests cover:
  - every frontmatter rule
  - draft filtering in prod and dev
  - sort order
  - the topic filter
  - reading time
  - the redirect shape
- [ ] `pnpm test`, `pnpm lint` and `pnpm build` all pass. A deliberately broken fixture fails with a readable message.
- [ ] `curl -sI localhost:3000/blog/why-i-chose-next-js-for-my-site` returns 308 to `/writing/...` (run against `pnpm start`).
- [ ] Pushed.
