# Phase 0 plan: No Vacancies

**Status:** waiting for your approval. No application code has been written.
**Date:** 26 November 2026
**Companion file:** [SCHEMA.md](SCHEMA.md) holds the full database design.

## 1. The short version

The brief can be built as written. None of the locked decisions blocks it.

Four things you should know before anything else:

1. **This GitHub repository is public.** Anyone can read the brief today and would be able to read all the code, including competitors and prospects. Nothing secret is in it, but you probably want it private. You change that in the repository's Settings page on GitHub; I cannot do it for you.
2. **SumUp can do what the brief needs on paper, but four points are unproven and one may need SumUp to switch a feature on for each hotel.** Details are in section 4. Stripe supports everything on a standard account.
3. **I cannot reach the Stripe or SumUp test systems, or host your demo, from the workspace I build in.** Payment tests and the demo have to run on GitHub's test service and on your server. Section 7 lists what I need from you and when.
4. **This is a long build.** Each phase ends with a stop, a summary and something you can see working, exactly as the brief sets out.

To approve, reply with one of:

- "Approved with your recommendations", or
- "Approved, except…" and the question numbers you want handled differently.

Section 5 holds 14 questions that need your decision. Section 6 lists the assumptions I will work to unless you object.

## 2. Proposed stack

One language, TypeScript, from the database layer to the screens, with PostgreSQL, as you prefer.

**Why this stack.** Every part is mainstream, widely documented and free of any paid service, so another developer could take over without specialist knowledge. The database does the safety-critical work (no double bookings, no edited audit log) through its own rules, so that protection holds even if application code has a bug. Nothing here needs an account that only you hold.

| Part | Choice | Plain-English reason |
| --- | --- | --- |
| Language | TypeScript on Node.js (current long-term-support release, version pinned in the repo) | One language everywhere |
| Web framework | Next.js with React | The most widely used TypeScript web framework; plenty of documentation and developers |
| Database | PostgreSQL | As the brief requires; strong built-in rules for data integrity |
| Database access | Drizzle ORM, with migrations kept as readable SQL files | Stays close to plain SQL, which matters because the no-double-booking guarantee lives in database rules. Prisma was the alternative; it hides more of the SQL |
| Scheduled and background work | pg-boss | Uses the same PostgreSQL database, so there is no extra service to run or back up |
| Login and two-factor | A small in-house module built from standard parts: Argon2id password hashing, authenticator-app codes (the TOTP standard), sessions stored in the database | No outside login service, so no lock-in, and every rule in the brief can be tested directly |
| Screens and styling | Tailwind CSS with React Aria components | React Aria gives a date picker and form controls that already work with keyboards and screen readers |
| Email | React Email templates sent over standard SMTP | Works with any email-sending account the hotel owns |
| Payments | Official Stripe and SumUp libraries, each behind one internal interface | As the brief requires |
| Reverse proxy and HTTPS | Caddy | Issues and renews HTTPS certificates automatically with almost no configuration |
| Packaging | Docker Compose | As the brief requires |
| Tests | Vitest for logic and database tests, Playwright for full browser journeys, axe for accessibility checks | Standard tools; Playwright also takes the phone, tablet and desktop screenshots |
| Automated checks | GitHub Actions | Runs every test on every change, including the payment tests I cannot run myself |

## 3. How the pieces fit

**Services on each hotel's server**

| Service | What it is |
| --- | --- |
| `proxy` | Caddy. Receives all web traffic, handles HTTPS, sends each request to the right service |
| `booking` | The booking app: guest booking flow, admin portal and the programming interface the website uses |
| `worker` | The same booking app code running scheduled jobs: releasing holds, due-date charges, reminder emails, retention clean-up, backups |
| `site` | The starter hotel website. Left out when the hotel keeps its existing site |
| `db` | PostgreSQL |

**Web addresses.** By default everything sits on the hotel's one domain: the website at `/`, the booking flow at `/book`, the admin portal at `/admin`. That is what makes the single-address sales demo work. A subdomain such as `book.hotelname.co.uk` is a setting for hotels that keep an existing site.

**Folder layout**

