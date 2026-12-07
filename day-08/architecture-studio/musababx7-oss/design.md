# 360 Space: musababx7-oss

## 0. What my PRD adds

Every feature in my Day 3 PRD that the brief does not ask for, and where it lives in this design.

| Feature from my PRD | Where it lives (table, column, server rule, page) |
|---|---|
| Plans Pro / Advanced / Ultimate / Daily, and the manager adds new plans and changes their prices | `plans` table, written from `/admin/plans`. At purchase the price and quotas are copied into `subscriptions`, so a price change never alters a running subscription |
| Fixed desk for a subscriber (the manager decides per plan: included, or an add-on price) | `plans.includes_desk`, `plans.desk_addon_price`, `subscriptions.desk_space_id` with an `EXCLUDE` constraint: one desk, one active subscription at a time |
| Unassigned seat: the platform picks a free seat for the day | Server rule in `POST /api/v1/bookings`: it picks a free `spaces` row of kind `seat`, so the same no-double-booking constraint covers seats and rooms |
| Meeting-room rules: slot (30 or 60 min), min and max length, daily cap per person, hourly price | Columns on `spaces` (room rows only), checked by the API before insert |
| Room hours and print pages in the plan, no roll-over, overage billed | `usage_entries`; balance = plan quota minus usage inside the subscription period. Reception enters print pages at `/reception` |
| Lockers for Advanced and Ultimate | `lockers` + `subscriptions.locker_id`, same one-at-a-time constraint as desks |
| Who sees the ID number | `user.national_id_enc` (encrypted) + `user.national_id_last4`. API rule: manager gets the full number, reception the last 4 digits, the subscriber only their own. Every full view writes an `audit_log` row |
| Platform account: email and phone, code by WhatsApp or SMS, the user picks the channel | Better Auth (`user`, `session`, `account`, `verification`) + `user.otp_channel`. The send hook calls the WhatsApp Cloud API or Resala |
| Attendance check-in, separate from the account login: NFC on the phone, or a one-time QR that changes every 30 s | `checkin_points` (the NFC tag on the reception desk), `attendance_devices` (one phone per person), `access_events`, `visits`. Page `/t` opened by the tag, page `/me/pass` shows the QR. Each check-in is signed by the phone's attendance passkey |
| A shared account cannot get in, even when a friend signs in with your password | Check-in needs the attendance passkey, not the password: a WebAuthn key created inside the phone when reception activates it, after checking the ID and taking the photo. It never leaves the phone's secure chip and unlocks only with the owner's fingerprint, face or phone PIN, so signing in to the account on another phone gives bookings but no check-in. A new phone means a new activation at reception, which revokes the old key. One active `attendance_devices` row per person; QR step used once (unique index); NFC counter must grow; one open `visits` row per person; photo on the reception screen |
| Sharing penalty: warning, then 7-day suspension, then cancellation without refund | `sharing_strikes` + `user.status`, `user.suspended_until` |
| Reception cancels or extends a booking when the space is free | `PATCH /api/v1/bookings/:id` (role reception). An extension re-runs the `EXCLUDE` check. Nothing is deleted: status becomes `cancelled` |
| Reception records cash only for bookings whose owner chose cash | `bookings.payment_method = 'cash'`; a trigger refuses a cash `payments` row for any other booking. Cash needs a staff member, an open shift and a receipt number |
| Online payment through DPay | `payments.dpay_session_id`, `POST /api/v1/payments/dpay/webhook`. The platform never touches the merchant balance |
| Refund tiers by hours before the start, set by the manager | `refund_tiers`. The platform computes the amount, the manager pays it from the DPay or bank dashboard or in cash and records it |
| No-show release after a delay, and a window to restore the same booking | `settings.release_after_min`, `settings.restore_window_min`, `bookings.released_at`. A pg-boss job releases; a restore re-runs the `EXCLUDE` check |
| Opening hours per weekday and holidays | `opening_hours`, `holidays`. Bookings outside them are refused; auto check-out runs at closing time |
| Guests of a meeting room give their own details | `booking_attendees` + invite link; each guest gets a guest attendance pass valid for that booking only |
| Daily visitors book online and pay online, or walk in and pay cash | `plans` row of kind `daily`, `bookings.source` (`online`, `walk_in`) |
| Minors with guardian consent | `user.guardian_name`, `user.guardian_phone`, `user.guardian_consent_at` |
| Electronic contract | `contract_versions`; `subscriptions.contract_version_id` + `contract_accepted_at` |
| Cash shifts | `shifts`: expected cash vs counted cash at closing |
| Who is inside the space right now | `visits` rows with `checkout_at` null, one per person. Page `/reception/now` and a panel on `/admin`: the count against total capacity, names with photo and check-in time, and a "Check out" button for anyone who left without tapping (writes `checkout_type = 'staff'`). Auto check-out at closing clears the rest |
| Reception works without internet | `/reception` is a PWA; events queue in the browser with a `client_event_id`, unique in `access_events`, so a resend never doubles |
| Audit trail | `audit_log`, append-only by trigger. Bookings, payments and visits cannot be deleted |

