# eHotels

eHotels is a hotel management and room search system built with PostgreSQL and Next.js.  
This repository has been separated from the `2026Winter` project. Please follow the structure and commands in this repository only (the old `part2/ehotels` path is no longer used).

## 1. Prerequisites

- PostgreSQL 14+ (running locally is recommended)
- Node.js 18+ (LTS recommended)
- npm (included with Node.js)

## 2. Database Setup

### 2.1 Create the database

Run the following in `psql`:

```sql
CREATE DATABASE ehotels;
```

### 2.2 Initialize database objects (required order)

From the repository root, run:

```bash
psql -U <db_user> -d ehotels -f schema.sql
psql -U <db_user> -d ehotels -f populate.sql
psql -U <db_user> -d ehotels -f indexes.sql
psql -U <db_user> -d ehotels -f triggers.sql
psql -U <db_user> -d ehotels -f views.sql
```

Optional (for sample-query verification only):

```bash
psql -U <db_user> -d ehotels -f queries.sql
```

### 2.3 Configure application database connection

Create `.env.local` in the repository root:

```bash
DATABASE_URL=postgresql://<db_user>:<db_password>@localhost:5432/ehotels
```

Notes:
- The app uses `pg` and reads the connection from `DATABASE_URL`.
- If your database is remote, replace `localhost:5432` with the real host and port.

## 3. Install and Run the App

From the repository root:

```bash
npm install
npm run dev
```

Default URL: `http://localhost:3000`

Production mode:

```bash
npm run build
npm start
```

## 4. Quick Verification (Recommended)

After database initialization and app startup, verify these endpoints:

- `GET /api/hotels`
- `GET /api/views/available-per-area`
- `GET /api/views/hotel-capacity?hotel_id=1`

If you get HTTP 500, check:
- `DATABASE_URL` in `.env.local`
- PostgreSQL service status
- SQL script execution order and completion

## 5. Relevant Project Structure

- `schema.sql`: schema and constraints
- `populate.sql`: seed data
- `indexes.sql`: indexes
- `triggers.sql`: triggers
- `views.sql`: SQL views
- `queries.sql`: sample queries (optional)
- `pages/api/`: backend API routes
- `lib/db.js`: database connection pool

## 6. Documentation Scope

This README intentionally focuses on:
- Database initialization and connection setup
- Local app startup and basic verification

For additional documentation, add content under `docs/`, for example:
- architecture details
- business flow and page-level behavior
- detailed API contracts (request/response examples)
- troubleshooting and deployment guides (Docker, cloud, CI/CD)

