## Summary

Describe what changed and why.

## Related issue

Closes #

## Type of change

- [ ] Bug fix
- [ ] Feature
- [ ] Security hardening
- [ ] Refactoring
- [ ] Documentation
- [ ] Infrastructure or operations
- [ ] Dependency update

## Scope

### Included

- 

### Not included

- 

## Implementation

Explain the important design decisions, data flow, and tradeoffs.

## Security and financial impact

- [ ] No security or financial impact
- [ ] Authentication or authorization changed
- [ ] Wallet or credential handling changed
- [ ] Provider integration changed
- [ ] Order construction, submission, reconciliation, or cancellation changed
- [ ] Automation execution changed
- [ ] Sensitive data handling changed

Describe applicable risks and mitigations:

## Database and API impact

- [ ] No database changes
- [ ] Migration added
- [ ] Migration tested against an existing database
- [ ] API contract changed
- [ ] OpenAPI documentation updated
- [ ] Backward compatibility preserved

Migration or API notes:

## User experience

Describe visible behavior changes, loading and error states, accessibility, and responsive behavior.

## Validation

List every command and manual flow that was actually run.

```text
command
```

Results:

- 

## Screenshots or recordings

Add before and after evidence for user-interface changes.

## Deployment and rollback

Describe configuration changes, deployment ordering, feature flags, migration requirements, and rollback steps.

## Reviewer checklist

- [ ] The change is focused and does not include unrelated work.
- [ ] User input and provider data are validated at trust boundaries.
- [ ] Secrets, credentials, signatures, tokens, and personal data are not logged or exposed.
- [ ] Financial values use explicit units and appropriate precision.
- [ ] Provider failures, retries, and ambiguous outcomes are handled safely.
- [ ] Tests cover important success and failure paths.
- [ ] Documentation and environment examples are updated where required.
- [ ] Breaking changes and known limitations are clearly documented.

## Author checklist

- [ ] I reviewed my own changes.
- [ ] I ran the validation listed above.
- [ ] I did not commit secrets, generated credentials, private keys, or production data.
- [ ] I added or updated tests where practical.
- [ ] I documented follow-up work that is intentionally excluded.
