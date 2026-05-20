# Private Project Case Study: Web3 Decentralized Marketplace 🌐🛒🔗

> [!IMPORTANT]
> **Confidentiality Notice:** Source code is private due to client confidentiality. This repository documents the architecture, technical decisions, backend structure, security model, and deployment approach.

A decentralized Web3 marketplace and escrow auction system tailored for digital assets, social channels, and advertising placement. The system uses secure smart contracts on **The Open Network (TON) blockchain** to enable broker-free, trustless transactions between digital publishers and advertisers.

---

## 🎯 Project Goal

The system was designed to address high fee overheads and escrow fraud in conventional digital advertising brokers. The goals were:
1.  Enable secure, peer-to-peer advertising and channel trades without central intermediaries.
2.  Provide automated smart-contract escrows that manage bids, enforce buy-now conditions, allocate referral payout cuts, and handle secure refunds.
3.  Synchronize off-chain relational databases with the TON blockchain state in real time with sub-second latency.

---

## 👤 My Role

As the **Lead Web3 & Solutions Architect**, I engineered:
*   Developing, writing, and auditing the secure **Tact smart contracts** for the escrow, auction, and referral payment logic.
*   Integrating **TonConnect 2.0** wallet flows and secure state signature routines inside the frontend.
*   Designing the **FastAPI clean-architecture microservices** and real-time blockchain indexer.
*   Optimizing Celery transaction queues to handle block confirmations and update PostgreSQL database tables.

---

## 🏗️ System Architecture

```
                           WEB3 SYSTEM ARCHITECTURE
                           
  ┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
  │ React Frontend  ├──────►│ TonConnect 2.0  ├──────►│  TON Blockchain  │
  └────────┬────────┘       └─────────────────┘       └────────┬────────┘
           │                                                   │ (Emit Event)
           │ (REST API / JSON)                                 ▼
           ▼                                          ┌─────────────────┐
  ┌─────────────────┐                                 │ Celery Block    │
  │ FastAPI Gateway │◄────────────────────────────────┤   Indexer API   │
  └────────┬────────┘                                 └────────┬────────┘
           │                                                   │
           ▼                                                   ▼
  ┌─────────────────┐                                 ┌─────────────────┐
  │   Redis Cache   │                                 │  PostgreSQL DB  │
  └─────────────────┘                                 └─────────────────┘
```

---

## 🛠️ Tech Stack Matrix

*   **Smart Contracts:** Tact Programming Language, TON SDK, Blueprint testing suite
*   **Web3 Integration:** TonConnect 2.0, ton.js, crypto-safe signatures
*   **Frontend Client:** React, TypeScript, Tailwind CSS, Framer Motion
*   **Backend Services:** Python, FastAPI, Celery
*   **Database & Cache:** PostgreSQL, Redis, SQLAlchemy
*   **DevOps:** Docker, Docker Compose, Nginx, DigitalOcean

---

## ⚙️ Backend Design & Escrow Logic

The core backend uses a **Separation of Concerns (SoC)** model, keeping off-chain caches synchronized with on-chain states.

```
       [ Initialized ] ──► [ Bid Submissions ] ──► [ Auction Closed ]
                                                            │
                                                            ▼
    [ Arbitration / Dispute ] ◄── [ Review Window ] ◄── [ Payout Release ]
```

*   **Secure Escrow States:** Tact contracts enforce strict transition parameters. Bids are securely stored in the contract cell state until a higher bid is verified or the auction closes.
*   **Blockchain Indexer:** A background worker monitors TON blockchain events. The service processes transactions and updates campaign states in PostgreSQL after verifying three block confirmations.

---

## 🔒 Security Decisions

*   **Wallet Verification Signature:** Access to the FastAPI backend requires cryptographic verification. Dynamic handshakes sign the Telegram `initData` payload using the Bot Token as a key, preventing session hijacking.
*   **Tact Contract Guardrails:** Escrow smart contracts are secured against transaction failures. Contracts include refund and dispute timeouts, preventing funds from being locked indefinitely.
*   **Strict Access Policies:** Admin controls are restricted to verified hardware keys, and API gateways are protected with strict rate limits.

---

## 🚀 Deployment Approach

*   **Celery Worker Pools:** Distributes indexing and transaction tracking across multiple workers, preventing long blockchain confirmations from blocking backend routing threads.
*   **Redis Queue Isolation:** Leverages Redis as a broker to separate client web traffic from background ledger synchronizations.
*   **Secure Environment management:** All smart contract codes, keys, and database passwords are managed using isolated environment configs, ensuring they are never exposed in source files.

---

## 💡 What I Learned

1.  **Strict Tact Contract Testing:** TON blockchain cell processing is highly precise. Comprehensive testing using local blueprints is essential before deploying to testnets.
2.  **Indexer State Sync:** Handling block reorganizations requires the indexing database to support idempotent transactions, preventing duplicate entries.
3.  **Clean User Friction:** Guide users through transaction processing states (estimating gas fees, waiting for block confirmations) to deliver a smooth Web3 experience.
