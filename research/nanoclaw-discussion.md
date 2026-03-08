# NanoClaw Service - Detailed Discussion Document

**Created:** 2026-02-23
**Status:** Planning & Discussion Phase
**Pricing:** $10 USD per bot (single plan)

---

## 💬 Let's Discuss the Details

Poom, before we start coding, let's think through this together. I'll ask questions and give you options — you tell me what fits your vision.

---

## 1️⃣ PAYMENT FLOW - Critical Decision

### Option A: Direct USDT Wallet (Manual)
**How it works:**
```
User → Bot sends YOUR USDT address → User sends 10 USDT → 
User sends TX hash → YOU verify manually → You approve → Bot deploys
```

**Pros:**
- ✅ No integration work (works TODAY)
- ✅ No fees (except TRC20 network gas ~1 USDT)
- ✅ Full control — you decide who gets approved
- ✅ Simple for MVP testing

**Cons:**
- ❌ You must verify each payment manually
- ❌ Users wait for you (could be hours)
- ❌ Doesn't scale (what if 100 users sign up?)
- ❌ Trust issue — users send crypto to random person

**My take:** Good for first 10-20 users while you validate the idea.

---

### Option B: NowPayments Gateway (Automated)
**How it works:**
```
User → Bot creates payment invoice → User pays → 
NowPayments verifies → Webhook triggers → Bot auto-deploys
```

**Pros:**
- ✅ Fully automated (no manual work)
- ✅ Users get instant deployment
- ✅ Professional (looks like real business)
- ✅ Supports 100+ cryptocurrencies
- ✅ Built-in webhook system

**Cons:**
- ❌ 0.5% fee per transaction (on $10 = $0.05)
- ❌ Need to set up account + KYC
- ❌ Slightly more complex integration

**My take:** **This is the right choice for production.** The 5 cent fee is worth automation.

---

### Option C: Hybrid Approach (Recommended)
**Start with Option A** (direct wallet) for first 2 weeks
**Then switch to Option B** (NowPayments) when you have paying users

**Why:**
- Validate people actually want this before building complex payment system
- Save development time upfront
- Can always upgrade later

---

### ❓ My Questions for You:

1. **How soon do you want to launch?**
   - Tomorrow → Direct wallet
   - Next week → NowPayments

2. **How many users do you expect in month 1?**
   - < 20 → Direct wallet is fine
   - 20+ → NowPayments worth it

3. **Do you have a NowPayments account?**
   - If no, takes 1-2 days for approval + KYC

---

## 2️⃣ USER ONBOARDING - How Much Info to Collect?

### Minimal Flow (Recommended)
```
1. User sends /start
2. Bot shows: "10 USDT per bot. Send to: [address]"
3. User sends TX hash
4. Bot asks: "What's your AI provider?" (OpenAI / Anthropic / Bailian / Other)
5. Bot asks: "Send API key"
6. Bot asks: "Send bot token from @BotFather"
7. ✅ Deploy!
```

**Time:** ~10-15 minutes for user
**Messages:** 6-8 back and forth

---

### Detailed Flow (More Professional)
```
1. User sends /start
2. Bot shows pricing + features
3. User sends /deposit
4. Bot creates invoice (with expiry: 30 minutes)
5. User pays
6. Payment confirmed automatically
7. Bot shows onboarding form:
   - Bot name (what should your bot be called?)
   - Bot purpose (what will it do?)
   - AI provider selection (dropdown)
   - API key
   - Bot token
8. ✅ Deploy!
9. Bot sends welcome message with tutorial
```

**Time:** ~20-30 minutes for user
**Messages:** 10-15 back and forth
**Better for:** Reducing support requests, setting expectations

---

### ❓ My Questions for You:

4. **Do you want minimal (fast) or detailed (professional) onboarding?**

5. **Should users be able to name their bot something specific?**
   - Like "My AI Assistant" vs just using Telegram's default bot username

6. **Do you want to collect what the bot will be used for?**
   - Helps you understand your users
   - But adds friction to signup

---

## 3️⃣ TECHNICAL ARCHITECTURE - How to Run User Bots

### Option A: One Docker Container Per User
**How it works:**
- Each user gets their own Docker container
- Runs independent NanoClaw instance
- Isolated from other users

