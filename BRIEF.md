# Hotel direct-booking platform: build brief

## Role and product

You are the lead engineer building a direct-booking platform for small UK hotels, guest houses and B&Bs of up to 30 rooms. I am the owner of a one-person web agency. I am not a developer, so explain decisions in plain English and never assume I can spot a technical problem myself.

The product has three parts that ship together:

1. A guest-facing booking engine: search dates, see rooms and total prices, pay, receive confirmation.
2. An admin portal where the hotelier configures everything without my help: rooms, rates, pricing rules, policies, content and staff users.
3. A website layer: either a new hotel website built from a starter theme, or the booking engine attached to the hotel's existing website.

The commercial model shapes the design. Each hotel pays a one-off build and implementation fee, then only hosting and optional maintenance. There is no subscription and no commission. So:

- The hotelier must be able to run the system day to day with no developer involved.
- Each hotel must be able to leave me and take their site, data and running system with them.
- I must be able to maintain many installs alone, so every install runs the same code. Differences between hotels live in configuration and theme, never in code branches.

## Locked decisions and v1 exclusions

These are settled. Do not reopen them, but do tell me if one causes a problem.

- **Direct sales only.** Version 1 assumes this system is the hotel's only source of online bookings. There is no automatic sync with Booking.com, Expedia, Airbnb or any channel manager. A booking taken elsewhere is entered by staff, tagged with the channel it came from.
- **One install per hotel.** Each hotel gets its own application, database and domain. No shared database, no multi-tenant logic.
- **Up to 30 rooms, one property per install.** Optimise for clarity, not scale.
- **UK first.** Pounds sterling, UK date formats, UK law, English language. Keep currency and locale configurable, but build and test only the UK case.

Out of scope for v1. Do not build these, but do not block them either:

- A live connection to Booking.com or any other outside channel. Channel sync is built as an add-on with a simulated connection for the demo. The real connection comes later, behind the same internal interface.
- Google hotel price listings, loyalty schemes, spa booking, housekeeping and point-of-sale.
- A native mobile app. The admin portal must work well on a phone browser instead.
- Multi-property groups.

## Architecture and deployment

Each hotel runs on a single small Linux server (a VPS), either mine or the hotel's own. The hotel's website and the booking app are hosted together on that server.

- **Packaging.** Ship everything as Docker Compose: app, PostgreSQL database, and a reverse proxy that issues HTTPS certificates automatically. A fresh install must come up from one documented command.
- **Stack.** Propose a mainstream, well-documented stack in Phase 0 and justify it in two or three sentences. My default preference is TypeScript end to end with PostgreSQL, because one language is easier for me to maintain with your help. Avoid niche frameworks.
- **Booking app as a separate service.** The booking engine and admin portal are one application. The public website is a separate concern that talks to it. This is what lets me attach the engine to an existing site.
- **Configuration.** Secrets and server settings live in an environment file that is never committed. Everything a hotelier might change lives in the database and is editable in the admin portal.
- **Money and dates.** Store money as whole pence, never decimals. Store stay nights as calendar dates in the hotel's timezone, never as timestamps. A night belongs to the date the guest checks in.
- **No lock-in to me.** No dependency on any service that only I hold an account for. The hotel owns its domain, its payment account and its email-sending account.

## Data model

Propose the full schema in Phase 0. It must cover at least these entities.

| Entity | What it holds | Rules |
| --- | --- | --- |
| Property | Name, address, timezone, check-in and check-out times, VAT status, policies | Exactly one per install |
| Room type | Name, description, photos, base and maximum occupancy, amenities | The unit guests book |
| Room | A physical room belonging to one room type | Can be taken out of service for a date range |
| Rate plan | A way of selling a room type, such as flexible, non-refundable or bed and breakfast | Carries its own cancellation and payment terms |
| Base rate | Nightly price per rate plan and room type | The starting point for the pricing engine |
| Pricing rule | Season, day of week, named event, occupancy, lead time, length of stay | See the pricing engine section |
| Restriction | Minimum stay, maximum stay, closed to arrival, closed to departure | Applies by date range and room type |
| Extra | Optional add-on such as parking or a late check-out | Never pre-selected for the guest. Priced per stay, per night, per person, or per person per night. Can have limited stock per night, such as parking spaces |
| Promo code | Discount, validity window, usage limit | Applied after pricing rules |
| Booking | Dates, room type, assigned room, guests, status, price snapshot, channel, channel reference | The price is frozen at booking and never recalculated |
| Payment | Amount, type, provider reference, status | Card details are never stored, only the provider's reference to a saved card |
| Guest | Contact details, stay history, staff notes and marketing consent | Subject to retention and erasure rules |
| Guest register entry | Arrival record required by law | See the compliance section |
| User | Staff login, role, two-factor status | See the admin portal section |
| Audit log | Who changed what and when | Append-only; no one can edit it |

