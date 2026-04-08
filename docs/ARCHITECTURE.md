# Architecture

This document explains how the eHotels system is structured and how requests move across the database, API, and frontend layers.

## 1. System Overview

The project follows a standard three-layer architecture:

- **Database layer (PostgreSQL)**
  - Schema and constraints: `schema.sql`
  - Seed data: `populate.sql`
  - Triggers: `triggers.sql`
  - Indexes: `indexes.sql`
  - Views: `views.sql`

- **API layer (Next.js API Routes)**
  - Implemented under `pages/api/**`
  - Uses the shared PostgreSQL pool in `lib/db.js`
  - Returns JSON responses consumed by the frontend

- **UI layer (Next.js Pages + React)**
  - Implemented under `pages/**`
  - Sends HTTP requests to internal API routes
  - Renders search, booking, renting, and analytics workflows

## 2. Repository Areas (Runtime-Relevant)

- `pages/`
  - `index.js`: room search entry page
  - `search.js`: search results and booking/renting actions
  - `views.js`: analytics page backed by SQL views
  - `login.js`: employee login entry
  - `employee/*.js`: employee management pages
  - `customer/bookings.js`: customer bookings page

- `pages/api/`
  - `rooms/available.js`: room availability query endpoint
  - `bookings/*.js`: booking create/read/update/delete operations
  - `rentings/*.js`: renting operations
  - `customers/*.js`: customer operations
  - `employees/[id].js`: employee lookup
  - `hotels/index.js`: hotel list endpoint
  - `views/*.js`: SQL-view-backed analytics endpoints

- `lib/db.js`
  - Initializes and reuses the PostgreSQL connection pool via `DATABASE_URL`

## 3. Core Request Flows

### 3.1 Room Search

1. The frontend sends `GET /api/rooms/available` with filters such as date range, capacity, area, chain, category, and price.
2. The API builds and executes SQL against room/hotel/chain data.
3. Availability checks include overlap checks against existing bookings and rentings.
4. The frontend renders available room options.

### 3.2 Booking

1. The frontend submits booking data through `POST /api/bookings`.
2. The API inserts a new row into `BOOKING`.
3. Trigger-based overlap rules in `triggers.sql` protect data integrity.

### 3.3 Renting

1. Employee workflows call renting endpoints in `pages/api/rentings`.
2. A renting can be created directly (walk-in) or linked to an existing booking.
3. Database constraints enforce valid one-to-one booking-to-renting conversion when `booking_id` is present.

### 3.4 Analytics Views

The `/views` page is backed by SQL views exposed through API routes:

- `GET /api/views/available-per-area` -> `view_available_rooms_per_area`
- `GET /api/views/hotel-capacity?hotel_id=...` -> `view_hotel_room_capacity`
- `GET /api/views/chain-summary` -> `view_chain_summary`

## 4. Operational Notes

- This repository is standalone and no longer uses the old `part2/ehotels` path.
- Runtime configuration is environment-driven; database connectivity depends on `DATABASE_URL` in `.env.local`.
- For local development and startup steps, use the root `README.md`.

