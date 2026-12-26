# OWASP Panel Security

Defensive only: build software that withstands attacks; never produce attack tooling.

## Workflow
1. Classify the surface (public, authenticated, admin, payment-adjacent) and pick an ASVS level to verify against.
2. Threat-model the few actions that move money, change records or grant access.
3. Verify each requirement with a test or code read, not an assumption.

## Checks that catch real bugs
- Authorization on every object access (IDOR): changing an id in a request must not reach another user's record.
- Parameterized queries everywhere; output encoding per context.
- Session rotation on login/privilege change, secure cookie flags, CSRF tokens on state-changing forms.
- Passwords hashed with Argon2id/bcrypt; secrets in a vault, never chat or repo.
- Deny by default: new routes/sections are inaccessible until a role is granted.
- Audit log for approvals, edits and messages, with personal data masked.
