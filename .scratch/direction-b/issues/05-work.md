# 05 — Work page and both case studies

**Blocked by:** 04.

**Boards:** Work, CasePractice and CaseFinance, with their Phone, Tablet and Wide variants.

## Do
1. **Finish `lib/work.ts`:**
   - all case-study content, verbatim from the boards
   - the `CAREER` timeline, shared with About. It covers the Work "Before I went independent" entries and the About timeline.
2. **Build the components:**
   - `ProjectFacts` (the aside)
   - `FeatureGrid`
   - `CaseQuote` (returns null without a quote; neither study has one yet)
   - `NextCase`
   - `CareerTimeline`
   - `SideProjects` ("This website" card only, plus the "See my GitHub" link)
   - `ProcessFigure`: recreate the CasePractice "How we got there" SVG as an inline component in token colours
3. **Routes:**
   - `app/work/page.tsx`, with a ContactSection: "Got a system that needs the same treatment?"
   - `app/work/[slug]/page.tsx`: static params from `CASE_STUDIES`, `notFound()` for unknown slugs, and each study's own contact heading and intro
4. **Assets:** the remaining case-study screenshots. Use the same approval flow as before.
5. **Check:** no client names, no prices, and no placeholder brackets are rendered.

## Done when
- [ ] All three pages match their boards at four widths.
- [ ] `/work/nope` returns 404.
- [ ] Code is pushed. Assets are pushed only after Perry's yes.
