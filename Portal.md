# Portal

*The account where an invoice and an activation key are collected. Sign-in is a one-time link sent to the e-mail the invoice was issued for — there is no password.*

---

## Why there is no password

A buyer opens this page two or three times in the whole life of a licence. A password would have to be chosen, stored, salted, reset and supported — for an account with three fields. A one-time link has none of that cost and nothing to steal:

- the link lives **15 minutes** and works **once**;
- the database keeps a **sha256 of the token**, never the token itself;
- a used or expired link says so plainly and asks for a new one.

---

## Signing in

1. Open <https://ragraf.ru/portal/>.
2. Enter the e-mail address the invoice was issued for.
3. Open the link from the message. Without a working mail setup the page says the sign-in is unavailable and offers to write to the rights holder — it never shows the link to a random visitor, because that would be a way into someone else's account.

---

## What the page shows

| Block | What is in it |
|---|---|
| Invoices | number, level, period, amount, status, a link to the PDF |
| Payment check | the button asks the bank for the current status and updates the row |
| Activation key | for a paid invoice only, with the command that turns it into a licence file |
| Used key | a mark that the key is already activated, and that a second activation will be refused |

Statuses are named in words, not codes: awaiting payment, paid, expired, cancelled.

**Another e-mail never sees your invoice.** An invoice id that belongs to a different address gives the same answer as an id that does not exist — "not found" — so the page cannot be used to enumerate who bought what.

---

## Turning the key into a licence

```bash
ragraf edition license-offline      # interactive: paste the key, get edition.license
ragraf edition --verbose            # what the licence unlocked
```

The licence file is signed locally, on your machine. The site neither signs it nor can reissue it: a lost licence file is recovered with the same key while the key has not been activated, and after activation the key is spent — a new invoice is the honest path.

Steps and the verification the build performs: [15 · Editions & Licensing](15-Editions-and-Licensing#activation-steps) and [op · license_offline](op-license_offline).

---

## Boundaries

- The page is **not indexed** (`noindex, nofollow`) and it never shows a full key of someone else's invoice.
- It does not refund, cancel or reissue anything: those are decisions of the rights holder.
- It does not send e-mail itself: the sign-in message is sent by the site, and while the mail setup is absent the page says so instead of pretending.
- Purchase itself — prices, periods, the invoice — is described on [Pricing and Billing](Pricing-and-Billing).
