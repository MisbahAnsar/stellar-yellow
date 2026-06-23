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

Set environment variables in `frontend/.env`:

```env
VITE_CONTRACT_ID=CC5RS5GXAPO7NW27U65XXHKSEWO4ODYX5WLYDHCPBOX4XVXBP7LRFWQ2
VITE_BACKEND_URL=http://localhost:4000
VITE_NETWORK=TESTNET
```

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