## 1. Diagram

```mermaid
flowchart TB
    subgraph PEOPLE["Who uses it: a web platform in the browser, nothing to install"]
        direction LR
        SUB["<b>Subscriber or daily visitor</b> · own phone<br/>sign up with email and phone<br/>book a seat, desk or room · pay<br/>check in with NFC or the one-time QR"]
        REC["<b>Reception</b> · front-desk laptop, PWA<br/>today's list with photos · confirm check-in<br/>cancel or extend a booking · record cash"]
        MGR["<b>Manager</b><br/>spaces, plans and prices, rules<br/>refund tiers, hours · daily attendance"]
    end

    TAG["<b>NFC tag on the reception desk</b><br/>NTAG 424 DNA: a new signed link on every tap"]

    subgraph VPS["Libyan Spider VPS Araneae · Tripoli · Docker Compose"]
        direction TB
        CADDY["<b>Caddy</b> · HTTPS for 360space.ly"]
        subgraph WEB["Next.js platform · React + TypeScript"]
            direction LR
            PAGES["<b>Pages</b><br/>/book · /me/pass · /t<br/>/reception (PWA) · /admin"]
            AUTH["<b>Better Auth</b><br/>email + phone, code by<br/>WhatsApp or SMS (user picks)<br/>roles: subscriber, reception, manager"]
            API["<b>API /api/v1</b> · Hono + Zod<br/>OpenAPI document<br/>bookings · checkins · payments<br/>admin · reception"]
        end
        WORKER["<b>Worker · pg-boss</b><br/>every minute: release no-shows,<br/>expire unpaid bookings<br/>at closing: auto check-out<br/>nightly: encrypted pg_dump"]
        subgraph PG["PostgreSQL 18 · Drizzle"]
            direction LR
            D1["<b>Accounts</b><br/>user · session<br/>account · verification"]
            D2["<b>Catalogue</b><br/>spaces · plans · lockers<br/>settings · opening_hours<br/>holidays · refund_tiers"]
            D3["<b>Bookings and money</b><br/>subscriptions · bookings<br/>booking_attendees · payments<br/>usage_entries · shifts"]
            D4["<b>Attendance</b><br/>attendance_devices · checkin_points<br/>access_events · visits<br/>sharing_strikes · audit_log"]
        end
    end

    DPAY["<b>DPay</b> · hosted checkout<br/>Moamalat, Sadad, EDFali, MobiCash…"]
    WA["<b>WhatsApp Cloud API</b> · Meta"]
    SMS["<b>Resala</b> · SMS to Libyana and Almadar"]
    B2["<b>Backblaze B2</b> · encrypted backups"]

    PEOPLE -->|"HTTPS"| CADDY --> PAGES
    SUB -. "taps the phone" .-> TAG -. "opens /t with a signed link" .-> PAGES
    PAGES --> API
    API -->|"checks session and role first"| AUTH
    AUTH --> D1
    AUTH -->|"sign-up and new-device codes"| WA
    AUTH --> SMS
    API -->|"admin writes them, nothing fixed in code"| D2
    API -->|"one transaction · EXCLUDE refuses<br/>an overlap → 409"| D3
    API -->|"signed link or QR step used once<br/>one open visit per person"| D4
    API -->|"open checkout session"| DPAY
    DPAY -->|"signed webhook · then the API<br/>re-reads the session"| API
    WORKER --> D3
    WORKER --> D4
    WORKER -->|"every night"| B2
```