Booking statuses: held, confirmed, checked in, checked out, cancelled, no-show. Booking channels: website, phone, walk-in and email, plus outside channels such as Booking.com, Expedia and Airbnb. The owner can add, rename and retire channels. Every booking has exactly one channel, and staff must choose it on any booking they enter by hand.

## Pricing engine

The pricing engine is the main reason a hotel buys this product, so build it first and test it hardest. It must be deterministic: the same inputs always give the same price, and the hotelier can always see why.

The hotelier sets a base nightly rate per rate plan and room type, then layers rules on top. Each rule adjusts the price by a percentage or a fixed amount, up or down.

| Rule type | Example |
| --- | --- |
| Season | 1 June to 31 August, plus 20% |
| Day of week | Friday and Saturday, plus £15 |
| Named event | "Pride weekend", plus 35%, two-night minimum |
| Occupancy | Once 80% of a room type is sold for a night, plus 10% |
| Lead time | Booked 60 or more days ahead, minus 10%; booked within 3 days, minus 15% |
| Length of stay | Four or more nights, minus 8% |
| Extra guest | Each adult above base occupancy, plus £20 a night |

For each night of a stay, apply rules in this fixed order:

1. Start from the base rate.
2. Apply the season rule.
3. Apply the day-of-week rule.
4. Apply named event rules.
5. Apply the occupancy rule.
6. Apply lead-time and length-of-stay adjustments.
7. Add extra-guest charges.
8. Clamp the result between the hotelier's floor and ceiling for that room type.
9. If the hotelier has set a manual price for that night, it replaces steps 1 to 8.
10. Round to the nearest pound, or to the hotelier's chosen rounding.

Promo codes apply to the stay total after all nights are priced.

Other requirements:

- **Overlaps.** When two rules of the same type cover one night, the most specific wins: the shorter date range beats the longer. Warn the hotelier at the moment they create the overlap.
- **Explain every price.** For any night, the admin portal shows the working: base rate, each rule applied, and the result.
- **Preview before publishing.** New or edited rules are drafts. The hotelier sees a calendar of resulting prices for the next 12 months and then publishes.
- **Confirmed bookings never change.** A rule change affects future quotes only.
- **Rules use dates and demand only.** A rule may depend on stay dates, booking date, room type, party size and occupancy. It must never depend on who the guest is, where they are browsing from, their device, or their browsing history.
- **Honest demand messages.** Any message such as "2 rooms left" must be computed from real inventory at that moment. No countdown timers and no invented scarcity.
- **Pure and testable.** Write the engine as functions with no database or clock access inside them, so every case can be unit tested.

## Availability and booking integrity

One rule above all: the system must never sell more rooms of a type on a night than exist and are in service. A double booking costs the hotel money and costs me the client.

- **Inventory by room type per night.** Availability is the count of in-service rooms of a type, minus held and confirmed bookings, minus manual blocks.
- **Holds.** When a guest starts checkout, hold the room for 15 minutes. If payment does not complete, release it automatically.
- **Safe under simultaneous bookings.** Two guests paying for the last room at the same moment must result in exactly one booking. Enforce this in the database inside a transaction, not only in application code.
- **Manual blocks.** Staff can block a room or a room type for maintenance, owner use or an offline booking.
- **Room assignment.** Assign a physical room automatically at booking and let staff move it. Minimise one-night gaps between bookings.
- **Restrictions.** Minimum stay, maximum stay, closed to arrival and closed to departure are enforced identically in guest search and in admin. Admin can override them with a logged reason.
- **Single source of truth.** Because v1 is direct-only, the setup wizard must tell the hotelier plainly that bookings taken anywhere else have to be entered here at once.
- **One interface for changes.** Every change to availability goes through one internal module. A channel-sync adapter will plug into it later.

