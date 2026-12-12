<div align="center">

<img src="app/public/favicon.svg" width="88" height="88" alt="ArcSlicer logo" />

# ArcSlicer

**Private dark-pool SOL/USDC execution on Solana, powered by Arcium.**

Sellers add SOL liquidity with hidden price floors, buyers submit one encrypted buy intent, and Arcium matches inside encrypted computation. Solana only sees the executable settlement result.

<p>
  <img alt="Solana Devnet" src="https://img.shields.io/badge/SOLANA-DEVNET-9945FF?style=for-the-badge&logo=solana&logoColor=white&labelColor=111111" />
  <img alt="Anchor 0.32.1" src="https://img.shields.io/badge/ANCHOR-0.32.1-22D98E?style=for-the-badge&logo=rust&logoColor=white&labelColor=111111" />
  <img alt="Arcium 0.9.7" src="https://img.shields.io/badge/ARCIUM-MPC_0.9.7-6366F1?style=for-the-badge&labelColor=111111" />
  <img alt="Arcis Circuits" src="https://img.shields.io/badge/ARCIS-ENCRYPTED_RUST-DEA584?style=for-the-badge&logo=rust&logoColor=white&labelColor=111111" />
</p>
<p>
  <img alt="React 18" src="https://img.shields.io/badge/REACT-18-61DAFB?style=for-the-badge&logo=react&logoColor=61DAFB&labelColor=111111" />
  <img alt="Vite" src="https://img.shields.io/badge/VITE-FRONTEND-646CFF?style=for-the-badge&logo=vite&logoColor=white&labelColor=111111" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TYPESCRIPT-STRICT-3178C6?style=for-the-badge&logo=typescript&logoColor=white&labelColor=111111" />
  <img alt="Vercel" src="https://img.shields.io/badge/VERCEL-LIVE-F8FAFC?style=for-the-badge&logo=vercel&logoColor=white&labelColor=111111" />
</p>

