# User Personas - Carbon Credit P2P DEX

**Created:** 2026-03-08
**Sprint:** S1-07
**Status:** 📋 In Progress

---

## 🎯 Overview

We're designing a **Binance P2P-style marketplace** for carbon credits on CO2E Chain. Two primary user types:

| Persona | Role | Primary Goal |
|---------|------|--------------|
| **Buyer** | Companies/Individuals buying carbon credits | Offset emissions easily, verify authenticity |
| **Seller** | Project developers selling carbon credits | Monetize carbon projects, reach buyers directly |

---

## 💳 Payment Method Decision

**Stablecoin ONLY on blockchain** (no bank transfers, no fiat)

| Implication | Design Impact |
|-------------|---------------|
| **Buyers need crypto onboarding** | Must abstract wallet complexity for non-crypto users |
| **Single payment method** | Simpler UX — no payment method selection |
| **Instant settlement** | No 30-90 day delays like traditional brokers |
| **Global by default** | No cross-border payment friction |
| **Escrow in stablecoin** | Smart contract holds funds until release |

**Key Design Challenge:** Make stablecoin payments feel as simple as credit card checkout for users like Sarah (non-crypto-native).

---

## 👤 Persona 1: The Buyer

### Profile: "Corporate Sustainability Officer"

| Attribute | Details |
|-----------|---------|
| **Name** | Sarah Chen |
| **Role** | Sustainability Manager at mid-size tech company |
| **Company** | 500-2000 employees, net-zero commitment by 2030 |
| **Location** | Singapore / Bangkok / Developed markets |
| **Age** | 35-50 |
| **Tech Level** | Comfortable with SaaS tools, not crypto-native |

### Goals

- ✅ Purchase verified carbon credits to meet company ESG targets
- ✅ Ensure credits are legitimate (no greenwashing risk)
- ✅ Get transparent pricing (no hidden fees)
- ✅ Complete purchase quickly (board/executive deadlines)
- ✅ Receive documentation for reporting/auditing

### Pain Points

- ❌ Current brokers are opaque about pricing and fees
- ❌ Hard to verify if credits are real/retired properly
- ❌ Minimum purchase amounts too high for smaller companies
- ❌ Paperwork and documentation is manual/slow
- ❌ Don't want to deal with complex crypto wallets

### Behavior Patterns

- Researches extensively before buying
- Needs to show proof to management/board
- Willing to pay slight premium for trust/verification
- **Payment:** Stablecoin only (needs onboarding support)
- Values clear documentation and receipts

### Quote

> "I need to buy 500 tons of verified carbon credits this quarter. Just make it easy, legitimate, and give me the paperwork I need for our ESG report."

---

## 👤 Persona 2: The Seller

### Profile: "Carbon Project Developer"

| Attribute | Details |
|-----------|---------|
| **Name** | Marcus Okonkwo |
| **Role** | Founder of renewable energy carbon project |
| **Project** | Solar farm in Nigeria / Reforestation in SE Asia |
| **Location** | Emerging markets (Africa, SE Asia, Latin America) |
| **Age** | 30-55 |
| **Tech Level** | Varies — some crypto-native, most are not |

### Goals

- ✅ Sell carbon credits directly (cut out middlemen)
- ✅ Get fair market price (not broker-discounted)
- ✅ Access global buyer pool (not just local brokers)
- ✅ Receive payment reliably and quickly
- ✅ Prove project legitimacy to attract buyers

### Pain Points

- ❌ Brokers take 30-50% of credit value
- ❌ Payment delays (30-90 days common)
- ❌ Hard to reach international buyers
- ❌ Verification/certification is expensive and slow
- ❌ Price opacity — don't know if getting fair deal

### Behavior Patterns

- Lists credits with detailed project documentation
- Responsive to buyer questions (builds trust)
- May offer volume discounts
- Needs escrow protection (doesn't trust unknown buyers)
- Values platform that brings serious buyers
- **Payment:** Stablecoin only (comfortable with crypto)

### Quote

> "I've spent 3 years building this solar project. I deserve fair price for the credits, not what brokers offer. Let me sell direct to companies who actually care."

---

## 🎨 Design Implications

### For Buyers (Sarah)

| Need | Design Solution |
|------|-----------------|
| Trust/Verification | Show project docs, verification status, third-party audits |
| Simple onboarding | Minimal crypto friction — abstract wallet complexity |
| Clear pricing | Show all-in price (no hidden fees), price per ton clearly |
| Documentation | Auto-generate purchase receipts, retirement certificates |
| Support | Easy dispute resolution, platform escrow protection |

### For Sellers (Marcus)

| Need | Design Solution |
|------|-----------------|
| Fair pricing | Market-driven pricing, compare similar projects |
| Trust from buyers | Verified seller badge, project documentation upload |
| Payment security | Escrow system, release on buyer confirmation |
| Easy listing | Simple form to list credits (amount, price, project info) |
| Global reach | Multi-language support, multiple payment methods |

---

## 📊 User Flow Priorities

### Buyer Flow (Most Important Screens)

1. **Browse/Search** — Filter by price, project type, location, verification standard
2. **Project Detail** — See full project docs, verification, seller reputation
3. **Purchase** — Select amount, confirm price, pay (bank transfer or crypto)
4. **Receipt/Docs** — Download purchase confirmation, retirement certificate

### Seller Flow (Most Important Screens)

1. **Create Listing** — Enter amount, price per ton, upload project docs
2. **Manage Listings** — See active listings, offers, completed sales
3. **Trade Dashboard** — Confirm payment received, release credits
4. **Sales History** — Track revenue, buyer ratings, repeat customers

---

## 🔍 Tech Level Considerations

| User Type | Crypto Comfort | Wallet Experience | Payment Method |
|-----------|----------------|-------------------|----------------|
| **Buyer (Sarah)** | Low-Medium | Needs abstraction | Stablecoin (onboarding required) |
| **Seller (Marcus)** | Medium | Can manage wallet | Stablecoin |

**Design Decision:** Stablecoin ONLY. Abstract wallet complexity for buyers like Sarah — make it feel as simple as credit card checkout.

---

## 🎯 Success Metrics

### Buyer Success
- Time to first purchase < 10 minutes
- Can complete purchase without customer support
- Receives documentation automatically
- Would recommend to colleague (NPS > 8)

### Seller Success
- Lists first credit within 15 minutes
- Gets first sale within 1 week
- Receives payment within 24 hours of trade
- Lists more credits after first sale (retention)

---

## 📝 Notes for Sprint 2 (Wireframes)

- Keep onboarding under 5 steps for both personas
- Show trust signals prominently (verification, escrow, reviews)
- Default to simple mode, offer "advanced" toggle
- Mobile-first (sellers in emerging markets use phones)
- Multi-language from day 1 (EN + TH + local languages)
- **Stablecoin onboarding flow** for non-crypto buyers (Sarah)
- **Wallet abstraction** — hide complexity, show simple "Pay USDT" button

---

*Last updated: 2026-03-08*
