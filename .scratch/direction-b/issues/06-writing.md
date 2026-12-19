# 06 — Writing: list, topics, post page

**Blocked by:** 02, 03.

**Boards:** Writing, Post and States (long titles, empty topic), with their Phone, Tablet and Wide variants.

## Do
1. **Build the components:**
   - `TopicFilter`: links to All (`/writing`) and to each topic (`/writing/topic/[topic]`), with `aria-current` on the current one
   - `FeaturedPost`: the newest post. Its photo is optional; with no image, render the canvas layout without the photo.
   - `PostRow`
   - `EmptyState` ("Nothing here yet", from States)
   - `PostCta` ("Sound familiar?"), rendered only when `getTopic(post.topic).showsCta`
2. **Routes:**
   - `app/writing/page.tsx`: hero "Notes on software, business and life", the filter, featured post, "All posts", and a ContactSection with "Got a problem you'd like me to write about? Or fix?"
   - `app/writing/topic/[topic]/page.tsx`: static params from `TOPICS`, `notFound()` for unknown topics, and the empty state when the topic has no posts
   - `app/writing/[slug]/page.tsx`: static params from `getPosts()`
     - post header: back link, topic chip, title, description, author, date and reading time
     - MDX body styled per the Post board, with `rehype-pretty-code` restyled to match the board's code block
     - the CTA
     - "Keep reading": `getRelatedPosts(slug, 2)`, hidden if it returns none
     - ContactSection: "Yes, you. What's slowing you down?"
3. **Verify both real posts render in dev** (they're drafts). In a prod build, `/writing` shows the empty state.

## Done when
- [ ] The pages match the Writing, Post and States boards at four widths. Check the post page with a draft in dev.
- [ ] The States stress cases don't break the layout: long title, unbreakable word, missing description and one-word title. Try them with a temporary fixture post; don't commit it.
- [ ] Pushed.
