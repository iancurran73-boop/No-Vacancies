# Proposed database schema

**Status:** proposal for approval with the [Phase 0 plan](PLAN.md). Nothing has been created yet.

This lists every table, what it holds in plain English, its main fields and the rules the database itself enforces. Exact field types are settled in each phase's migration files.

## Conventions

- Every table has an `id`, a created time and an updated time. They are not repeated below.
- **Money** is whole pence in fields ending `_pence`. No decimals anywhere.
- **Percentages** are stored in hundredths of a percent, so 20% is `2000`. This avoids decimals too.
- **Stay nights** are calendar dates. A night belongs to the date the guest checks in. **Moments in time** (a payment, a login) are timestamps.
- Records that other records depend on are retired, not deleted, so history stays intact.
- "Encrypted" means encrypted inside the database with the master key from the server's environment file, in addition to backup encryption.

## A. Property and settings

| Table | Holds | Main fields | Rules |
| --- | --- | --- | --- |
| `property` | The hotel | Name, legal name, address, phone, email, timezone, currency, locale, check-in and check-out times, VAT registered, VAT number, VAT rate, default payment rule and its number of days, deposits on/off, deposit type and size, hold length (15 minutes), price rounding, child age limit, whether a manual booking may have no card, marketing consent box on/off and its wording, setup wizard progress, went-live date | The database allows exactly one row |
| `policy_document` | Booking terms, cancellation wording, privacy notice, cookie notice, voucher terms | Type, version number, title, text, published time, published by | A published version can never be edited. A change creates a new version, so each booking can point at the exact text the guest accepted |
| `mandatory_fee` | Any charge a guest cannot avoid, such as a future visitor levy | Name, how it is calculated (percent, per night, per stay, per person per night), value, VAT rate, active dates | Always included in every total shown |
| `channel` | Where a booking came from | Name, direct or outside, whether a card is needed, default commission, active, display order | Website, phone, walk-in, email, Booking.com, Expedia and Airbnb are created at install. The owner can add, rename and retire. A channel in use cannot be deleted |
| `retention_policy` | How long each kind of data is kept | Data type, period in months, the reason, whether a legal minimum applies | Drives the anonymisation job |
| `email_template` | The editable wording of each email | Key, subject, body, last edited by | One per email type |

## B. Rooms

| Table | Holds | Main fields | Rules |
| --- | --- | --- | --- |
| `room_type` | The unit guests book | Name, web address name, description, base occupancy, maximum occupancy, maximum adults, maximum children, price floor, price ceiling, display order, active | Floor cannot exceed ceiling |
| `room` | A physical room | Room type, name or number, floor, staff notes, display order, active | Belongs to exactly one room type |
| `amenity`, `room_type_amenity` | Amenities and which room types have them | Name, icon | |
| `media` | Uploaded photos | File location, description for screen readers, size, credit and source | Description is required, for accessibility |
| `room_type_media` | Which photos show on which room type | Display order | |

## C. Rates, rules and extras

