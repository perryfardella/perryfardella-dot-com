# 09 — Contact form behaviour (TDD)

**Blocked by:** 03.

**Boards:** Warm (idle) and States (error and sent).

## Do
1. **`lib/contact.ts`**, test-first with the `tdd` skill, following the SPEC interface:
   - one function, `submitContact(input, deps)`, tested only through that interface with a fake `fetch`
   - cover trimming, required fields, email shape, the honeypot and the 3000ms minimum (both must return `sent` without calling fetch)
   - also cover the payload fields, the subject line with and without a business, and each `failed` cause: missing key, fetch throws, non-2xx, `success: false`
2. **`ContactForm`**, a client component inside `ContactSection`. It calls `submitContact` and maps the outcome to a state, with no spam logic of its own:
   - records `renderedAt` on mount
   - has a hidden `botcheck` field (visually hidden, `tabIndex=-1`, `autocomplete=off`)
   - **States:**
     - **invalid:** per-field errors as on the States board, with `aria-invalid` and `aria-describedby`, and focus moved to the first invalid field
     - **sending:** the button is disabled
     - **sent:** the panel reads "Got it, thanks {first name}.", with `role="status"`
     - **network failure:** a message pointing to me@perryfardella.com
3. **Env:** pass `process.env.NEXT_PUBLIC_WEB3FORMS_KEY` as `accessKey`. A missing key comes back as `failed`, and in dev the form also logs a warning. Never hard-code a key.

## Done when
- [ ] `pnpm test` covers every `submitContact` outcome and each `failed` cause.
- [ ] The error and sent states match the States board at four widths.
- [ ] Tested manually with a fake fetch, or with Perry's real key once he sets it.
- [ ] Pushed.
