# ⚽ Football Ticket Booking System

A relational database project designed for a football match ticket booking system, including table design, sample data seeding, and a set of SQL queries.

## 📌 About the Project

This database has three main entities — **Users**, **Matches**, and **Bookings**. A user (either a Football Fan or a Ticket Manager) can book tickets for multiple matches, and each booking is linked to a specific user and a specific match.

## 🗺️ ERD (Entity Relationship Diagram)

The full ER diagram has been created in Lucidchart:

🔗 [View ER Diagram — Lucidchart](https://lucid.app/lucidchart/ce62acf8-3aa8-4d5c-accc-de93d784be11/edit?viewport_loc=-171%2C-103%2C1777%2C1021%2C0_0&invitationId=inv_16e2bd94-6b2b-4448-b208-8ad45e6fbba9)

## 🎥 Recording

🔗 [Watch Recording — Google Drive](https://drive.google.com/file/d/1lh9RxsAqi0hM1wySDqBpI5QNEvm8Rz50/view?usp=sharing)

## 🗄️ Database Schema

### 1. Users
| Column | Type | Constraint |
|---|---|---|
| user_id | INTEGER | PRIMARY KEY |
| full_name | VARCHAR(100) | |
| email | VARCHAR(200) | UNIQUE |
| role | VARCHAR(20) | CHECK IN ('Football Fan', 'Ticket Manager') |
| phone_number | VARCHAR(15) | |

### 2. Matches
| Column | Type | Constraint |
|---|---|---|
| match_id | INTEGER | PRIMARY KEY |
| fixture | VARCHAR(100) | |
| tournament_category | VARCHAR(50) | |
| base_ticket_price | DECIMAL(10,2) | CHECK (>= 0) |
| match_status | VARCHAR(20) | CHECK IN ('Available', 'Selling Fast', 'Sold Out') |

### 3. Bookings
| Column | Type | Constraint |
|---|---|---|
| booking_id | INTEGER | PRIMARY KEY |
| user_id | INTEGER | FOREIGN KEY → Users(user_id) |
| match_id | INTEGER | FOREIGN KEY → Matches(match_id) |
| seat_number | VARCHAR(10) | |
| payment_status | VARCHAR(20) | CHECK IN ('Confirmed', 'Pending') |
| total_cost | DECIMAL(10,2) | CHECK (>= 0) |

**Relationships:**
- `Users (1) — (N) Bookings`
- `Matches (1) — (N) Bookings`

## 🌱 Sample Data

- **Users:** 4 users (3 Football Fans, 1 Ticket Manager)
- **Matches:** 5 matches (Champions League, Premier League, Serie A)
- **Bookings:** 5 booking records

## 📝 SQL Queries

| # | Description |
|---|---|
| 1 | Retrieve all `Champions League` matches with `Available` status |
| 2 | Find users whose name starts with `Tanvir` or contains `Haque` (case-insensitive) |
| 3 | Retrieve bookings with a NULL `payment_status`, replacing it with `'Action Required'` using `COALESCE` |
| 4 | **INNER JOIN** `Bookings`, `Users`, and `Matches` to show full booking details |
| 5 | **LEFT JOIN** `Users` with `Bookings` so fans who never booked a ticket are still listed |
| 6 | Find bookings where `total_cost` is higher than the average booking cost (subquery) |
| 7 | Retrieve the top 2 most expensive matches, skipping the single most expensive one (`OFFSET` + `LIMIT`) |

## ⚙️ How to Run

1. Run `football_ticket_booking.sql` on any PostgreSQL-compatible database.
2. The script first drops any existing tables, then creates new tables and inserts sample data.
3. Finally, run all 7 queries one by one to verify the output.

```bash
psql -U <username> -d <database_name> -f football_ticket_booking.sql
```

## 🛠️ Tools Used

- **Database:** PostgreSQL (uses `ILIKE` and `COALESCE`, so it's PostgreSQL-specific)
- **Design Tool:** Lucidchart (for the ERD)

## 👤 Author

MONJURUL AHAMED
