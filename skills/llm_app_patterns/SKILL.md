# LLM App Patterns

## Choose the smallest pattern that works
- Classification/extraction: one prompt, structured JSON output, schema validation, reject-and-retry once on invalid shape.
- Grounded Q&A: retrieve your own documents first, answer only from retrieved text, cite the source section; if retrieval is empty, say so instead of inventing.
- Agent/tool use: only when the task needs actions. Allowlist tools, validate arguments server-side, require human approval before sends, payments, posts or deletes.
- Draft-then-approve: announcements, product text and replies are drafts until the owner approves; never auto-publish.

## Production rules
- Keys and prompts with business data stay server-side; the browser/app never holds a provider key.
- Set timeouts, max tokens and a cheaper fallback model; a provider outage must degrade the feature, not the panel.
- Log prompt version, model, latency and outcome; redact personal data, phone numbers and payment details.
- Build a small eval set from real cases (including Persian input) and re-run it on every prompt or model change; a model upgrade is a behavior change.
- Budget per feature: estimate tokens per request x daily volume before launch, and cap runaway loops.

## Honesty
- Label AI output where users could mistake it for a human or an official record.
- Never present generated prices, specs, search volumes or legal claims as facts; verify against source data.
