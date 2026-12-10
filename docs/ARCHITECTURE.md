# Architecture - SellingTicket (TicketBox)

> Every claim below cites `path:line` in this repository (checked against commit `50516c9` plus this change). Mermaid diagrams are written for GitHub's renderer; rendering was not verified before push. The Vietnamese teaching guides in `SellingTicketJava/docss/` were used only as a guide to where to look; the claims here come from the source.

## 1. System context

```mermaid
flowchart LR
  cust["Customer"]
  org["Organizer"]
  staff["Event staff"]
  sup["Support agent / Admin"]
  app["SellingTicketJava - Servlet 6 / JSP on Tomcat"]
  db[("Microsoft SQL Server: SellingTicketDB")]
  sepay["SePay (bank transfer webhook)"]
  goog["Google OAuth 2.0"]
  cld["Cloudinary"]
  cust --> app
  org --> app
  staff --> app
  sup --> app
  app --> db
  sepay --> app
  app --> goog
  app --> cld
```

- Servlet 6.0 web app on Tomcat, Java 17: `SellingTicketJava/src/webapp/WEB-INF/web.xml:2`, `SellingTicketJava/nbproject/project.properties:71`, `SellingTicketJava/nbproject/project.properties:48`.
- Actors in the code: roles `customer`, `organizer`, `admin`, `support_agent`; "staff" is per-event through the `EventStaff` table rather than a separate DB role: `SellingTicketJava/database/schema/ticketbox_schema.sql:463`, filter `SellingTicketJava/src/java/com/sellingticket/filter/StaffAccessFilter.java:23`.
- SePay webhook: `SellingTicketJava/src/java/com/sellingticket/controller/api/SeepayWebhookServlet.java:44`. Google OAuth servlet: `SellingTicketJava/src/java/com/sellingticket/controller/GoogleOAuthServlet.java:36`. Cloudinary wrapper: `SellingTicketJava/src/java/com/sellingticket/util/CloudinaryUtil.java:21`.
- Secrets and settings are read from `.properties` files on the classpath (`db.properties`: `SellingTicketJava/src/java/com/sellingticket/util/DBContext.java:20`) or from environment variables `TICKETBOX_JWT_SECRET`, `TICKETBOX_ADMIN_KEY`, `TICKETBOX_PLATFORM_FEE_RATE` (`SellingTicketJava/src/java/com/sellingticket/util/AppConstants.java:144`, `SellingTicketJava/src/java/com/sellingticket/util/AppConstants.java:161`, `SellingTicketJava/src/java/com/sellingticket/util/AppConstants.java:128`).

## 2. Components and layers

```mermaid
flowchart TB
  subgraph Filters
    F1["CacheFilter (static)"]
    F2["SecurityHeadersFilter /*"]
    F3["CsrfFilter (forms)"]
    F4["AuthFilter (session, then JWT cookie)"]
    F5["OrganizerAccessFilter, StaffAccessFilter"]
    F6["ProtectedJspAccessFilter"]
  end
  subgraph Controllers["controller/"]
    C1["public + customer"]
    C2["organizer/"]
    C3["admin/"]
    C4["staff/"]
    C5["api/ (JSON, webhook)"]
  end
  subgraph Services["service/"]
    S1["Order, Ticket, Event, User, Voucher"]
    S2["payment/ PaymentFactory -> Seepay | BankTransfer"]
    S3["Auth token, CheckIn, Chat, Notification"]
  end
  subgraph DAO["dao/ (BaseDAO + DBContext pool)"]
    D1["Order, TicketType, Event, User, ..."]
  end
  WS["websocket/ChatWebSocketEndpoint"]
  Filters --> Controllers --> Services --> DAO --> DB[("SQL Server")]
  WS --> Services
```