| Table | Holds | Main fields | Rules |
| --- | --- | --- | --- |
| `rate_plan` | A way of selling a room | Name, description, includes breakfast, cancellation policy, payment rule (or "use the property default"), number of days, takes a deposit, requires payment in full, active, display order | |
| `rate_plan_room_type` | Which rate plans sell which room types | Active | |
| `cancellation_policy` | Structured cancellation terms | Name, free cancellation until N days before arrival and at what time, late cancellation charge (none, first night, percentage, full stay), no-show charge (same choices), non-refundable yes/no | |
| `cancellation_policy_version` | A frozen copy of a policy each time it changes | The values above, version number, the plain-English summary shown to guests | Never edited. Bookings point here |
| `rule_set` | A version of the hotel's whole pricing set-up | Version number, status (draft, published, archived), published time and by whom, note | Only one draft and one published set at a time |
| `base_rate` | Nightly starting price | Rule set, rate plan, room type, price in pence | One price per rate plan and room type in each rule set |
| `pricing_rule` | One pricing rule | Rule set, type (season, day of week, event, occupancy, lead time, length of stay, extra guest), name, room type or all, rate plan or all, date range, days of week, occupancy threshold, lead-time range in days, minimum nights, adult or child, adjustment type (percent or fixed), adjustment value (up or down), priority, event pack reference | Only the fields relevant to the rule's type may be filled. No field exists for anything about the guest, device or location, so such a rule cannot be created |
| `manual_price` | A price the hotelier fixed for one night | Room type, rate plan, night, price, reason, set by | One per room type, rate plan and night. Takes effect at once |
| `restriction` | Stay restrictions | Room type or all, date range, minimum stay, maximum stay, closed to arrival, closed to departure, the event rule it came from if any | Read by guest search and by admin through the same code |
| `event_pack_confirmation` | The owner's yearly confirmation of local event dates | Pack (blackpool), event, year, confirmed dates, confirmed by and when | Drives the "confirm this year's dates" prompt |
| `extra` | Optional add-on such as parking | Name, description, charge basis (per stay, per night, per person, per person per night), price, VAT rate, stock per night if limited, photo, active, display order | Never pre-selected; there is no "default on" field |
| `extra_room_type` | Which extras are offered with which room types | | |
| `promo_code` | Discount codes | Code, discount type and value, booking-date window, stay-date window, usage limit, times used, minimum nights, active | Code is unique ignoring capitals. Times used can never exceed the limit, enforced by the database |
| `promo_code_rate_plan` | Which rate plans a code works on | | |

## D. Availability

This is where the "never double book" guarantee lives.

| Table | Holds | Main fields | Rules |
| --- | --- | --- | --- |
| `room_night_claim` | One row for every room on every night it is taken | Room, night, kind of claim (hold, booking, block), and which hold, booking or block owns it | **The database allows only one row per room per night.** A second claim is refused by the database itself, whatever the application code does |
| `block` | A manual block | A room or a whole room type, date range, reason (maintenance, owner use, offline booking, out of service), note, created by | Creating a block writes its claims; removing it removes them |
| `extra_night_stock` | How many of a limited extra are taken each night | Extra, night, number claimed | Number claimed can never exceed the extra's stock |

How a sale works: the system opens a database transaction, takes a lock on the room type so simultaneous attempts queue in order, finds a room free for every night (reshuffling unpinned future bookings if that helps), writes the claims and commits. Fifty simultaneous attempts on the last room produce one success and forty-nine clean "sorry, just sold" answers. Even if that queueing code had a bug, the one-row-per-room-per-night rule would still refuse the second booking.

All of this sits behind one internal module, `availability`. Nothing else in the application may write to these tables. The future channel-sync adapter plugs into the same module.

## E. Quotes and bookings

| Table | Holds | Main fields | Rules |
| --- | --- | --- | --- |
| `quote` | A price shown to a guest and locked for a short time | Search dates, adults, children, room type, rate plan, the per-night working, total, rule set version, expiry time | Lets the total stay fixed between steps |
| `booking` | A booking | Reference, status (held, confirmed, checked in, checked out, cancelled, no-show), channel, channel's own reference, lead guest, check-in date, check-out date, adults, children, arrival time, guest requests, hold expiry, payment rule applied, balance due date, room total, extras total, compulsory fees total, promo discount, stay total, VAT included, deposit, commission, price override reason and by whom, restriction override reason and by whom, rule set version, rate plan, cancellation policy version, terms version, promo code, created by (staff member, or blank for a guest), cancelled time, reason and by whom, check-in and check-out times, secure self-service link (stored only as a fingerprint), group reference (for the add-on) | Channel is compulsory: the database refuses a booking without one. Check-out must be after check-in. Totals are written once and never recalculated |
| `booking_room` | The room on a booking | Booking, room type, assigned room, pinned by staff yes/no, adults, children | One per booking in the core product; the Group bookings add-on allows several |
| `booking_night` | The frozen price of each night | Booking room, night, final price, the full working (base rate, each rule applied in order, clamp, manual price, rounding) | Never changed after booking. This is the "explain every price" record |
| `booking_extra` | Extras on a booking | Booking, extra, name and price as they were at booking, quantity, total, VAT rate | Copied at booking, so later price changes do not alter it |
| `booking_fee` | Compulsory fees on a booking | Name, amount, VAT rate, as they were at booking | |
| `booking_guest` | Each person staying | Booking, name, lead guest yes/no, adult or child, link to a guest record if known | Feeds the guest register |
| `booking_status_change` | The booking's timeline | From status, to status, when, by whom, reason | Added to, never edited |
| `card_consent` | The guest's agreement to card-on-file terms | Booking, terms version, the exact wording shown, the amounts authorised (balance and its date, no-show charge, late cancellation charge), time agreed | Added to, never edited. A saved card may only be charged an amount listed here |

