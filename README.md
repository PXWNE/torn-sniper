# Torn Sniper

Watches the [Torn](https://www.torn.com) item market and player bazaars, and flags listings priced below a profit margin you set.

100% client-side — no backend, no build step. Your Torn API key is stored only in your browser's `localStorage` and sent only to `api.torn.com`.

## Usage

Open `index.html` in a browser (or visit the hosted deployment), paste a Torn **Public** API key, add items to your watchlist, and hit Start.

- **Item Market** data comes directly from Torn's own API.
- **Bazaar** data comes from [weav3r.dev](https://weav3r.dev), a third-party aggregator (no API key required, ~60s cache).

Each result links directly to the seller's bazaar (or the general Item Market page) so you can buy immediately.

## Access control

Only whitelisted Torn player IDs can use this tool. Everyone enters their **own** API key — nothing is shared or synced between users. On save, the key is resolved to its owner's player ID via Torn's own API, and that ID (never the key) is checked against `ALLOWED_PLAYER_IDS` in `index.html`.

To grant someone access, add their numeric Torn ID to that array and redeploy:

```js
const ALLOWED_PLAYER_IDS = [
  3702492,
];
```