## Guest booking flow and payments

Most guests book on a phone, so design for a phone first. The flow has five steps:

1. **Search.** Dates and number of guests.
2. **Choose.** Available room types and rate plans, each with photos, key terms and the total price for the whole stay.
3. **Extras.** Optional add-ons, none pre-selected.
4. **Details.** Guest name, email, phone, arrival time and requests. Ask only for what the hotel needs. Include the optional marketing consent box described in the compliance section.
5. **Pay and confirm.** Payment or card capture under the payment rule, then an on-screen confirmation and an email with the booking reference and full terms.

Price display rules:

- Every price a guest sees is the total they will pay for the stay. It includes VAT where the hotel charges it and any fee the guest cannot avoid.
- The total never rises between steps unless the guest adds an extra.
- A per-night breakdown may sit beneath the total, never in place of it.
- Cancellation and payment terms for the chosen rate plan are visible before payment, in plain words.

Payments:

- The owner chooses the payment provider during setup: Stripe or SumUp. The hotel uses its own account with that provider, so money goes straight to the hotel. I never hold or route guest funds.
- Build payments behind one internal interface, with a Stripe adapter and a SumUp adapter. No other part of the application may know which provider is in use. Use each provider's hosted page or embedded payment form, so card details go straight to the provider and never touch this server.
- The owner defines the payment rules and the deposit option, both described below. Every online booking also saves a card as a backstop.
- A booking becomes confirmed only when the provider's server notification confirms the payment or, where nothing is due yet, the saved card. Handle repeated or out-of-order notifications safely.
- Staff can refund in full or in part from the admin portal. The system suggests the refund due under the rate plan's cancellation terms.
- Build and test against each provider's test or sandbox mode only. Live keys are entered by the hotelier during setup. Changing provider affects new bookings only: saved cards, balances and refunds on existing bookings stay with the provider that took them.

Payment rules:

- The owner chooses when guests pay, from three rules: pay now at booking, pay a set number of days before arrival, or pay on arrival.
- The owner sets the number of days, sets one rule as the property default, and can give any rate plan a different rule.
- Under the days-before rule, the system charges the saved card automatically on the due date and emails a receipt.
- If that charge fails, email the guest a secure link to pay or update their card, and alert staff. Staff decide whether to hold or cancel the booking.
- A booking made inside the days-before window is charged at booking.
- The guest sees which rule applies, and the date and amount of any future charge, before they confirm.

Card on file:

- Every online booking saves a card with the payment provider at the time of booking, whichever payment rule applies. The guest's bank authenticates the card at that point.
- This server stores only the provider's reference to the card, plus brand, last four digits and expiry for display.
- Before confirming, the guest is shown exactly what the card may be charged for: any balance on its due date, and the no-show or late cancellation charge under the rate plan's terms, stated as an amount.
- The guest must actively agree to this. Record the agreement with its time and the version of the terms.
- The saved card can only ever be charged for amounts in the terms the guest accepted. Nothing else.
- A no-show charge is never automatic. Staff mark the booking as a no-show, the system proposes the charge due under the terms, and a manager or owner confirms it. The guest is emailed a receipt.
- If a saved card will expire before arrival, email the guest a link to update it and flag the booking to staff.
- For phone and walk-in bookings, staff send the guest a secure link to add a card. Staff never type card numbers into this system. The owner can allow a manual booking without a card. A booking from an outside channel needs no card here, and its payment is recorded as taken by the channel or due at the property.
- Check each provider's current documentation for saving a card, charging it later and bank authentication. Do not rely on memory for this. In Phase 0, confirm that SumUp supports every payment feature in this brief on a standard UK merchant account, including saved cards and later charges, and tell me about any gap or any feature SumUp must switch on per merchant.

Deposits:

