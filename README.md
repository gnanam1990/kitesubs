# KiteSubs

> Recurring USDC.e subscriptions on the Kite blockchain — merchants publish plans, subscribers pay each period from their own wallet.

## Overview

KiteSubs is a Substack-style subscription system whose payment rail is the
[Kite](https://gokite.ai) chain. Merchants create plans (price, token, billing
period); subscribers pay the first period and each renewal directly from their
wallet. Every payment claim is verified on-chain before a subscription is created
or renewed — the API trusts nothing from the client. It is aimed at creators,
API vendors, and agent services that want crypto-native recurring revenue without
a custodial billing processor.

## Features

- **Plan creation** — merchants define title, description, amount (in raw token
  units), token address/decimals/symbol, billing period, and network
  (mainnet/testnet).
- **Wallet payments** — subscribers sign an ERC-20 `transfer` (or a native KITE
  send) from their wallet for the first payment and each renewal.
- **On-chain verification** — for each subscribe/renew claim the API fetches the
  transaction receipt and confirms a matching `Transfer` event (or native value)
  from the subscriber, to the plan recipient, for at least the plan amount.
- **Replay protection** — a transaction hash can only be used once; reused
  first-payment or renewal hashes are rejected by both the API and the
  browser-local demo store.
- **Write authentication** — all mutating routes require
  `Authorization: Bearer <KITESUBS_WRITE_API_KEY>`; if no key is configured the
  write routes fail closed (HTTP 503).
- **Merchant & subscriber dashboards** — list plans, subscriptions, and payment
  history; a shareable plan page with a QR code.
- **Persistent storage** — the API persists plans, subscriptions, payments, and
  the used-tx index to a JSON file via atomic writes.

## Tech stack

