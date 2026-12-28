# Free API Discovery and Evaluation

## Before building on any free API
- Confirm it is actually free for your use: auth model (none / API key / OAuth), rate limits, commercial-use terms, attribution requirements, and whether the free tier can disappear.
- Check reachability from where it will run: an API blocked or slow from Iran, or only reachable through a VPN exit, is not a dependency for a customer-facing panel. Test from the real server.
- Check data freshness and ownership: who publishes it, update cadence, and what happens to your feature when it stops.
- Prefer APIs with versioned endpoints, documented error shapes and a status page over undocumented endpoints scraped from a website.

## Evaluation checklist
1. One real request with realistic parameters; record status, latency, payload shape.
2. Error behavior: bad key, rate limit (429), empty result. Plan the user-visible fallback for each.
3. Cost at your volume: requests/day for store, bot or panel traffic vs free quota, with headroom.
4. Exit plan: cache last good response, degrade gracefully, and keep the provider behind one adapter module so it can be swapped.

## Secrets and terms
- API keys live in server-side config or secure vault, never in chat, client code, public repos or screenshots.
- Respect terms of service: no scraping behind a paywall, no sharing one key across unrelated products, no storing data the terms forbid.
- For prices, exchange rates and market data, label source and timestamp in the UI; never present delayed free data as live.
