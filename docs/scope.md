# Scope — Cloudflare Hardening & Migration

## In scope

- DNS audit and migration to Cloudflare (zone import, record verification, SSL).
- Cloudflare WAF + Bot Fight Mode + rate limiting tuned for your traffic patterns.
- Caching rules, image optimization (Polish/Mirage), and Argo Smart Routing review.
- One Worker for a custom redirect, A/B test, or auth gate (if useful).
- Email DNS hardening: SPF, DKIM, DMARC.
- Documented runbook + 30-day support window.

## Out of scope

- Application code changes (we'll flag issues but won't rewrite your app).
- Full SOC2 / ISO compliance program (see secure-by-default-baseline).
- Multi-zone enterprise migrations (>5 domains — quoted separately).

## Change requests

Anything outside the above is handled via a written change order. We will not start unscoped work without one — protects you from surprise invoices and protects us from scope creep.

## Assumptions

- Decision-maker is reachable within 1 business day during the engagement.
- All access (logins, admin invites) provided within the first 48 hours of kickoff.
- Engagement is paused — not extended — if access is delayed beyond 5 business days. Day count resumes when access is restored.

## Acceptance criteria

Each deliverable in [`deliverables.md`](./deliverables.md) has a checkbox. Engagement is complete when all are checked off and you have signed the handoff doc. Optional 30-day warranty applies to anything we built that regresses without you changing it.
