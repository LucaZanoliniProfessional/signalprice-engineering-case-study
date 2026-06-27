# Interview Deep Dive

This is a public, sanitized technical page. These are safe prompts an interviewer can use to evaluate the private SignalPrice work without requiring the source code to be public.

## Product And Ownership

**What did you build?**  
A full-stack Amazon repricing SaaS with seller onboarding, marketplace integration, inventory and pricing workflows, subscription gating, AI-assisted recommendations, background processing, and production operations.

**What parts did you own?**  
I owned the product direction, frontend, backend APIs, database model, worker architecture, marketplace integration, billing integration, deployment flow, debugging, and operational runbooks.

**Why is the source private?**  
It contains proprietary pricing behavior, seller-sensitive workflows, infrastructure details, and integration code that should not be public.

## Architecture

**Why use background workers?**  
Repricing and marketplace synchronization are not simple web requests. They involve slow external APIs, bursty workloads, long-running processes, retries, and user-visible progress.

**How is user data isolated?**  
Authenticated routes scope seller-specific records by user ownership. That applies to inventory, credentials, pricing rules, cost data, recommendations, and repricing history.

**What was the hardest technical area?**  
Coordinating long-running repricing work with deploys, worker ownership, marketplace events, and user-level state while keeping the web app responsive and safe.

## Reliability

**How did you approach deploy safety?**  
I separated routine web/backend deploys from worker-sensitive changes, added health checks and runbooks, and treated repricing workers carefully because they may be handling live marketplace work.

**What did production teach you?**  
The system needed better boundaries, better observability, and more careful operational defaults than a normal CRUD SaaS. A lot of the engineering work became about making the system understandable under pressure.

## Code Walkthrough Topics

In a private screen share, I can walk through:

- FastAPI route structure and user-scoped data access
- Database models for inventory, pricing rules, history, and subscriptions
- Worker task organization and queue separation
- Marketplace integration boundaries
- Billing state handling
- Admin and logging surfaces
- Examples of production debugging and follow-up hardening
