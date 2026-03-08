# NanoClaw Telegram Bot Service - Research & Implementation Plan

**Created:** 2026-02-23
**Author:** Yodchai
**Status:** Research Phase

---

## 🎯 Business Model Overview

**Service Name:** NanoClaw / OpenClawd Bot Service

**Value Proposition:** Users deposit USDT → Get their own AI agent bot on Telegram powered by NanoClaw

**Merchant Flow:**
1. User contacts @NanoClawBot (official account)
2. User deposits USDT (payment for service)
3. User provides: AI provider + API key + Telegram bot token
4. System deploys NanoClaw instance on server
5. System sends user their bot's Telegram link

---

## 📋 Technical Architecture

### Component Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    @NanoClawBot (Official)                      │
│                    Telegram Bot (Payment + Onboarding)          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Payment Processor                            │
│         - USDT (TRC20/ERC20/BEP20)                             │
│         - Telegram Stars (for smaller amounts)                 │
│         - Crypto.com Pay / Coinbase Commerce                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Deployment System                            │
│         - Docker container per user                            │
│         - NanoClaw instance                                    │
│         - User's Telegram bot token                            │
│         - User's AI provider config                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    User's Bot                                   │
│         - Runs on your server                                  │
│         - Connected to user's Telegram bot                     │
│         - Uses user's AI API key                               │
│         - Sends messages to user's chats                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 💰 Payment Integration Options

### Option 1: Telegram Bot Payments (Native)
**Best for:** Fiat payments, credit cards

**Pros:**
- ✅ Native Telegram integration
- ✅ 200+ countries supported
- ✅ 20+ payment providers (Stripe, PayPal, etc.)
- ✅ No commission from Telegram
- ✅ Users don't leave Telegram app

**Cons:**
- ❌ Not ideal for crypto/USDT
- ❌ Requires payment provider account
- ❌ KYC may be required

**Implementation:**
```python
# Using python-telegram-bot
from telegram import Bot

bot = Bot(token='YOUR_BOT_TOKEN')

# Send invoice
await bot.send_invoice(
    chat_id=chat_id,
    title='NanoClaw Service - 1 Month',
    description='AI Agent Bot Service Subscription',
    payload='nanoclaw_1month',
    provider_token='YOUR_PAYMENT_PROVIDER_TOKEN',
    currency='USD',
    prices=[LabeledPrice(label='NanoClaw Service', amount=5000)]  # $50.00
)
```

**Docs:** https://core.telegram.org/bots/payments

---

### Option 2: Crypto Payment Gateway (Recommended for USDT)
**Best for:** USDT, cryptocurrency payments

**Providers:**
| Provider | USDT Support | Fee | Integration |
|----------|--------------|-----|-------------|
| **Coinbase Commerce** | ✅ ERC20, TRC20 | 1% | API + Webhooks |
| **Crypto.com Pay** | ✅ Multiple chains | 0.5% | API |
| **NowPayments** | ✅ 100+ coins | 0.5% | API + Telegram bot |
| **CoinPayments** | ✅ 2000+ coins | 0.5% | API |
| **BTCPay Server** | ✅ Self-hosted | 0% | Self-hosted |

**Recommended:** **NowPayments** or **Crypto.com Pay**
- Low fees (0.5%)
- Good API documentation
- Telegram bot integration examples
- Support for USDT on multiple chains

**Implementation Flow:**
```python
# 1. Create payment link
import requests

def create_payment(user_id, amount_usd):
    response = requests.post(
        'https://api.nowpayments.io/v1/invoice',
        headers={
            'x-api-key': 'YOUR_API_KEY',
            'Content-Type': 'application/json'
        },
        json={
            'price_amount': amount_usd,
            'price_currency': 'USD',
            'pay_currency': 'usdttrc20',  # or 'usdterc20'
            'order_id': f'nanoclaw_{user_id}',
            'ipn_callback_url': 'https://your-server.com/webhook/nowpayments'
        }
    )
    return response.json()

# 2. Send payment link to user via Telegram
payment = create_payment(user_id=123, amount_usd=50)
await bot.send_message(
    chat_id=chat_id,
    text=f"💰 Please send {payment['pay_amount']} USDT to:\n\n"
         f"`{payment['pay_address']}`\n\n"
         f"Or pay via this link: {payment['invoice_url']}",
    parse_mode='Markdown'
)

# 3. Handle webhook (payment confirmation)
@app.route('/webhook/nowpayments', methods=['POST'])
def nowpayments_webhook():
    data = request.json
    if data['payment_status'] == 'finished':
        user_id = data['order_id'].split('_')[1]
        # Trigger NanoClaw deployment
        deploy_nanoclaw(user_id)
    return 'OK'
```