- Filter registration: `SellingTicketJava/src/webapp/WEB-INF/web.xml:12`, `SellingTicketJava/src/webapp/WEB-INF/web.xml:52`, `SellingTicketJava/src/webapp/WEB-INF/web.xml:64`, `AuthFilter` `SellingTicketJava/src/webapp/WEB-INF/web.xml:113`; annotation-registered filters `SellingTicketJava/src/java/com/sellingticket/filter/OrganizerAccessFilter.java:23`, `SellingTicketJava/src/java/com/sellingticket/filter/StaffAccessFilter.java:23`. Filter classes: `SellingTicketJava/src/java/com/sellingticket/filter/CsrfFilter.java:24`, `SellingTicketJava/src/java/com/sellingticket/filter/AuthFilter.java:34`, `SellingTicketJava/src/java/com/sellingticket/filter/ProtectedJspAccessFilter.java:21`.
- `AuthFilter` checks the session first, then JWT cookies (class comment at `SellingTicketJava/src/java/com/sellingticket/filter/AuthFilter.java:34`); JWT uses HMAC-SHA256 implemented in plain Java (`SellingTicketJava/src/java/com/sellingticket/util/JwtUtil.java:21`); token service `SellingTicketJava/src/java/com/sellingticket/service/AuthTokenService.java:26`; login throttling `SellingTicketJava/src/java/com/sellingticket/security/LoginAttemptTracker.java:25`.
- Controllers per actor: `controller/` (public, checkout, profile), `controller/organizer`, `controller/admin`, `controller/staff`, `controller/api`. Login: `SellingTicketJava/src/java/com/sellingticket/controller/LoginServlet.java:18`; checkout: `SellingTicketJava/src/java/com/sellingticket/controller/CheckoutServlet.java:31`.
- Database access: `DBContext` is a small connection pool over `DriverManager` whose `close()` returns the connection to the pool: `SellingTicketJava/src/java/com/sellingticket/util/DBContext.java:31`.
- Payment providers are pluggable: `SellingTicketJava/src/java/com/sellingticket/service/payment/PaymentProvider.java:10`, registered in `SellingTicketJava/src/java/com/sellingticket/service/payment/PaymentFactory.java:32` (`SeepayProvider` `SellingTicketJava/src/java/com/sellingticket/service/payment/SeepayProvider.java:22`, `BankTransferProvider` `SellingTicketJava/src/java/com/sellingticket/service/payment/BankTransferProvider.java:13`; unknown methods fall back to bank transfer).
- Realtime support chat: `SellingTicketJava/src/java/com/sellingticket/websocket/ChatWebSocketEndpoint.java:28`; check-in: `SellingTicketJava/src/java/com/sellingticket/service/CheckInService.java:20`, `SellingTicketJava/src/java/com/sellingticket/controller/organizer/OrganizerCheckInController.java:38`, `SellingTicketJava/src/java/com/sellingticket/controller/staff/StaffCheckInController.java:33`.

## 3. Main flow: buying a ticket and paying by transfer

```mermaid
sequenceDiagram
  participant C as Customer
  participant F as Filters (Csrf, Auth)
  participant K as CheckoutServlet
  participant O as OrderService / OrderDAO
  participant D as SQL Server
  participant S as SePay
  participant W as SeepayWebhookServlet
  C->>F: POST /checkout
  F->>K: authenticated, CSRF ok
  K->>O: create order
  O->>D: one transaction: reserve stock with UPDLOCK,HOLDLOCK + insert order and items
  K-->>C: payment-pending page (QR / bank info)
  C->>S: bank transfer
  S->>W: POST /api/seepay/webhook (Authorization: Bearer key)
  W->>D: dedup row, verify amount, confirm order
  C->>K: polls /api/payment/status
```

