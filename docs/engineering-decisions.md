# Engineering Decisions

This file summarizes several decisions that shaped SignalPrice. It is intentionally implementation-level enough to show judgment, but not detailed enough to expose private operations or proprietary pricing logic.

## Keep The Product A Focused Monolith

SignalPrice uses a single primary web/API codebase with background workers instead of splitting early into many services. This kept feature development fast while still allowing heavy work to scale independently through queues.

The tradeoff is that module boundaries and deploy discipline matter. Shared code used by both the API and workers has to be reviewed carefully because a small change can affect both product behavior and background processing.

## Move Expensive Work Out Of Web Requests

Marketplace enrichment, AI-assisted recommendations, planning, and repricing are not good request/response workloads. They can be slow, bursty, API-limited, or long-running.

SignalPrice uses queues and workers so the UI can stay responsive while background jobs advance independently. The UI reports status and history through the API instead of waiting for large workflows to complete synchronously.

## Treat Multi-Tenancy As A Core Constraint

Seller data isolation is not an add-on. User ownership is part of API access patterns, database queries, credentials, inventory records, rules, cost data, and pricing history.

That decision affected early schema design and later operational tooling: admin views need visibility without weakening normal user boundaries.

## Prefer Operational Guardrails Over Heroic Deploys

Repricing systems can affect real seller outcomes, so deploys need more care than a normal dashboard app. SignalPrice uses health checks, service boundaries, and cautious worker restarts to reduce avoidable interruptions.

The guiding principle is simple: if a background process is handling live marketplace work, a routine deploy should not casually interrupt it.

## Make Observability Product-Aware

Generic logs are useful, but SignalPrice also needs product-aware visibility: which workflows are running, where background work is stuck, whether setup has advanced, and whether repricing is healthy.

Admin and logging surfaces were built to answer operational questions without requiring constant shell access.

## Avoid Publishing Sensitive Internals

The public story focuses on architecture and ownership. It intentionally avoids exact infrastructure names, secret paths, restart commands, seller identifiers, production logs, and proprietary pricing strategy details.