**Why this check-in fits.** The client left check-in open and asked that reception checks people in. The person taps their phone on the tag at the desk (or shows the QR), and reception sees their photo and confirms. Signing in to the platform and proving you are in the room are separate: the account uses email, phone and a code; attendance uses something that only works at the desk and only once, so a screenshot or a forwarded link does not get a second person in. Giving a friend your password does not help either: check-in is signed by a passkey that lives only in your activated phone and opens with your fingerprint or face. No turnstile is needed, which keeps the build budget for the essentials.

## 2. Stack

| Part | Runs on | Why |
|---|---|---|
| Server | Libyan Spider VPS Araneae Native (2 vCPU, 4 GB RAM, 40 GB SSD), Tripoli | ID numbers and photos stay in Libya. 4 GB holds PostgreSQL, the platform and the worker together |
| Containers | Docker Compose: `caddy`, `web`, `worker`, `postgres` | One file starts everything; the same file runs on a laptop for development |
| Package manager | pnpm, pinned in `package.json` (`packageManager`) and enabled with Corepack | Faster installs, and a package that is not listed in `package.json` cannot be imported by mistake. Workspaces let a future mobile app share the API types in the same repository |
| HTTPS | Caddy | Gets and renews the certificate for `360space.ly` by itself |
| Platform | Next.js (React, TypeScript) | One codebase for the subscriber, reception and manager pages. Widely known, so the next developer finds help easily |
| API | Hono + Zod inside the Next.js project, under `/api/v1`, with an OpenAPI document | The pages call the same API a future mobile app would call. Zod checks every input |
| Account sign-in | Better Auth: email, phone number, OTP, admin roles | Plugins make later additions small: Google sign-in or two-step codes are a plugin, not a rewrite |
| Attendance passkey | WebAuthn through SimpleWebAuthn, in our own `attendance_devices` table, not in Better Auth | Kept apart from account sign-in on purpose: the password opens the account, only the passkey on the activated phone checks a person in. Free, built into iPhone and Android browsers |
| Verification codes | WhatsApp Cloud API (Meta) or Resala SMS, the user picks | WhatsApp is cheaper and common; SMS reaches phones without WhatsApp. Both sit behind one `sendCode(channel)` interface |
| Database | PostgreSQL 18 + Drizzle | `EXCLUDE` constraints stop double booking inside the database. Drizzle migrations can hold that raw SQL |
| Jobs | pg-boss (queue inside PostgreSQL) | No extra service to run or pay for |
| Payments | DPay hosted checkout, API v2 | One integration covers the Libyan gateways. DPay takes 0; only the bank's commission applies, under the client's merchant contract |
| Backups | Backblaze B2 | Off the server; the nightly dump is encrypted before upload because it holds IDs and photos |
| Check-in hardware | NFC tags NTAG 424 DNA | Each tap produces a new signed counter (SUN), so a copied link is refused |

## 3. Data

