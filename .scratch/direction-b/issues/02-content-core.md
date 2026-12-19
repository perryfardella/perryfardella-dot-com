# 02 — Content core: topics, posts, redirect (TDD)

**Blocked by:** 01.

Use the `tdd` skill throughout. The interfaces are specified in `../SPEC.md` under Modules.

## Do
1. **`lib/topics.ts`**, test-first: `TOPICS`, `getTopic` and `isTopicSlug`.
2. **`lib/posts.ts`**, rewritten test-first.
   - Follow the interface in the SPEC: `getPosts`, `getPost` and `getRelatedPosts`, with `dir` and `includeDrafts` options. Parsing stays private.
   - An invalid post throws `InvalidPostError`, naming the file and every bad field: missing required field, bad date format, unknown topic, non-boolean draft.
   - `limit` caps the result. `getRelatedPosts` puts the same topic first, then fills from other topics, newest first, never the post itself.
   - Reading time is ceil(words / 200), shown as "N min read".
   - Fixtures go in `lib/__fixtures__/posts/<case>/` (one dir per scenario: valid set, each kind of invalid post, mixed topics), with fictional content only. Tests reach them only through the `dir` option.
3. **Content folder:** move `content/blog/*.mdx` to `content/writing/`.
   - Add `topic: tax-money` to `automating-your-tax-workflow`.
   - Add `topic: personal` to `why-i-chose-next-js-for-my-site`.
   - **Keep `draft: true` on both.**
   - Note for Perry: the tax post says "fifteen years as a CPA", but the canvas says 13 years across tax and software. Flag this in the ticket's report and don't change the post.
4. **Redirect:** add `/blog/:slug` → `/writing/:slug` (`permanent: true`) directly in `next.config.ts`. No module and no unit test.
5. Delete `app/blog/` (ticket 06 builds the new post route).
6. Point any remaining imports at the new API.

## Done when
- [ ] Tests cover:
  - every frontmatter rule
  - draft filtering in prod and dev
  - sort order
  - the topic filter and `limit`
  - `getRelatedPosts`: same topic first, filling from others, excluding itself, too few posts, no posts
  - reading time
- [ ] `pnpm test`, `pnpm lint` and `pnpm build` all pass. A deliberately broken fixture fails with a readable message.
- [ ] `curl -sI localhost:3000/blog/why-i-chose-next-js-for-my-site` returns 308 to `/writing/...` (run against `pnpm start`).
- [ ] Pushed.
