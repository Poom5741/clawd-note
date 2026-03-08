# Smart Contract Pseudo-Code - Carbon Credit P2P DEX

**Created:** 2026-03-08
**Sprint:** S1-08
**Status:** ✅ Done (Design Assumptions)

---

## 🎯 Overview

This document defines **assumed contract capabilities** for the Carbon Credit P2P DEX. Design will proceed based on these assumptions. Actual contract implementation may vary — UX designed to be flexible.

---

## 📦 Core Contracts

### 1. CarbonCredit Token (ERC20 + Extensions)

```solidity
// SPDX-License-Identifier: MIT
contract CarbonCreditToken is ERC20, ERC20Burnable {
    
    // Each token = 1 ton of CO2 equivalent
    uint8 public constant decimals = 6;
    
    // Project registry (who can mint?)
    mapping(address => bool) public authorizedMinters;
    
    // Credit metadata (off-chain IPFS hash)
    struct CreditInfo {
        string projectId;      // e.g., "VCS-1234"
        string vintage;        // e.g., "2024"
        string methodology;    // e.g., "VM0042"
        string location;       // e.g., "Nigeria"
        uint256 issuanceDate;  // timestamp
        string ipfsHash;       // documentation
    }
    
    mapping(uint256 => CreditInfo) public creditMetadata;
    
    // Mint new credits (only authorized projects)
    function mint(
        address to,
        uint256 amount,
        CreditInfo calldata info
    ) external onlyAuthorizedMinter returns (uint256 tokenId);
    
    // Burn/retire credits (permanent removal)
    function retire(
        uint256 amount,
        string calldata beneficiary,  // who claims the offset?
        string calldata reason
    ) external returns (bool);
    
    // Events
    event CreditsMinted(address indexed to, uint256 amount, uint256 tokenId);
    event CreditsRetired(address indexed from, uint256 amount, string beneficiary);
}
```

**UX Implications:**
- Buyers need to see project metadata before purchase
- Retirement requires beneficiary name (company/individual)
- Burn is permanent — show confirmation dialog

---

### 2. P2P Escrow Contract

```solidity
// SPDX-License-Identifier: MIT
contract P2PEscrow {
    
    // Trade states
    enum TradeStatus {
        Created,        // Seller created listing
        InEscrow,       // Buyer deposited stablecoin
        Completed,      // Credits released, seller paid
        Disputed,       // Under dispute resolution
        Cancelled,      // Trade cancelled, refund issued
        Expired         // Timeout, auto-refund
    }
    
    // Trade structure
    struct Trade {
        uint256 id;
        address seller;
        address buyer;
        address token;          // Carbon credit token address
        address stablecoin;     // USDT/USDC address
        uint256 creditAmount;   // Amount of credits
        uint256 pricePerCredit; // In stablecoin decimals
        uint256 totalAmount;    // pricePerCredit * creditAmount
        TradeStatus status;
        uint256 createdAt;
        uint256 expiresAt;
        bool buyerConfirmed;    // Buyer received credits
        bool sellerConfirmed;   // Seller received payment
    }
    
    mapping(uint256 => Trade) public trades;
    uint256 public nextTradeId;
    
    // Platform fee (e.g., 2%)
    uint256 public platformFeeBps = 200;  // basis points
    address public feeRecipient;
    
    // === SELLER FLOWS ===
    
    // Create trade listing
    function createTrade(
        address token,
        uint256 creditAmount,
        uint256 pricePerCredit,
        uint256 durationDays
    ) external returns (uint256 tradeId);
    
    // Cancel own trade (if not in escrow)
    function cancelTrade(uint256 tradeId) external;
    
    // === BUYER FLOWS ===
    
    // Accept trade and deposit stablecoin
    function acceptTrade(
        uint256 tradeId,
        string calldata retirementBeneficiary  // optional: retire immediately
    ) external payable;
    
    // Confirm receipt of credits (releases payment)
    function confirmReceipt(uint256 tradeId) external;
    
    // === ESCROW RELEASE ===
    
    // Auto-release after timeout (if buyer doesn't confirm)
    function autoRelease(uint256 tradeId) external;
    
    // Manual release (seller calls if buyer unresponsive)
    function requestRelease(uint256 tradeId) external;
    
    // === DISPUTE RESOLUTION ===
    
    // Open dispute (either party)
    function openDispute(
        uint256 tradeId,
        string calldata reason
    ) external;
    
    // Resolve dispute (admin only)
    function resolveDispute(
        uint256 tradeId,
        bool refundToBuyer,  // true = refund, false = release to seller
        string calldata notes
    ) external onlyAdmin;
    
    // === VIEW FUNCTIONS ===
    
    function getTrade(uint256 tradeId) external view returns (Trade);
    function getActiveTradesBySeller(address seller) external view returns (uint256[]);
    function getActiveTradesByBuyer(address buyer) external view returns (uint256[]);
    
    // === EVENTS ===
    
    event TradeCreated(uint256 indexed tradeId, address seller, address token, uint256 amount);
    event TradeAccepted(uint256 indexed tradeId, address buyer);
    event CreditsReleased(uint256 indexed tradeId, address seller);
    event TradeCancelled(uint256 indexed tradeId);
    event DisputeOpened(uint256 indexed tradeId, address by);
    event DisputeResolved(uint256 indexed tradeId, bool refundToBuyer);
}
```