```mermaid
erDiagram
    user ||--o{ session : "signs in"
    user ||--o{ account : "password lives in"
    user ||--o{ subscriptions : "holds"
    user ||--o{ bookings : "makes"
    user ||--o| attendance_devices : "one active phone"
    user ||--o{ visits : "comes in"
    user ||--o{ sharing_strikes : "gets"
    plans ||--o{ subscriptions : "sold as"
    contract_versions ||--o{ subscriptions : "accepted in"
    spaces ||--o{ bookings : "is booked in"
    spaces ||--o{ subscriptions : "desk held by"
    lockers ||--o{ subscriptions : "given to"
    subscriptions ||--o{ bookings : "covers"
    subscriptions ||--o{ usage_entries : "uses"
    bookings ||--o{ booking_attendees : "invites"
    bookings ||--o{ payments : "paid by"
    subscriptions ||--o{ payments : "paid by"
    shifts ||--o{ payments : "holds cash"
    checkin_points ||--o{ access_events : "tapped at"
    attendance_devices ||--o{ access_events : "shown"
    access_events ||--o| visits : "opens or closes"
    bookings ||--o{ visits : "used by"

    user {
        text id PK
        text name
        text email UK
        boolean emailVerified
        text phoneNumber UK
        boolean phoneNumberVerified
        text otp_channel "whatsapp or sms, the user picks"
        text role "subscriber, guest, reception, manager"
        text status "active or suspended"
        timestamptz suspended_until
        bytea national_id_enc "encrypted"
        text national_id_last4 "what reception sees"
        text photo_key "file on the server"
        text guardian_name "under 18 only"
        text guardian_phone
        timestamptz guardian_consent_at
        timestamptz privacy_accepted_at
    }
    session {
        text id PK
        text userId FK
        text token UK
        timestamptz expiresAt
    }
    account {
        text id PK
        text userId FK
        text providerId "credential"
        text password "hash only"
    }
    verification {
        text id PK
        text identifier "phone or email"
        text value "code hash"
        timestamptz expiresAt
    }
    plans {
        uuid id PK
        text name "set by the manager"
        text kind "daily or monthly"
        numeric price "LYD, the manager edits it"
        int duration_days "1 or 30"
        int internet_mbps
        int max_devices "null means unlimited"
        int print_pages_quota
        int room_minutes_quota
        boolean includes_locker
        boolean includes_desk
        numeric desk_addon_price
        boolean active
    }
    contract_versions {
        uuid id PK
        int version UK
        text body
        date effective_from
    }
    subscriptions {
        uuid id PK
        text user_id FK
        uuid plan_id FK
        timestamptz starts_at
        timestamptz ends_at "starts_at + 30 days"
        text status "pending_payment, active, frozen, expired, cancelled"
        numeric price_paid "copied from the plan"
        int print_pages_quota "copied"
        int room_minutes_quota "copied"
        uuid desk_space_id FK "EXCLUDE: one active holder"
        uuid locker_id FK "EXCLUDE: one active holder"
        uuid contract_version_id FK
        timestamptz contract_accepted_at
    }
    spaces {
        uuid id PK
        text kind "seat, desk or room"
        text name "set by the manager"
        int capacity "above 0"
        int slot_minutes "room only: 30 or 60"
        int min_minutes "room only"
        int max_minutes "room only"
        int daily_cap_minutes "room only, per person"
        numeric hourly_price "room only"
        text status "active, maintenance, removed"
    }
    lockers {
        uuid id PK
        text number UK
        text status
    }
    bookings {
        uuid id PK
        text kind "seat or room, must match the space"
        uuid space_id FK
        text user_id FK
        uuid subscription_id FK "null for a paid one-off"
        timestamptz starts_at
        timestamptz ends_at
        int attendees "room only, up to capacity"
        text status "pending_payment, confirmed, checked_in, completed, released, cancelled"
        text payment_method "online, cash or included"
        text source "online or walk_in"
        timestamptz pay_by "unpaid holds expire"
        timestamptz released_at "start of the restore window"
        text changed_by FK "reception who cancelled or extended"
    }
    booking_attendees {
        uuid id PK
        uuid booking_id FK
        text user_id FK
        text invite_token_hash UK
        text method "pre_registered or at_door"
    }
    payments {
        uuid id PK
        text kind "charge or refund"
        text user_id FK
        uuid booking_id FK
        uuid subscription_id FK
        numeric amount "LYD"
        text method "dpay or cash"
        text status "pending, paid, failed, refunded"
        text dpay_session_id UK
        numeric amount_charged "from DPay, includes the fee"
        bigint receipt_no UK "cash only"
        text staff_id FK "cash and refunds"
        uuid shift_id FK "cash only"
    }
    shifts {
        uuid id PK
        text staff_id FK
        timestamptz opened_at
        timestamptz closed_at
        numeric expected_cash
        numeric counted_cash
    }
    usage_entries {
        uuid id PK
        uuid subscription_id FK
        text kind "print_pages or room_minutes"
        int quantity
        uuid booking_id FK
        uuid payment_id FK "set when it is overage"
    }
    attendance_devices {
        uuid id PK
        text user_id FK "one active per person"
        text passkey_credential_id UK "WebAuthn, created at activation"
        bytea passkey_public_key "the private key never leaves the phone"
        bigint passkey_sign_count
        bytea qr_secret_enc "for the 30 s QR"
        text activated_by FK "reception"
        timestamptz revoked_at
    }
    checkin_points {
        uuid id PK
        text name "reception desk"
        text tag_uid UK
        bytea sun_key_enc
        int last_sun_counter "must grow on every tap"
        text status
    }
    access_events {
        uuid id PK
        uuid client_event_id UK "offline resend is ignored"
        uuid checkin_point_id FK
        uuid attendance_device_id FK
        bigint qr_step "unique per device: a QR works once"
        text user_id FK
        text direction "in or out"
        text result "granted or denied"
        text deny_reason
        text staff_id FK "manual entries"
        text manual_reason
        timestamptz occurred_at
    }
    visits {
        uuid id PK
        text user_id FK "one open visit per person"
        uuid booking_id FK
        uuid subscription_id FK
        timestamptz checkin_at
        timestamptz checkout_at
        text checkout_type "tap, staff or auto"
        boolean needs_review
    }
    sharing_strikes {
        uuid id PK
        text user_id FK
        text level "warning, suspension, termination"
        uuid access_event_id FK
        text created_by FK
    }
    settings {
        boolean id PK "a single row"
        int release_after_min
        int restore_window_min
        int pay_hold_min
        numeric extra_page_price
        numeric extra_room_hour_price
        int suspension_days "7"
    }
    opening_hours {
        int weekday PK
        time opens_at
        time closes_at
        boolean closed
    }
    holidays {
        date day PK
        text reason
    }
    refund_tiers {
        uuid id PK
        text booking_kind "seat or room"
        int min_hours_before
        int refund_percent "0 to 100"
    }
    audit_log {
        bigint id PK
        text actor_id FK
        text entity
        text entity_id
        text action "create, update, view_national_id, manual_checkin"
        jsonb before
        jsonb after
        timestamptz at
    }
```

