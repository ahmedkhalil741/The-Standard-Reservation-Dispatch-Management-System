# The Standard Private Car Service

The website, booking system and dispatch for **The Standard Private Car Service LLC** — a family-run private car service in New Providence, New Jersey, founded by Hany Khalil.

Live at **[standardnj.com](https://standardnj.com)**.

This is not a brochure site with a contact form bolted on. It quotes a real fare, takes the booking, writes it to the company's records, puts it on the calendar, emails the owner, remembers the customer, tracks what they've earned, and hands the driver his ride sheet. The dispatch page is where the business is actually run from.

---

## The idea behind it

The Standard is aimed at people who want a trustworthy, professional ride without limousine prices — pricing in reach of a normal family, but with a driver who shows up and doesn't cancel on you at 4am.

It's also meant to be fair to the driver. On the big platforms a driver works hard for little and no respect. Here the passenger gets a better ride at a fair price *and* the driver is treated properly. Both halves matter; one without the other isn't the business.

Two principles run through the whole codebase, and most of the design decisions fall out of them:

**One price, agreed before you book.** No meter, no surge, tolls included, nothing added at the airport. So the fare has to be worked out server-side and has to come out the same everywhere it appears — the quote, the email, the calendar entry, the sheet.

**The relationship is the product.** Returning customers are recognised, their preferences are remembered, and what they've earned follows them. That's why there's a customer record at all rather than just a list of bookings.

---

## How it's built

Plain HTML, CSS and JavaScript on the front, served as static files. No framework, no build step for the pages themselves.

**Netlify** hosts it and runs the serverless functions. **Google Sheets is the database** — not a placeholder for a "real" one. It's the right tool here: the owner can open it on his phone, sort it, fix a typo, and do the year-end totals in it, which no admin panel would let him do as easily.

**Google Calendar** holds every ride so it shows up beside everything else in the day. **Resend** sends the mail. **Stripe** is in `package.json` and `create-checkout.js` is still in the repo, but online prepayment is on hold — cards on file live in Square instead, and no card number is ever stored anywhere in this project.

### Pages

| Page | Who it's for |
|---|---|
| `index.html` | The public site: fares, the fleet, Hany's story, and the two-step booking form |
| `policy.html` | Terms, cancellation tiers, waiting time, luggage, child seats, and the FAQ structured data |
| `dispatch.html` | **Private.** The owner's working screen — today's rides, driver assignment, fare edits, status, customer records |
| `admin-booking.html` | **Private.** Quick entry for a ride taken by phone, text or email, with the same fields as the public form |
| `feedback.html` | **Private.** A short form a passenger reaches from a link in their own message after a ride |

The three private pages are excluded in `robots.txt`, kept out of `sitemap.xml`, and — the part that actually matters — the functions behind them check `ADMIN_TOKEN` server-side before returning anything. robots.txt is housekeeping, not a lock.

---

## The functions

Everything in `netlify/functions/`. Files beginning with `_` are shared helpers, not endpoints.

### Shared helpers

| File | What it holds |
|---|---|
| `_sheet.js` | Reads and writes the sheet **by column header name, never by position**, so inserting a column doesn't silently corrupt everything. Also finds a booking by its ID, and protects text columns from being re-parsed as numbers |
| `_fare-calc.js` | The fare engine: the town rate card, airports, hourly, round trips, tolls, discounts |
| `_card-fee.js` | What each payment method costs to accept, and what that adds to the bill |
| `_loyalty.js` | The credit rules in one place |
| `_first-ride.js` | Whether this person has ridden before, and so whether the $10 comes off |
| `_booking-id.js` | Generates the `MMDD-XXXXXX` booking ID |
| `_calendar.js` | Finds a ride's calendar entry |
| `_drivers.js` | The drivers who can be assigned, read from the `Drivers` tab |
| `_email.js` | One place for the Resend plumbing |
| `_format.js` | Date and time formatting, so nobody reads a raw ISO string |

### Endpoints

**Taking a booking** — `quote.js` and `quote-fare.js` price a trip without writing anything down. `log-booking.js` writes it to the sheet, `add-to-calendar.js` puts it in the calendar, `send-booking-notification.js` emails the owner, `save-customer.js` creates or updates the customer's profile, and `get-customer.js` reads it back to prefill the form for a regular.

**Running the day** — `list-bookings.js` feeds the dispatch. `assign-driver.js` puts a ride on a driver's phone. `set-ride-status.js` marks it Completed, Cancelled or No-show, and awards the loyalty point on Completed. `update-booking.js`, `update-fare.js` and `update-customer.js` fix details, prices and customer records. `delete-booking.js` removes a row, with guards against deleting a completed ride.

**Looking after people** — `grant-credit.js` puts a birthday or win-back credit on an account. `save-feedback.js` records what the passenger said.

**Running on a schedule** — `daily-reminders.js` emails the owner each morning with who to reach out to today, because birthdays and quiet customers aren't triggered by anyone clicking anything. `weekly-backup.js` emails a CSV copy of every tab each Monday, because the sheet is the database and Google's version history only reaches back about a month.

**On hold** — `create-checkout.js`, Stripe, unused.

**One-off** — `backfill-booking-ids.js`, run once from the dispatch to give older rides an ID.

---

## The spreadsheet

One Google Sheet, four tabs. The code finds columns by their header text, so columns can be reordered or added without breaking anything — but **renaming a header will break the code that reads it.**

- **Bookings** — every ride, web and phone alike, with its booking ID, route, fare, payment method, status and driver
- **Customers** — one row per phone number: name, preferences, ride count, credit, birthday
- **Drivers** — who can be assigned a ride, one row each
- **Feedback** — what passengers said

Two gotchas worth knowing before touching it:

**A booking's row number is not its identity.** Delete a row and everything below shifts up, so a saved row number then points at somebody else's ride. That's what booking IDs are for, and why `_sheet.js` refuses rather than guessing when an ID doesn't match.

**Values written back get re-parsed.** `2026-11` becomes a date serial and a ten-digit phone number becomes scientific notation unless the text columns are protected, which `_sheet.js` does on every write.

---

## Setting it up

Environment variables, set in Netlify under **Site settings → Environment variables**:

**Google** — one service account is shared by the sheet and the calendar.

- `GOOGLE_SERVICE_ACCOUNT_EMAIL`
- `GOOGLE_SERVICE_ACCOUNT_KEY`
- `GOOGLE_SHEET_ID`
- `GOOGLE_CALENDAR_ID`

Enable the Google Sheets and Calendar APIs, then **share both the sheet and the calendar with the service account's email address** — this is the step that's easy to miss, and everything fails quietly without it.

**Email (Resend)**

- `RESEND_API_KEY`
- `OWNER_EMAIL`
- `FROM_EMAIL`

**Private pages**

- `ADMIN_TOKEN` — any long random string; treat it as a password. With it unset, the private functions refuse every request rather than falling open.
- `DRIVERS` — optional; the `Drivers` tab is the usual source.

**Payments (unused for now)**

- `STRIPE_SECRET_KEY`

`netlify.toml` sets the esbuild bundler and the two schedules: daily reminders at 12:00 UTC, weekly backup at 11:00 UTC on Mondays.

---

## Working on it

There's no build step for the site. Edit the HTML, commit, push, and Netlify deploys from `main`.

```
git add -A
git commit -m "what changed and why"
git push
```

The functions need `npm install` locally if you want to run them, and `netlify dev` to serve them.

A few conventions that are deliberate and worth keeping:

**The comments explain decisions, not syntax.** Most files open with why they exist and what was tried before. That history is the useful part — it stops the same mistake being made twice.

**Never put a number in two places.** A fare, a cancellation fee, a credit amount: one home each. Most of the bugs this project has had came from the same figure living in two files and drifting apart.

**Never add `aggregateRating` to the structured data by hand**, and never add a `geo` block or coordinates — the street address is deliberately not published.

**`business/` is gitignored** and stays that way. Nothing secret belongs in this repo.

---

## Status

Live and in daily use. Bookings come through the site, by phone and by text, and all of them land in the same place in the same shape.

Still open: online prepayment is on hold, and the homepage's example fares are sedan prices while the booking form offers the Suburban and the Tesla — worth reconciling.