**UX Implications:**
- Trade creation = simple form (amount, price, duration)
- Buyer sees trade details before accepting
- Confirmation step after receiving credits
- Timeout protection for both parties
- Dispute flow needs clear UI (evidence upload, status tracking)

---

### 3. Marketplace Listing Contract (Optional Layer)

```solidity
// SPDX-License-Identifier: MIT
contract Marketplace {
    
    // Listing structure
    struct Listing {
        uint256 id;
        address seller;
        address token;          // Carbon credit token
        uint256 amount;         // Available credits
        uint256 pricePerCredit; // In stablecoin
        uint256 minPurchase;    // Minimum credits to buy
        uint256 maxPurchase;    // Maximum per buyer
        bool active;
        string ipfsMetadata;    // Project docs, terms
        uint256 createdAt;
    }
    
    mapping(uint256 => Listing) public listings;
    mapping(address => uint256[]) public sellerListings;
    uint256 public nextListingId;
    
    // Create listing
    function createListing(
        address token,
        uint256 amount,
        uint256 pricePerCredit,
        uint256 minPurchase,
        string calldata ipfsMetadata
    ) external returns (uint256 listingId);
    
    // Update listing (price, amount)
    function updateListing(
        uint256 listingId,
        uint256 newAmount,
        uint256 newPrice
    ) external;
    
    // Deactivate listing
    function deactivateListing(uint256 listingId) external;
    
    // Purchase from listing (creates trade automatically)
    function purchaseFromListing(
        uint256 listingId,
        uint256 amount,
        string calldata retirementBeneficiary
    ) external payable returns (uint256 tradeId);
    
    // Search/filter listings
    function getListings(
        uint256 offset,
        uint256 limit,
        address tokenFilter,
        uint256 minPrice,
        uint256 maxPrice
    ) external view returns (Listing[]);
    
    // Events
    event ListingCreated(uint256 indexed listingId, address seller, uint256 price);
    event ListingUpdated(uint256 indexed listingId, uint256 newAmount, uint256 newPrice);
    event ListingDeactivated(uint256 indexed listingId);
    event ListingPurchased(uint256 indexed listingId, uint256 amount, address buyer);
}
```

**UX Implications:**
- Browse screen = list of active listings
- Filter by token/project, price range
- Listing detail = full metadata + purchase button
- Purchase = creates trade in escrow contract

---

## 🔄 Complete Trade Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        TRADE FLOW                               │
└─────────────────────────────────────────────────────────────────┘

SELLER FLOW:
1. Create Listing
   └─→ Marketplace.createListing()
   └─→ Approve token transfer (if escrow required)
   └─→ Listing goes live

2. Wait for Buyer
   └─→ Can update price/amount
   └─→ Can deactivate if needed

3. Trade Created (buyer accepts)
   └─→ P2PEscrow.acceptTrade()
   └─→ Stablecoin locked in escrow
   └─→ Seller notified

