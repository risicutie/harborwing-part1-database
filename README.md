# HarborWing Air — Part 1 (Midterm Drill): Relational Database Design & Synthetic Data

This repository is the **standalone submission for Part 1 (Midterm Drill)** of the HarborWing Air database project. It models HarborWing Air's reservation, flight schedule, flight leg, flight cost, airport, passenger, booking agent, and payment data in MySQL (InnoDB) and populates every table with **55 to 120 realistic synthetic rows** using `@faker-js/faker`.

> **Connected Part 2 Repository (CRUD Application):** [https://github.com/risicutie/harborwing-part2-crud-app](https://github.com/risicutie/harborwing-part2-crud-app)

---

## Repository Contents (Part 1 Deliverables)

| Deliverable | File Path | Description |
| :--- | :--- | :--- |
| **Database Diagram** | `diagram/harborwing_eer.mwb` & `diagram/harborwing_eer.png` | MySQL Workbench `.mwb` model and exported PNG image of the EER diagram (`harborwing_db`). Also documented via the Mermaid EER diagram below. |
| **SQL Code (Schema)** | [`sql/01_schema.sql`](file:///c:/Users/rasci/OneDrive/Documents/MISSING%20ACTIVITIES/part1-harborwing-database/sql/01_schema.sql) | Creates `harborwing_db`, all 11 core InnoDB tables, primary keys, foreign keys, composite keys, `CHECK` validation constraints, indexes, and helper view. |
| **SQL Code (Queries & Verification)** | [`sql/02_queries.sql`](file:///c:/Users/rasci/OneDrive/Documents/MISSING%20ACTIVITIES/part1-harborwing-database/sql/02_queries.sql) | Row-count verification query across all 11 tables + the 4 required Midterm example SQL queries. |
| **SQL Code (Seed Dump)** | [`sql/03_seed_data.sql`](file:///c:/Users/rasci/OneDrive/Documents/MISSING%20ACTIVITIES/part1-harborwing-database/sql/03_seed_data.sql) | Pre-generated SQL insert script with 55–120 rows per table (fixed seed `20261127`). |
| **Data-Generation Code** | [`seed.js`](file:///c:/Users/rasci/OneDrive/Documents/MISSING%20ACTIVITIES/part1-harborwing-database/seed.js) & [`package.json`](file:///c:/Users/rasci/OneDrive/Documents/MISSING%20ACTIVITIES/part1-harborwing-database/package.json) | Repeatable `@faker-js/faker` data generation script with deterministic seed `20261127`. |

---

## 1. Quick Setup & Execution Instructions

### Option A: Automated Setup via Node.js & Faker (`npm run seed`)
1. Open a terminal in `part1-harborwing-database/`:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env` and set your local MySQL password:
   ```bash
   cp .env.example .env
   ```
3. Run the deterministic Faker generator to create `harborwing_db`, build all 11 tables, insert 55+ rows per table, and print the verified row counts:
   ```bash
   npm run seed
   ```

### Option B: Direct Import in MySQL Workbench
1. Open **MySQL Workbench** and connect to your local MySQL server.
2. Open and execute [`sql/01_schema.sql`](file:///c:/Users/rasci/OneDrive/Documents/MISSING%20ACTIVITIES/part1-harborwing-database/sql/01_schema.sql).
3. Open and execute [`sql/03_seed_data.sql`](file:///c:/Users/rasci/OneDrive/Documents/MISSING%20ACTIVITIES/part1-harborwing-database/sql/03_seed_data.sql).
4. Open and execute [`sql/02_queries.sql`](file:///c:/Users/rasci/OneDrive/Documents/MISSING%20ACTIVITIES/part1-harborwing-database/sql/02_queries.sql) to verify row counts and run the 4 required queries.

---

## 2. EER Diagram & Purpose of Each Table (11 Core Tables)

```mermaid
erDiagram
    PASSENGERS ||--o{ RESERVATIONS : "main passenger (1 to 0..N)"
    BOOKING_AGENTS |o--o{ RESERVATIONS : "optional agent (0..1 to 0..N)"
    RESERVATIONS ||--o{ RESERVATION_PAYMENTS : "linked to (0..N)"
    PAYMENTS ||--o{ RESERVATION_PAYMENTS : "covers (0..N)"
    RESERVATIONS ||--o{ RESERVATION_FLIGHT_LEGS : "includes (0..N)"
    FLIGHT_LEGS ||--o{ RESERVATION_FLIGHT_LEGS : "booked on (0..N)"
    FLIGHT_SCHEDULES ||--o{ FLIGHT_LEGS : "operates as (1 to 0..N)"
    FLIGHT_SCHEDULES ||--o{ FLIGHT_COSTS : "priced by (1 to 0..N)"
    AIRPORTS ||--o{ FLIGHT_SCHEDULES : "origin / destination"
    AIRPORTS ||--o{ FLIGHT_LEGS : "origin / destination"
    CALENDAR_DATES ||--o{ FLIGHT_COSTS : "valid_from / valid_to"
```

| # | Table Name | Primary Key | Purpose & Relationships |Seed Rows |
| :- | :--- | :--- | :--- | :-: |
| 1 | `booking_agents` | `agent_id` | Stores partner travel agencies/agents handling reservations (`1 : 0..N` with `reservations`). | **55** |
| 2 | `passengers` | `passenger_id` | Stores main passenger contact & address info once instead of repeating across spreadsheets (`1 : 0..N` with `reservations`). | **60** |
| 3 | `airports` | `airport_code` | Canonical regional/island airport directory referenced by `flight_schedules` and `flight_legs`. | **55** |
| 4 | `calendar_dates` | `calendar_date` | Stores calendar dates, day of month (`1..31`), and business-day indicator (`0/1`) referenced by `flight_costs`. | **120** |
| 5 | `flight_schedules` | `flight_number` | Stores published routes, airline, usual aircraft type, origin/destination airports, and scheduled UTC departure/arrival times. | **55** |
| 6 | `flight_legs` | `leg_id` | Stores individual flight leg instances belonging to a schedule, with separate nullable actual departure/arrival times. | **60** |
| 7 | `flight_costs` | `(flight_number, aircraft_type_code, valid_from_date)` | Stores historical and seasonal costs per flight and aircraft type across calendar date ranges. | **66** |
| 8 | `reservations` | `reservation_id` | Stores customer bookings belonging to 1 main passenger and 0 or 1 booking agent, with `number_in_party > 0`. | **60** |
| 9 | `payments` | `payment_id` | Stores positive payment records (`payment_amount > 0`). | **60** |
| 10 | `reservation_payments` | `(reservation_id, payment_id)` | Junction table linking reservations and payments (`M:N`) without duplicate pairs or allocation amounts. | **83** |
| 11 | `reservation_flight_legs` | `(reservation_id, leg_id)` | Junction table linking reservations and connecting flight legs (`M:N`) without duplicate pairs. | **83** |

---

## 3. Design & Developer Explanations

- **Why the two linking tables (`reservation_payments` and `reservation_flight_legs`) are necessary:**
  - A reservation can have multiple installment payments, and a single group/corporate payment can cover several reservations (`M:N`).
  - A reservation can include multiple connecting flight legs, and each flight leg carries many reservations (`M:N`).
  - The composite primary keys `(reservation_id, payment_id)` and `(reservation_id, leg_id)` prevent duplicate links.
- **Why scheduled and actual times are separate:**
  - In HarborWing's old spreadsheets, entering actual flight times overwrote the scheduled times. Furthermore, actual departure and arrival times are unknown (`NULL`) before a flight operates, while scheduled times are always known (`NOT NULL`). Keeping scheduled times in `flight_schedules` and nullable actual times in `flight_legs` preserves schedule history and allows delay tracking.
- **Why `flight_costs` uses a composite key `(flight_number, aircraft_type_code, valid_from_date)`:**
  - Updating flight costs previously deleted old cost information. By using `(flight_number, aircraft_type_code, valid_from_date)` as the composite primary key, HarborWing can store multiple seasonal cost periods for the same flight and aircraft type while keeping full historical pricing.
- **Simplifying assumption (`flight_number` as unique schedule identifier):**
  - Here `flight_number` (e.g., `HW101`) is the primary key of `flight_schedules`. In a real production airline system, the same flight number operates across multiple days or seasons with different schedules, so a production system would use a surrogate `schedule_id` or a composite key `(airline_code, flight_number, effective_from_date)`.

### Explicit Design Limitations & Trade-Offs
1. **Shared payment links do not reveal exact per-reservation allocation:** Because `reservation_payments` does not store an allocation amount column, when one payment is shared by multiple reservations, the schema records the relationship link but not how much of that payment is allocated to each individual reservation.
2. **Party size does not identify every traveler:** `reservations` stores the main `passenger_id` and `number_in_party` (`> 0`), so companion travelers in the party are counted but not individually identified.
3. **Separating data reduces duplication but requires joins:** Normalization eliminates repeated passenger and airport data, but viewing a complete reservation requires joining across multiple tables (and aggregating payments and legs in separate subqueries so payment sums are never inflated when a reservation has both multiple payments and multiple legs).
4. **Cost validity periods require a policy for overlapping periods:** When querying `flight_costs` for a date (`? BETWEEN valid_from_date AND valid_to_date`), overlapping ranges are resolved by selecting `ORDER BY valid_from_date DESC LIMIT 1` (most recently effective cost period).
