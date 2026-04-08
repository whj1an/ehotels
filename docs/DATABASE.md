# Database Design

This document describes the database model and SQL assets used by eHotels.

- Schema and constraints: `schema.sql`
- Seed data: `populate.sql`
- Triggers: `triggers.sql`
- Indexes: `indexes.sql`
- Views: `views.sql`
- Optional sample queries: `queries.sql`

## 1. Domain Model Overview

The schema models four major areas:

- **Hotel network**
  - chains, hotels, room inventory
  - contact details and metadata

- **People**
  - customers
  - employees and role assignments
  - hotel manager mapping

- **Booking lifecycle**
  - room booking
  - check-in/renting (from booking or walk-in)

- **Historical records**
  - archived booking/renting snapshots for traceability

## 2. Core Tables and Relationships

### 2.1 Hotels and Rooms

- `HOTEL_CHAIN` -> `HOTEL` -> `ROOM` defines the ownership hierarchy.
- Parent-child relationships use foreign keys to keep referential integrity.
- Room-level attributes support availability filtering (capacity, price, view, extendable flag, condition flags).
- Multi-valued room amenities are normalized via `ROOM_AMENITY`.

### 2.2 Customers and Employees

- `CUSTOMER` stores identity and registration information.
- `EMPLOYEE` links staff to hotels.
- `ROLE` and `EMPLOYEE_ROLE` model role assignments.
- `HOTEL_MANAGER` enforces manager assignment semantics per hotel.

### 2.3 Booking and Renting

- `BOOKING` stores customer-room reservations for date ranges.
- `RENTING` stores active stays and supports:
  - booking conversion (`booking_id` provided), or
  - walk-in flow (`booking_id` is `NULL`).
- Key constraints and triggers prevent invalid overlaps and inconsistent states.

## 3. Integrity and Trigger Logic

Trigger logic is defined in `triggers.sql` and is responsible for business-safe writes:

- preventing overlapping bookings/rentings for the same room and date range
- preserving history by archiving records on delete
- keeping summary counters synchronized (where implemented)

These rules complement table-level constraints in `schema.sql`.

## 4. Archive Strategy

Archive tables (`BOOKING_ARCHIVE`, `RENTING_ARCHIVE`) store snapshots of deleted transactional records, including enough context to preserve historical meaning after source rows are removed.

This design supports:

- auditability
- historical reporting
- safer cleanup/deletion behavior

## 5. Views

Views are defined in `views.sql` and exposed through API routes:

- `view_available_rooms_per_area`
- `view_hotel_room_capacity`
- `view_chain_summary`
- `view_active_bookings` (if enabled in current SQL file)

They provide read-optimized, report-friendly projections over transactional tables.

## 6. Indexing Strategy

Indexes in `indexes.sql` are intended to improve high-frequency workloads:

- availability search by area/date/capacity/price
- filtering and joins across room/hotel/chain data
- lookup-heavy operations used by API endpoints

When adding new queries, review execution plans and extend indexing accordingly.

## 7. Setup Order (Fresh Database)

Run SQL scripts in this order from the repository root:

1. `schema.sql`
2. `populate.sql`
3. `indexes.sql`
4. `triggers.sql`
5. `views.sql`
6. `queries.sql` (optional)

If trigger/view definitions change, re-run the corresponding SQL files.