```
no-vacancies/
  BRIEF.md                 your brief, unchanged
  DECISIONS.md             every significant choice and why
  README.md
  apps/
    booking/               booking engine + admin portal (one application)
      src/
        app/               the screens: book/, admin/, api/
        modules/           business logic, one folder per subject:
          availability/    the single gateway for every availability change
          bookings/
          payments/        one interface; stripe/, sumup/ and simulated/ adapters
          guests/
          compliance/      register, retention, export, erasure, consent
          users/           login, roles, two-factor
          audit/
          emails/
          content/         website text and photos edited in the portal
          reports/
          addons/          licence check, plus one folder per add-on
          demo/            demo mode, outbox, nightly reset
        jobs/              scheduled work
        db/                schema and migration files
      tests/
    site/                  starter hotel website
      themes/              one theme file per look
  packages/
    pricing/               the pricing engine: pure functions, no database, no clock
    ui/                    shared accessible components
    embed/                 the one-snippet date-search box
    event-packs/           one data file per resort, starting with blackpool
  deploy/
    compose.yaml           the Docker Compose definition
    Caddyfile
    .env.example           every setting explained, no real secrets
    scripts/               install, update, backup, restore, exit-pack, demo-reset
    existing-site/         recipes for hosting static sites and WordPress beside the app
  docs/
    phase-0/               this plan
    runbook/
    hotelier-guide/
    photo-sources.md
  .github/workflows/       automated test runs
```

**Two design choices worth knowing now**

- **Double bookings are prevented by a database rule, not by careful code.** Every hold, booking and block claims specific room-nights in one table, and the database refuses a second claim on the same room and night. The detail is in SCHEMA.md, section D.
- **Pricing rules live in versioned sets.** The hotelier edits a draft set, previews it, then publishes. Each booking records which published version priced it, so any past price can be explained exactly.

## 4. Payment provider check

Checked against each provider's current public documentation on 26 November 2026.

### Stripe

Everything in the brief is supported on a standard UK account with no special activation: saving a card with bank authentication at booking, charging it later without the guest present, part and full refunds, signed server notifications, and an embedded payment form that keeps card details off our server. One caution from Stripe's own guidance: a bank can still demand authentication on a later charge, so the "email the guest a secure link" fallback in the brief is needed and will be built.