- Checkout POST handler: `SellingTicketJava/src/java/com/sellingticket/controller/CheckoutServlet.java:115`; order creation service `SellingTicketJava/src/java/com/sellingticket/service/OrderService.java:41`; atomic reservation `createOrderAtomic` `SellingTicketJava/src/java/com/sellingticket/dao/OrderDAO.java:27` using `UPDATE TicketTypes WITH (UPDLOCK, HOLDLOCK)` at `SellingTicketJava/src/java/com/sellingticket/dao/OrderDAO.java:29` (same pattern at `SellingTicketJava/src/java/com/sellingticket/dao/TicketTypeDAO.java:130`).
- Webhook handler `SellingTicketJava/src/java/com/sellingticket/controller/api/SeepayWebhookServlet.java:78` rejects a request whose `Authorization` header is not `Bearer <api key>` (`SellingTicketJava/src/java/com/sellingticket/controller/api/SeepayWebhookServlet.java:87`), limits body size (`SellingTicketJava/src/java/com/sellingticket/controller/api/SeepayWebhookServlet.java:48`) and de-duplicates via `SeepayWebhookDedupDAO` (`SellingTicketJava/src/java/com/sellingticket/controller/api/SeepayWebhookServlet.java:54`, table `SellingTicketJava/database/schema/ticketbox_schema.sql:327`).
- The payment page polls `SellingTicketJava/src/java/com/sellingticket/controller/api/PaymentStatusServlet.java:36`; a manual confirmation path exists at `SellingTicketJava/src/java/com/sellingticket/controller/api/PaymentStatusServlet.java:74`, and admins can confirm payments through `SellingTicketJava/src/java/com/sellingticket/controller/api/AdminConfirmPaymentApiServlet.java:30`.

## 4. Data model (SQL Server)

```mermaid
erDiagram
  Users ||--o{ Orders : "user_id"
  Events ||--o{ Orders : "event_id"
  Events ||--o{ TicketTypes : "event_id"
  Orders ||--o{ OrderItems : "order_id"
  OrderItems ||--o{ Tickets : "order_item_id"
  Orders ||--o{ PaymentTransactions : "order_id"
  Events ||--o{ EventStaff : "event_id"
  Users ||--o{ SupportTickets : "user_id"
```

- Foreign keys drawn above: `SellingTicketJava/database/schema/ticketbox_schema.sql:229`, `SellingTicketJava/database/schema/ticketbox_schema.sql:230`, `SellingTicketJava/database/schema/ticketbox_schema.sql:191`, `SellingTicketJava/database/schema/ticketbox_schema.sql:261`, `SellingTicketJava/database/schema/ticketbox_schema.sql:284`, `SellingTicketJava/database/schema/ticketbox_schema.sql:316`, `SellingTicketJava/database/schema/ticketbox_schema.sql:470`, `SellingTicketJava/database/schema/ticketbox_schema.sql:504`.
- Schema has 24 `CREATE TABLE` statements (`database/README.md` says the full reset script creates 21 tables; `full_reset_seed.sql` also contains 24 `CREATE TABLE` statements): `SellingTicketJava/database/schema/ticketbox_schema.sql:26`, `SellingTicketJava/database/schema/ticketbox_schema.sql:133`, `SellingTicketJava/database/schema/ticketbox_schema.sql:177`, `SellingTicketJava/database/schema/ticketbox_schema.sql:202`, `SellingTicketJava/database/schema/ticketbox_schema.sql:254`, `SellingTicketJava/database/schema/ticketbox_schema.sql:273`, `SellingTicketJava/database/schema/ticketbox_schema.sql:296`, `SellingTicketJava/database/schema/ticketbox_schema.sql:327`, `SellingTicketJava/database/schema/ticketbox_schema.sql:343`, `SellingTicketJava/database/schema/ticketbox_schema.sql:463`, `SellingTicketJava/database/schema/ticketbox_schema.sql:484`, `SellingTicketJava/database/schema/ticketbox_schema.sql:537`. How to initialise: `SellingTicketJava/database/README.md:10`.

## 5. Deployment

```mermaid
flowchart LR
  ide["NetBeans / Ant (build.xml)"] --> war["WAR: SellingTicketJava"]
  war --> tc["Tomcat 10.x"]
  tc --> db[("SQL Server")]
  tc --> ext["SePay, Google, Cloudinary"]
```

- Built with Ant through NetBeans (`SellingTicketJava/build.xml`, `nbproject/`); target server type Tomcat: `SellingTicketJava/nbproject/project.properties:48`. The Google redirect URI documented in the properties template points to `http://localhost:8080/SellingTicketJava/...`: `SellingTicketJava/src/java/google-oauth.properties:9`.
- No Dockerfile, CI or cloud configuration is in the repo; any hosted deployment is not documented and was not verified.
