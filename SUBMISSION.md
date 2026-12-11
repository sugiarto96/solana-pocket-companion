# Superteam Earn submission draft — Long Tail, Consumer Apps track

> Repo, demo, and video are live (2026-12-11). Ready for final Superteam submit.
> Track listing: https://superteam.fun/earn/listing/long-tail-consumer-apps-with-coingecko-data
> Submissions close ~2026-12-16 06:59 WIB. Free CoinGecko API Analyst claim form closes 2026-12-13 06:59 WIB.

## Title

Solana Pocket Companion

## One-liner

A read-only consumer companion that shows what any Solana wallet holds and what it's worth — CoinGecko prices, live on-chain balances, network health and dip targets, with no wallet connect and no signing, ever.

## Description (paste-ready)

Most consumer crypto apps start by asking you to connect your wallet and sign something. For everyday users — checking a balance, helping a family member, verifying an address someone shared — that's exactly the scary part, and it's unnecessary for simply *looking*.

**Solana Pocket Companion** is built around that idea: paste any Solana address and instantly see its SOL and token holdings, valued in USD, without connecting anything. Around that core it adds the three things a casual Solana holder actually checks: how ecosystem tokens are doing, whether the network is healthy, and how far prices are from a level they'd like to buy at.

**Features**

1. **Wallet checker** — paste any address; native SOL plus SPL and Token-2022 holdings are read live from Solana mainnet RPC, recognised tokens (USDC, USDT, BONK, JUP, PYTH, WIF, RAY, ORCA) are identified by mint, and the portfolio is valued with CoinGecko prices. Unknown tokens are shown by mint with no invented price and excluded from the total, and the UI says so.
2. **Market pulse** — price, 24h change, market cap, 24h volume and 7-day sparklines for nine Solana-ecosystem tokens, all from the CoinGecko API.
3. **Network health** — live epoch, slot, block height, epoch progress and recent TPS from Solana RPC, in plain language.
4. **Dip target helper** — save a target buy price per token (browser-local only) and see the distance to target at a glance.

**Live out of the box, honestly labelled:** no key is needed — market data is live by default through CoinGecko's keyless public API (one cached `/coins/markets` call feeds both the market pulse and wallet valuation, respecting the ~5 calls/min keyless limit). Visitors may optionally add their own CoinGecko key (Demo or Analyst/Lite/Pro) in Settings for higher limits — stored only in their browser, sent only to CoinGecko. The badge always says which mode is showing (keyed live / keyless public-API live / sample), sample data appears only if the live API is unavailable, and wallet and network data remain live on-chain. The app never fakes live prices.

It's a single static page with zero dependencies: it loads instantly, works on a phone, and can be hosted anywhere (GitHub Pages) for free — which matters for the long-tail, everyday users this hackathon is about.

## How CoinGecko is used

CoinGecko is the core data source — every price, 24h change, market cap, volume figure, sparkline and wallet valuation comes from the CoinGecko API:

- `GET /coins/markets?vs_currency=usd&ids=solana,usd-coin,tether,bonk,jupiter-exchange-solana,pyth-network,dogwifcoin,raydium,orca&sparkline=true&price_change_percentage=24h` — a single call whose response powers both the market pulse and wallet-valuation prices (no duplicate `/simple/price` call), cached 60s in `localStorage` with an "updated Xs ago" indicator.
- Keyless by default: CoinGecko's documented public API tier on `https://api.coingecko.com/api/v3` (~5 calls/min, IP-shared), so the demo is live for judges with zero setup.
- Optional visitor key for higher limits — Demo: `x-cg-demo-api-key` header on `https://api.coingecko.com/api/v3`; Analyst/Lite/Pro: `x-cg-pro-api-key` header on `https://pro-api.coingecko.com/api/v3`.
- CoinGecko attribution is shown in the app footer and README. No key is embedded in the code; each visitor optionally supplies their own.

## How Solana is used

- Public mainnet JSON-RPC (`api.mainnet-beta.solana.com`, PublicNode fallback): `getBalance`, `getTokenAccountsByOwner` (SPL Token + Token-2022, jsonParsed), `getEpochInfo`, `getRecentPerformanceSamples`.
- Known mint → symbol mapping for USDC, USDT, BONK, JUP, PYTH, WIF, RAY, ORCA.
- Fully read-only: no wallet connection, no signatures, no transactions — a deliberate consumer-safety design choice.

