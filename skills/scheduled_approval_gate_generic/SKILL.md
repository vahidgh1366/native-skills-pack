# Scheduled Approval Gate

- A one-time approval authorizes exactly one run; making work recurring or widening scope needs its own approval naming the schedule.
- Classify work: read-only, reversible write, or gated (publish, post, send, pay, delete, price/stock change, release). Gated work never runs unattended; preview first, approval, then execute.
- Idempotency locks and single-writer queues stop overlapping runs deploying against each other.
- Respect quiet hours and channel rules defined by the owner; approval cards pause work safely instead of keeping anyone awake.
- Every run reports what was done, what was skipped and why, what waits for approval, and what remains unproven.
- Backups precede bulk or destructive-adjacent work, and restores are verified.
