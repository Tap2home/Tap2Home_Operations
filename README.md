# Tap2Home Operations

Private, isolated foundation for the Tap2Home Business Command Center and AI Agents initiative.

**Status:** Documentation-only sandbox foundation. No live services are connected. No deployment is authorized.

## Repository layout
- `docs/` — architecture, operating procedures, decision records and release gates.
- `agents/` — proposed agent specifications and approval boundaries.
- `apps/` — future isolated command-center application code.
- `tests/` — synthetic fixtures and offline regression tests only.
- `SECURITY.md` — security policy and production isolation rules.
- `.gitignore` — exclusions for credentials, private records and local output.

## Non-negotiable boundaries
- No production Supabase, Cloudflare, Webflow, Stripe, Twilio or email connection.
- No customer, pet, tag, order, financial or personally identifying records. Use invented test data only.
- No credentials, API keys, database exports or production configuration.
- No hosting, workflows, deployments, paid resources, messages or external writes without explicit founder approval.
- Keep repository private. Use a feature branch and a reviewed pull request for future changes.

Current authorized phase: repository setup only. A future isolated hosted target requires separate founder approval.
