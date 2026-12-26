# API Integration Resilience

## Client side
- Set explicit connect and total timeouts on every call; no unbounded waits.
- Retry only idempotent operations, or operations carrying an idempotency key the provider honors. Retrying a charge/order POST without a key can double-charge.
- Backoff with jitter, cap attempts, and budget retries against the provider rate limit. A 429 is a hard stop for that provider in the current run, not a cue to retry faster.
- Circuit-break a failing dependency so one dead API cannot stall checkout, bots or panels.
- Parse responses at the boundary into typed shapes; never trust provider JSON deep inside business logic.

## Webhook receiver side
- Verify the signature with a constant-time comparison and a timestamp window to block replays.
- Deduplicate by provider event id before acting; delivery is at-least-once.
- Acknowledge fast, process async, and make handlers idempotent so a redelivery is harmless.
- Version payloads additively; ignore unknown fields instead of failing.

## Secrets and logs
- Keys live in a secret store or server-side config, never in chat, client code, logs or fixtures.
- Log request ids, status and timing; redact tokens, signatures, phone numbers and payment data.
- Test fixtures are sanitized copies, never real customer payloads.