- **API:** TypeScript, [Hono](https://hono.dev) (`@hono/node-server`),
  [viem](https://viem.sh) for chain reads, `tsx` runtime.
- **Web:** TypeScript, [React](https://react.dev) 19, [Vite](https://vite.dev),
  [wagmi](https://wagmi.sh) + [RainbowKit](https://www.rainbowkit.com) for wallet
  connection, [viem](https://viem.sh), [TanStack Query](https://tanstack.com/query),
  [Tailwind CSS](https://tailwindcss.com).
- **Tooling:** pnpm workspaces, TypeScript.

## Architecture

pnpm monorepo with two packages:

- `packages/api` — Hono server exposing `/plans` and `/subscriptions` routes.
  On-chain verification lives in `src/lib/verify-tx.ts`, chain clients in
  `src/lib/chain.ts`, write-auth middleware in `src/lib/auth.ts`, and a
  file-backed store (with the used-tx replay index) in `src/lib/store.ts`.
- `packages/web` — Vite/React single-page app. Wallet payments are built in
  `src/lib/payment.ts`; the API client in `src/lib/api-client.ts` talks to the
  Hono API when `VITE_API_BASE` is set and otherwise falls back to a
  browser-local store so the UI is usable without a backend.

## Getting started

### Prerequisites

- Node.js 20+ (the web devDependencies target current Node typings)
- [pnpm](https://pnpm.io)
- A wallet (e.g. MetaMask) connected to the Kite network for end-to-end payment
  flows

### Installation

```bash
pnpm install
```

### Configuration

Environment variables the code reads (names and purpose only — never commit real
secret values):

**API (`packages/api`)**

| Variable                | Purpose                                                                 |
| ----------------------- | ----------------------------------------------------------------------- |
| `KITESUBS_WRITE_API_KEY`| Bearer token required for all write routes. If unset, writes fail closed.|
| `KITESUBS_STORE_FILE`   | Path to the JSON store file. Defaults to `.data/kitesubs-store.json`.    |
| `PORT`                  | API listen port. Defaults to `3030`.                                    |

**Web (`packages/web`)**

| Variable                       | Purpose                                                                                       |
| ------------------------------ | --------------------------------------------------------------------------------------------- |
| `VITE_API_BASE`                | Base URL of the API. If unset in production the app uses its browser-local store; in dev it defaults to `http://localhost:3030`. |
| `VITE_WALLETCONNECT_PROJECT_ID`| WalletConnect project id used by RainbowKit's wallet connector.                               |
| `DISABLE_HMR`                  | Set to `true` to disable Vite HMR / file watching.                                            |

### Running

```bash
# Terminal 1 — API
pnpm --filter @kitesubs/api dev   # http://localhost:3030

# Terminal 2 — web
pnpm --filter @kitesubs/web dev   # http://localhost:3040
```

Convenience scripts from the repo root: `pnpm dev:api`, `pnpm dev:web`, and
`pnpm build:web`.

## Usage

### Networks

| Network         | Chain ID | RPC                              | Explorer                       |
| --------------- | -------- | -------------------------------- | ------------------------------ |
| Kite Mainnet    | 2366     | `https://rpc.gokite.ai`          | `https://kitescan.ai`          |
| Kite Testnet    | 2368     | `https://rpc-testnet.gokite.ai`  | `https://testnet.kitescan.ai`  |

### Known tokens

| Network  | Token   | Address                                        | Decimals |
| -------- | ------- | ---------------------------------------------- | -------- |
| Mainnet  | USDC.e  | `0x7aB6f3ed87C42eF0aDb67Ed95090f8bF5240149e`   | 6        |
| Testnet  | tUSDT   | `0x0fF5393387ad2f9f691FD6Fd28e07E3969e27e63`   | 18       |
| Either   | KITE    | native (no contract)                           | 18       |

### Key API endpoints

All write routes require `Authorization: Bearer <KITESUBS_WRITE_API_KEY>`.

| Method & path                       | Auth  | Description                                              |
| ----------------------------------- | ----- | ------------------------------------------------------- |
| `GET  /health`                      | —     | Liveness check.                                         |
| `POST /plans`                       | write | Create a plan.                                          |
| `GET  /plans?merchant=<address>`    | —     | List a merchant's plans.                                |
| `GET  /plans/:id`                   | —     | Fetch a plan.                                           |
| `GET  /plans/:id/subscriptions`     | —     | List subscriptions for a plan.                          |
| `GET  /plans/:id/payments`          | —     | List payments for a plan.                               |
| `POST /plans/:id/active`            | write | Activate / deactivate a plan.                           |
| `POST /subscriptions`              | write | Subscribe — verifies `first_tx_hash` on-chain.         |
| `GET  /subscriptions?subscriber=<address>` | — | List a subscriber's subscriptions.                  |
| `GET  /subscriptions/:id`           | —     | Subscription with plan and payment history.            |
| `GET  /subscriptions/:id/payments`  | —     | Payment history for a subscription.                    |
| `POST /subscriptions/:id/cancel`    | write | Cancel a subscription.                                  |
| `POST /subscriptions/:id/renew`     | write | Record a renewal — verifies `tx_hash` on-chain.        |

## Status

MVP (v0.1). The API and web app are functional: plan creation, wallet-signed
payments, on-chain transaction verification, replay protection, and bearer-token
write auth are all implemented.

Honest caveats:

- **File-based storage.** The API persists to a single JSON file. Use a durable
  mounted volume for any hosted deployment; it is not suited to multi-instance
  writes.
- **Manual renewals only.** Subscribers click "Renew now" and sign each renewal;
  there is no auto-renew, scheduler, or overdue-marking worker.
- **No notifications.** No email/webhook reminders for upcoming renewals.
- **No smart contract.** Enforcement is off-chain via verified one-off transfers;
  there is no on-chain allowance/escrow contract.
- **Web fallback.** When `VITE_API_BASE` is not configured, the web app stores
  data in the browser only (no shared backend) and does not perform server-side
  on-chain verification.

## License

No license specified.
