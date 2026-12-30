# Isolation and release gate

Repository setup is approved; deployment is not. This repo is not a production mirror.

## Before any hosted test
- Obtain founder approval for a new isolated target, exact account and maximum cost. Default budget: $0.
- No production service connections, access tokens, database migration, real data, DNS changes, outbound messages or deployment.
- Use synthetic test data, least privilege, local-only validation and an explicit rollback plan.
- Record the target, approved scope, change owner, test results and approval in a decision record.
- Stop if an operation requires a production credential or incurs an unapproved cost.

## Release checklist
- [ ] Confirm target is isolated and private.
- [ ] Review source and dependency changes; scan for secrets and real records.
- [ ] Run offline tests for access boundaries and failure cases.
- [ ] Obtain founder approval before changing infrastructure, enabling automation or deploying.
- [ ] Verify operation and record evidence without exposing sensitive information.
