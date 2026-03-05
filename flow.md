---
layout: default
title: User Flow
---

# User Flow - Binance P2P Reference

This document breaks down the Binance P2P flow as a reference for our CO2E DEX design.

---

## Core Screens

### 1. Home / Browse Ads

```
┌─────────────────────────────────────┐
│  [Buy] [Sell]  |  Filter ▼         │
├─────────────────────────────────────┤
│  Price   Amount   Available  Trader │
│  $X.XX   $50-500  10,000 USDT  ⭐4.9│
│  $X.XX   $100-1k  50,000 USDT  ⭐4.8│
│  ...                                │
└─────────────────────────────────────┘
```

**Key elements:**
- Buy/Sell toggle
- Filter by price, payment method, amount
- Each row = one ad with trader reputation

---

### 2. Ad Detail

```
┌─────────────────────────────────────┐
│  Price: $X.XX per USDT              │
│  Limits: $100 - $1,000              │
│  Available: 10,000 USDT             │
├─────────────────────────────────────┤
│  Trader: MerchantName ⭐⭐⭐⭐⭐ (4.9) │
│  Trades: 1,234 | Completion: 98%    │
│  Response time: 5 min               │
├─────────────────────────────────────┤
│  Terms:                             │
│  - Pay within 15 minutes            │
│  - No third-party payments          │
├─────────────────────────────────────┤
│  [Buy USDT]  [Sell USDT]            │
└─────────────────────────────────────┘
```

---

### 3. Create Ad (Seller)

```
┌─────────────────────────────────────┐
│  I want to: [Buy] [Sell]            │
│  Token: USDT ▼                      │
│  Price: $____ (or market rate)      │
│  Limits: $____ to $____             │
│  Available amount: ______           │
│  Payment methods: [Bank] [PromptPay]│
│  Terms: ___________________________ │
├─────────────────────────────────────┤
│  [Create Ad]                        │
└─────────────────────────────────────┘
```

---

### 4. Trade Chat / Escrow

```
┌─────────────────────────────────────┐
│  Trade #12345 | Escrow Active       │
│  Buyer pays, Seller releases        │
├─────────────────────────────────────┤
│  Chat:                              │
│  Buyer: I've sent payment           │
│  Seller: Confirming...              │
├─────────────────────────────────────┤
│  [Payment Sent]  [Release Crypto]   │
│  [Appeal]                           │
└─────────────────────────────────────┘
```

---

### 5. Portfolio / Orders

```
┌─────────────────────────────────────┐
│  [Active] [Completed] [Cancelled]   │
├─────────────────────────────────────┤
│  #12345 | Buy 100 USDT | Pending    │
│  #12344 | Sell 500 USDT | Completed │
│  ...                                │
└─────────────────────────────────────┘
```

---

## User Flows

### Buyer Flow

1. Browse ads (filter by price, amount)
2. Click ad → see details + trader reputation
3. Click "Buy" → enter amount → confirm
4. **Escrow locks seller's crypto**
5. Buyer sends payment (off-chain: bank transfer)
6. Buyer clicks "Payment Sent"
7. Seller confirms → escrow releases crypto
8. Trade complete, rate seller

### Seller Flow

1. Create ad (set price, limits, terms)
2. Wait for buyer to initiate
3. **Escrow locks your crypto automatically**
4. Buyer sends payment (off-chain)
5. Confirm receipt → release crypto
6. Trade complete, rate buyer

---

## Key UX Patterns to Copy

| Pattern | Why It Works |
|---------|--------------|
| **Reputation system** | Stars, trade count, completion rate builds trust |
| **Escrow protection** | Crypto locked until both sides confirm |
| **Trade chat** | Built-in communication for disputes |
| **Clear status** | Pending, paid, completed, appealed |
| **Time limits** | Auto-cancel if payment not sent in X minutes |
| **Appeal process** | Support介入 when dispute happens |

---

## Adaptation for CO2E DEX

**What's Different:**
- ✅ No off-chain bank transfers
- ✅ Everything is on-chain (token ↔ token)
- ✅ Simpler confirmation flow

**What Stays:**
- ✅ Browse + filter ads
- ✅ Trader reputation
- ✅ Trade chat (optional but recommended)
- ✅ Clear status indicators
- ✅ Escrow mechanism

---

*Next: Wireframe screens based on this flow*