---

### Option 3: Direct Wallet Transfer (Simplest)
**Best for:** MVP, testing, low volume

**Flow:**
1. Bot sends user your USDT wallet address
2. User sends USDT manually
3. User sends transaction hash to bot
4. You verify on blockchain explorer
5. Manual approval → Deploy NanoClaw

**Pros:**
- ✅ No integration needed
- ✅ No fees (except network gas)
- ✅ Full control

**Cons:**
- ❌ Manual verification required
- ❌ Not scalable
- ❌ Trust required from users

**Implementation:**
```python
USDT_WALLET = "YOUR_USDT_TRC20_ADDRESS"

async def handle_deposit_command(update, context):
    await update.message.reply_text(
        f"💰 **Deposit USDT (TRC20)**\n\n"
        f"Send payment to:\n"
        f"`{USDT_WALLET}`\n\n"
        f"⚠️ Important:\n"
        f"- Use TRC20 network only\n"
        f"- Minimum: 10 USDT\n"
        f"- After sending, share the transaction hash\n\n"
        f"Expected amount: 50 USDT (1 month service)",
        parse_mode='Markdown'
    )
```

---

## 🤖 Telegram Bot Setup

### Step 1: Create Official Bot

1. Open Telegram → Search @BotFather
2. Send `/newbot`
3. Choose name: `NanoClaw` or `OpenClawd`
4. Choose username: `@NanoClawBot` or `@OpenClawdBot`
5. Save the token: `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`

### Step 2: Bot Commands Setup

```
/start - Start NanoClaw service
/deposit - Get deposit instructions
/status - Check your bot status
/pricing - View pricing plans
/help - Get help
/support - Contact support
```

### Step 3: Bot Code Structure