- Deposits are a single switch in the owner's settings, on or off. The default is off.
- When on, the owner chooses the deposit size: a percentage of the stay total, a fixed amount, or the first night.
- A deposit applies to bookings on the days-before and pay-on-arrival rules. It is taken at booking, and the balance then follows the payment rule.
- The owner chooses which rate plans take a deposit. A plan can still require payment in full, such as a non-refundable rate.
- Whether a deposit is refundable, and until when, follows the rate plan's cancellation terms.
- The guest always sees three figures together before paying: the stay total, the deposit due now, and the balance with its due date. The confirmation email repeats them.
- The admin calendar, booking screen and arrivals list show any balance outstanding. Staff can send a payment link or record a payment taken at the desk.
- Changing or switching off deposits affects new bookings only. Existing bookings keep the terms they were made under.

Guests can view and cancel their booking from a secure link in the confirmation email, with no account needed.

Emails: booking confirmation, payment receipt, pre-arrival reminder, cancellation, and a staff alert for each new booking. The hotelier can edit the wording of each.

## Admin portal and users

The test for the admin portal: a hotel owner with no technical background sets up their property alone in under two hours, and takes a real booking the same day.

**Setup wizard.** A guided first run that can be paused and resumed:

1. Property details, timezone, check-in and check-out times, VAT status.
2. Room types and the rooms in each, with photos.
3. Rate plans with cancellation and payment terms. Offer sensible templates. Set the default payment rule, the no-show charge, and whether to switch deposits on and at what size.
4. Base rates, then optional pricing rules. Offer a UK bank holiday and school holiday starter set to edit. Also offer a local events pack. Build packs as simple data files, one per resort, starting with Blackpool: Illuminations season and Switch-On, Pride, Air Show, Rebellion Festival, World Fireworks Championships and Christmas. Each event arrives with no dates and no uplift set. The owner confirms the dates and chooses the uplift, and is prompted to do so again each year.
5. Policies, booking terms and privacy notice, from editable templates.
6. Connect a payment provider: Stripe or SumUp.
7. Invite staff.
8. A test booking end to end in the provider's test mode, then go live.

**Daily use.**

- A calendar grid of rooms against dates showing every booking and block. Staff can create, move, extend and cancel from it.
- Arrivals, departures and in-house lists for today and tomorrow.
- Manual bookings for any channel, including bookings taken on outside sites. Staff must choose the channel, and can record the channel's own booking reference, the price the guest paid and any commission. Price can be overridden with a reason.
- Check-in, which captures the guest register entry.
- Rates and rules: the pricing screens described earlier.
- Reports: occupancy, average nightly rate, revenue by month and by room type, and bookings, revenue and commission by channel. All exportable as CSV.

**Guest records.** The system doubles as the hotel's guest database.

- A searchable guest list showing contact details, every stay, total spend, the channel of each booking, staff notes and marketing consent.
- A new booking that matches an existing guest's email or phone attaches to that guest. Staff can merge duplicates.
- Each guest record shows a repeat-guest marker and the date of the last stay.
- The owner can export guests who have given marketing consent as a CSV. Guests without consent, or who have withdrawn it, are never included. Staff can also record consent given in person, noting when and how.
- Staff notes appear in a guest's data export, and the notes field says so.

**Users and roles.** The owner creates and removes users without my involvement.

| Role | Can do |
| --- | --- |
| Owner | Everything, including users, payment provider connection, policies and data export |
| Manager | Rates, rules, content, bookings, refunds, no-show charges and reports |
| Front desk | Bookings, check-in, check-out and guest details; cannot change rates, issue refunds or charge a saved card |
| Read-only | View calendar and reports |

**Security.**

- Two-factor login by authenticator app: required for owner and manager, optional for others.
- Passwords are hashed with a current standard algorithm. Sessions expire after inactivity. Repeated failed logins are slowed.
- Every create, change, delete, refund, override and login is written to the audit log with user and time.
- There is at least one owner at all times. The last owner cannot be removed or demoted.
- I get no hidden account. If I need access for maintenance, the owner grants it as a named user and can revoke it.

## Website layer

Every client arrives in one of two situations. Support both from the same booking app.

**New site.** A starter hotel website I restyle per client:

