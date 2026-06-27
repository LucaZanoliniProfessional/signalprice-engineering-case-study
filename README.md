# SignalPrice Engineering Case Study

SignalPrice is a solo-built Amazon repricing SaaS that helps sellers manage pricing workflows, marketplace data, subscriptions, and background automation.

Everything in this repository is public and safe to share. It is a sanitized case study, not the real application source code. The production code remains private to protect customer data, proprietary pricing logic, deployment details, and marketplace credentials. I can walk through the private codebase and architecture live in an interview.

## What I Built

- Full-stack SaaS product with Next.js, FastAPI, PostgreSQL, Redis, Celery, PgBouncer, DigitalOcean, Stripe, Amazon SP-API, and OpenAI-assisted recommendation workflows.
- Multi-tenant user flows for onboarding, Amazon connection, inventory management, pricing rules, cost data, subscription state, and admin visibility.
- Event-driven repricing architecture that handles marketplace notifications, background planning, batch sweeps, queue-aware worker routing, and safe operational handoffs.
- Production operations layer with deployment guardrails, health checks, logs, worker observability, and runbooks for safe changes.

## Quick Reviewer Scan

- **Role demonstrated:** full-stack/product engineer with backend, frontend, infrastructure, and operations ownership.
- **System type:** production SaaS with marketplace integration, billing, async workers, and multi-tenant data.
- **Primary complexity:** coordinating live repricing workflows, background jobs, external APIs, subscription state, and safe deploys.
- **Public artifact type:** sanitized case study; private code available for interview walkthrough.

## Why This Is Publicly Sanitized

The real system touches seller credentials, pricing strategy, marketplace events, billing state, and production infrastructure. This case study intentionally avoids:

- Real application source code
- Customer, seller, account, inventory, or pricing data
- Production hostnames, IP addresses, shell commands, or secret locations
- Exact autoscaling rules, restart procedures, or incident runbooks
- Proprietary repricing algorithm internals

## Architecture At A Glance

```mermaid
flowchart LR
    User["Seller / Admin UI"] --> Web["Next.js frontend"]
    Web --> API["FastAPI backend"]
    API --> DB[("PostgreSQL")]
    API --> Cache[("Redis")]
    API --> Billing["Billing provider"]
    API --> Amazon["Amazon SP-API"]

    Amazon --> Events["Marketplace notifications"]
    Events --> Queues["Background queues"]
    API --> Queues

    Queues --> Planning["Planning workers"]
    Queues --> Repricing["Repricing workers"]
    Queues --> AI["AI recommendation workers"]
    Queues --> Enrichment["Marketplace data enrichment"]

    Planning --> DB
    Repricing --> DB
    AI --> DB
    Enrichment --> DB
    Repricing --> Amazon

    Ops["Health checks, logs, deploy guardrails"] --> API
    Ops --> Queues
```

## Sanitized Product Views

These are scrubbed visual mockups based on real product workflows. They use demo data only.

![Sanitized dashboard view](assets/dashboard-demo.png)

![Sanitized repricing policy view](assets/repricing-policy-demo.png)

![Sanitized onboarding view](assets/onboarding-demo.png)

![Sanitized worker observability view](assets/worker-observability-demo.png)

## Engineering Highlights

- **Multi-tenant data isolation:** authenticated API routes scope seller inventory, credentials, pricing rules, and history by user.
- **Async worker architecture:** long-running and bursty work is separated from request/response paths through queues and worker pools.
- **Event-driven repricing:** marketplace notifications can trigger repricing flows without relying only on slow polling.
- **Billing-aware access:** subscription state gates product access and plan behavior.
- **Operational safety:** deployments are treated as production changes with checks, service boundaries, and rollback-aware discipline.
- **Pragmatic observability:** admin views and logs expose worker state, queue progress, and user-level processing without requiring shell access for routine checks.

## Public Technical Pages

These pages are public-facing too. They explain the work at a higher technical level without exposing private code, customer data, infrastructure details, or proprietary pricing logic.

- [Architecture overview](docs/architecture.md)
- [Engineering decisions](docs/engineering-decisions.md)
- [Interview deep dive](docs/interview-deep-dive.md)

## My Role

I designed, built, deployed, and operated SignalPrice as a solo founder-engineer. That included product design, frontend implementation, backend APIs, database modeling, worker orchestration, Amazon integration, billing integration, deployment automation, production debugging, and ongoing reliability work.

## Interview Note

This repository is meant to make the work scannable without exposing the private implementation. For technical interviews, I can provide a live walkthrough of selected private modules, architecture decisions, debugging stories, and production tradeoffs.
