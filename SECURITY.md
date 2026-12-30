# Security policy

This repository is private and isolated. The founder controls all authorization.

## Data and access
- Never commit credentials, API tokens, private keys, production connection strings, customer records or real financial data. `.gitignore` is a convenience, not a security boundary. Review every diff and scan for secrets before commit.
- Use fabricated fixtures and offline tests. Do not reuse production account IDs, tokens or exports.
- Keep access owner-only unless the founder explicitly approves named collaborators and minimum permissions. Use MFA on individual accounts.
- No deploy keys, webhooks, repository secrets, third-party installations or production integrations without specific approval.

## Change control
- Keep Actions and Pages disabled during foundation setup. No workflow or deployment configuration may be activated.
- Future work uses feature branches, reviewed pull requests, and documented offline test evidence. Never force-push or delete main. Where GitHub plan limits prevent enforcement, these are manual requirements, not technical guarantees.
- Any hosted target requires a separate documented approval: exact account/project, isolation, budget, permissions, rollback and test evidence.

## Incident response
Stop work on suspected exposure. Notify the founder privately, revoke and rotate any exposed credential through its authorized owner, contain affected access, and review the history. Merely deleting a file does not remove it from Git history. Do not disclose private incident details in public issues.