Sources: [Setup Intents](https://docs.stripe.com/payments/setup-intents), [Save and reuse a payment method](https://docs.stripe.com/payments/save-and-reuse).

### SumUp

| Brief requirement | SumUp position | Source |
| --- | --- | --- |
| Card details never touch our server | Supported. SumUp's embedded Payment Widget collects the card | [Card tokenization guide](https://developer.sumup.com/online-payments/guides/tokenization-with-payment-sdk) |
| Save a card at booking, with bank authentication | Supported through the Payment Widget. Authentication happens during the save | Same guide |
| Charge the saved card later (balance, no-show) | Supported. Each later charge is a new payment using the saved card's token | Same guide; [API reference](https://developer.sumup.com/api/) |
| Full and part refunds | Supported | [Refund guide](https://developer.sumup.com/online-payments/guides/refund/) |
| Server notification of payment | Supported, but basic. See gap 5 | [Webhooks](https://developer.sumup.com/online-payments/webhooks/) |
| Test mode | A sandbox account exists. See gap 7 | [Online payments](https://developer.sumup.com/online-payments/) |

**Gaps and unknowns**

1. **Saving a card puts a small charge on the guest's card, then reverses it.** SumUp authorises the set-up amount (their example is 1 unit of currency) and refunds it at once. A guest may see a pending £1 on their banking app. The booking page must say so.
2. **Switch-on per hotel: possibly.** SumUp's authorisation page marks the permissions for taking payments and for saving cards as restricted and manually verified for registered applications. The documentation does not say whether a hotel using its own API key needs the same activation. Their card-saving guide says testing needs no activation; it is silent on live accounts. **This needs a direct answer from SumUp before you promise SumUp to any hotel.**
3. **"Pay now and save the card" in one step is not documented.** It will probably take two steps behind the scenes: save the card, then charge it straight away. I need to prove in the sandbox that the second step does not ask the guest to authenticate twice.
4. **The guest may be able to skip saving the card.** The guide describes a "save for future payments" option inside the widget. If the guest can leave it unticked, the booking cannot meet the brief's rule that every online booking has a saved card. I would treat that as an incomplete booking and ask again, but it needs testing.
5. **Notifications carry no proof of origin.** SumUp's notification says only "this payment changed" with no signature, and SumUp tells integrators to call back and check. That is safe and I will build it that way. SumUp sends no notification for refunds or for disputes, so chargebacks will only show in the hotel's SumUp dashboard.
6. **Saving a card on SumUp's hosted payment page is not documented.** The guide covers the embedded widget only, so the SumUp adapter will use the widget.
7. **The sandbox has an open fault.** A public report dated 22 November 2026 says new-card payments and card saving in the sandbox have been failing since about 21 November. It was unresolved when I checked. If it is still broken in Phase 4, SumUp testing waits. ([Issue report](https://github.com/sumup/sumup-developer/issues/1175))
8. **Not confirmed:** whether SumUp returns the card's expiry date for a saved card, which the brief needs for the "card expires before arrival" email. One documentation page I needed for this required your approval to open and the request went unanswered.
9. **SumUp reserves the right to change its API without notice.** Their API reference says so. See risk R4.

**My recommendation.** Build and prove Stripe first as the reference. Build SumUp second, with gaps 3, 4 and 8 tested in the sandbox at the start of Phase 4, before any SumUp screens are built. Meanwhile, put gap 2 to SumUp support in writing. I can draft that message for you.

## 5. Questions that need your decision

Each has my recommendation. Where you agree, you need do nothing.

**Q1. Manual price and extra guests.** Step 9 says a manual price replaces steps 1 to 8, which includes the extra-guest charge in step 7. So a night manually set to £90 would cost £90 for two guests or four.
*Recommend:* a manual price replaces the base rate and rules, the extra-guest charge is still added on top, and the floor and ceiling do not apply to it.

**Q2. One room per booking, and children.** The booking flow describes one room type per booking, and the pricing rules mention only adults. A family needing two rooms, or a child sharing, is not covered.
*Recommend:* in the core product each booking is one room; a guest wanting two rooms books twice, and the Group bookings add-on covers the rest. I will shape the database so several rooms per booking needs no rebuild later. Guests enter adults and children separately; the hotelier sets a child age limit and an optional per-child nightly charge, which can be £0.

**Q3. Selling a count, or a real room.** The brief counts availability by room type per night. A count can say "one double free each night" for a three-night stay when no single double is free for all three nights, so the guest would have to change rooms mid-stay.
*Recommend:* only sell a stay when one physical room is free for every night. Before saying no, the system quietly reshuffles future bookings that staff have not pinned to a particular room.

**Q4. Charges the brief does not settle.**
(a) A late cancellation charge: automatic, or confirmed by a manager as a no-show charge is? *Recommend:* same as no-show. The system proposes, a manager or owner confirms.
(b) Under pay-on-arrival, may the saved card be charged for the balance at check-in? *Recommend:* yes, by a manager or owner only, and only because the terms the guest accepted will say so. Front desk records a payment taken at the desk or sends a payment link.

**Q5. Changing a confirmed stay.** Prices are frozen at booking, and staff can extend or shorten from the calendar.
*Recommend:* nights already booked keep their frozen price. Added nights are priced at today's rates and the guest's total rises by exactly that. A length-of-stay discount is not applied backwards. Shortening leaves any refund to staff, with the system suggesting the amount under the cancellation terms.

**Q6. Gaps in the roles table.**
*Recommend:* overriding a price or a restriction needs manager or owner. Front desk can create manual bookings at the calculated price, cancel bookings, and mark a no-show (the charge itself still needs a manager). Read-only users see guest names on the calendar but no contact details, register entries or notes.

**Q7. The add-on licence against "the hotel can leave".** A hotel that hosts on its own server controls that server completely, so "cannot edit" can only mean "cannot edit without it being detected". I would make the licence a digitally signed file: you sign it, the app checks the signature, and an altered licence is ignored. A determined developer could still change the code.
*Needs your decision:* when a hotel leaves you, do the add-ons it paid for keep working for ever? *Recommend:* yes, licences have no expiry. You should also decide, with legal advice, what licence the hotel gets to the code itself. That is a contract question the software cannot answer.

**Q8. "Powered by No Vacancies".** The brief does not mention a footer credit or the product name.
*Recommend:* a small "Powered by No Vacancies" credit in the website and booking-flow footer, switchable per hotel in the theme file. Tell me if you want it compulsory.

**Q9. Payment that lands after the hold has expired.** A guest can finish paying at minute 14 and the provider can confirm at minute 16. SumUp spreads its notification retries over more than two hours.
*Recommend:* once payment starts, the hold is extended until the provider gives a final answer, up to 30 minutes. If money arrives after the room has been sold to someone else, the system refunds in full automatically, emails the guest an apology and alerts staff.

**Q10. Matching guests by phone number.** The brief attaches a new booking to an existing guest when email or phone matches. Phone numbers are shared by families and offices, so this could merge two people and carry one person's marketing consent to another.
*Recommend:* attach automatically on email only. A phone-only match is shown to staff as a possible duplicate to merge by hand.

**Q11. Accounts the brief needs but does not name.** Three features need an outside account that somebody must own:
- off-server backup storage,
- an uptime check that runs from outside the server (a server cannot report its own death),
- the email-sending account.

*Recommend:* the hotel owns all three, as it owns its domain and payment account, and the setup wizard gains a "connect email" step with a test send. For hotels on your maintenance plan you may hold the backup and monitoring accounts for them, on the understanding these are handed over if they leave.

**Q12. Repository visibility.** See point 1 in the short version. *Recommend:* make it private now.

**Q13. SumUp.** *Recommend:* the order of work in section 4, and that you ask SumUp support about per-hotel activation.

**Q14. Saving a card on a booking that is already paid in full.** The brief saves a card on every online booking. On a non-refundable, pay-now booking there is nothing left to charge, and on SumUp it adds the £1 pending charge from gap 1.
*Recommend:* keep the rule as written for now, because it is your stated backstop. Revisit once you have seen the SumUp flow in the Phase 4 demo.

## 6. Assumptions I will work to unless you object

**Pricing**

- A1. Percentage rules compound in the fixed order. Base £80, season +20% gives £96, Friday +£15 gives £111, event +35% gives £149.85.
- A2. Where lead-time and length-of-stay rules both apply, lead time is applied first.
- A3. When two rules of the same type cover a night and their date ranges are the same length, the hotelier's priority number decides. The overlap warning asks for it.
- A4. After rounding, the price is checked against the floor and ceiling once more, so rounding can never push a price outside them.
- A5. The occupancy rule uses rooms sold and held at the moment of the quote, not counting the guest's own booking.
- A6. A guest's price is locked for 30 minutes from the results screen. This is what guarantees "the total never rises between steps" even when another booking tips the occupancy rule. If the lock lapses, the guest sees a clear "prices have been updated" message before continuing.
- A7. The 12-month preview shows prices "if booked today, at today's occupancy", and says so on screen.
- A8. Lead time is counted in whole days on the hotel's calendar, not the guest's.
- A9. Base rates, floors, ceilings and rules are drafted and published together. A manual price for a single night takes effect at once, because it is a deliberate one-off.
- A10. A named event's minimum stay is stored as a restriction linked to the event, so it is enforced in exactly one place.
- A11. Promo codes reduce room charges only, not extras.

**Money and tax**

- A12. The hotelier enters prices including VAT. The system works out the VAT inside each price for reports and the accounting export. Each extra can carry its own VAT rate.
- A13. The data model has a slot for compulsory charges such as a visitor levy, included in every total shown. See risk R10.

**Bookings and payments**

- A14. "Confirmed only when the provider's notification confirms" is read as "confirmed only when our server has checked the result with the provider". The check is triggered by the notification, by the guest returning from payment, and by a safety sweep every few minutes. Without this, one lost notification means a guest who has paid and has no booking.
- A15. Due-date charges run at 10:00 hotel time. There is no automatic second attempt; the guest gets the payment link and staff decide, as the brief says.
- A16. Limited-stock extras such as parking get the same database protection against overselling as rooms.
- A17. Cancellation terms are stored as structured values (free until N days before arrival; then first night, a percentage or the full stay), so the charge can always be shown to the guest as an amount.

**Security and data**

- A18. Payment keys are entered by the hotelier in the portal, so they are stored in the database, encrypted with a master key held in the server's environment file. This reconciles "secrets live in the environment file" with "the hotelier connects the provider".
- A19. The audit log records who changed which field on which record, not the personal values themselves. This lets the log stay untouchable while guest erasure still works.
- A20. Passport and identity document numbers are encrypted in the database as well as in backups.
- A21. Demo mode is a server setting. Only in demo mode can the ready-made owner and manager logins skip two-factor, and demo mode refuses live payment keys and always shows the banner. A live install cannot turn it on from the portal.
- A22. The register's "next destination" can be added at departure, which is when the 1972 Order asks for it.

**Order of work**

- A23. A basic Docker Compose file and demo seed appear in Phase 1 and grow each phase, so there is always a demo to show. Phase 7 hardens them. The brief lists both under Phase 7 but also asks for a demo from Phase 1.
- A24. The guest register form and the consent box are built with check-in (Phase 3) and the booking flow (Phase 4). Phase 6 then adds retention jobs, export, erasure, withdrawal links and the register report.
- A25. The booking flow in Phase 4 uses a clean neutral theme. It takes on the chosen visual direction in Phase 5.
- A26. The add-on tables in SCHEMA.md section J are outlines. Each is finalised when its add-on is built.

## 7. What I need from you, and when

| When | What | Why |
| --- | --- | --- |
| Now | Your answers to section 5 | To start Phase 1 |
| Now | Decide on repository visibility | Before code goes in |
| Before Phase 3 ends | A small server (2 processor cores, 4 GB memory, Ubuntu LTS) and a web address pointed at it | To host the demo you can open and show |
| Before Phase 4 | A Stripe account in test mode and a SumUp sandbox account, with their test keys saved as GitHub secrets. I will give you step-by-step instructions | The automated payment tests run on GitHub, which can reach the providers. My workspace cannot |
| Before Phase 5 | A yes or no on photo sourcing (risk R13) | Demo photography |
| Before Phase 7 | A storage account for off-server backups | Backup and restore tests |

**Where each acceptance test can be proven**

| Tests | Where they run |
| --- | --- |
| Pricing, availability, the 50-simultaneous-bookings test, roles, audit log, compliance | In my workspace and on GitHub, against a real PostgreSQL database |
| Stripe and SumUp tests | On GitHub only |
| Accessibility checks and screenshots | In my workspace and on GitHub |
| "Fresh server to working demo using only the runbook" and backup restore | On GitHub using a clean machine each run, then repeated on your server |

## 8. Risks you may have missed

- **R1. Whoever controls the server can read the database.** "No hidden account" is true inside the app, but on a server you run, you can reach guest data directly. That is normal for a hosting provider, and it is why you need a written data processing agreement with each hotel. You will probably also need your own registration with the ICO. Worth confirming with whoever advises you on data protection.
- **R2. One server, nightly backups.** If a server's disk fails at 6pm, a nightly backup loses that day's bookings. *Suggest:* hourly encrypted database backups in addition to the nightly full backup. It costs almost nothing.
- **R3. Security patching across many servers.** Each install is an internet-facing server holding personal data. Operating-system and application updates need applying on every one. For hotels that host without you, the contract should say who does this.
- **R4. One-off pricing against moving targets.** Stripe and SumUp change their systems over time, and SumUp says it may do so without notice. An install that is never updated will eventually stop taking payments. Hotels that decline maintenance need to be told this plainly at sale.
- **R5. Email deliverability.** Confirmation emails only arrive reliably if the hotel's domain is set up correctly for sending (the SPF, DKIM and DMARC records). The wizard's email step will check these and explain how to fix them.
- **R6. Disputed no-show charges.** A guest can dispute a no-show charge with their bank. The system will keep the evidence a hotel needs: the terms shown, the amount stated, and the time the guest agreed. Card schemes also have their own rules on no-show charges that the hotel's terms must fit. That is for the hotel to confirm with its provider.
- **R7. Hosting an existing WordPress site on the same server.** WordPress sites are a common target for attack. I will isolate it from the booking database, but a shared server is still shared. For existing sites I would steer hotels towards a static copy where possible.
- **R8. Manual entry of outside bookings.** You have locked this decision and I am not reopening it. It remains the most likely cause of a double booking in real use, and the product will be blamed. The wizard warning matters, and so does choosing direct-only hotels.
- **R9. "A real booking the same day."** A new Stripe or SumUp account can take days to be verified. The two-hour setup target holds only if the hotel's payment account is already active.
- **R10. Visitor levy.** In September 2026 the government confirmed it will legislate to let mayors and strategic authorities in England charge a levy on overnight stays. Whether and when Lancashire uses it is unknown. Assumption A13 means the product can show it inside the total price when it arrives.
- **R11. VAT on gift vouchers.** Whether VAT is due when a voucher is sold or when it is redeemed depends on the type of voucher. I will make this a setting and flag it in the accounting export. An accountant should confirm the right treatment.
- **R12. Review requests.** The 2024 Act the brief cites also covers fake and misleading reviews. The review-request email will go to every guest who stayed, never only the happy ones.
- **R13. Demo photography.** My build workspace cannot download from photo libraries. Either I give you a list of specific free-for-commercial-use photos to approve and you add them to the repository, or you supply photos. I will list sources in the repository either way.
- **R14. Accessibility of the payment forms.** The card fields are drawn by Stripe and SumUp, not by us. I will test them and report anything that falls short of WCAG 2.2 AA, but I cannot fix their forms.
- **R15. Card security paperwork.** Keeping card data off the server shrinks the hotel's obligations but does not remove them. Each hotel still completes its provider's annual card-security self-assessment.
- **R16. Disputes are invisible on SumUp.** See section 4, gap 5.

## 9. What happens next

On your approval I start Phase 1 on a new branch: the data model for rates and rules, the pricing engine and its tests, with no screens. At the end I will tell you what was built, what was not, and how to see it working.
