# TicketBox Database Seed Data

This document explains the database seed data configured in the TicketBox system. Database seeding is managed automatically using Flyway migration scripts when the backend API service boots up.

The relevant migration scripts are located at:
* [`api/src/main/resources/db/migration/V17__seed_auth_accounts.sql`](api/src/main/resources/db/migration/V17__seed_auth_accounts.sql)
* [`api/src/main/resources/db/migration/V18__seed_demo_data.sql`](api/src/main/resources/db/migration/V18__seed_demo_data.sql)
* [`api/src/main/resources/db/migration/V19__seed_checker_assignments.sql`](api/src/main/resources/db/migration/V19__seed_checker_assignments.sql)
* [`api/src/main/resources/db/migration/V20__open_demo_ticket_sales.sql`](api/src/main/resources/db/migration/V20__open_demo_ticket_sales.sql)

---

## 1. Seeded User Accounts

All seeded users use the default password: **`password`**

| Role | Email | User ID | Description |
| :--- | :--- | :--- | :--- |
| **ORGANIZER** | `organizer@ticketbox.vn` | `10000000-0000-0000-0000-000000000001` | Main administrative organizer; can manage concerts, upload press-kits, and review AI artist bios. |
| **CHECKER** | `checker1@ticketbox.vn` | `10000000-0000-0000-0000-000000000002` | staff member scanning QR codes at the gate. |
| **CHECKER** | `checker2@ticketbox.vn` | `10000000-0000-0000-0000-000000000003` | staff member scanning QR codes at the gate. |
| **AUDIENCE** | `audience1@ticketbox.vn` | `10000000-0000-0000-0000-000000000004` | Simulated customer for test purchase flow. |
| **AUDIENCE** | `audience2@ticketbox.vn` | `10000000-0000-0000-0000-000000000005` | Simulated customer for test purchase flow. |
| **AUDIENCE** | `audience3@ticketbox.vn` | `10000000-0000-0000-0000-000000000006` | Simulated customer for test purchase flow. |

---

## 2. Seeded Concerts

Four primary concerts are seeded. Each comes with a pre-written public biography (`artist_bio`) so the pages are functional without needing a live external AI quota on startup.

| Event Code | Concert Name | Venue | Event Date | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`ATSH-HCM-2026`** | Anh Trai Say Hi | Sân vận động Thống Nhất, TP. Hồ Chí Minh | 2026-09-12 20:00:00+07 | Stadium show highlighting vocal stages, dance choreography, and guest collabs. |
| **`ATVNCG-HN-2026`** | Anh Trai Vượt Ngàn Chông Gai | Sân vận động Mỹ Đình, Hà Nội | 2026-10-03 19:30:00+07 | Large-format stadium show focused on mature vocals and band arrangements. |
| **`EXSH-HCM-2026`** | Em Xinh Say Hi | Nhà thi đấu Phú Thọ, TP. Hồ Chí Minh | 2026-11-07 20:00:00+07 | Arena pop concert focusing on group dynamics and close audience interaction. |
| **`CDDG-HN-2026`** | Chị Đẹp Đạp Gió Rẽ Sóng | Cung Điền kinh Mỹ Đình, Hà Nội | 2026-12-05 19:30:00+07 | Refined performance showcase from standout vocalists and ensemble acts. |

---

## 3. Ticket Types (Allocations & Limits)

For **each** of the four concerts listed above, five distinct ticket types are created. Every ticket type enforces a maximum purchase limit per user.

| Zone / Name | Price (VND) | Total Seats/Qty | Per-User Limit | Description |
| :--- | :--- | :--- | :--- | :--- |
| **SVIP** | 3,500,000 | 200 | **2** | Super VIP zone directly in front of the stage. |
| **VIP** | 2,000,000 | 500 | **2** | VIP seats behind SVIP. |
| **CAT1** | 1,200,000 | 1,000 | **4** | Premium standard seating. |
| **CAT2** | 800,000 | 2,000 | **4** | Standard seating. |
| **GA** | 500,000 | 5,000 | **4** | General Admission standing/seating. |

*Total ticket capacity per concert: **8,700 seats**.*
*Total overall system ticket capacity: **34,800 seats**.*

---

## 4. Checker Assignments & Gates

Gate staff assignments are pre-configured to enable quick validation testing of the QR checker mobile/web services:

| Checker Email | Device ID | Gate ID | Lane ID | Allowed Zones | Active Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `checker1@ticketbox.vn` | `checker1-device` | `GATE-A` | `LANE-1` | GA, CAT2, CAT1, VIP, SVIP | **ACTIVE** (Online) |
| `checker2@ticketbox.vn` | `checker2-device` | `GATE-A` | `LANE-2` | GA, CAT2, CAT1, VIP, SVIP | **STANDBY** (Online) |

---

## 5. Automated Sales Opening Logic

Although migrations define fixed opening times, script `V20__open_demo_ticket_sales.sql` runs dynamically. If any of the four demo concerts has a `sale_opens_at` value in the future at startup, Flyway automatically sets it to `now() - 1 minute`. This guarantees that the purchase queue, checkout, and verification flows are immediately operational on any clean deploy.
