# PMS-Tool
Repo for initial attempts at the Practice Management Tool

# paperos-labs/legalpm

A minimal Legal Practice Management (LPM) starter: simple REST API in Go + tiny static UI.
Designed for incremental improvement, clear abstractions, and maximum clarity.

Principles
- Minimal dependencies; start with an in-memory store.
- Clear domain model: Clients, Matters (Cases), Tasks, TimeEntries, Invoices, Documents.
- One obvious way to extend: replace the in-memory store with a persistent one implementing the store interface.

Quickstart (development)
1. Build and run:
   - `make run`  # requires Go 1.20+
   - opens server at http://localhost:8080
2. Open UI:
   - Visit http://localhost:8080 in your browser (serves `web/index.html`)
3. Try API:
   - `curl http://localhost:8080/api/clients`
   - `curl -X POST -H "Content-Type: application/json" -d '{"name":"Acme"}' http://localhost:8080/api/clients`

How to contribute
- Follow the repo conventions described in docs/ARCHITECTURE.md
- Keep interfaces small and explicit; prefer simple and testable code.

License
- MIT (see LICENSE file)

Features to build
-----------------

This project should evolve incrementally. Below is a prioritized, explicit feature list with brief descriptions and simple acceptance criteria so design and implementation stay focused and testable.

MVP — core features (Minimum shippable product)
- Clients
  - CRUD for client records (name, contact info, metadata).
  - Acceptance: API endpoints to create, list, retrieve a client; UI to add and view clients.
- Matters
  - CRUD for matters/cases associated with a client (title, notes, status).
  - Acceptance: Create a matter tied to a client; list matters for a client.
- Tasks
  - Create and track tasks linked to matters (title, assignee, status, due date).
  - Acceptance: Create tasks via API, update status, and list tasks by matter.
- Time entries
  - Manual time tracking items (duration, date, user, matter, description).
  - Acceptance: Create and list time entries; basic aggregation per matter.
- Simple invoicing
  - Create an invoice from time entries and tasks; invoice lines and totals.
  - Acceptance: Generate invoice JSON with lines and total; mark invoice as sent/paid.
- In-memory store & API
  - Keep zero external deps; store implementations must be replaceable via small interfaces.
  - Acceptance: App runs locally without external services.
- Minimal static UI
  - Single-page static UI to exercise core flows (clients → matters → tasks → time → invoice).
  - Acceptance: Walk-through flows work against the API.

Near-term features (Phase 1)
- Persistent storage (SQLite)
  - Replace or add a store implementation backed by SQLite with simple migrations.
  - Acceptance: Data persists across restarts; store implements the same interface as MemoryStore.
- User accounts & RBAC (basic)
  - Users, authentication (session or token for dev), and role-based access (admin, attorney, staff).
  - Acceptance: Auth required for write endpoints; basic role checks on sensitive actions.
- Document management
  - Attach documents to matters and clients; store on disk or in object storage.
  - Acceptance: Upload/download document endpoints; metadata stored in DB.
- Import / Export CSV
  - Import clients/matters and export lists for reporting or migration.
  - Acceptance: CSV import validates rows and reports errors; export returns CSV.
- Audit logging
  - Record create/update/delete actions with user, timestamp, and change summary.
  - Acceptance: Readable audit trail per resource; append-only semantics.
- Search & filters
  - Basic indexed search across clients, matters, and documents (title, notes).
  - Acceptance: Search endpoint returns relevant, paginated results.
- Email notifications (outbound)
  - Send notifications for critical events (invoice sent, task assigned).
  - Acceptance: Pluggable email adapter with a dev mode that logs outbound messages.

Long-term / optional (Phase 2+)
- Payments integration (Stripe)
  - Accept payments for invoices and reconcile payments to invoices.
  - Acceptance: Create a payment, mark invoice paid, and persist payment details securely.
- Advanced invoicing & billing rules
  - Retainers, multi-rate line items, adjustments, recurring invoices.
  - Acceptance: Invoice generator supports rate rules and recurring schedules.
- Calendar sync & reminders
  - Integrate with calendar providers (iCal/Google Calendar) and schedule reminders.
  - Acceptance: Export events and receive webhook reminders for tasks/duedates.
- E-signature integration
  - Sign documents using a third-party e-sign provider.
  - Acceptance: Initiate signature workflow and record signature status.
- Full-text search and analytics
  - Move to full-text search (e.g., SQLite FTS or external search) and provide basic reports.
  - Acceptance: Fast, relevant search; analytics endpoints for billable hours, revenue, etc.
- SSO / SAML / OAuth for enterprise
  - Single sign-on support for firm deployments.
  - Acceptance: Users can authenticate via an SSO provider.

Non-functional requirements
- Security & privacy
  - Encryption at rest for sensitive document storage where appropriate; secure defaults.
  - Acceptance: Sensitive config read from env; docs outline threat model and handling.
- Data protection & backups
  - Easy export and backup procedures; clear retention and deletion paths.
- Observability
  - Structured logs, request tracing, and basic metrics (request counts, latencies).
  - Acceptance: Logs include request IDs and minimal telemetry; health endpoint.
- Testing
  - Unit tests for store and critical business logic; integration tests for handlers.
  - Acceptance: CI runs tests on every push; coverage targets are set pragmatically.
- Performance & scalability
  - Reasonable response times for typical firm-sized data; horizontal scaling plan.
- Accessibility & UX
  - Basic WCAG conformance for the UI; usable on mobile.

Prioritization guidance
- Start with the MVP; make each piece small and fully testable.
- Replace in-memory store with SQLite early if you need persistence or demos.
- Add RBAC and audit logging before any external integrations that affect billing or payments.
- Keep interfaces tiny and explicit so implementations can be swapped without ripple effects.

Examples of API surface (MVP)
- GET /api/clients
- POST /api/clients
- GET /api/clients/{id}
- GET /api/clients/{id}/matters
- POST /api/clients/{id}/matters
- POST /api/clients/{id}/matters/{id}/tasks
- POST /api/matters/{id}/time-entries
- POST /api/invoices (generate)

Acceptance criteria and tests
- For each feature, define one or two acceptance tests that exercise the happy path and at least one edge case.
- Keep tests fast and deterministic; prefer unit tests for logic and small integration tests for HTTP handlers.

Roadmap notes
- Keep iterations small: implement a single feature end-to-end (store, API, UI) and ship.
- Document architecture decisions in docs/ARCHITECTURE.md and keep the README as a high-level guide.
- Prefer simple, auditable code over clever shortcuts.

Would you like me to:
- Add the MVP API endpoints and example curl commands to the README?
- Generate a prioritized Kanban-style feature list (GitHub issues) from this feature set?
- Add a small CI workflow and Dockerfile to the scaffold?
```
