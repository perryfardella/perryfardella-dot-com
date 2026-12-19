# 01 — Foundation: tokens, fonts, deps, Vitest

**Blocked by:** nothing.

Read `../SPEC.md` first, especially Hard rules and Design system.

## Do
1. Remove the following, deleting whatever imports them:
   - packages: `next-themes`, `@radix-ui/react-separator`, `@radix-ui/react-slot`, `class-variance-authority`, `@tailwindcss/typography` (if the post prose is restyled by hand in ticket 07; otherwise keep it and theme it with tokens)
   - files: `components/ui/separator.tsx`, `components/ui/button.tsx`
   - the theme toggle
2. Keep `lib/utils.ts` (`cn`). Keep `lucide-react` only if the canvas icons match it. Otherwise use inline SVGs copied from the boards.
3. Fonts:
   - `next/font/google`: Bricolage Grotesque (500, 600 and 700, with the `opsz` axis) and Figtree (400–700).
   - Expose them as `--font-display` and `--font-body`.
   - Delete Playfair and Source Sans.
4. `app/globals.css`:
   - every token in the SPEC as `@theme` colours
   - radius, max width, gutter and section spacing as CSS variables with the SPEC's responsive steps
   - type scale utilities (h1, h1-sm, h2, h3, h4, lede)
   - hover and reduced-motion rules
5. Strip the old layout styling, but keep the pages building. They can look bare.
6. Vitest:
   - `pnpm add -D vitest`
   - `"test": "vitest run"` in package.json
   - `vitest.config.ts` with the `@/` alias
   - one smoke test so the runner is proven
7. Create `.scratch/direction-b/tools/shoot.mjs`:
   - takes a base URL and a path
   - writes full-page PNGs at 390, 834, 1440 and 2560 to the session scratchpad
   - uses the preinstalled Playwright
8. Add `.env.local` and the `*.local` patterns to `.gitignore` if they're missing.

## Done when
- [ ] `pnpm lint`, `pnpm test` and `pnpm build` all pass.
- [ ] No mention of `next-themes`, dark mode, Playfair or Source Sans remains (check with `grep -ri`).
- [ ] Pushed to `claude/hopeful-ptolemy-n2bfwr`, with no PR.
