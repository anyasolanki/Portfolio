# Anya Solanki | Software Engineering Portfolio

Projects in backend development, data systems, and full-stack applications. My work spans API integrations, relational databases, streaming analytics, and interfaces that make those systems useful.

## Featured projects

### [Pulse — Streaming Attention Analytics](./Pulse/README.md)

A local full-stack prototype that tracks Hacker News attention and explains why a story is accelerating.

- **Data pipeline:** Python collectors, Kafka messaging, Flink event-time processing, and ClickHouse observation history.
- **Application:** FastAPI endpoints and a React/TypeScript investigation interface with growth charts and evidence.
- **Persistence and correctness:** PostgreSQL-backed predictions and watchlists, duplicate handling, sampling checks, and checkpoint/savepoint recovery.

**Python · Kafka · Flink · ClickHouse · PostgreSQL · FastAPI · React · TypeScript · Docker**

[Live snapshot demo](https://pulse-attention-radar.vercel.app) · [Overview & runnable code sample](./Pulse/README.md) · [Full repository](https://github.com/anyasolanki/Pulse)

*Status: public snapshot demo on Vercel Hobby; the live collection stack runs locally. The portfolio code sample includes 31 passing analytics tests.*

### [Plaid Finance Dashboard](./Plaid%20Finance%20Dashboard/README.md)

A full-stack finance application built around Plaid's sandbox API, with account balances, transaction history, and spending visualizations.

- Built Express endpoints for Plaid Link token creation, token exchange, account retrieval, and transactions.
- Used PostgreSQL to persist user and linked-item records.
- Created React components for account tables, spending charts, and budget summaries.

**Node.js · Express · PostgreSQL · React · Vite · Plaid API**

[Project overview](./Plaid%20Finance%20Dashboard/README.md) · [Backend source](./Plaid%20Finance%20Dashboard/Backend/index.js)

*Status: source available; previously hosted demo is offline. Uses Plaid sandbox test data.*

### [Rate My Co-op](./Rate%20My%20Co-Op%20%28Python%20and%20SQL%29)

A team-built Python and MySQL application for creating, viewing, and updating co-op reviews through a command-line interface.

- Connected a Python application to a relational database using MySQL Connector.
- Implemented review workflows and SQL-backed data operations.
- Contributed project coordination and application/database development.

**Python · MySQL · SQL · Command-line interfaces**

[Python source](./Rate%20My%20Co-Op%20%28Python%20and%20SQL%29/Python%20Code) · [SQL source](./Rate%20My%20Co-Op%20%28Python%20and%20SQL%29/SQL%20Code.sql)

## Data analysis projects

| Project | Focus | Technologies |
| --- | --- | --- |
| [Stock Prediction and Analysis](./Stock%20Prediction%20and%20Analysis%20%28Python%29) | Stock-data exploration, company clustering, and predictive modeling evaluated with regression metrics | Python, machine learning, data visualization |
| [Diabetes and Insurance Analysis in the United States](./Diabetes%20and%20Insurance%20Analysis%20in%20the%20United%20States%20%28Python%29) | Exploration of insurance coverage, insulin prices, diabetes rates, and demographic disparities | Python, pandas, Matplotlib, seaborn |

## Product design

**Defendify** — A team fintech concept exploring transaction verification, cybersecurity, and a subscription-based business model.

[Figma prototype](https://www.figma.com/file/lmpuZ9XzB1cIfe7QOlPpRL/Finnovate-Prototype?type=design&node-id=0%3A1&mode=design&t=E3fvH9UaZ8YVUsUy-1)

---

Each project links to its source or supporting artifact. Development prototypes, sandbox integrations, and analysis projects are labeled with their scope.
