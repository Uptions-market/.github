# Contributing

## Before starting

Search existing issues and pull requests before opening new work. Use an issue for significant features, breaking changes, security-sensitive changes, and architectural decisions.

Security vulnerabilities must be reported privately according to `SECURITY.md`.

## Development standards

Contributions should:

- Solve the root cause
- Remain focused on the stated scope
- Preserve backward compatibility unless a breaking change is approved
- Validate user input and external provider data
- Avoid exposing secrets, credentials, signatures, tokens, and personal data
- Use explicit units and appropriate precision for financial values
- Handle retries and ambiguous provider outcomes safely
- Include tests for meaningful success and failure paths
- Update API documentation, environment examples, and migrations when needed

## Branches

Use descriptive branch names:

```text
feat/order-history
fix/wallet-association
security/session-revocation
chore/dependency-updates
```

## Commits

Use concise imperative commit messages following Conventional Commits where practical:

```text
feat: add order cancellation
fix: preserve provider order lifecycle
security: verify wallet ownership before association
chore: update deployment configuration
```

## Pull requests

Complete the pull request template and include:

- The problem and solution
- Related issue
- Security and financial impact
- Database and API changes
- Validation that was actually performed
- Screenshots for interface changes
- Deployment and rollback instructions
- Known limitations and follow-up work

Keep pull requests reviewable. Split unrelated backend, frontend, migration, or infrastructure work when independent review is safer.

## Review expectations

Reviewers should verify:

- Authorization at every data boundary
- Wallet, signer, maker, and funder semantics
- Idempotency and concurrency behavior
- Provider request and response contracts
- Financial units, rounding, and precision
- Error, retry, timeout, and reconciliation paths
- Migration safety and rollback expectations
- User-facing loading, error, empty, and success states
- Accessibility and responsive behavior

## Validation

Run the checks defined by the repository. At minimum, backend changes should be formatted, checked, and tested. Frontend changes should pass type checking, source checks, tests, and production build validation.

Do not claim a check passed unless it was run successfully.
