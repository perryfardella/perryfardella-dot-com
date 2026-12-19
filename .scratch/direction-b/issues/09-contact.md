# 09 — Contact form behaviour (TDD)

**Blocked by:** 03.

**Boards:** Warm (idle) and States (error and sent).

## Do
1. **`lib/contact.ts`**, test-first with the `tdd` skill, following the SPEC interface:
   - `checkSubmission`: trimming, required fields, email shape, the honeypot, the 3000ms minimum, and the subject line with and without a business
   - `sendSubmission(payload, fetchImpl)`: test it with a fake fetch, covering both success and failure
2. **`ContactForm`**, a client component inside `ContactSection`:
   - records `renderedAt` on mount
   - has a hidden `botcheck` field (visually hidden, `tabIndex=-1`, `autocomplete=off`)
   - **States:**
     - **invalid:** per-field errors as on the States board, with `aria-invalid` and `aria-describedby`, and focus moved to the first invalid field
     - **sending:** the button is disabled
     - **sent:** the panel reads "Got it, thanks {first name}.", with `role="status"`
     - **spam:** shows the same sent panel and sends nothing
     - **network failure:** a message pointing to me@perryfardella.com
3. **Env:** read `NEXT_PUBLIC_WEB3FORMS_KEY`. If it's missing in dev, log a warning and show the network-failure message. Never hard-code a key.

## Done when
- [ ] `pnpm test` covers every `checkSubmission` branch and both send outcomes.
- [ ] The error and sent states match the States board at four widths.
- [ ] Tested manually with a fake fetch, or with Perry's real key once he sets it.
- [ ] Pushed.
