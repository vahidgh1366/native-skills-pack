# Learn by Building

## Pick the build
- Choose one small system to recreate (a CLI tool, a tiny HTTP server, a key-value store, a bot) sized to finish in days, not months. Difficulty tiers: beginner = one file, no database; intermediate = persistence + tests; advanced = concurrency, protocols or parsing.
- Prefer builds tied to real work: a price checker for the store, a charge calculator for a building panel, a log parser for the VPS. Motivation survives when the artifact is used.
- One language at a time. Finish the Python track before starting PHP; note differences instead of switching mid-project.

## Method
1. Write the spec first: inputs, outputs, 3-5 user stories, explicit non-goals.
2. Build the thinnest end-to-end slice, run it, then add one feature per iteration.
3. Read reference tutorials for concepts, then close them and write your own code; copying a tutorial verbatim teaches typing, not programming.
4. Keep a short build log: what broke, root cause, fix. Review it weekly.
5. End every project with: README in your own words, one automated test per core rule, and a demo you can run from a clean checkout.

## Guardrails
- Tutorial links rot; verify a resource opens and matches your language version before planning around it.
- Never paste API keys or real customer data into learning projects or public repos.
- A finished small project beats five abandoned large ones; scope down before giving up.
