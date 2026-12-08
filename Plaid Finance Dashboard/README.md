# Plaid Finance Dashboard

A full-stack personal finance application that uses Plaid's sandbox to display account balances, transactions, and spending summaries.

[Backend source](./Backend/index.js) · [Frontend source](./Frontend/src)

## Features

- Connect a sandbox bank account through Plaid Link.
- Exchange the public token through an Express backend and persist linked-item records in PostgreSQL.
- Retrieve account balances and transaction history from Plaid.
- Explore spending charts, category summaries, and budget estimates in React.

## Architecture

```text
React / Vite → Express API → Plaid sandbox
                   ↕
               PostgreSQL
```

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, CSS |
| Backend | Node.js, Express |
| Database | PostgreSQL on Neon |
| Integration | Plaid API in sandbox mode |
| Previous hosting | Vercel frontend, Render backend (no longer hosted) |

## Sandbox development

The application is not currently hosted. For local development, it uses test banking data. Depending on the selected Plaid flow, use the following sandbox values:

| Field | Test value |
| --- | --- |
| Username | `user_good` |
| Password | `pass_good` |
| Phone number | `415-555-0011` |
| Verification code | `123456` |

## Code guide

- [`Backend/index.js`](./Backend/index.js): API routes, Plaid integration, and database operations.
- [`Backend/migrate.js`](./Backend/migrate.js): user and linked-item database schema.
- [`Frontend/src/components`](./Frontend/src/components): account tables, Plaid Link, charts, and summaries.

This is a sandbox portfolio project; it is not presented as a production banking application.
