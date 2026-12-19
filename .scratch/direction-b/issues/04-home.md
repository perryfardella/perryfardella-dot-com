# 04 — Home page

**Blocked by:** 02, 03.

**Board:** Warm, plus WarmPhone, WarmTablet and WarmWide.

## Do
1. Create `lib/work.ts` with the `CaseStudy` type and enough data for the home cards (see `../SPEC.md`). Write tests for `getCaseStudy` and `getNextCaseStudy` (it wraps around).
2. Build the components:
   - `Hero`, with the hero photo
   - `ServiceCards`
   - `CaseCard`, which takes the shot stack, sector · status, title, summary and `homeLine`
   - `ShotsSpread` and `ShotsRow`, with the exact percentages from the SPEC, `next/image` and alt text taken from the board's `aria-label`s
   - `ProcessSteps` ("Working with me, step by step")
   - `AboutTeaser` ("Why an accountant builds software", with credentials)
   - `PostList`
3. Build `app/page.tsx`: hero → How I can help (band) → Recent client projects (`#work`) → step by step → Why an accountant (band) → Recent posts (`getPosts({ limit: 3 })`, hidden with no posts) → ContactSection ("Yes, you. What's slowing you down?").
4. **Assets:**
   - the hero photo and the screenshot images used on Warm
   - process them as in ticket 03
   - keep them out of git and ask Perry for one batch approval listing every file

## Done when
- [ ] The page matches Warm at 390, 834, 1440 and 2560.
- [ ] Hover lift works on link cards. Screenshot cards nudge their shots instead. Nothing moves under reduced motion.
- [ ] Tests pass. Code is pushed. Assets are pushed only after Perry's yes.
