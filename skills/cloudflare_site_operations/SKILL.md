# Cloudflare Site Operations

## Per-site decisions, never blanket
- Proxy on/off is decided per hostname from evidence: audience geography, origin reachability without VPN, payment/webhook endpoints, and whether the origin must stay direct. Record the decision and reason per site.
- Never enable proxy/CDN on a site whose users reach it directly until a no-VPN check from the audience region passes.
- Payment, webhook and API hostnames get their own explicit decision; they do not inherit the marketing site's setting.

## Cache and WAF
- Cache rules name public, static content; purge narrowly by URL/tag, avoid full purges at peak traffic.
- WAF/bot rules go simulate, then tune on real false positives, then enforce. Crawlers, uptime monitors and legitimate automation must keep working.
- Full (strict) TLS with a valid origin certificate; no flexible-mode shortcuts.
- Features that rewrite pages (optimizers, script loaders) are tested on the rendered site mobile and desktop before staying on.
