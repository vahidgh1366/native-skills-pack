# VPS Nginx + systemd Operations

## Nginx
- Know location precedence and `proxy_pass` trailing-slash semantics before editing; test with `nginx -t` before every reload, reload never restart blindly.
- `add_header` does not inherit into locations that define their own; repeat security headers deliberately.
- Never cache personalized, cart, checkout or authenticated responses; cache rules name exactly what is public.
- Rate-limit auth and webhook endpoints; cap upload sizes per location, not globally by accident.
- HSTS includeSubDomains/preload only after every subdomain is proven HTTPS.

## systemd
- Units run as a dedicated non-root user with restart policy plus start-limit so a crash loop stops instead of spinning.
- Sandbox progressively (NoNewPrivileges, ProtectSystem, PrivateTmp) and re-test state-writing services after each tightening; a database that cannot write is down, not secure.
- Secrets via credential files / LoadCredential, never in unit text or environment dumps.
- Timers replace cron only with the same approval and logging; journald gets size caps and retention.
- Watchdog/health checks prove the service answers, not merely that the process exists.