| Table | Who writes it | The rule it holds |
|---|---|---|
| `user`, `session`, `account`, `verification` | Better Auth; the manager sets `role` | Email and phone are unique and verified by a code before the first booking. No public sign-up for staff roles |
| `plans` | Manager | Price and quotas are data. Editing a plan changes only new subscriptions |
| `contract_versions` | Manager | A new contract is a new row; old acceptances keep pointing at the text that was accepted |
| `subscriptions` | API at purchase (subscriber online, reception for walk-ins) | `EXCLUDE (desk_space_id, period)` and `EXCLUDE (locker_id, period)` while pending, active or frozen: one desk or locker, one holder |
| `spaces` | Manager | Capacity above 0; room rules required when `kind = 'room'`. Removed spaces keep their history |
| `lockers` | Manager | A locker number exists once |
| `bookings` | API (subscriber, visitor, reception) | `EXCLUDE USING gist (space_id WITH =, tstzrange(starts_at, ends_at) WITH &&)` for pending, confirmed and checked-in rows: two people can never hold the same seat, desk or room at the same time. Composite FK `(space_id, kind)` stops a fixed desk from being booked by the day. Never deleted |
| `booking_attendees` | Organiser by invite, or reception at the door | One row per person per booking; the invite link is stored only as a hash |
| `payments` | DPay webhook (online), reception (cash), manager (refunds) | DPay rows are confirmed only after the API re-reads the session. Cash is allowed only when the booking's `payment_method = 'cash'`, with staff, open shift and receipt number. Never deleted |
| `shifts` | Reception opens and closes | Counted cash is compared with the cash payments of the shift |
| `usage_entries` | API (room bookings), reception (print pages) | Balance = copied quota minus usage in the subscription period; nothing rolls over |
| `attendance_devices` | Reception, when it activates the phone after checking the ID and taking the photo | One active device per person (partial unique index). The passkey is created only on the reception activation screen; every check-in must carry a valid passkey signature for that device |
| `checkin_points` | Manager | The tag counter only grows: a tap with an old counter is a copied link and is refused |
| `access_events` | API on every tap, scan or manual entry | `client_event_id` unique; `(attendance_device_id, qr_step)` unique, so a QR works once. A manual entry needs a staff member and a reason |
| `visits` | API from granted events; the worker at closing | One open visit per person (partial unique index on `user_id` where `checkout_at` is null). This is the daily attendance report the client asked for |
| `sharing_strikes` | API on a detected share, manager confirms | Third strike cancels the subscription without refund |
| `settings`, `opening_hours`, `holidays`, `refund_tiers` | Manager | Release delay, restore window, overage prices, hours and refund percentages are rows, never constants in code |
| `audit_log` | API and database triggers | Append-only: a trigger refuses update and delete. Every view of a full ID number is logged |

## 4. Cost