**Pros:**
- ✅ Complete isolation (user A can't access user B's data)
- ✅ Easy to limit resources per user
- ✅ Can restart one user's bot without affecting others
- ✅ Easy to track usage per user

**Cons:**
- ❌ More resource overhead (each container uses ~100MB RAM idle)
- ❌ More complex to manage (100 users = 100 containers)
- ❌ Need Docker orchestration for scaling

**Server requirements:**
- 10 users → 2GB RAM, 2 CPU cores
- 50 users → 8GB RAM, 4 CPU cores
- 100 users → 16GB RAM, 8 CPU cores

---

### Option B: Single Process, Multiple Configs
**How it works:**
- One NanoClaw process handles all user bots
- Each bot has config file in `/configs/{user_id}.json`
- Bot token determines which config to use

**Pros:**
- ✅ Much more efficient (one process, shared resources)
- ✅ Easier to manage (no Docker orchestration)
- ✅ Lower server costs

**Cons:**
- ❌ Less isolation (bug could affect all users)
- ❌ Harder to limit per-user usage
- ❌ One bug = all bots down

---

### Option C: Hybrid (Recommended for You)
**Start with Option B** (single process) for first 50 users
**Switch to Option A** (containers) when you scale

**Why:**
- Most efficient for early stage
- Can migrate to containers later
- Saves money on server costs

---

### ❓ My Questions for You:

7. **What's your server budget per month?**
   - <$20 → Single process
   - $20-50 → Docker containers on VPS
   - $50+ → Can scale properly

8. **Where will you host?**
   - Thailand? (local latency)
   - Singapore? (good for SEA users)
   - Europe/US? (cheaper but higher latency for Asia)

9. **Do you already have a server, or need recommendations?**

---

## 4️⃣ API KEY SECURITY - Critical!

Users are trusting you with their AI API keys. This is sensitive.

### Security Levels

#### Level 1: Basic (Not Recommended)
- Store API keys in database as plain text
- Risk: If database is compromised, all keys exposed

#### Level 2: Encrypted at Rest (Recommended)
- Encrypt API keys before storing
- Use encryption key from environment variable
- Risk: Low — keys safe even if database stolen

**Implementation:**
```python
from cryptography.fernet import Fernet

# Generate once, store in environment
ENCRYPTION_KEY = Fernet.generate_key()
cipher = Fernet(ENCRYPTION_KEY)

# Store
encrypted_key = cipher.encrypt(user_api_key.encode())
db.save(user_id, encrypted_key)

# Retrieve
encrypted_key = db.get(user_id)
api_key = cipher.decrypt(encrypted_key).decode()
```

#### Level 3: Hardware Security Module (Overkill for Now)
- Use AWS KMS or similar
- Keys never leave HSM
- Risk: Extremely low
- Cost: High, complex setup

---

### ❓ My Questions for You:

