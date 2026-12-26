# Checkout Reuse Verification

- A single-customer payment link is not a public pay button. Match the provider product to the buying shape: one-off link, reusable link, hosted checkout, or API order.
- Verify reuse, expiry, currency and amount behavior in provider docs and dashboard state before publishing any button; never guess or test with invented URLs.
- Keep the button hidden until evidence shows a second, unrelated buyer can pay the correct amount.
- Proving it never means an unapproved real payment: dashboard/docs evidence first, then one small approved purchase test, refunded/voided per policy.
- Audit checkout friction qualitatively when traffic is too low for powered A/B tests: field count, guest path, total shown early, mobile completion on a real phone.
