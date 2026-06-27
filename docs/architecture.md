# Architecture Overview

This is a public, sanitized technical page. It explains the shape of the system without exposing production source code, customer data, private infrastructure details, or proprietary pricing logic.

SignalPrice is built as a focused SaaS monolith with dedicated background workers. The web application and API stay straightforward, while asynchronous work handles marketplace synchronization, pricing recommendations, repricing sweeps, and operational monitoring.

## Main Surfaces

- **Frontend:** Next.js product UI for onboarding, dashboard views, pricing configuration, billing settings, and admin visibility.
- **Backend:** FastAPI service for authenticated APIs, user-scoped data access, marketplace integration, billing state, and orchestration endpoints.
- **Database:** PostgreSQL stores users, inventory, pricing rules, cost data, recommendation history, subscription state, worker-visible progress, and audit-oriented records.
- **Cache and coordination:** Redis supports queues, locks, worker ownership signals, progress state, and cross-process coordination.
- **Workers:** Celery workers process marketplace enrichment, AI-assisted recommendations, planning work, batch repricing, notification-driven repricing, maintenance, and monitoring.

## Data Flow

1. A seller signs up, connects marketplace access, and completes setup.
2. The backend stores seller-scoped configuration, inventory, costs, rules, and subscription state.
3. Marketplace updates and user actions enqueue background jobs.
4. Workers process jobs outside the request path and write outcomes back to PostgreSQL.
5. The UI reads current status, history, recommendations, and logs through authenticated APIs.
6. Operational checks monitor queues, service health, and worker progress.

## Multi-Tenancy

SignalPrice uses authenticated API access and user-scoped database queries for seller data. Sensitive domains such as credentials, inventory, pricing rules, cost data, recommendations, and repricing history are isolated by user ownership. Admin surfaces are separated from normal seller flows.

## Background Processing

The product has several classes of async work:

- Marketplace data enrichment and freshness checks
- AI-assisted recommendation generation
- Inventory planning and setup flows
- Notification-driven repricing
- Batch repricing sweeps
- Monitoring, maintenance, and health checks

Worker responsibilities are intentionally separated so slow, API-limited, or long-lived processes do not block normal web requests.

## Reliability Shape

The production architecture emphasizes safe operation over cleverness:

- Web requests remain stateless where practical.
- Worker queues keep expensive work out of the API request path.
- Database connection pooling protects the primary database during bursts.
- Health checks and logs provide feedback after deploys and during incidents.
- Long-running repricing work is handled carefully so routine deploys do not interrupt active processing unnecessarily.

## What Is Not Public Here

This document omits production hostnames, IPs, exact queue names, secret locations, deploy commands, customer data, internal runbooks, and proprietary repricing algorithm details.