```python
# nanoclaw_bot.py
from telegram import Update
from telegram.ext import Application, CommandHandler, MessageHandler, filters, ContextTypes
import os
import docker
from datetime import datetime

# Configuration
BOT_TOKEN = os.getenv('TELEGRAM_BOT_TOKEN')
USDT_WALLET = os.getenv('USDT_WALLET_ADDRESS')
DOCKER_CLIENT = docker.from_client()

# User database (use PostgreSQL in production)
users_db = {}

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Welcome message"""
    await update.message.reply_text(
        "🤖 **Welcome to NanoClaw!**\n\n"
        "I'll help you deploy your own AI agent bot on Telegram.\n\n"
        "Use /pricing to see plans\n"
        "Use /deposit to get started",
        parse_mode='Markdown'
    )

async def pricing(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Show pricing plans"""
    await update.message.reply_text(
        "💰 **NanoClaw Pricing**\n\n"
        "🥉 **Starter** - 10 USDT/month\n"
        "   - 1 AI bot\n"
        "   - Basic models (Qwen, GLM)\n"
        "   - 1000 messages/day\n\n"
        "🥈 **Pro** - 50 USDT/month\n"
        "   - 3 AI bots\n"
        "   - All models (Qwen, Claude, GPT)\n"
        "   - Unlimited messages\n"
        "   - Priority support\n\n"
        "🥇 **Enterprise** - 200 USDT/month\n"
        "   - Unlimited bots\n"
        "   - Custom models\n"
        "   - Dedicated server\n"
        "   - 24/7 support\n\n"
        "Use /deposit to get started!",
        parse_mode='Markdown'
    )

async def deposit(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Show deposit instructions"""
    user_id = str(update.message.from_user.id)
    
    await update.message.reply_text(
        f"💰 **Deposit USDT**\n\n"
        f"**Network:** TRC20 (Tron)\n"
        f"**Address:** `{USDT_WALLET}`\n\n"
        f"**Amount:** 50 USDT (Pro plan)\n\n"
        f"⚠️ After sending:\n"
        f"1. Copy transaction hash\n"
        f"2. Send it to this chat\n"
        f"3. I'll verify and deploy your bot\n\n"
        f"⏱️ Verification time: 5-30 minutes",
        parse_mode='Markdown'
    )
    
    # Store user state
    users_db[user_id] = {
        'state': 'waiting_for_tx_hash',
        'plan': 'pro',
        'created_at': datetime.now()
    }

async def handle_tx_hash(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Handle transaction hash submission"""
    user_id = str(update.message.from_user.id)
    tx_hash = update.message.text
    
    # Verify transaction (use blockchain API)
    verified = verify_usdt_transaction(tx_hash, USDT_WALLET, amount=50)
    
    if verified:
        await update.message.reply_text(
            "✅ **Payment Verified!**\n\n"
            "Now I need some information:\n\n"
            "1. **AI Provider** (OpenAI, Anthropic, Bailian, etc.)\n"
            "2. **API Key** (your provider API key)\n"
            "3. **Bot Token** (from @BotFather)\n\n"
            "Send them one by one, starting with AI provider.",
            parse_mode='Markdown'
        )
        users_db[user_id]['state'] = 'waiting_for_ai_provider'
        users_db[user_id]['tx_hash'] = tx_hash
    else:
        await update.message.reply_text(
            "❌ **Transaction Not Found**\n\n"
            "Please check:\n"
            "- You used TRC20 network\n"
            "- Amount is correct (50 USDT)\n"
            "- Transaction is confirmed\n\n"
            "If everything is correct, contact support.",
            parse_mode='Markdown'
        )

async def handle_ai_provider(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Handle AI provider submission"""
    user_id = str(update.message.from_user.id)
    users_db[user_id]['ai_provider'] = update.message.text
    users_db[user_id]['state'] = 'waiting_for_api_key'
    
    await update.message.reply_text(
        f"✅ AI Provider: {update.message.text}\n\n"
        "Now send your **API Key**:\n\n"
        "⚠️ This will be stored securely and only used for your bot.",
        parse_mode='Markdown'
    )

async def handle_api_key(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Handle API key submission"""
    user_id = str(update.message.from_user.id)
    users_db[user_id]['api_key'] = update.message.text
    users_db[user_id]['state'] = 'waiting_for_bot_token'
    
    await update.message.reply_text(
        "✅ API Key received\n\n"
        "Now send your **Telegram Bot Token**:\n\n"
        "1. Open @BotFather\n"
        "2. Create a new bot (/newbot)\n"
        "3. Copy the token\n"
        "4. Send it here\n\n"
        "⚠️ Format: `123456:ABC-DEF...`",
        parse_mode='Markdown'
    )

async def handle_bot_token(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Handle bot token submission and deploy NanoClaw"""
    user_id = str(update.message.from_user.id)
    bot_token = update.message.text
    user_data = users_db[user_id]
    
    # Deploy NanoClaw
    try:
        deploy_nanoclaw(
            user_id=user_id,
            bot_token=bot_token,
            ai_provider=user_data['ai_provider'],
            api_key=user_data['api_key'],
            plan=user_data['plan']
        )
        
        bot_username = get_bot_username(bot_token)
        
        await update.message.reply_text(
            f"🎉 **Your NanoClaw Bot is Ready!**\n\n"
            f"**Bot:** @{bot_username}\n"
            f"**Link:** https://t.me/{bot_username}\n\n"
            f"**Configuration:**\n"
            f"- AI Provider: {user_data['ai_provider']}\n"
            f"- Plan: {user_data['plan']}\n\n"
            f"Start chatting with your bot now!\n\n"
            f"Use /status to check your bot status anytime.",
            parse_mode='Markdown'
        )
        
        users_db[user_id]['state'] = 'active'
        users_db[user_id]['bot_username'] = bot_username
        
    except Exception as e:
        await update.message.reply_text(
            f"❌ **Deployment Failed**\n\n"
            f"Error: {str(e)}\n\n"
            f"Please contact support.",
            parse_mode='Markdown'
        )

async def status(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Show user's bot status"""
    user_id = str(update.message.from_user.id)
    user_data = users_db.get(user_id)
    
    if not user_data:
        await update.message.reply_text("No active service found. Use /start to begin.")
        return
    
    await update.message.reply_text(
        f"📊 **Your NanoClaw Status**\n\n"
        f"**Status:** {'✅ Active' if user_data.get('state') == 'active' else '⏳ Pending'}\n"
        f"**Bot:** @{user_data.get('bot_username', 'Not deployed')}\n"
        f"**Plan:** {user_data.get('plan', 'Unknown')}\n"
        f"**AI Provider:** {user_data.get('ai_provider', 'Unknown')}\n"
        f"**Started:** {user_data.get('created_at', 'Unknown')}",
        parse_mode='Markdown'
    )

def verify_usdt_transaction(tx_hash, wallet_address, amount):
    """Verify USDT transaction on TRON blockchain"""
    # Use TronGrid API or similar
    import requests
    
    response = requests.get(
        f'https://api.trongrid.io/v1/transactions/{tx_hash}'
    )
    
    if response.status_code != 200:
        return False
    
    tx_data = response.json()
    
    # Check if transaction is to our wallet and amount matches
    # Implementation depends on API response structure
    return True  # Placeholder

def deploy_nanoclaw(user_id, bot_token, ai_provider, api_key, plan):
    """Deploy NanoClaw Docker container for user"""
    import docker
    
    client = docker.from_client()
    
    container = client.containers.run(
        'nanoclaw/openclawd:latest',
        detach=True,
        name=f'nanoclaw_{user_id}',
        environment={
            'TELEGRAM_BOT_TOKEN': bot_token,
            'AI_PROVIDER': ai_provider,
            'AI_API_KEY': api_key,
            'PLAN': plan
        },
        labels={
            'nanoclaw.user_id': user_id,
            'nanoclaw.plan': plan
        },
        restart_policy={'Name': 'always'}
    )
    
    return container

def get_bot_username(bot_token):
    """Get bot username from token"""
    import requests
    
    response = requests.get(f'https://api.telegram.org/bot{bot_token}/getMe')
    data = response.json()
    
    if data['ok']:
        return data['result']['username']
    else:
        raise Exception("Invalid bot token")

# Main application
def main():
    app = Application.builder().token(BOT_TOKEN).build()
    
    # Command handlers
    app.add_handler(CommandHandler('start', start))
    app.add_handler(CommandHandler('pricing', pricing))
    app.add_handler(CommandHandler('deposit', deposit))
    app.add_handler(CommandHandler('status', status))
    
    # Message handlers (for collecting user input)
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_user_input))
    
    app.run_polling()

if __name__ == '__main__':
    main()
```