**[Live Demo](https://arcslicer.vercel.app)** · [How It Works](#what-it-does) · [Why Arcium](#why-arcium-matters) · [Architecture](#current-architecture) · [Arcium Computations](#arcium-computations) · [Run Locally](#running-locally) · [Deploy](#devnet-deployment-flow)

</div>

---

**Live Demo:** https://arcslicer.vercel.app  
**Devnet Program:** `8N8DZqLjpjmVey83Cy2BNKysBcBYvm9XHxpa7dyRsK9G`

## Contents

- [What It Does](#what-it-does)
- [Why Arcium Matters](#why-arcium-matters)
- [Execution Flow](#execution-flow)
- [Current Architecture](#current-architecture)
- [Arcium Computations](#arcium-computations)
- [Tech Stack](#tech-stack)
- [Running Locally](#running-locally)
- [Devnet Deployment Flow](#devnet-deployment-flow)
- [Judging Criteria](#judging-criteria)

## What It Does

ArcSlicer lets users discover that private liquidity exists without exposing the trade details needed to front-run it. A seller deposits SOL and encrypts the seller-side order data before it reaches the program. A buyer submits a desired SOL size and max USDC price, also encrypted before submission. Arcium evaluates the encrypted pool state and buyer request, then returns only the final fill amount and blended cost needed for settlement.

The product flow is intentionally simple:

1. Sellers add hidden SOL liquidity to the private pool.
2. Buyers submit one private buy intent instead of browsing individual vaults.
3. Arcium matches against encrypted seller balances and price floors.
4. The app settles only the filled amount and final USDC cost on Solana.
5. Sellers can withdraw earned USDC or cancel remaining liquidity.

## Why Arcium Matters

Traditional onchain order books expose intent before execution. That makes large orders vulnerable to front-running, copy trading, and MEV. ArcSlicer uses Arcium as the encrypted execution layer:

- Seller price floors stay encrypted.
- Buyer bid intent stays encrypted.
- Internal pool balances stay encrypted during matching.
- Matching happens inside Arcium computation definitions.
- Solana is used for custody, token transfers, and final settlement.

Some metadata is still public because this is a Solana application: users sign transactions, token transfers settle onchain, and the pool account exists on devnet. The sensitive trading data (prices, bid limits, and private balance updates) is what ArcSlicer keeps out of public pre-trade view.

## Execution Flow

```mermaid
flowchart TD
  S[Seller Deposits SOL + Encrypted Price Floor] --> P[Anchor Program: add_pool_order]
  B[Buyer Submits Encrypted Size + Max USDC] --> M[Anchor Program: match_pool_v2]
  P --> A[Arcium MPC Cluster: Encrypted Pool State]
  M --> A
  A --> R[Blended Fill Amount & Final USDC Cost]
  R --> T[Solana Devnet SPL Token Settlement]
  T --> W[Seller Withdraws USDC / Cancels Remaining Liquidity]
```

## Current Architecture

```text
arcslicer_2/
├── encrypted-ixs/          Arcis encrypted Rust computation definitions
├── programs/arcslicer_2/   Anchor program queueing Arcium work and settling SPL transfers
├── app/src/                React + Vite frontend for wallets, encrypted orders, and faucet UX
├── scripts/                Computation definition init and devnet faucet setup scripts
└── migrations/             Anchor deployment scripts
```

The private pool uses four encrypted seller slots in the current devnet build. That keeps the demo focused and reliable while still proving the core dark-pool mechanic: buyer intent is submitted once, routed internally, and returned as one blended fill result.

## Arcium Computations

ArcSlicer currently defines these encrypted instructions:

- `init_pool_book`: initializes the encrypted private pool book.
- `add_pool_order`: adds a seller order into an encrypted pool slot.
- `match_pool_v2`: matches a buyer request across encrypted pool liquidity.
- `cancel_pool_order`: removes a seller's remaining encrypted liquidity.
- `init_vault_balance`, `match_slice_v2`, `reveal_fill`: legacy v1 vault computations kept in the program for compatibility.

After changing `encrypted-ixs/`, rebuild Arcis, upload the generated `.arcis` files to the Supabase public circuits bucket, then initialize computation definitions on devnet.

## Tech Stack

- Solana devnet
- Anchor `0.32.1`
- Arcium client `0.9.7`
- Arcis encrypted Rust circuits
- SPL Token and wrapped SOL
- React `18` + Vite
- Solana Wallet Adapter
- Supabase storage for `.arcis` circuit artifacts
- Vercel for frontend deployment

## Running Locally

Install dependencies:

```bash
yarn
```

Create a `.env` file with:

```bash
VITE_RPC_URL=https://api.devnet.solana.com
VITE_USDC_MINT=<devnet-usdc-mint>
VITE_FAUCET_SECRET_KEY=<optional-devnet-faucet-keypair-json>
```

Start the frontend:

```bash
yarn dev
```

Build the frontend:

```bash
yarn build
```

If the in-app SOL faucet is rate limited, fund the wallet with devnet SOL from another devnet faucet before testing.

## Devnet Deployment Flow

Build the Solana program and Arcium circuits:

```bash
anchor build
arcium build
```

Upload the generated `.arcis` files from `build/` to the configured Supabase circuits bucket. The program expects the files under:

```text
https://sszoguizxkwwfjihhrpx.supabase.co/storage/v1/object/public/circuits
```

Deploy the upgraded program:

```bash
arcium deploy \
  --cluster-offset 456 \
  --recovery-set-size 4 \
  --keypair-path ~/.config/solana/id.json \
  --rpc-url "https://devnet.helius-rpc.com/?api-key=<key>" \
  --skip-init
```

Initialize computation definitions:

```bash
node --no-experimental-fetch scripts/init-comp-defs.mjs
```

Deploy the frontend:

```bash
vercel deploy --prod
```

## Judging Criteria

**Innovation:** ArcSlicer turns a simple SOL/USDC swap into a private execution venue where buyers submit encrypted intent and receive only the settled result. The v2 pool removes buyer-side vault browsing and moves routing into encrypted computation.

**Technical Implementation:** The app combines Anchor custody, SPL token settlement, Arcium encrypted shared state, client-side encryption, computation definition initialization, and a production frontend. The matching circuit updates encrypted pool balances and reveals only the minimum data needed to settle tokens.

**User Experience:** The interface is built around three actions: add liquidity, submit a private buy, and manage your pool slot. Error messages are translated into user-friendly language where possible, and devnet funding tools are included for testing.

**Impact:** Private execution is useful for traders, funds, OTC desks, and protocols that need onchain settlement without broadcasting intent before execution. ArcSlicer demonstrates how encrypted computation can reduce front-running risk while keeping Solana as the settlement layer.

**Clarity:** The app explains what is public, what is encrypted, and why Arcium is needed. Public Solana data handles custody and settlement; Arcium protects pre-trade prices, bids, and private pool balance updates.