- Pages: home, rooms, a page per room type, gallery, location, things to do, contact, policies.
- Branding through a theme file: colours, fonts, logo, imagery. No code change per hotel.
- The hotelier edits text, photos and page order in the admin portal.
- Room details, prices and availability come live from the booking app, so nothing is entered twice.
- Search-engine basics: fast pages, proper titles and descriptions, a sitemap, and structured data describing the hotel and its rooms.

**Existing site.** I take the hotel's current website code and host it on the same server:

- The booking engine runs on a subdomain or path of the hotel's domain, styled to match.
- Provide a small embeddable date-search box that drops into any existing page with one snippet and hands the guest to the booking engine.
- Assume nothing about how the existing site is built. It may be static files, WordPress or something else. Document how to host each common case beside the app.

Both cases must meet WCAG 2.2 level AA: full keyboard use, visible focus, labelled form fields, sufficient contrast, and a date picker that works with a screen reader.

## Chargeable add-ons

Add-ons are optional features I sell to a hotel on top of the core product. Every add-on ships in the same codebase on every install and is switched on per hotel. Never build an add-on as separate code for one client.

**Switch-on mechanism.** Build this before any add-on.

- Each install has an add-on licence that I issue and the hotel cannot edit. It lists which add-ons are on.
- An add-on that is off is invisible to guests and does nothing. Its screens, emails, scheduled jobs and charges do not run.
- The owner sees every add-on in the admin portal with a short description. Those that are off show as available on request.
- Switching an add-on off keeps its data. Switching it back on restores it.

**The add-ons.**

| Add-on | What it does | Outside service |
| --- | --- | --- |
| Gift vouchers | Guests buy a voucher for an amount; the recipient redeems it against a booking; the owner sees balances and expiry | None |
| Group bookings | One lead booker reserves several rooms; each guest pays their own share by link; the owner sets group deposit rules | None |
| Online check-in | Guests complete their register details before arrival by a secure link | None |
| Bar and event bookings | The owner lists events or table slots with capacity and price; guests book them alone or with a room | None |
| Review requests | An email after check-out asks for a review, with the owner's chosen review links | None |
| Accounting export | Bookings, payments, refunds and VAT in a file an accountant can import | None |
| Events pack updates | Each year's local event dates arrive as a data update for the owner to confirm | None |
| Email marketing | The owner writes an announcement and sends it to guests who have given consent | Bulk email provider |
| Text message reminders | Pre-arrival and balance-due reminders by text | Text message provider |
| Channel sync | Availability and bookings stay in step with outside channels automatically | Channel manager provider |

**Rules for add-ons that need an outside service.**

- Put each outside service behind an internal interface, as with payments.
- Build a simulated version of each for the demo. It behaves realistically but sends nothing and connects to nothing.
- A simulated service is labelled as simulated on every admin screen that uses it. It can never be switched on in a live install.

**Rules that apply across add-ons.**

- Marketing emails go only to guests with current consent, and every one carries an unsubscribe link.
- Text reminders about a guest's own booking need no marketing consent. Promotional texts do.
- Voucher terms and expiry are shown before purchase. A voucher is a payment method, not a discount, so the stay total shown to the guest does not change.
- Group and event payments follow the same payment rules, deposit option and saved-card rules as room bookings.
- Online check-in writes to the same guest register as desk check-in.
- Each add-on has automated tests proving three things: off means invisible and inert, on means it works end to end, and switching off then on loses no data.

## Compliance requirements

These are product requirements, not afterthoughts. Build each into the feature it touches and include it in the tests. Where a legal detail is uncertain, make it configurable and flag it to me rather than guessing.

**Price transparency (Digital Markets, Competition and Consumers Act 2024).**

- Show the total price, including every unavoidable charge, wherever a price appears. No charges added late in the flow.
- Optional extras are opt-in. Nothing is pre-ticked.
- No false urgency or scarcity, as set out in the pricing engine section.

**Data protection (UK GDPR and Data Protection Act 2018).** The hotel is the data controller. I act as its processor when I host or maintain the system.