---

## 🚀 Deployment Architecture

### Server Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | 2 cores | 8+ cores |
| **RAM** | 4 GB | 16+ GB |
| **Storage** | 20 GB | 100+ GB SSD |
| **Bandwidth** | 100 Mbps | 1 Gbps |
| **OS** | Ubuntu 22.04 | Ubuntu 22.04 LTS |

### Docker Setup

```yaml
# docker-compose.yml
version: '3.8'

services:
  # Main Telegram Bot (Payment + Onboarding)
  nanoclaw-bot:
    build: ./bot
    restart: always
    environment:
      - TELEGRAM_BOT_TOKEN=${BOT_TOKEN}
      - USDT_WALLET_ADDRESS=${USDT_WALLET}
      - DATABASE_URL=postgresql://user:pass@db:5432/nanoclaw
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis

  # PostgreSQL Database
  db:
    image: postgres:15
    restart: always
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=nanoclaw
    volumes:
      - postgres_data:/var/lib/postgresql/data

  # Redis (for caching & sessions)
  redis:
    image: redis:7
    restart: always
    volumes:
      - redis_data:/data

  # Payment Webhook Handler
  webhook-handler:
    build: ./webhook
    restart: always
    environment:
      - NOWPAYMENTS_API_KEY=${NOWPAYMENTS_KEY}
      - DATABASE_URL=postgresql://user:pass@db:5432/nanoclaw
    ports:
      - "8001:8001"

  # NanoClaw Manager (deploys user bots)
  nanoclaw-manager:
    build: ./manager
    restart: always
    environment:
      - DOCKER_HOST=unix:///var/run/docker.sock
      - DATABASE_URL=postgresql://user:pass@db:5432/nanoclaw
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock

volumes:
  postgres_data:
  redis_data:
```

---

## 📱 User Journey

### Step-by-Step Flow

```
1. User finds @NanoClawBot
   ↓
2. User sends /start
   ↓
3. Bot shows welcome + /pricing
   ↓
4. User sends /pricing → sees plans
   ↓
5. User sends /deposit → gets USDT address
   ↓
6. User sends 50 USDT to address
   ↓
7. User sends transaction hash to bot
   ↓
8. Bot verifies transaction (5-30 min)
   ↓
9. Bot asks for AI provider
   ↓
10. User sends: "OpenAI" or "Bailian"
    ↓
11. Bot asks for API key
    ↓
12. User sends API key
    ↓
13. Bot asks for bot token
    ↓
14. User creates bot via @BotFather, sends token
    ↓
15. Bot deploys NanoClaw instance
    ↓
16. Bot sends user their bot link
    ↓
17. User starts chatting with their bot!
```

