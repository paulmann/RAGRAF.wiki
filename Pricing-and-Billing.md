# Pricing and billing

*One delivery, two paid levels, three periods. The invoice comes from the rights holder, the licence file is signed on your own machine.*

---

## What is sold

| Level | What it opens | Period |
|---|---|---|
| **Pro** | document graph, quality loop, live databases and the rest of the Pro capability set | month, year or perpetual |
| **Enterprise** | single sign-on, SIEM export, offline licence, delivery attestation | month, year or perpetual |

The capability split itself is on [15 · Editions & Licensing](15-Editions-and-Licensing) — that page answers "what does a level contain", this one answers "how do I buy it".

A period is a licence term, not a subscription that renews by itself: `month` is 31 days, `year` is 366, `lifetime` has no term. The term starts when you **activate the key**, not when you pay the invoice — you do not lose days while the transfer is in flight.

---

## How the purchase goes

1. Choose the level and the period on <https://ragraf.ru/pricing/> and give an e-mail address. Payer details (company, tax number) are optional — without them the invoice names your e-mail only.
2. The site creates an invoice at the bank and opens the PDF in a new tab. **No e-mail is sent**: the invoice and the key are collected on the site and in the account.
3. You pay by bank transfer, using the invoice.
4. The payment status moves `waiting → paid` (or `expired`), and only forward. A payment that arrives **after** the invoice expired is still accepted: refusing it would lose the customer's money.
5. For a paid invoice the site issues an **activation key** — once. A repeated request returns the same key, not a second one.
6. You take the key in the account. The key proves the payment; it is not the licence.
7. The licence file is signed by the rights holder and bound to your installation, so
   your installation names itself first: `ragraf edition --fingerprint` works on every
   edition, Community included. Send the fingerprint and the key, and the licence file
   comes back.

The whole path, step by step, is on the site: <https://ragraf.ru/en/docs/buying/>.

---

## Key versus licence

| Thing | Who produces it | Where it lives |
|---|---|---|
| Activation key, `XXXXX-XXXXX-XXXXX-XXXXX` | the site, after payment | the site's database and your account |
| Licence files `edition.license`, `edition.license.sig`, `edition.pub` | the rights holder, locally (signing key is not shipped) | your machine, state directory |

Three files, not one. The signature proves the file did not change after signing; the
trusted `edition.pub` proves **who** signed it. Without that key the product answers
`licence: untrusted` — "authorship not confirmed, the paid edition does not apply"
(measured 22.11.2026 on a clean install from the archive, 0.13.1).

The site **never signs a licence** and does not hold the signing key. Whoever breaks
into the site gets unactivated keys at worst, and those cannot forge a licence. About
binding: the installation fingerprint is compared by the **acceptance** step
(`license_offline --mode accept`), not when the product reads the file at start-up.
Acceptance on another machine is refused and names both fingerprints; a copied file
read by the product therefore works until acceptance is demanded. Binding is an
accounting record, not copy protection — and it is not presented as one.

The activation steps are on [15 · Editions & Licensing](15-Editions-and-Licensing#activation-steps); the offline operation itself is [op · license_offline](op-license_offline).

---

## The account

Sign-in is by e-mail, without a password: you ask for a link, it lives 15 minutes and works once. There is no password to forget, reset or steal, and the database stores only a hash of the token.

The account shows your invoices, their status, a link to each PDF, and the key of a paid invoice with the instruction for activating it. **Another e-mail never sees your invoice**: asking for an invoice id that belongs to someone else gives the same answer as asking for one that does not exist.

**The account page asks search engines to stay away** (`noindex, nofollow`): it displays an address and invoices, and that does not belong in a search result.

---

## What is not there

- **Fiscal receipts.** An invoice is a payment document, not a fiscal receipt. Receipts under Russian law (54-ФЗ) are not integrated, so a purchase here is settled by the invoice plus the bank's payment order.
- **E-mails to the buyer.** Neither the invoice nor the confirmation is mailed; both are taken on the site.
- **Refunds from the interface.** A refund is a separate bank operation, done by the rights holder.
- **Recurring billing.** Nothing renews automatically: a period that ends simply ends, and the paid operations close until a new key is activated.

---

## What is honest about the current state

The site is published with `PAYMENTS_MODE=off`: it does not issue invoices automatically and says "under an agreement" instead of showing a price. That is a deliberate state, not a defect — a made-up price is worse than a named absence.

When it is switched on, the pages show the price from the settings and the form issues a real invoice; nothing else about the flow changes.

What is promised and what is not, with the settings needed to enable the payment: [`docs/03_implementation/LICENSING-AND-BILLING.md`](https://github.com/paulmann/RAGRAF/blob/main/docs/03_implementation/LICENSING-AND-BILLING.md).
