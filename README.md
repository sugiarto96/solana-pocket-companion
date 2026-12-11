# Solana Pocket Companion

A read-only consumer web app for everyday Solana users: paste any wallet address to see what it holds and what it's worth, follow Solana-ecosystem market prices, check network health, and track dip-buy targets — **without connecting a wallet or signing anything**.

Built for the CoinGecko **"Long Tail"** hackathon on Superteam Earn (Consumer Apps track).

## Features

1. **Wallet checker** — paste any Solana address (no wallet connect, no signing). SOL balance and SPL / Token-2022 token accounts are read live from public Solana mainnet RPC, recognised tokens (USDC, USDT, BONK, JUP, PYTH, WIF, RAY, ORCA) are named by mint address, and holdings are valued in USD with CoinGecko prices.
2. **Market pulse** — price, 24h change, market cap, 24h volume and a 7-day sparkline for nine Solana-ecosystem tokens (SOL, USDC, USDT, BONK, JUP, PYTH, WIF, RAY, ORCA), powered by the CoinGecko API (`/coins/markets` with `sparkline=true`).
3. **Network health** — live epoch, slot, block height, epoch progress and recent TPS from Solana RPC (`getEpochInfo`, `getRecentPerformanceSamples`).
4. **Dip target helper** — set a target buy price for any listed token; targets persist in `localStorage` and the UI shows how far the current CoinGecko price is from your target.

## How CoinGecko is used

CoinGecko is the core data source: every price, 24h change, market cap, volume figure, sparkline and wallet valuation in the app comes from the CoinGecko API.

- **No key (default):** requests use CoinGecko's documented **keyless public API** on `https://api.coingecko.com/api/v3` (~5 calls/min, IP-shared, for testing/prototypes), so judges and visitors see live data immediately. To respect those limits, the app makes **one** `/coins/markets` call that feeds both the market pulse and wallet-valuation prices (no separate `/simple/price` call) and caches the response in `localStorage` for 60 seconds, with an honest "updated Xs ago" indicator.
- **Demo (free) keys** are sent as the `x-cg-demo-api-key` header to `https://api.coingecko.com/api/v3`.
- **Analyst / Lite / Pro keys** are sent as the `x-cg-pro-api-key` header to `https://pro-api.coingecko.com/api/v3`.
- Endpoint used: `GET /coins/markets?vs_currency=usd&ids=…&sparkline=true&price_change_percentage=24h`.

No API key is embedded in this repository. A visitor may optionally paste **their own** key in Settings for higher limits; it is stored only in their browser's `localStorage` and sent only to CoinGecko. The badge always states which mode is showing: "Live CoinGecko data" (keyed), "Live CoinGecko data · public API (add a free key for higher limits)" (keyless), or — only if the live request fails, e.g. a keyless HTTP 429 — clearly-labelled **sample data** badged "Demo data — live API unavailable, add CoinGecko API key", so the full UI can still be explored. Wallet balances and network health are always live on-chain data. Sample prices are never presented as live.

Market data provided by [CoinGecko](https://www.coingecko.com).

## How Solana is used

- Public mainnet JSON-RPC (`https://api.mainnet-beta.solana.com`, with `https://solana-rpc.publicnode.com` as a fallback if the primary endpoint times out or rate-limits).
- `getBalance` for native SOL, `getTokenAccountsByOwner` (SPL Token and Token-2022 programs, `jsonParsed`) for token holdings, `getEpochInfo` and `getRecentPerformanceSamples` for network health.
- Known mints are mapped to symbols: USDC `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`, USDT `Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB`, BONK `DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263`, JUP `JUPyiwrYJFskUPiHa7hkeR8VUtAeFoSYbKedZNsDvCN`, PYTH `HZ1JovNiVvGrGNiiYvEozEVgZ58xaU3RKwX8eACQBCt3`, WIF `EKpQGSJtjMFqKZ9KQanSqYXRcF8fBopzLHYxdM65zcjm`, RAY `4k3Dyjzvzp8eMZWUXbBCjEvwSkkk59S5iCNLY3QrkX6R`, ORCA `orcaEKTdK7LKz57vaAYr9QeNsVEPfiu6QeMU1kektZE`.
- The app is **read-only by design**: it never connects a wallet, never requests a signature, and cannot move funds. That is the consumer-safety point of the product — anyone can safely check any address, including one a friend or family member shares.

## Run it

No build step, no dependencies, no CDN. It's a single static `index.html` (vanilla JS + inline CSS/SVG).

```bash
# any static server works, e.g.
python3 -m http.server 8000
# then open http://localhost:8000
```

Or deploy as-is to GitHub Pages (Settings → Pages → deploy from branch, root folder).

## Configuration

See [`.env.example`](.env.example). Because this is a static site, there is no server-side env at runtime and **no key is required** — live data works out of the box via CoinGecko's keyless public API. An optional CoinGecko key can be entered in the in-app Settings (kept in `localStorage`) for higher limits. The `.env.example` documents the expected variable names for anyone adapting this into a proxied/server version — never commit a real key.

## Tech stack

- HTML/CSS/vanilla JavaScript, single file, zero dependencies
- CoinGecko API v3 (`/coins/markets`)
- Solana mainnet JSON-RPC (public endpoints, with fallback)
- `localStorage` for the visitor's optional API key, the 60-second CoinGecko response cache, and dip targets

## Safety & honesty notes

- Not financial advice.
- Sample/demo prices are always badged as such and appear only when the live API is unavailable; live modes are badged "Live CoinGecko data" (keyed) or "Live CoinGecko data · public API…" (keyless), with an "updated Xs ago" freshness indicator.
- Unknown tokens in a wallet are shown by mint address with no invented price, and excluded from the USD total (the UI says so).
- Public RPC endpoints can rate-limit; the app falls back to a second endpoint and reports failures plainly instead of showing stale numbers as live.

## License

MIT — see [LICENSE](LICENSE).