---

## 🔒 Security Considerations

### API Key Storage
```python
# Use encryption at rest
from cryptography.fernet import Fernet

class SecureStorage:
    def __init__(self):
        self.key = os.getenv('ENCRYPTION_KEY')
        self.cipher = Fernet(self.key)
    
    def store_api_key(self, user_id, api_key):
        encrypted = self.cipher.encrypt(api_key.encode())
        # Store encrypted in database
        db.execute(
            "INSERT INTO user_configs (user_id, encrypted_api_key) VALUES (?, ?)",
            (user_id, encrypted)
        )
    
    def get_api_key(self, user_id):
        encrypted = db.execute(
            "SELECT encrypted_api_key FROM user_configs WHERE user_id = ?",
            (user_id,)
        ).fetchone()
        return self.cipher.decrypt(encrypted).decode()
```

### Best Practices
- ✅ Encrypt all API keys at rest
- ✅ Use environment variables for sensitive config
- ✅ Implement rate limiting on bot commands
- ✅ Log all payment transactions
- ✅ Use HTTPS for all webhooks
- ✅ Implement 2FA for admin access
- ✅ Regular security audits
- ✅ Backup database daily

---

## 💵 Pricing Strategy

### Recommended Plans

| Plan | Price (USDT) | Features | Target |
|------|--------------|----------|--------|
| **Starter** | 10/month | 1 bot, basic models, 1000 msgs/day | Hobbyists |
| **Pro** | 50/month | 3 bots, all models, unlimited | Power users |
| **Enterprise** | 200/month | Unlimited, dedicated server, 24/7 support | Businesses |

### One-Time Setup Fee
- Optional: 10 USDT one-time setup fee (waived for Pro+)

---

## 📝 Next Steps

### Phase 1: MVP (1-2 weeks)
- [ ] Create @NanoClawBot on Telegram
- [ ] Implement basic commands (/start, /pricing, /deposit)
- [ ] Set up direct wallet payment (manual verification)
- [ ] Create NanoClaw Docker deployment script
- [ ] Test end-to-end flow

### Phase 2: Automation (2-4 weeks)
- [ ] Integrate NowPayments or Crypto.com Pay
- [ ] Automate transaction verification
- [ ] Build user database (PostgreSQL)
- [ ] Add /status command
- [ ] Implement API key encryption

### Phase 3: Scaling (1-2 months)
- [ ] Add multi-chain support (ERC20, BEP20)
- [ ] Implement usage tracking & limits
- [ ] Add admin dashboard
- [ ] Set up monitoring & alerts
- [ ] Create documentation

### Phase 4: Growth (ongoing)
- [ ] Marketing & user acquisition
- [ ] Add more AI providers
- [ ] Implement referral program
- [ ] Add team/collaboration features
- [ ] Enterprise features

---

## 🛠️ Tech Stack Summary

| Component | Technology |
|-----------|------------|
| **Telegram Bot** | python-telegram-bot v20+ |
| **Backend** | Python 3.11+ / FastAPI |
| **Database** | PostgreSQL 15 |
| **Cache** | Redis 7 |
| **Container** | Docker + Docker Compose |
| **Payment** | NowPayments / Crypto.com Pay |
| **Blockchain** | TronGrid API (for USDT TRC20) |
| **Deployment** | Docker Swarm / Kubernetes |
| **Monitoring** | Prometheus + Grafana |

---

## 📚 Resources

- **Telegram Bot API:** https://core.telegram.org/bots/api
- **Telegram Payments:** https://core.telegram.org/bots/payments
- **NowPayments API:** https://nowpayments.io/api
- **TronGrid API:** https://developers.tron.network/docs/tron-grid-intro
- **python-telegram-bot:** https://docs.python-telegram-bot.org/
- **Docker SDK for Python:** https://docker-py.readthedocs.io/

---

## 🤔 Questions for Poom

1. **Payment preference:** Direct wallet (simple, manual) or payment gateway (automated, fees)?
2. **Pricing:** Are the suggested plans reasonable for your target market?
3. **AI providers:** Which providers should we support at launch? (Qwen, OpenAI, Anthropic, etc.)
4. **Server location:** Where will you host this? (affects latency and legal considerations)
5. **Legal:** Have you considered legal requirements for accepting payments in your jurisdiction?

---

**Ready to build?** Let me know which phase you want to start with and I'll help you implement it! 🚀