## F. Payments

| Table | Holds | Main fields | Rules |
| --- | --- | --- | --- |
| `payment_provider_account` | The hotel's connection to Stripe or SumUp | Provider, test or live, active or legacy, keys (encrypted), merchant reference, connected by and when | One active account at a time. A replaced account becomes "legacy" and keeps serving the bookings it took |
| `provider_customer` | The provider's reference for a guest | Guest, provider account, provider's customer reference | |
| `saved_card` | A card saved with the provider | Guest, booking, provider account, provider's card reference, brand, last four digits, expiry month and year, status | No card number or security code is ever stored. There are no fields for them |
| `payment` | Money received or attempted | Booking, provider account if any, kind (deposit, balance, full, no-show charge, late cancellation charge, voucher), method (card online, saved card, card at desk, cash, bank transfer, collected by channel, voucher), amount, status (pending, succeeded, failed, cancelled), provider reference, a unique request key, started by (guest, system or staff member), confirmed by (for no-show and late cancellation charges), failure reason | The unique request key means the same charge can never be taken twice |
| `scheduled_charge` | A future automatic charge | Booking, kind, due date, amount, status (scheduled, processing, charged, failed, cancelled), the payment it produced | One per booking and kind, so a due-date charge runs once only |
| `refund` | A refund | Payment, amount, reason, status, provider reference, unique request key, the amount the system suggested, issued by | Total refunded can never exceed the payment |
| `provider_event` | Every notification received from a provider | Provider account, the provider's event reference, type, received time, processed time, outcome | **The same event reference cannot be stored twice**, which is what makes repeated notifications harmless |
| `payment_link` | A secure link sent to a guest | Booking, purpose (pay balance, pay deposit, add card, update card), amount, expiry, used time; the link is stored only as a fingerprint | Single use |
| `dispute` | A chargeback notified by the provider | Payment, provider reference, status, amount | Stripe only; SumUp does not notify |

## G. Guests and compliance

| Table | Holds | Main fields | Rules |
| --- | --- | --- | --- |
| `guest` | A guest | First name, last name, email, phone, address (optional), country, current marketing consent, personal withdrawal link (fingerprint only), anonymised time, merged-into reference | Email matching ignores capitals |
| `guest_note` | Staff notes | Guest, author, time, text | Included in the guest's data export, and the screen says so |
| `consent_record` | Every time marketing consent is given or withdrawn | Guest, email or text, given or withdrawn, the exact wording shown, where it happened (booking flow, in person, withdrawal link), how (for in-person consent), time, recorded by, booking | Added to, never edited. The latest row is the guest's current position |
| `guest_register_entry` | The legal arrival record | Booking, full name, nationality, arrival date, whether British, Irish or Commonwealth, document type, document number (encrypted), place of issue, next destination, captured at desk or by online check-in, captured by, keep-until date | Survives guest erasure until its keep-until date, which is at least 12 months after arrival |
| `data_request` | Each export or erasure request | Guest, export or erasure, requested and completed times, handled by, what was kept and the legal reason | |
| `email_message` | Every email sent or queued | Recipient, template, booking, status (queued, sent, failed, captured by demo outbox), time | In demo mode nothing is sent; messages land here and show in the demo outbox |

## H. Users, security and audit