10. **Are you comfortable with Level 2 encryption?** (I'll implement it)

11. **Do you want users to be able to rotate their API keys?**
    - Like if they think it's compromised
    - Adds complexity but good security practice

---

## 5️⃣ USAGE LIMITS & FAIR USE

Even with unlimited plan, you need some limits to prevent abuse.

### Suggested Limits (Per Bot)

| Limit | Value | Reason |
|-------|-------|--------|
| **Messages/day** | 10,000 | Prevent spam bots |
| **Messages/minute** | 60 | Prevent rate limit abuse |
| **Concurrent chats** | 100 | Reasonable for most users |
| **Storage** | 100 MB | For conversation history |

### What Happens When Limit Hit?

**Option A:** Soft limit (recommended)
- Bot sends warning: "You've used 90% of daily limit"
- Still works, but user notified
- Reset at midnight UTC

**Option B:** Hard limit
- Bot stops responding
- User must wait until next day
- More enforcement, but more frustration

**Option C:** Overage fees
- Charge extra for usage above limit
- Complex to implement
- Probably not worth it for $10 plan

---

### ❓ My Questions for You:

12. **Do you want usage limits at all for the $10 plan?**
    - Unlimited = simpler, but risk of abuse
    - Limited = more complex, but protects you

13. **If limited, what should happen when user hits limit?**
    - Soft warning (continue but notify)
    - Hard stop (pause until next day)

---

## 6️⃣ SUPPORT & MAINTENANCE

Users WILL have problems. Plan for it.

### Common Support Issues

| Issue | Frequency | Resolution Time |
|-------|-----------|-----------------|
| "My bot isn't responding" | High | 5-30 min |
| "How do I get API key?" | High | 5 min |
| "Payment not confirmed" | Medium | 30 min |
| "I want to change AI provider" | Medium | 5 min |
| "Bot is giving weird answers" | Low | 15 min |
| "I want refund" | Low | 30 min |

### Support Options

#### Option A: You Handle Everything
- Users message @NanoClawBot support
- You respond manually
- **Good for:** First 50 users
- **Bad for:** Scaling

#### Option B: Documentation + Tickets
- Create FAQ / documentation
- Users submit support tickets
- You respond within 24 hours
- **Good for:** 50-500 users

#### Option C: Community Support
- Create Telegram group for users
- Users help each other
- You step in for complex issues
- **Good for:** 500+ users

---

### ❓ My Questions for You:

14. **How much time can you spend on support per day?**
    - < 1 hour → Need good documentation
    - 1-2 hours → Can handle manually at first
    - 2+ hours → Can be very hands-on

15. **Do you want to offer refunds?**
    - If yes, what's the policy? (7 days? 30 days?)
    - If no, need clear terms of service

---

## 7️⃣ LEGAL & TERMS

You're running a business. Need to protect yourself.

### Required Documents

1. **Terms of Service**
   - What users can/can't do
   - Your liability limitations
   - Refund policy
   - Termination rights

2. **Privacy Policy**
   - What data you collect
   - How you store it
   - Who you share it with (hopefully no one)

3. **Acceptable Use Policy**
   - No spam bots
   - No illegal content
   - No impersonation
   - No harassment

---

### ❓ My Questions for You:

16. **Do you have a lawyer, or should I draft basic terms?**
    - I can create reasonable templates
    - But not a substitute for legal advice

17. **What's your policy on banned uses?**
    - Spam bots? (❌ Ban)
    - Adult content? (Your call)
    - Political bots? (Your call)
    - Commercial use? (✅ Allowed)

---

## 8️⃣ MARKETING & USER ACQUISITION

How will people find your service?

### Marketing Channels

| Channel | Cost | Effort | Expected Users/Month |
|---------|------|--------|---------------------|
| **Telegram groups** | Free | Medium | 10-50 |
| **Twitter/X** | Free | High | 5-20 |
| **Reddit (r/telegram, r/ai)** | Free | Medium | 10-30 |
| **Product Hunt launch** | Free | High | 50-200 (one-time) |
| **Paid ads (Google/FB)** | $100+ | Low | 20-100 |
| **Influencer partnerships** | Varies | Medium | 50-500 |

### Recommended Strategy (Month 1)
1. Post in 5-10 Telegram AI/tech groups
2. Post on Reddit (r/telegram, r/sideproject, r/ai)
3. Tweet about it (tag AI influencers)
4. Ask friends to try + share

---

### ❓ My Questions for You:

18. **Do you have any existing audience?**
    - Twitter followers?
    - Telegram groups?
    - Email list?

19. **What's your marketing budget (if any)?**
    - $0 → Organic only
    - $100+ → Can test paid ads

---

## 9️⃣ PRICING - Let's Talk Numbers

### Your Model: $10 per bot

**Revenue Scenarios:**

| Users | Monthly Revenue | Annual Revenue |
|-------|----------------|----------------|
| 10 bots | $100 | $1,200 |
| 50 bots | $500 | $6,000 |
| 100 bots | $1,000 | $12,000 |
| 500 bots | $5,000 | $60,000 |
| 1000 bots | $10,000 | $120,000 |

**Costs to Consider:**

| Expense | Monthly Cost |
|---------|--------------|
| Server (VPS) | $20-100 |
| Payment fees (0.5%) | $0.50-50 |
| Domain name | $1.50 |
| Your time | ??? |
| **Total** | ~$25-150 |

**Profit Margin:** ~85-95% (very good!)

---

### Pricing Questions

20. **Is $10/month your final price, or open to adjustment?**
    - Could test $5, $10, $15 to find optimal
    - Could offer annual discount ($100/year = 2 months free)

21. **Do you want a free trial?**
    - 7 days free → Higher conversion, but some abuse
    - No trial → Lower conversion, but serious users only
    - Money-back guarantee → Best of both worlds

22. **What payment methods besides USDT?**
    - USDT only → Simplest
    - USDT + BTC + ETH → More options
    - Fiat (credit card) → Much more complex

---

## 🔟 KILL SWITCH & EMERGENCIES

What if something goes wrong?

### Scenarios to Plan For

| Scenario | Response |
|----------|----------|
| **User's bot goes rogue** (spamming) | Instant bot disable |
| **API key compromised** | Rotate key, notify user |
| **Server crash** | Auto-restart, notify users |
| **Payment fraud** (chargeback) | Ban user, disable bots |
| **Legal issue** (user does something illegal) | Cooperate with authorities, have logs |
| **You want to shut down** | 30-day notice, data export for users |

---

### ❓ My Questions for You:

23. **Do you want an admin dashboard?**
    - See all users
    - Disable bots instantly
    - View payments
    - Send announcements

24. **How will you handle abuse reports?**
    - If someone reports a user's bot for spam/scam
    - Need process to investigate + respond

---

## 1️⃣1️⃣ MY RECOMMENDATIONS

Based on everything, here's what I'd do if this were my project:

### Phase 1: Validate (Week 1-2)
- [ ] Direct USDT wallet (manual verification)
- [ ] Single process architecture
- [ ] Minimal onboarding (6 steps)
- [ ] Basic encryption for API keys
- [ ] You handle support manually
- [ ] No usage limits (trust users initially)
- [ ] Launch in 3-5 Telegram groups
- **Goal:** Get 10 paying users

### Phase 2: Automate (Week 3-4)
- [ ] NowPayments integration
- [ ] Auto-deployment on payment
- [ ] User database (PostgreSQL)
- [ ] /status command
- [ ] Basic FAQ documentation
- [ ] Soft usage limits (warnings only)
- **Goal:** Reduce your manual work to <1 hour/day

### Phase 3: Scale (Month 2-3)
- [ ] Docker containers per user
- [ ] Admin dashboard
- [ ] Automated support tickets
- [ ] Marketing push (Reddit, Twitter, Product Hunt)
- [ ] Consider annual pricing option
- **Goal:** 100+ users, sustainable business

---

## 📋 DECISION SUMMARY

Here are the key decisions I need from you:

| # | Decision | Your Answer |
|---|----------|-------------|
| 1 | Payment: Direct wallet or NowPayments? | |
| 2 | Launch timeline: Tomorrow or next week? | |
| 3 | Onboarding: Minimal or detailed? | |
| 4 | Architecture: Single process or Docker? | |
| 5 | Server budget: <$20, $20-50, or $50+? | |
| 6 | Server location: Thailand/Singapore/Europe/US? | |
| 7 | API key encryption: Level 2 OK? | |
| 8 | Usage limits: Yes or no? | |
| 9 | Support time: <1hr, 1-2hr, or 2+ hr/day? | |
| 10 | Refunds: Yes or no? | |
| 11 | Free trial: Yes or no? | |
| 12 | Admin dashboard: Yes or no? | |
| 13 | Marketing budget: $0 or $100+? | |

---

## 🎯 Next Steps

**After you answer these questions, I'll:**

1. Create detailed technical specification
2. Set up project structure
3. Start coding the bot
4. Set up payment integration
5. Create deployment scripts
6. Write documentation

**Estimated timeline:**
- MVP (direct wallet): 3-5 days
- Full automation (NowPayments): 7-10 days

---

## 💬 How to Respond

Just reply with your answers to the questions above. Don't worry about being perfect — we can adjust as we go. The goal is to get you launched and learning from real users.

**Most important question:** What's your #1 goal for this service?
- Make money? (Focus on conversion + marketing)
- Learn/build skills? (Focus on clean code + architecture)
- Help people? (Focus on UX + support)
- All of the above? (We'll balance)

Let me know, Poom! 🚀
