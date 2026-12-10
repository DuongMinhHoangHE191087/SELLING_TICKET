<p align="center"><img src="docs/assets/icon.svg" alt="SellingTicket" width="96" height="96"></p>

# SellingTicket (TicketBox) - event ticket sales web app

**English** | [Tiếng Việt](README.vi.md) | [Architecture](docs/ARCHITECTURE.md)

A Servlet/JSP web app (Jakarta EE 10, Tomcat) for selling event tickets: customers browse events and buy tickets with bank-transfer payment confirmed by a SePay webhook, organizers run their events, admins approve events, and staff check tickets in. Built for a PRJ301 course project (group 4, per the folder name used in the existing docs). UI copy is Vietnamese.

## Features

- Roles in code: customer, organizer, admin, support agent; per-event staff through the `EventStaff` table.
- Auth: register, login with session plus JWT cookie, Google OAuth, password change, login-attempt tracking.
- Events and ticket types: list, detail, create and edit by organizers, approve or reject by admins, categories, media upload (Cloudinary).
- Checkout with atomic stock reservation (`UPDLOCK, HOLDLOCK`) to avoid overselling; vouchers.
- Payment: pluggable providers (SePay QR / bank transfer), SePay webhook with API-key check and dedup, payment status polling, admin manual confirmation.
- My tickets, order confirmation, ticket check-in for organizers and staff.
- Support tickets, live chat over WebSocket, notifications, activity log.
- Admin and organizer dashboards: users, events, orders, vouchers, reports, settings, team.
- Security: CSRF filter, auth and role filters, security-headers filter, direct-JSP access blocked.

## Tech stack

Java 17, Jakarta Servlet 6.0, JSP with JSTL and custom tags, Tomcat, Microsoft SQL Server (JDBC), jBCrypt, a hand-written HMAC-SHA256 JWT, Cloudinary SDK, Ant through NetBeans. Libraries are referenced from `SellingTicketJava/src/webapp/WEB-INF/lib` in `nbproject/project.properties`, but no jar files are committed, so you must supply them (Servlet/JSP/JSTL API, jBCrypt, mssql-jdbc, Cloudinary and httpclient jars are listed there).

## Architecture summary

Filters (cache, security headers, CSRF, auth, organizer and staff access) front controllers grouped by actor; controllers call services; services call DAOs over a small pooled `DBContext`. Payment providers are registered in a factory. A WebSocket endpoint serves support chat. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Run locally

Requirements: JDK 17, Apache Tomcat 10.x, SQL Server, NetBeans (Ant).

1. Create the database: run `SellingTicketJava/database/schema/full_reset_seed.sql` (recreates `SellingTicketDB`, tables, indexes and sample data). For schema only use `ticketbox_schema.sql` (see `SellingTicketJava/database/README.md`).
2. Configure your own values in the properties files under `SellingTicketJava/src/java/` (`db.properties`, `seepay.properties`, `cloudinary.properties`, `google-oauth.properties`). Do not commit real credentials. Environment variables `TICKETBOX_JWT_SECRET`, `TICKETBOX_ADMIN_KEY`, `TICKETBOX_PLATFORM_FEE_RATE` are read by `AppConstants`.
3. Open `SellingTicketJava` in NetBeans, Clean and Build, Run on Tomcat. The documented Google redirect URI assumes `http://localhost:8080/SellingTicketJava`.

## Project structure

```
SellingTicketJava/
  src/java/com/sellingticket/   controller, service (payment/), dao, model, filter, security, util, websocket
  src/webapp/                   JSP pages (admin, organizer, staff), WEB-INF (web.xml, tags, lib), assets
  database/                     README and schema/ (the README also mentions migrations/ and seeds/, which are not in the repo)
  docss/                        existing Vietnamese teaching guides (00 to 18)
full_reset_seed.sql             another version of the reset-and-seed script at the repo root (differs from database/schema/full_reset_seed.sql)
```

## Contributors (from git history)

2 commits, both from the repo owner's account. Counts come from `git log`.
