# 07 — About page

**Blocked by:** 05 (it needs `CAREER` and `CareerTimeline`).

**Board:** About, with its Phone, Tablet and Wide variants.

## Do
1. `app/about/page.tsx`:
   - hero "An accountant and software engineer who actually gets invited to things"
   - How I got here
   - Timeline (band), from `CAREER`
   - credentials
   - Off the clock, with `PhotoGallery`
   - ContactSection: "Reckon we'd get along?"
2. **`PhotoGallery`:** the named grid areas from the board (r, f, h, c, l, p), using the six photos only:
   - lowrider (keep the car visible)
   - ribs
   - Brașov
   - futsal
   - Japan curry
   - sunset park

   Write alt text for each.
3. **Assets:**
   - Strip EXIF and GPS data from all six. Check for GPS with `exiftool` or `sharp` metadata.
   - Keep them out of git, show Perry the list and wait for his yes.
   - **Drop any photo with a bystander's face rather than blurring it.** Ask Perry if unsure.

## Done when
- [ ] The page matches the About board at four widths.
- [ ] Code is pushed. Photos are pushed only after Perry's yes.