| Item | Quantity | Build (LYD) | Per month (LYD) | Price source |
|---|---|---|---|---|
| Libyan Spider VPS Araneae Native (2 vCPU, 4 GB, 40 GB SSD), billed per quarter at 245 LYD | 1 | 245.00 | 81.67 | [libyanspider.com/virtual-private-servers](https://libyanspider.com/virtual-private-servers/) |
| Domain `360space.ly` from Libyan Spider, per year | 1 | 40.00 | 3.33 | Brief, fixed number (local registrar) |
| Verification codes, about 300 a month. The user picks WhatsApp or SMS; costed at the SMS price, the dearer one | 300 / month | 0.00 | 30.00 | [resala.ly/en](https://resala.ly/en/): 0.10 LYD per SMS. Resala also charges a yearly account fee whose amount is not published |
| WhatsApp Cloud API account (Meta) | 1 | 0.00 | 0.00 | Libya is in the "Rest of Africa" rate group on [Meta's pricing page](https://developers.facebook.com/docs/whatsapp/pricing). The rate card itself did not render; secondary sources give about 0.004 USD (0.045 LYD) per code, below the SMS price used above |
| DPay hosted checkout | 1 | 0.00 | 0.00 | [dpay.ly](https://dpay.ly/): DPay takes 0. The bank's commission comes off each payment under the client's own merchant contract |
| Backblaze B2 backups (first 10 GB free; a nightly dump is a few MB) | 1 | 0.00 | 0.00 | [backblaze.com/cloud-storage/pricing](https://www.backblaze.com/cloud-storage/pricing) |
| NFC tags NTAG 424 DNA, 24 mm, pack of 10 at 1.28 USD each (one on the desk, the rest spare) | 10 | 144.64 | 0.00 | [store.gototags.com](https://store.gototags.com/fpc-nfc-tag-ntag-424-dna-24-mm-circle/). Shipping to Libya not included |
| UPS APC Easy UPS BV650I for the router and the reception laptop: 297 AED = 80.87 USD (AED fixed at 3.6725 per USD) | 1 | 913.85 | 0.00 | [lastbestprice.com](https://lastbestprice.com/?p=43245). No LYD price was found; a Libyan shop may differ |
| Reception laptop | 0 | 0.00 | 0.00 | The client's existing front-desk laptop |
| **Total** | | **1,343.49** | **115.00** | |

Budgets: 5,000 LYD to build, 200 LYD a month. 1 USD = 11.3 LYD.

## 5. When it fails

The one failure I planned for, and what the user sees:

**The internet at the front desk goes down.** The server is in a Tripoli data centre, so subscribers on mobile data can still tap the tag and check in. The reception laptop is the part that loses its connection. `/reception` is a PWA. When it loads in the morning it keeps today's expected list and photos in the browser. While offline, the receptionist searches a name, matches the face with the photo, and taps "Check in". The event is stored in the browser with its own `client_event_id`.

What the receptionist sees: a yellow bar, "Offline: saved on this laptop, it will sync when the connection is back", and a counter of events waiting. When the connection returns, the events go to `POST /api/v1/checkins/sync`. The unique `client_event_id` means a resend is ignored, never doubled. An event the server cannot accept, such as a subscription that expired, is not dropped: the visit is kept and marked `needs_review` for the manager. The UPS keeps the router and the laptop running through a short power cut.

## 6. Not built

One thing I chose not to build or buy, and why:

**Turnstiles at the door.** Turnstiles with controllers and installation would use most of the 5,000 LYD, and the client asked for reception to check people in, not for a barrier. The phone tap at the desk, the photo and the one-open-visit rule already stop a shared account. The `checkin_points` table can hold a gate later without changing the rest of the design.

## 7. Overruled

One thing my agent proposed that I changed, and why:

My agent first proposed SMS codes and NFC cards, then dropped SMS completely to save money and used one check-in for everything. I changed it: **signing in to the platform and checking in at the space are two separate things.** The account uses email, phone and a code by WhatsApp or SMS, and the user picks the channel, because the account holds bookings and payments and must belong to a real phone number. Attendance uses NFC on the phone or a QR that works once and changes every 30 seconds, because it has to prove the person is standing at the desk, which a code sent to a phone cannot prove. I also chose WhatsApp as an option since its codes cost less than SMS, which keeps the monthly total well under 200 LYD.
