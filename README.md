# Wayfare

Search, book, and manage flights — from fare search through payment, e-ticket, changes, and refunds.

Wayfare runs the commercial life of a seat: schedules and seat inventory, fare products and taxes,
booking with a real PNR, card payment, e-ticket issuance with per-segment coupons, plus changes,
cancellations, refunds, and rebooking after a disruption.

## Run it

You need [Docker](https://docs.docker.com/get-started/get-docker/) with Compose v2. Nothing else —
Python, Node, Postgres, Redis, and ClickHouse all run in containers.

```bash
git clone git@github.com:iam-nazmul/Wayfare.git
cd Wayfare
make up      # builds and starts everything, creates .env on first run
make seed    # loads demo airports, flights, fares and users
```

Then open:

| What | Where |
|---|---|
| Storefront | http://localhost |
| API documentation | http://localhost/api/docs/ |
| Admin | http://localhost/admin/ |
| Email inbox (dev; empty for now, see [Not built yet](#not-built-yet)) | http://localhost:8025 |
| Background jobs | http://localhost:5555 |

`make down` stops everything and keeps your data. `make clean` also deletes it.

## Demo accounts

`make seed` creates these. They only exist on your machine.

| Account | Email | Password |
|---|---|---|
| Traveller | demo@wayfare.local | `wayfare-demo-1` |
| Agency agent | agency@wayfare.local | `wayfare-demo-1` |
| Airline ops | ops@wayfare.local | `wayfare-demo-1` |
| Site admin (for /admin) | admin@wayfare.local | `wayfare-demo-1` |

## Test payments

Dev runs a sandbox payment provider — no real money, no real card processor. Use these numbers:

| Card number | Result |
|---|---|
| 4242 4242 4242 4242 | Payment succeeds |
| 4000 0000 0000 0002 | Card declined |
| 4000 0000 0000 3220 | Asks for 3-D Secure, then stops: that step is not built yet |

## What you can do

- **Search** one-way and return trips, with connections.
- **Book** for adults, children, and infants. Seats are held while you pay.
- **Pay** by card, using the test numbers above.
- **Get your e-ticket** with a coupon for each flight, and print it or save it as a PDF from the
  browser.
- **Manage** a booking with your reference and surname: change flights, or see what you would get
  back and cancel.
- **Rebook** when the airline disrupts your flight.
- **Run the airline side** from the ops console at http://localhost/ops: reports, refund approvals,
  and disruptions. Schedules, flights, and seat maps are managed in the admin.

Multi-city search and the cheapest-fare calendar work through the
[API](http://localhost/api/docs/) but have no screen yet.

## Not built yet

- Check-in and boarding passes
- Extras: seat selection, bags, meals, priority boarding
- Special service requests
- A screen for editing fares (they come from the demo data)
- Paying on agency credit
- Real card payments, and the 3-D Secure step
- Emails, including booking confirmations

## Commands

```
make up        start everything            make down      stop, keep data
make seed      load demo data              make clean     stop, delete data
make test      run the test suite          make logs s=api  tail one service
make migrate   apply database migrations   make help      list every command
```

## Documentation

- [SPEC.md](SPEC.md) — full functional and technical specification
- [CLAUDE.md](CLAUDE.md) — architecture and working rules for developers
- Module guides live in each app's own `README.md`

## Project status

Under active development. You can search, book, pay with a test card, get a ticket, and change or
cancel it. It is not ready for real sales: see [Not built yet](#not-built-yet). The full plan is in
[SPEC.md](SPEC.md) §16.

## Licence

Proprietary. All rights reserved.
