# cafe_ops

Small web app for a single coffee shop: the owner runs the place, one waiter per shift takes drink orders by table. Drinks only — no food, no fiscal receipts, no card payments. Totals are just for a daily overview.

**Stack:** Spring Boot 4 (Java 17), PostgreSQL, Angular 19. Postgres for local dev runs in Docker.

This is one backend and one frontend, not a set of microservices. The browser talks to a single Spring REST API, and that API talks to one Postgres database.

## What it does

**Owner:** staff accounts, open and close shifts, edit the drink menu, drag tables on a floor map, see a basic daily summary.

**Waiter (during an open shift):** see the same floor map, start or update an order for a table, pick drinks by category (name, image, quantity), close the order when the table is done.

Rules: one open shift for the cafe, one open order per table.

## How it's wired

Browser (Angular, port 4200) talks to the Spring API (port 8080). Login returns a JWT; every other call sends `Authorization: Bearer …`. Postgres schema is managed with Flyway migrations. The API URL for local dev is `http://localhost:8080`.

- `backend/` — API
- `frontend/` — UI
- `docker-compose.yml` — Postgres for local dev
- `.env.example` — local database settings (copy to `.env`)

## Run it locally

Needs Docker, Java 17, and Node.js.

```powershell
copy .env.example .env
docker compose up -d

cd backend
.\mvnw.cmd spring-boot:run
```

In a second terminal:

```powershell
cd frontend
npm install
npm start
```

Open http://localhost:4200.

Demo logins (password for all three is `password`):

- `owner@lumen.cafe`
- `waiter1@lumen.cafe`
- `waiter2@lumen.cafe`

Postgres on the host is port **5433**, user `cafeops`, password `cafeops`, database `cafeops`.

Stop the API and the UI with Ctrl+C in each terminal. Stop the database with `docker compose down` from the project root.
