# 🔭 Opuscope — AI Alpha Prediction Protocol

Real-time AI-powered protocol streaming pump.fun tokens via PumpPortal WebSocket API.

---

## 🔌 API Integrations

### PumpPortal WebSocket (Free, no API key)
- **Endpoint:** `wss://pumpportal.fun/api/data`
- **Streams:** `subscribeNewToken` + `subscribeMigration`
- **Data:** mint address, symbol, name, marketCapSol, vSolInBondingCurve, initialBuy, traderPublicKey (dev), transaction signature
- **Docs:** https://pumpportal.fun/data-api/real-time

### CoinGecko Price Ticker (Free, no API key)
- **Endpoint:** `api.coingecko.com/api/v3/simple/price`
- **Coins:** SOL, BTC, ETH, BONK, WIF, JUP, RENDER
- **Refresh:** Every 60 seconds

---

## 🧠 Alpha Score Calculation

Each new token gets scored (20–99) based on:
- **Market Cap (SOL):** Higher mcap at launch = stronger signal
- **vSOL in Bonding Curve:** More liquidity = healthier token
- **Initial Buy Ratio:** Small dev buy = organic; large dev buy = risky
- **Migration Event:** Tokens that migrate to Raydium get +15 bonus

Dev Risk is flagged as Safe/Caution/Risk based on initial buy ratio.

---

## 📁 Project Structure

```
opuscope/
├── index.html          ← Main app (single file, all JS inline)
├── favicon.ico         ← Browser tab icon
├── assets/
│   ├── logo.png        ← Opuscope logo
│   ├── logo-192.png    ← PWA icon
│   └── banner.png      ← Banner image
└── README.md           ← This file
```

---

## 🚀 Deploy to Vercel (No Git Bash!)

### Step 1 — Upload to GitHub (Browser Only)
1. Go to **github.com** → click **+** → **New repository**
2. Name it `opuscopeapp`, set to **Public**, check **Add a README**
3. Click **Create repository**
4. Click **Add file** → **Upload files**
5. Drag & drop ALL files from the unzipped folder
6. Click **Commit changes**

### Step 2 — Deploy on Vercel
1. Go to **vercel.com** → **Sign Up** with GitHub
2. Click **Add New...** → **Project**
3. Import your `opuscopeapp` repo
4. Leave defaults → Click **Deploy**
5. Live in ~30 seconds at `opuscopeapp.vercel.app`

### Step 3 — Update Anytime
- Edit files directly on GitHub → Vercel auto-deploys

---

## ⚙️ Customization

### Upgrade to paid PumpPortal API
Add your API key to the WebSocket URL:
```js
ws = new WebSocket('wss://pumpportal.fun/api/data?api-key=YOUR_KEY');
```
This enables PumpSwap data and higher rate limits.

### Add more data sources
The `calculateAlphaScore()` function can be extended to pull from:
- Birdeye API (holder count, volume)
- Helius RPC (transaction history)
- Jupiter API (price data)

---

Built with 🔭 by Opuscope Team | Powered by PumpPortal API
