# 🐘 Awesome Free PostgreSQL as a Service

A curated list of **free PostgreSQL as a Service** (PaaS) providers. Ideal for hobby projects, prototypes, learning, and experiments.

## ❓ Why This List?

PostgreSQL is a powerful open-source relational database — but running it in the cloud can cost money.  
Luckily, several cloud providers offer **free-tier** PostgreSQL services.

This repo helps developers discover and compare these options in one place.

## 📌 Inclusion Criteria

To be included in this list, a PostgreSQL provider must meet all of the following:

- **Free registration** and **no credit card required**.
- **No time limits** on usage of the free tier — i.e., you can run your DB 24/7 without auto-deletion after a fixed trial period.

## 📊 Comparison

### 🔧 Core Specs

| Provider                                                                                                         | Space      | CPU     | RAM     | Backups                                                                                                                                                                                 |
| ---------------------------------------------------------------------------------------------------------------- | ---------- | ------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Seemi.Cloud](https://cloud.seemi.net/products/postgresql) \*                                                    | 10 GB      | 0.5     | 1.2 GB  | Automated backups every 3 days, plus on-demand backups anytime. Restore included.                                                                                                       |
| [aiven.io](https://aiven.io/docs/platform/concepts/free-plan)                                                    | 1 GB       | 1       | 1 GB    | [Daily backups](https://aiven.io/docs/products/postgresql/concepts/pg-backups). Restore is [paid-only](https://aiven.io/community/forum/t/how-do-i-get-mysql-backup-in-free-tier/1127). |
| [filess.io](https://filess.io)                                                                                   | 2 × 10 MB  | N/A     | N/A     | Weekly backups                                                                                                                                                                          |
| [mkdb.sh](https:/mkdb.sh)                                                                                        | 10 × 20 MB | N/A     | N/A     | ❌                                                                                                                                                                                      |
| [supabase.com](https://supabase.com)                                                                             | 500 MB     | N/A     | 500 MB  | ❌                                                                                                                                                                                      |
| [prisma.io](https://prisma.io/pricing)                                                                           | 2 GB       | N/A     | N/A     | [12h PITR](https://www.prisma.io/pricing)                                                                                                                                              |
| [nhost.io](https://nhost.io/)                                                                                    | 1 GB       | 0.5 CPU | 256 MiB | ❌                                                                                                                                                                                      |
| [tigerdata.com](https://www.tigerdata.com/blog/introducing-agentic-postgres-free-plan-experiment-ai-on-postgres) | 2 x 750 MB | N/A     | N/A     | 24h PITR                                                                                                                                                                                |
| [layerbase.com](https://layerbase.com/pricing) \*\*                                                            | 5 GB       | 0.5     | 0.5 GB  | 1 manual backup slot                                                                                                                                                                    |

\* **Seemi Cloud** free tier includes one database (PostgreSQL or MySQL) plus 5 GB of S3-compatible storage. AI agents can deploy both directly through its [MCP server](https://cloud.seemi.net/features/mcp).

\*\* **Layerbase** free tier includes 7 other database engines besides PostgreSQL (MariaDB, SQLite, DuckDB, libSQL, Redis, Valkey, TypeDB) from the same account, with 2 databases total.

### 🛑 Limits

> ℹ️ All limits below are applied **monthly**, unless stated otherwise.

| Provider                                                                                                         | Network                    | Other Limits              | Pause Policy                                                                                                                                       |
| ---------------------------------------------------------------------------------------------------------------- | -------------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Seemi.Cloud](https://cloud.seemi.net/products/postgresql)                                                       | Egress not billed (fair use) | 1 database                | Stops every few days unless renewed with a click in the portal (free, unlimited renewals)                                                          |
| [aiven.io](https://aiven.io)                                                                                     | —                          | —                         | [Shuts down after inactivity; exact duration not specified](https://aiven.io/docs/platform/concepts/free-plan#free-plan-features-and-limitations). |
| [filess.io](https://filess.io)                                                                                   | —                          | —                         | No pause                                                                                                                                           |
| [mkdb.sh](https://mkdb.sh)                                                                                       | —                          | —                         | No pause                                                                                                                                           |
| [supabase.com](https://supabase.com)                                                                             | 5 GB                       | —                         | [May pause after 7 days of low activity](https://supabase.com/docs/guides/deployment/going-into-prod#availability).                                |
| [prisma.io](https://prisma.io/pricing)                                                                           | 200,000 operations / month | 50 databases              | No pause                                                                                                                                           |
| [nhost.io](https://nhost.io/)                                                                                    | 5 GB egress                | 1 project, 1 memeber      | [Paused after 1 week inactivity](https://nhost.io/pricing)                                                                                         |
| [tigerdata.com](https://www.tigerdata.com/blog/introducing-agentic-postgres-free-plan-experiment-ai-on-postgres) | —                          | —                         | No pause                                                                                                                                           |
| [layerbase.com](https://layerbase.com)                                                                           | N/A                        | 2 databases               | [Sleeps after 60 min idle, wakes automatically on connect in ~1-5 s](https://layerbase.com/docs/database-lifecycle). Archived after 14 days asleep; restorable from the dashboard. |

### 🌍 Regions & Registration

| Provider                                                                                                     | Registration                     | Locations                       |
| ------------------------------------------------------------------------------------------------------------ | -------------------------------- | ------------------------------- |
| [Seemi.Cloud](https://cloud.seemi.net/products/postgresql)                                                   | Google, Microsoft                | Europe                          |
| [aiven.io](https://aiven.io)                                                                                 | Email, Google, GitHub, Microsoft | US, Europe, Asia, South America |
| [filess.io](https://filess.io) \*                                                                            | Email, Google                    | US, Europe, Asia                |
| [mkdb.sh](https://mkdb.sh)                                                                                   | GitHub                           | US, Europe, Asia                |
| [supabase.com](https://supabase.com)                                                                         | Email, GitHub                    | US, Europe, Asia                |
| [prisma.io](https://prisma.io/docs/postgres/more/faq#what-regions-is-prisma-postgres-available-in) \*\*      | GitHub, Google, Email            | US, Europe, Asia                |
| [nhost.io](https://nhost.io/)                                                                                | GitHub, Email                    | US, Europe, Asia, South America |
| [tigerdata.com](https://tigerdata.com/blog/introducing-agentic-postgres-free-plan-experiment-ai-on-postgres) | Google, Email                    | US                              |
| [layerbase.com](https://layerbase.com)                                                                       | GitHub, Google                   | US                              |

\* **Filess** automatically selects a region based on your location. In my case, it was Nuremberg with no way to change the region manually.

\*\* **Prisma** also works without registration at first: `npx create-db` creates a database with no account. It is deleted after 72 hours unless you [claim it](https://www.prisma.io/docs/postgres/npx-create-db) with a free account, which moves it to the free tier above.

## 🤝 Contributing

Found a new service? Something outdated or inaccurate?

Check out [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=alexeyfv/awesome-free-postgres&type=Date)](https://www.star-history.com/#alexeyfv/awesome-free-postgres&Date)