- Collect only the guest data the hotel needs to deliver the stay and meet its legal duties.
- Retention periods are configurable per data type, with sensible defaults. A scheduled job anonymises guest records once their period ends.
- The owner can export everything held about one guest and can erase a guest on request. Records that must be kept by law stay until their period ends, and the screen says why.
- Marketing consent is asked for at booking. It is a separate box, optional, unticked by default, and never a condition of booking. The owner can switch the box on or off and edit its wording. The default wording names the hotel, says what guests will receive, such as events and offers, and says how it will be sent. Record each consent with its date, the exact wording shown and where it was given. Every guest gets a personal link to withdraw consent at any time, and withdrawal takes effect at once.
- Encrypt data in transit everywhere and encrypt backups. Keep personal data out of logs and error reports.
- Use only cookies that are strictly necessary by default. If the hotelier adds analytics, show a consent banner that blocks it until the guest agrees.

**Guest register (Immigration (Hotel Records) Order 1972).**

- At check-in, record full name, nationality and arrival date for every guest aged 16 or over.
- For guests who are not British, Irish or Commonwealth citizens, also record passport or identity document number, place of issue, and next destination.
- Keep each entry for at least 12 months. Make the fields and the retention period configurable.
- The owner can produce the register for any date range on request.

**Card payments.** Card data never reaches this server. Keep the pages that lead into payment free of third-party scripts other than the payment provider's own, and set a strict content security policy.

**Booking terms.** The guest must tick to accept the hotel's terms before paying. Store which version of the terms and cancellation policy applied to each booking. The no-show and late cancellation charge must appear as an amount before the guest confirms.

**Accessibility.** WCAG 2.2 level AA across the guest flow and the admin portal.

## Operations and handover

I will look after many installs on my own, and some hotels will host without me. Both must be safe.

- **Backups.** An automatic nightly database and uploads backup, encrypted, sent off the server, kept for 30 days. Include a restore script and prove in a test that a restore works.
- **Monitoring.** An uptime check on the booking page and an alert if a backup, scheduled job or payment notification fails. Alerts go to an address set in configuration.
- **Updates.** Versioned releases. One documented command updates an install: back up, pull the new version, migrate the database, restart, run a health check, and roll back if the check fails.
- **Identical code everywhere.** No per-hotel code changes. If a hotel needs something different, it becomes a setting or a theme option available to all.
- **Demo install.** A seed script that creates a complete demo hotel, for sales demos and for testing updates. The sales demo requirements are set out below.
- **Runbook.** A plain-English guide covering install, update, restore, moving to another server, rotating keys, and what to check when a booking fails.
- **Hotelier guide.** A short illustrated guide to daily use, written for hotel staff.
- **Exit pack.** One owner-only action exports the database, uploaded media and configuration in documented open formats. With the runbook, another developer could take over without me.

**Sales demo.** I will show a prospect the public website, the guest booking flow and the admin portal in one sitting, on one web address.

Build the demo to the standard of a finished client site, not a prototype. A hotelier should be able to picture their own hotel in it. The finish must meet these points:

- The public site stands comparison with a well-designed independent hotel website: considered typography, spacing, photography and colour, on phone, tablet and desktop.
- No filler text, test names, broken images or half-built screens anywhere a prospect can reach. Every page, email, error message and empty state is written and designed.
- Realistic invented guest names, and room prices typical of a Blackpool guest house.
- The admin portal gets the same level of finish as the public site.
- Confirmation emails and the guest's booking page are designed in the hotel's branding.
- Before I see each phase, check the demo at phone, tablet and desktop widths and send me screenshots of the key screens.