## Tech stack

HTML/CSS/vanilla JavaScript (single file, no build step, no CDN dependencies) · CoinGecko API v3 · Solana mainnet JSON-RPC · localStorage · GitHub Pages hosting.

## Links

- Live demo: https://sugiarto96.github.io/solana-pocket-companion/
- Public GitHub repo: https://github.com/sugiarto96/solana-pocket-companion
- Demo video (≤3 min): https://youtu.be/n6Smsb-mon0

## Demo instructions for judges

1. Open the live demo — **no key needed**. Prices are already live via CoinGecko's keyless public API; the badge says "Live CoinGecko data · public API (add a free key for higher limits)" and the market section shows how many seconds ago the data was updated. (If the public API is momentarily rate-limited, the badge honestly switches to "Demo data — live API unavailable, add CoinGecko API key" and sample prices are shown instead; wallet/network stay live.)
2. Click **"Try an example"** in the wallet checker — or paste any Solana address — to see live on-chain holdings valued in USD at those live CoinGecko prices, with a Solana Explorer link.
3. Scroll to **network health** for live epoch/slot/TPS from Solana RPC.
4. Add a **dip target** (e.g. SOL at a lower price) and see the distance-to-target calculation; reload to confirm it persists locally.
5. Optional, for higher limits/fresher data: paste your own free CoinGecko Demo key (or Analyst key, selecting the matching plan) in **Settings → Save key**. The badge flips to "Live CoinGecko data".

---

# Demo video script (≤3 minutes) + shot list

Target length ~2:30. Record screen (phone or desktop browser) with voiceover; no face needed. Speak slowly; each block below is one shot.

| Time | Shot (what's on screen) | Voiceover |
|---|---|---|
| 0:00–0:15 | App home, title + "Read-only · no wallet connect · no signing" badge | "This is Solana Pocket Companion — a consumer app for checking Solana wallets and markets, without ever connecting a wallet or signing anything." |
| 0:15–0:40 | Wallet checker: click "Try an example", holdings table loads | "Paste any address — or tap the example — and it reads live balances straight from Solana mainnet: SOL, USDC and other tokens, identified by mint and valued in dollars with CoinGecko prices. Unknown tokens get no invented price." |
| 0:40–1:05 | Scroll market pulse cards + sparklines; point at "Live CoinGecko data · public API" badge and "updated Xs ago" | "The market pulse tracks nine Solana-ecosystem tokens — price, 24-hour change, market cap, volume and a 7-day sparkline — all live from the CoinGecko API. No key, no signup: it uses CoinGecko's public API, cached for a minute to respect the rate limit, and the badge tells you exactly that." |
| 1:05–1:30 | Settings: paste CoinGecko key, select plan, Save key; badge flips to "Live CoinGecko data", prices refresh | "Want higher limits? Add your own free CoinGecko Demo key — or an Analyst key. The key stays in your browser and is only ever sent to CoinGecko. Nothing is embedded in the site." |
| 1:30–1:55 | Network health section, Refresh button | "Network health is live on-chain too: current epoch, slot, block height and recent transactions per second, straight from Solana RPC." |
| 1:55–2:20 | Dip helper: add SOL target below current price, show distance; reload page, target persists | "The dip helper lets you save the price you'd like to buy at and shows exactly how far away it is. Targets live only in your browser — no account needed." |
| 2:20–2:40 | Back to top, footer with CoinGecko attribution | "One static page, no dependencies, free to host — built for everyday Solana users. Market data by CoinGecko. Thanks for watching." |

**Recording checklist**

- [ ] The demo is live with no key, so recording needs no key at all. If you show the optional key step, paste only a throwaway Demo key on camera and delete it afterwards (or blur it) — never show a real Analyst/Pro key.
- [ ] Use the example address or a fresh public address — never show a wallet you care about alongside personal info.
- [ ] Check audio levels; keep it under 3:00; export 1080p if possible.
- [ ] Upload (YouTube unlisted or Loom), paste the link into the submission and README.
