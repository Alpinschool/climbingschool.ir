# Contact form (FormSubmit)

The mother-site contact page posts through **FormSubmit AJAX** to the school mailbox. No API keys or secrets are stored in the repo or shipped to the browser.

## Endpoint

```
https://formsubmit.co/ajax/me@kavehrs.com
```

Configured in `packages/tcs-shared/sites.ts` as `contactFormEndpoint` and used by `src/components/ContactForm.astro`.

## Behaviour

- Client-side validation for name, email, and message
- Honeypot field `_honey` (hidden); filled values are not sent to FormSubmit
- Loading / success / error UI with a retry control on failure
- JSON `POST` with `Accept: application/json`

## First-time activation

FormSubmit sends a one-time confirmation email to `me@kavehrs.com` on the first live submission. The mailbox owner must confirm that email before deliveries continue.