| Table | Holds | Main fields | Rules |
| --- | --- | --- | --- |
| `user` | A staff login | Email, name, password (hashed with Argon2id), role (owner, manager, front desk, read-only), status (invited, active, disabled), two-factor secret (encrypted), two-factor switched on time, maintenance access yes/no, last login, locked-until time | **The database refuses any change that would leave no active owner.** Maintenance access marks a user the owner created for you, so it is always visible and revocable |
| `user_invite` | Pending invitations | Email, role, expiry; link stored as a fingerprint | |
| `session` | Logged-in sessions | User, created, last active, expiry; stored as a fingerprint | Expires after inactivity |
| `recovery_code` | One-time codes for a lost authenticator | User, code (hashed), used time | |
| `login_attempt` | Recent login attempts | Account, time, succeeded or not | Used to slow repeated failures |
| `audit_log` | Who did what and when | Time, who (staff member, guest, system or provider), action, type of record, which record, summary, which fields changed | **Append-only. The database rejects every edit and delete, for every user including the owner.** Holds references and field names, not personal values |

## I. Website content

| Table | Holds | Main fields | Rules |
| --- | --- | --- | --- |
| `site_page` | A page of the website | Web address name, title, search description, kind (home, rooms, gallery, location, things to do, contact, policies), display order, published | |
| `site_block` | A section of a page | Page, type (text, image, gallery, map, list), content, display order | |
| `site_setting` | Site-wide choices | Chosen theme, logo, social links, footer credit on/off, analytics code if any | Analytics never loads before the visitor agrees |

Themes themselves are files in the code, not database rows, so restyling a hotel changes no code.

## J. Add-ons

Built in Phase 8. The switch-on tables are firm; the per-add-on tables are outlines.

| Table | Holds | Rules |
| --- | --- | --- |
| `addon_licence` | The signed licence you issue, listing which add-ons are on | Checked against a signature. An altered licence is ignored. Not editable in the portal |
| `addon_setting` | Each add-on's own settings | Kept when an add-on is switched off |
| `gift_voucher`, `voucher_transaction` | Vouchers sold, balances, redemptions, expiry | A voucher is a payment method, so redeeming one writes a `payment` and leaves the stay total unchanged |
| `booking_group`, `group_share` | A group booking and each guest's share to pay | Uses the same payment and deposit rules as any booking |
| `online_checkin` | A guest's pre-arrival submission | Writes to `guest_register_entry`, the same register as the desk |
| `event_listing`, `event_slot`, `event_booking` | Bar and event bookings with capacity | Capacity protected against overselling the same way as rooms |
| `review_request` | Review emails sent | One per stay |
| `accounting_export_run` | Each export file produced | |
| `campaign`, `campaign_recipient` | Marketing emails and who received them | Recipients are drawn only from guests with current consent |
| `sms_message` | Text messages sent or simulated | Booking reminders need no marketing consent; promotional texts do |
| `channel_connection`, `channel_room_mapping`, `channel_sync_log` | Channel sync set-up and history | Talks only to the `availability` module |

## K. Operations

| Table | Holds | Rules |
| --- | --- | --- |
| `job_run` | Each run of a scheduled job and its outcome | A failed run raises an alert |
| `backup_run` | Each backup: time, size, destination, outcome, last successful restore test | A missed or failed backup raises an alert |

The job queue itself keeps its own tables, managed by the pg-boss library.

## How the brief's entities map to this

| Brief entity | Tables |
| --- | --- |
| Property | `property`, `policy_document`, `mandatory_fee` |
| Room type, Room | `room_type`, `room`, `amenity`, `media` |
| Rate plan | `rate_plan`, `cancellation_policy`, `cancellation_policy_version` |
| Base rate | `base_rate` inside a `rule_set` |
| Pricing rule | `pricing_rule`, `manual_price`, `rule_set` |
| Restriction | `restriction` |
| Extra | `extra`, `extra_night_stock` |
| Promo code | `promo_code` |
| Booking | `booking`, `booking_room`, `booking_night`, `booking_extra`, `booking_guest`, `quote` |
| Payment | `payment`, `refund`, `saved_card`, `scheduled_charge`, `card_consent`, `provider_event` |
| Guest | `guest`, `guest_note`, `consent_record` |
| Guest register entry | `guest_register_entry` |
| User | `user`, `session`, `user_invite`, `recovery_code` |
| Audit log | `audit_log` |
