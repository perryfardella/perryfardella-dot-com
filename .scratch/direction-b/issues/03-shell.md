# 03 — Layout shell and primitives

**Blocked by:** 01.

**Boards:** every board's header and footer, Marks (option B), and States (the mobile "sheet" menu).

## Do
1. **Primitives:**
   - `Section`, with `band` and `narrow` variants
   - `Card`, with a `lift` flag (default true)
   - `Chip`
   - `Button`, in primary, ghost, light and link variants, with the hover states from the canvas CSS
2. **`SiteHeader`:**
   - sticky, with a blurred cream background
   - the photo mark (B) and the "Perry Fardella" wordmark
   - nav links Work, About and Writing; the current page is marked with `aria-current`
   - a "Let's chat" button linking to `/#contact`
3. **`MobileMenu`:**
   - a client component, shown at ≤639px, matching the States board sheet
   - no open/close animation
   - closes on route change and on Escape
   - traps focus while open
4. **`SiteFooter`:** columns as described in the SPEC. LinkedIn and GitHub only. Year © 2026.
5. **`ContactSection`, static form only.**
   - Props: `heading` and `intro`.
   - Layout and fields per the Warm board: Your name, Business, Email, What's slowing you down?, the "Send it over" button, and "Rather email? me@perryfardella.com".
   - It renders an uncontrolled `<form>` that does nothing yet. Ticket 10 adds the behaviour.
6. **Root layout:** fonts, header, `<main>` and footer.
7. **Photo mark asset.**
   - Download the mark photo from the Marks board (`/_blob/d7331590ce725db457f5a1761cc9d610`).
   - Strip EXIF and GPS data, and resize it.
   - Save it to `public/images/mark.jpg`, but **keep it out of git** until Perry approves.
   - Ask Perry: "OK to push `public/images/mark.jpg` (N KB, EXIF stripped)?"

## Done when
- [ ] The header and footer match the canvas at all four widths, checked with the shoot script.
- [ ] The mobile menu works by keyboard.
- [ ] Code is pushed. The image is pushed only after Perry's yes.
