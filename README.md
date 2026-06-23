# Stellar Payment Tracker

A multi-wallet payment tracking dApp on Stellar testnet with Soroban contract integration, real-time event streaming, and live transaction status.

## Live Demo

**https://misbahtwts-yellow.vercel.app**

**GitHub:** https://github.com/MisbahAnsar/stellar-yellow

---

## Features

- **Multi-Wallet Integration** — Freighter, xBull, and Albedo via StellarWalletsKit
- **Smart Contract** — Log and query payments on Soroban testnet
- **Real-Time Events** — Live activity feed from contract events
- **Transaction Status** — Pending, success, and failure states with explorer links
- **Error Handling** — Wallet not found, user rejected, insufficient balance
- **Responsive UI** — Light theme dashboard with analytics

---

## Wallet Options

![Multi-Wallet Integration](./screenshots/wallet-integration.png)

| Wallet | Type |
|--------|------|
| Freighter | Browser extension |
| xBull | Browser extension |
| Albedo | Web-based |

---

## Deployment Details

### Contract Address (Testnet)

```
CC5RS5GXAPO7NW27U65XXHKSEWO4ODYX5WLYDHCPBOX4XVXBP7LRFWQ2
```

### Example Transaction Hash

```
41672e07b4d6ba3fd6f4a2755eb6be7db5fb4ac9b6eeb977c5f7f23ea939d67e
```

**Verify on Stellar Explorer:**  
https://stellar.expert/explorer/testnet/tx/41672e07b4d6ba3fd6f4a2755eb6be7db5fb4ac9b6eeb977c5f7f23ea939d67e

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19 + Vite |
| Backend | Node.js + Express |
| Blockchain | Stellar Soroban |
| Wallets | @creit.tech/stellar-wallets-kit |
| Network | Stellar Testnet |

---

## Quick Start

### Prerequisites

- Node.js 18+
- A Stellar testnet wallet (Freighter, xBull, or Albedo)

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Runs at **http://localhost:5173**

### Backend

```bash
cd backend
npm install
npm start
```

Runs at **http://localhost:4000** (backend deployed separately at https://stellarback.vercel.app)

---

## Project Structure

```
stellar-payment-tracker/
├── frontend/          # React app
├── backend/           # Express API + Soroban helpers
├── contract/          # Soroban payment tracker contract
├── screenshots/       # Submission screenshots
└── README.md
```

Level 2 submission checklist and requirements live in the parent directory: `../LEVEL2_SUBMISSION.md`

---

## Configuration

Set these in your **Vercel project settings** (or a local `.env` file — never commit it).

### Frontend (`misbahtwts-yellow.vercel.app`)

| Variable | Value |
|----------|--------|
| `VITE_CONTRACT_ID` | `CC5RS5GXAPO7NW27U65XXHKSEWO4ODYX5WLYDHCPBOX4XVXBP7LRFWQ2` |
| `VITE_BACKEND_URL` | `https://stellarback.vercel.app` |
| `VITE_NETWORK` | `TESTNET` |

**Local dev:** create `frontend/.env` with `VITE_BACKEND_URL=http://localhost:4000` (gitignored).

### Backend (`stellarback.vercel.app`)

| Variable | Value |
|----------|--------|
| `CONTRACT_ID` | `CC5RS5GXAPO7NW27U65XXHKSEWO4ODYX5WLYDHCPBOX4XVXBP7LRFWQ2` |
| `FRONTEND_URL` | `https://misbahtwts-yellow.vercel.app` |

`PORT` and `VERCEL` are set automatically by Vercel. CORS already allows the frontend URL above.

### Vercel project setup

| Project | Root Directory | URL |
|---------|----------------|-----|
| Frontend | `frontend` | https://misbahtwts-yellow.vercel.app |
| Backend | `backend` | https://stellarback.vercel.app |

If the frontend Root Directory is the repo root instead, the root `vercel.json` will build from `frontend/` automatically.

---

## Screenshots

### Dashboard
![Dashboard](./screenshots/dashboard.png)

### Transactions
![Transactions](./screenshots/transaction.png)

### Wallet Selector
![Wallet Options](./screenshots/wallet-integration.png)

---

## Level 2 Requirements Met

| Requirement | Implementation |
|-------------|----------------|
| 3 error types handled | Wallet not found, rejected signature, insufficient balance |
| Contract on testnet | `CC5RS5GXAPO7NW27U65XXHKSEWO4ODYX5WLYDHCPBOX4XVXBP7LRFWQ2` |
| Contract called from frontend | `log_payment`, `get_total`, `get_recent_payments` |
| Transaction status visible | Floating status bar + explorer links |

---

## License

MIT

**Built on Stellar**

🔗 [GitHub Repository](https://github.com/MisbahAnsar/stellar-yellow)
