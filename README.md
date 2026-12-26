# ClientFlow

Property and investment management for real estate agencies, with separate portals for admins, investors, tenants and farm investors.

A [demo version](https://github.com/RantiDevs/ClientFlow_Demo) with sample data and screenshots is available. This repository is the full app, where the interface talks to the API and uses real logins.

## Features

- Admin: properties, units, tenants, investors, transactions, CRM pipeline and inspections
- Investor: portfolio, wallet, transfers and reports
- Tenant: rent, maintenance requests, messages and documents

## Tech stack

React, TypeScript, Vite, Tailwind CSS, Radix UI. Express, PostgreSQL, JWT.

## How login and roles work (API)

1. A user registers as an investor or tenant and confirms a 6-digit email code. Admin accounts cannot be self-registered.
2. Passwords are hashed with bcrypt. Login returns a JWT, valid for 7 days, carrying the user's id and role.
3. `authenticateToken` (in `server/middleware/auth.js`) verifies the token on protected routes. `requireRole` limits routes to certain roles.
4. Where records belong to a user, routes filter by the id in the token.
5. Repeated wrong passwords or codes lock that email for 15 minutes.

## Tests

```bash
npm install
npm test
```

The tests run the API against an in-memory Postgres (PGlite), so no database server is needed. They cover authentication, role checks, wallet transfers and code guessing.

## Run locally

Copy `.env.example` to `.env`, set `DATABASE_URL` and `JWT_SECRET`, then:

```bash
npm run install:all
npm run dev
node server/scripts/seed.js   # optional sample accounts; prints their password
```

## Known limitations

- Lockouts are held in memory, so they reset on restart and are not shared between serverless instances.
- Tokens cannot be revoked before they expire, and a suspended user's token keeps working until then.
- Paying rent records a transaction only; no payment provider is connected.
- Accounts created by an admin without a password get a random one; the user sets theirs with "Forgot password".