4. Transfer Credits
   └─→ Seller transfers credits to buyer
   └─→ OR escrow auto-transfers if pre-deposited

5. Buyer Confirms
   └─→ Buyer calls confirmReceipt()
   └─→ Stablecoin released to seller (minus fee)
   └─→ Trade complete!

6. Timeout / Dispute (if needed)
   └─→ Auto-release after timeout
   └─→ OR dispute resolution flow


BUYER FLOW:
1. Browse Listings
   └─→ Marketplace.getListings()
   └─→ Filter/search

2. View Listing Detail
   └─→ See project metadata, price, seller info

3. Accept Trade
   └─→ Marketplace.purchaseFromListing()
   └─→ Approve stablecoin transfer
   └─→ Stablecoin locked in escrow

4. Receive Credits
   └─→ Wait for seller transfer
   └─→ OR auto-receive if pre-deposited

5. Confirm Receipt
   └─→ P2PEscrow.confirmReceipt()
   └─→ Optional: retire credits immediately
   └─→ Payment released to seller

6. Done!
   └─→ Credits in wallet
   └─→ Can hold, resell, or retire
```

---

## 📊 On-Chain vs Off-Chain Data

### On-Chain (Immutable, Verifiable)
- Token balances
- Trade state (status, amounts, addresses)
- Retirement events (beneficiary, amount)
- Platform fees collected

### Off-Chain (Flexible, Updatable)
- Project documentation (IPFS)
- Seller reputation/ratings
- Dispute evidence
- Search indexes
- User profiles

---

## ⚠️ Design Assumptions & Flexibility

### Assumptions Made

| Assumption | Risk Level | Mitigation |
|------------|------------|------------|
| ERC20 carbon credits | Low | Standard token interface |
| Stablecoin (6 decimals) | Low | USDT/USDC standard |
| Escrow timeout (7 days default) | Medium | Configurable in UI |
| Platform fee (2%) | Low | Can be adjusted |
| Manual credit transfer | Medium | May become auto-transfer |
| Dispute resolution (admin) | High | May need DAO/multi-sig |

### Flexible UX Patterns

1. **Don't hardcode timeout values** — fetch from contract
2. **Abstract transfer mechanism** — user sees "Send Credits" not function call
3. **Hide gas complexity** — show estimated fee, handle behind scenes
4. **Graceful degradation** — if retirement fails, allow manual later

---

## 🎨 UI Functions Needed

### Wallet Connection
```javascript
connectWallet() → { address, chainId }
switchChain(0x...) → bool
```

### Token Operations
```javascript
getTokenBalance(tokenAddress, userAddress) → uint256
approveToken(tokenAddress, spenderAddress, amount) → txHash
transferToken(tokenAddress, toAddress, amount) → txHash
retireTokens(amount, beneficiary, reason) → txHash
```

### Marketplace Operations
```javascript
getListings(filters) → Listing[]
getListingDetail(listingId) → Listing
createListing(params) → txHash
purchaseListing(listingId, amount) → txHash
```

### Escrow Operations
```javascript
getTrade(tradeId) → Trade
acceptTrade(tradeId, beneficiary) → txHash
confirmReceipt(tradeId) → txHash
openDispute(tradeId, reason) → txHash
```

---

## 📝 Notes for Design

1. **Gas Fees:** Always show estimated gas before transaction
2. **Confirmations:** Show pending → confirming → confirmed states
3. **Error Handling:** Clear error messages (not "Transaction failed")
4. **Mobile:** All flows must work on mobile (sellers in emerging markets)
5. **Onboarding:** First-time crypto users need guided flow
6. **Retirement:** Make it optional at purchase, easy to do later

---

## 🔗 Next Steps

1. **Share this spec with co-worker** — validate assumptions
2. **Iterate based on contract capabilities** — adjust UX as needed
3. **Design wireframes** — based on confirmed contract functions
4. **Build frontend mock** — integrate with actual contracts when ready

---

*Last updated: 2026-03-08*
*Status: Design Assumptions (not final contract spec)*
