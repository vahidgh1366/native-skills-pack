# PWA Service Worker for Commerce

## Caching by resource type
- Versioned cache names; old caches deleted on activate, proven in a real upgrade test.
- Static assets cache-first, pages network-first with offline fallback, images stale-while-revalidate.
- Never cache: cart, checkout, payment, price, stock, account or any personalized API response. Never cache the service worker script itself.

## Update UX
- New version notifies and lets the user reload; forced skipWaiting/clients.claim mid-session strands users on mixed versions and stale data.
- Background sync never queues checkout/payment mutations without explicit user approval.
- Install prompt appears after value is shown, not on first paint; iOS PWA limits are stated honestly.

## Proof
- Test install, upgrade with stale cache, offline, and slow-network on a real phone; a served file is not a working PWA.