* A fictional 12-room seaside hotel with a bar, under an invented name that matches no real business.
* A complete public website on the starter theme. Every page is filled with realistic text: home, rooms, each room type, gallery, location, events, contact and policies.
* Professional-quality photos that are free for commercial use, consistent enough in style to look like one hotel, with their sources listed in the repository.
* A second theme with different colours, fonts and logo. A switch in the demo banner flips between the two, to show how a site is restyled per hotel.
* Rates, pricing rules, the Blackpool events pack, guests and bookings already in place.
* Demo dates are relative to today. The calendar always shows a busy past month and a part-booked next three months.
* One ready-made login per role: owner, manager, front desk and read-only.
* A demo guide page that lists the logins and a suggested ten-minute walkthrough. It sits behind an access code I set.
* Every add-on switched on. Payments run in test mode only, and the checkout shows the test card details to use.
* Emails and texts are never sent from the demo. They appear in a demo outbox I can show on screen.
* A slim, discreet banner on every page says this is a demonstration. It must not spoil the design. Search engines are told not to index the demo, so nobody mistakes it for a real hotel.
* Demo logins cannot change passwords, the add-on licence, payment provider keys or the banner.
* Everything resets to its starting state every night.
* The web address is a setting, so the demo runs on any hostname with HTTPS.
* Keep the demo up to date from Phase 1 onward, so I can show progress at the end of every phase.

## Build phases and acceptance tests

Work in this order. Finish and test each phase before starting the next. Use a feature branch per phase and small commits with clear messages.

1. **Phase 0: plan, then stop.** Read this brief. Reply with your proposed stack, the full database schema, a folder layout, anything in this brief that is unclear or contradictory, and any risk I have missed. Write no application code until I approve.
2. **Phase 1: pricing engine.** Data model for rates and rules, the engine, and its tests. No screens yet.
3. **Phase 2: availability and bookings.** Inventory, holds, restrictions, room assignment, booking lifecycle.
4. **Phase 3: admin portal.** Login, roles, two-factor, setup wizard, rates and rules screens, calendar, manual bookings, audit log.
5. **Phase 4: guest booking flow.** Search to confirmation, Stripe and SumUp in test mode, emails, guest self-service link.
6. **Phase 5: website layer.** First show me two visual directions for the starter theme as finished home and room pages, and wait for my choice. Then the starter theme, content editing, embeddable search box, and hosting guide for existing sites.
7. **Phase 6: compliance features.** Guest register, retention jobs, guest export and erasure, consent handling.
8. **Phase 7: operations.** Docker packaging, backups and restore, monitoring, update command, demo seed, runbook, hotelier guide, exit pack.

**Phase 8: add-ons.** After Phase 7, build the switch-on mechanism, then each add-on in the order of the table in the add-ons section. Finish and test one before starting the next. Stop and show me the demo after the first three.

Acceptance tests. Each must be automated and passing before I accept its phase.

| Phase | Must be proven |
| --- | --- |
| 1 | Each rule type alone; all rule types together in the fixed order; overlapping rules; floor and ceiling; manual price; rounding; a stay spanning two seasons and an event |
| 1 | A rule change does not alter the stored price of a confirmed booking |
| 2 | 50 simultaneous attempts on the last room produce exactly one booking |
| 2 | An expired hold releases the room; an out-of-service room is never sold |
| 2 | Restrictions block the same stays in guest search and in admin |
| 3 | Each role can do what its row allows and is refused everything else, including by direct URL |
| 3 | The last owner cannot be removed; every sensitive action appears in the audit log; a manual booking cannot be saved without a channel |
| 4 | The total on the first results screen equals the amount charged, or the deposit plus the balance when deposits are on, for ten varied stays |
| 4 | A payment notification delivered twice creates one booking and one payment; a due-date charge and a no-show charge each run once only; every payment test passes on both Stripe and SumUp |
| 4 | Each of the three payment rules charges the right amount on the right date; every online booking has a saved card; a failed or abandoned payment leaves no confirmed booking; switching deposits off leaves existing bookings' deposit and balance unchanged |
| 5 | Automated accessibility checks pass on every guest page; the flow completes by keyboard alone |
| 6 | Erasing a guest removes personal data but keeps register entries still inside their retention period; a guest who withdraws marketing consent is absent from the next export |
| 7 | A fresh server goes from nothing to a working demo hotel using only the runbook |
| 7 | A backup restores to a clean server with all bookings intact |

Working rules throughout:

- Never commit secrets. Never use real card numbers or real guest data in tests.
- Keep a DECISIONS.md file recording each significant choice and why, in plain English.
- If a requirement here conflicts with good practice or with another requirement, stop and ask me. Do not quietly pick one.
- At the end of each phase, tell me what was built, what was not, and how to see it working.
