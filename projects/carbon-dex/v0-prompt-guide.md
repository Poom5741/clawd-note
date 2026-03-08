# v0.dev Prompt Guide - Carbon Credit P2P DEX

## 🎯 Goal
Generate an interactive, navigable frontend mock for carbon credit P2P trading platform (Binance P2P style).

---

## 📋 Recommended v0 Prompts

### Prompt 1: Main Dashboard / Browse Screen
```
Create a modern P2P trading dashboard for carbon credits. Show:
- Header with wallet connect button (mock), navigation (Buy, Sell, My Trades, Portfolio)
- Search/filter bar (filter by price, amount, payment method)
- Table of listings showing: Trader name, price per credit, available amount, limits, payment methods, action button
- Clean, professional design like Binance P2P
- Use green/eco-friendly color scheme for carbon credit theme
- Mock data with 5-10 sample listings
```

### Prompt 2: Listing Detail Screen
```
Create a listing detail page for carbon credit P2P trade. Show:
- Trader profile card (name, completion rate, trades count, rating)
- Trade details: price, available amount, min/max limits
- Payment methods section
- Terms and conditions text area
- Buy/Sell action buttons
- Back button to browse screen
- Clean, trustworthy design
```

### Prompt 3: Create Listing Form
```
Create a "Create Ad" form for carbon credit P2P marketplace:
- Form fields: I want to (Buy/Sell toggle), Price per credit, Total amount, Min/Max trade limits
- Payment method selection (bank transfer, promptpay, etc.)
- Terms and conditions text area
- Submit button
- Form validation states
- Professional, clear layout
```

### Prompt 4: Trade/Escrow Flow
```
Create a trade dashboard showing escrow flow:
- Trade status indicator (Waiting for payment → Payment made → Release credits)
- Counterparty info card
- Payment instructions section
- Upload payment proof button
- Chat/messaging panel
- Release credits button (for seller)
- Dispute button
- Timeline/progress stepper
```

### Prompt 5: Portfolio/History
```
Create a portfolio page for P2P trading history:
- Stats cards: Total trades, completion rate, volume traded
- Tabs: Active Trades, Completed, Cancelled, Disputes
- Table of past trades with status badges
- Export/download button
- Clean, data-rich layout
```

---

## 🔗 Navigation Integration

After generating individual screens, prompt v0 to:
```
Add navigation between all screens:
- Browse screen → click listing → Listing Detail
- Header nav → Buy/Sell → Create Ad form
- Header nav → My Trades → Trade Dashboard
- Header nav → Portfolio → History page
- Wallet connect button → mock connection state
```

---

## 💡 Tips for Best Results

1. **Iterate**: Start with one screen, refine, then add navigation
2. **Reference**: Mention "like Binance P2P" for UX patterns
3. **Mock Data**: Ask for realistic sample data
4. **Responsive**: Request mobile-friendly design
5. **Export**: Use v0's GitHub export for Next.js code

---

## 📦 Deliverables

- [ ] v0 project URL (shareable preview)
- [ ] Exported code to `/home/node/clawd/projects/carbon-dex/frontend/`
- [ ] Screenshot of all screens for documentation
- [ ] Notes on what works well / needs iteration

---

## 🚀 Next Steps After v0

1. Review generated screens
2. Test full navigation flow
3. Identify gaps (missing screens, flows)
4. Iterate with v0 or manual tweaks
5. Share preview URL with co-worker for feedback
6. Plan Phase 2: Wireframe refinements

---

*Created: 2026-03-08*
