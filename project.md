---
layout: default
title: Project Details
---

# Project Details

## Overview

On-chain P2P marketplace for carbon credit trading on CO2E Chain.

---

## Technical Specifications

### Token
- **Contract:** `0xE930e25f64b93f9d696F2Fe67E9D6223a7B50174`
- **Standard:** ERC20
- **Chain:** CO2E Chain
- **RPC:** `https://exp.co2e.cc/rpc`
- **Explorer:** https://exp.co2e.cc

### UX Model
- **Reference:** Binance P2P
- **Trading:** On-chain token ↔ token swap
- **Escrow:** Smart contract holds tokens during trade
- **Simpler than Binance P2P:** No off-chain bank transfers

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│              Frontend (React/Next.js)           │
│  - Browse listings                              │
│  - Create ads                                   │
│  - Trade interface                              │
│  - Portfolio/History                            │
└─────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────┐
│           Smart Contracts (CO2E Chain)          │
│  - Escrow contract                              │
│  - Token approval                               │
│  - Trade settlement                             │
└─────────────────────────────────────────────────┘
```

---

## Key Features

### For Buyers
- Browse carbon credit listings
- Filter by price, amount, seller reputation
- View seller stats (completion rate, trade count)
- Initiate trade → escrow → receive tokens

### For Sellers
- Create listings (set price, limits, terms)
- Manage active ads
- Receive payment → release from escrow
- Build reputation over time

### For Both
- Trade chat for communication
- Dispute/appeal mechanism
- Trade history and analytics
- Portfolio tracking

---

## Project Facts

- **Responsibility:** UX/UI Design (Poom)
- **Smart Contract:** In progress by co-worker
- **Goal:** Production-ready interface, not POC
- **Timeline:** TBD (dependent on contract completion)

---

## Questions to Resolve

1. What carbon credit metadata is on-chain vs off-chain?
2. Does escrow contract support partial fills?
3. What's the dispute resolution mechanism?
4. Any KYC/compliance requirements?

---

*See [Goals](/goals) for milestone tracking*
