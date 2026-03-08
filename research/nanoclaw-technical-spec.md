# NanoClaw Service - Technical Specification

**Created:** 2026-02-23
**Status:** Ready for Development
**Pricing:** $10 USD per bot (single plan)
**Payment:** Direct USDT (manual verification)
**Goal:** Revenue generation

---

## 🏗️ System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER'S TELEGRAM                             │
│                      @NanoClawBot (Official)                        │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                │ HTTPS
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    HETZNER SERVER (Your VPS)                        │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              NanoClaw Bot Service (Python)                  │   │
│  │                                                             │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │   │
│  │  │   Telegram   │  │   Payment    │  │   User       │     │   │
│  │  │   Bot API    │  │   Manager    │  │   Manager    │     │   │
│  │  │   Handler    │  │   (Manual)   │  │   (Deploy)   │     │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘     │   │
│  │                                                             │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │   │
│  │  │   Bot        │  │   Config     │  │   Usage      │     │   │
│  │  │   Router     │  │   Manager    │  │   Tracker    │     │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                │                                    │
│                                │ SQLite                             │
│                                ▼                                    │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              users.db (SQLite Database)                     │   │
│  │  - users table                                              │   │
│  │  - payments table                                           │   │
│  │  - bots table                                               │   │
│  │  - configs table (encrypted)                                │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                │ HTTPS
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    EXTERNAL SERVICES                                │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │   Telegram   │  │   AI         │  │   Blockchain │             │
│  │   Bot API    │  │   Providers  │  │   Explorer   │             │
│  │   (Incoming) │  │   (OpenAI,   │  │   (TRON)     │             │
│  │              │  │   Anthropic) │  │              │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack (Detailed)

### Backend Framework
| Component | Technology | Why |
|-----------|------------|-----|
| **Language** | Python 3.11+ | Async support, great Telegram libraries |
| **Bot Framework** | `python-telegram-bot` v20.7 | Best maintained, async-native |
| **Web Framework** | FastAPI | For webhook endpoints (future) |
| **Database** | SQLite (Phase 1) → PostgreSQL (Phase 2) | Simple start, easy migration |
| **ORM** | SQLAlchemy 2.0 | Clean database abstraction |
| **Encryption** | `cryptography` (Fernet) | API key encryption at rest |
| **Process Manager** | systemd | Auto-restart, logging |
| **Reverse Proxy** | Nginx | SSL termination, rate limiting |

### Why This Stack?
- ✅ **Simple:** One server, no Docker orchestration needed initially
- ✅ **Scalable:** Can handle 100+ bots on single process
- ✅ **Maintainable:** Clean separation of concerns
- ✅ **Cost-effective:** Runs on $20/mo Hetzner server
- ✅ **Secure:** Encrypted API keys, isolated user configs

---

## 📁 Project Structure

```
/home/nanoclaw/
├── bot/                          # Main Telegram bot
│   ├── __init__.py
│   ├── main.py                   # Entry point
│   ├── config.py                 # Configuration loader
│   ├── handlers/                 # Command handlers
│   │   ├── __init__.py
│   │   ├── start.py              # /start command
│   │   ├── pricing.py            # /pricing command
│   │   ├── deposit.py            # /deposit command
│   │   ├── status.py             # /status command
│   │   ├── support.py            # /support command
│   │   └── input.py              # User input collector
│   ├── keyboards/                # Reply keyboards
│   │   ├── __init__.py
│   │   └── main_menu.py
│   └── messages/                 # Message templates
│       ├── __init__.py
│       └── texts.py
│
├── core/                         # Core business logic
│   ├── __init__.py
│   ├── database.py               # Database connection
│   ├── encryption.py             # API key encryption
│   ├── payment.py                # Payment verification
│   ├── deployment.py             # Bot deployment logic
│   └── usage_tracker.py          # Usage limits (future)
│
├── services/                     # External service integrations
│   ├── __init__.py
│   ├── telegram_bot_runner.py    # Runs user bots
│   ├── ai_providers.py           # AI provider abstraction
│   └── blockchain.py             # TRON blockchain API
│
├── models/                       # Database models
│   ├── __init__.py
│   ├── user.py
│   ├── payment.py
│   ├── bot.py
│   └── config.py
│
├── admin/                        # Admin dashboard (future)
│   ├── __init__.py
│   └── dashboard.py
│
├── utils/                        # Utilities
│   ├── __init__.py
│   ├── logging.py
│   └── helpers.py
│
├── data/                         # Application data
│   ├── nanoclaw.db               # SQLite database
│   ├── logs/                     # Application logs
│   └── configs/                  # User bot configs (encrypted)
│
├── scripts/                      # Deployment scripts
│   ├── setup.sh                  # Initial setup
│   ├── deploy.sh                 # Deploy update
│   └── backup.sh                 # Database backup
│
├── requirements.txt              # Python dependencies
├── .env.example                  # Environment template
├── .env                          # Actual config (gitignored)
├── systemd/                      # systemd service files
│   ├── nanoclaw-bot.service
│   └── nanoclaw-runner.service
└── nginx/                        # Nginx configs
    └── nanoclaw.conf
```

---

## 🗄️ Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    telegram_id TEXT UNIQUE NOT NULL,
    telegram_username TEXT,
    telegram_first_name TEXT,
    state TEXT DEFAULT 'new',  -- new, waiting_payment, waiting_tx, onboarding, active, suspended
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_active_at TIMESTAMP
);

CREATE INDEX idx_users_telegram_id ON users(telegram_id);
CREATE INDEX idx_users_state ON users(state);
```

### Payments Table
```sql
CREATE TABLE payments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    amount_usd REAL NOT NULL,
    amount_usdt REAL NOT NULL,
    tx_hash TEXT UNIQUE,
    status TEXT DEFAULT 'pending',  -- pending, verified, failed, refunded
    verified_by TEXT,  -- 'admin' or 'auto'
    verified_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE INDEX idx_payments_user_id ON payments(user_id);
CREATE INDEX idx_payments_tx_hash ON payments(tx_hash);
CREATE INDEX idx_payments_status ON payments(status);
```

### Bots Table
```sql
CREATE TABLE bots (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    bot_token TEXT NOT NULL,
    bot_username TEXT UNIQUE NOT NULL,
    bot_name TEXT,
    status TEXT DEFAULT 'inactive',  -- inactive, active, suspended, terminated
    ai_provider TEXT NOT NULL,  -- openai, anthropic, bailian, etc.
    plan TEXT DEFAULT 'standard',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_active_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE INDEX idx_bots_user_id ON bots(user_id);
CREATE INDEX idx_bots_username ON bots(bot_username);
CREATE INDEX idx_bots_status ON bots(status);
```

### Configs Table (Encrypted)
```sql
CREATE TABLE configs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    bot_id INTEGER UNIQUE NOT NULL,
    encrypted_api_key BLOB NOT NULL,
    encryption_version INTEGER DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bot_id) REFERENCES bots(id)
);

CREATE INDEX idx_configs_bot_id ON configs(bot_id);
```

### Usage Logs Table (Future)
```sql
CREATE TABLE usage_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    bot_id INTEGER NOT NULL,
    messages_sent INTEGER DEFAULT 0,
    messages_date DATE DEFAULT CURRENT_DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bot_id) REFERENCES bots(id),
    UNIQUE(bot_id, messages_date)
);

CREATE INDEX idx_usage_logs_bot_id ON usage_logs(bot_id);
CREATE INDEX idx_usage_logs_date ON usage_logs(messages_date);
```

---

## 🔐 Security Implementation

### API Key Encryption

```python
# core/encryption.py
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
import base64
import os

class EncryptionManager:
    def __init__(self, master_password: str, salt: bytes = None):
        """
        Initialize encryption with master password.
        Salt is stored in database for key derivation.
        """
        if salt is None:
            self.salt = os.urandom(16)
        else:
            self.salt = salt
        
        # Derive key from password
        kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            length=32,
            salt=self.salt,
            iterations=100_000,
        )
        key = base64.urlsafe_b64encode(kdf.derive(master_password.encode()))
        self.cipher = Fernet(key)
    
    def encrypt(self, plaintext: str) -> bytes:
        """Encrypt API key"""
        return self.cipher.encrypt(plaintext.encode())
    
    def decrypt(self, ciphertext: bytes) -> str:
        """Decrypt API key"""
        return self.cipher.decrypt(ciphertext).decode()
    
    def get_salt(self) -> bytes:
        """Return salt for storage"""
        return self.salt
```

### Usage in Database

```python
# Store encrypted API key
api_key = "sk-1234567890abcdef"
encrypted = encryption_manager.encrypt(api_key)

# Save to database
cursor.execute(
    "INSERT INTO configs (bot_id, encrypted_api_key, encryption_version) VALUES (?, ?, ?)",
    (bot_id, encrypted, 1)
)

# Retrieve and decrypt
cursor.execute("SELECT encrypted_api_key FROM configs WHERE bot_id = ?", (bot_id,))
encrypted = cursor.fetchone()[0]
api_key = encryption_manager.decrypt(encrypted)
```

### Environment Variables Security

```bash
# .env file (chmod 600, only readable by root)
TELEGRAM_BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
USDT_WALLET_ADDRESS=TYourUSDTAddressHere123456789
ENCRYPTION_MASTER_PASSWORD=YourSuperSecurePasswordHere123!
DATABASE_PATH=/home/nanoclaw/data/nanoclaw.db
LOG_LEVEL=INFO
ADMIN_TELEGRAM_ID=407303553  # Your Telegram ID
```

---

## 🤖 Bot Runner Architecture

### Single Process, Multi-Bot Design

```python
# services/telegram_bot_runner.py
import asyncio
from telegram import Bot, Update
from telegram.ext import Application, MessageHandler, filters, ContextTypes
from typing import Dict, List
import logging

logger = logging.getLogger(__name__)

class BotRunner:
    """
    Manages multiple user bots in a single process.
    Each bot runs as async task within same event loop.
    """
    
    def __init__(self):
        self.active_bots: Dict[int, Application] = {}  # bot_id -> Application
        self.running = False
    
    async def start_bot(self, bot_id: int, bot_token: str, ai_provider: str, api_key: str):
        """
        Start a user's bot.
        """
        if bot_id in self.active_bots:
            logger.warning(f"Bot {bot_id} already running")
            return
        
        # Create bot application
        app = Application.builder().token(bot_token).build()
        
        # Add message handler (routes to AI provider)
        app.add_handler(MessageHandler(
            filters.TEXT & ~filters.COMMAND,
            self.create_message_handler(ai_provider, api_key)
        ))
        
        # Start polling
        await app.initialize()
        await app.start()
        await app.updater.start_polling(allowed_updates=Update.ALL_TYPES)
        
        self.active_bots[bot_id] = app
        logger.info(f"Started bot {bot_id} (@{await self.get_bot_username(bot_token)})")
    
    async def stop_bot(self, bot_id: int):
        """
        Stop a user's bot.
        """
        if bot_id not in self.active_bots:
            logger.warning(f"Bot {bot_id} not running")
            return
        
        app = self.active_bots[bot_id]
        await app.updater.stop()
        await app.stop()
        await app.shutdown()
        
        del self.active_bots[bot_id]
        logger.info(f"Stopped bot {bot_id}")
    
    async def stop_all_bots(self):
        """
        Gracefully stop all bots (for shutdown).
        """
        logger.info(f"Stopping {len(self.active_bots)} bots...")
        for bot_id in list(self.active_bots.keys()):
            await self.stop_bot(bot_id)
    
    def create_message_handler(self, ai_provider: str, api_key: str):
        """
        Create message handler that routes to AI provider.
        """
        async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
            user_message = update.message.text
            
            # Route to AI provider
            response = await self.call_ai_provider(
                provider=ai_provider,
                api_key=api_key,
                message=user_message
            )
            
            # Send response
            await update.message.reply_text(response)
        
        return handle_message
    
    async def call_ai_provider(self, provider: str, api_key: str, message: str) -> str:
        """
        Call AI provider API.
        """
        # Implementation depends on provider
        if provider == 'openai':
            return await self.call_openai(api_key, message)
        elif provider == 'anthropic':
            return await self.call_anthropic(api_key, message)
        elif provider == 'bailian':
            return await self.call_bailian(api_key, message)
        else:
            return f"Unknown provider: {provider}"
    
    async def call_openai(self, api_key: str, message: str) -> str:
        """Call OpenAI API"""
        import aiohttp
        
        async with aiohttp.ClientSession() as session:
            async with session.post(
                'https://api.openai.com/v1/chat/completions',
                headers={'Authorization': f'Bearer {api_key}'},
                json={
                    'model': 'gpt-3.5-turbo',
                    'messages': [{'role': 'user', 'content': message}]
                }
            ) as response:
                data = await response.json()
                return data['choices'][0]['message']['content']
    
    async def get_bot_username(self, bot_token: str) -> str:
        """Get bot username from token"""
        import aiohttp
        
        async with aiohttp.ClientSession() as session:
            async with session.get(f'https://api.telegram.org/bot{bot_token}/getMe') as response:
                data = await response.json()
                return data['result']['username']
    
    def get_running_bots_count(self) -> int:
        """Return number of active bots"""
        return len(self.active_bots)
```

### Why Single Process Works

| Metric | Value |
|--------|-------|
| **Memory per bot** | ~5-10 MB idle |
| **CPU per bot** | ~0.1% idle |
| **100 bots** | ~500-1000 MB RAM, 10% CPU |
| **500 bots** | ~2.5-5 GB RAM, 50% CPU |

**Your Hetzner server can easily handle 100+ bots** with this architecture.

---

## 💰 Payment Verification Flow

### Manual Verification Process

```python
# core/payment.py
import aiohttp
from typing import Optional, Dict

class PaymentVerifier:
    """
    Verify USDT transactions on TRON blockchain.
    """
    
    TRONGRID_API = 'https://api.trongrid.io'
    
    def __init__(self, wallet_address: str):
        self.wallet_address = wallet_address
    
    async def verify_transaction(self, tx_hash: str, expected_amount: float) -> Dict:
        """
        Verify a USDT TRC20 transaction.
        
        Returns:
            dict: {
                'verified': bool,
                'amount': float,
                'from_address': str,
                'to_address': str,
                'confirmations': int,
                'timestamp': int,
                'error': str (if any)
            }
        """
        try:
            async with aiohttp.ClientSession() as session:
                # Get transaction details
                async with session.get(
                    f'{self.TRONGRID_API}/v1/transactions/{tx_hash}'
                ) as response:
                    if response.status != 200:
                        return {'verified': False, 'error': 'Transaction not found'}
                    
                    tx_data = await response.json()
                    
                    # Parse transaction
                    result = self._parse_transaction(tx_data, expected_amount)
                    return result
                    
        except Exception as e:
            return {'verified': False, 'error': str(e)}
    
    def _parse_transaction(self, tx_data: dict, expected_amount: float) -> dict:
        """
        Parse TRON transaction data.
        """
        # Check if transaction is confirmed
        if tx_data.get('confirmed') != True:
            return {'verified': False, 'error': 'Transaction not confirmed'}
        
        # Check if it's a TRC20 transfer
        if 'ret' not in tx_data or len(tx_data['ret']) == 0:
            return {'verified': False, 'error': 'Invalid transaction'}
        
        # Parse contract data (USDT TRC20 transfer)
        # This is simplified - actual implementation needs to decode contract data
        contracts = tx_data.get('raw_data', {}).get('contract', [])
        
        for contract in contracts:
            if contract.get('type') == 'TriggerSmartContract':
                # Extract USDT transfer details
                parameter = contract.get('parameter', {}).get('value', {})
                
                to_address = self._decode_address(parameter.get('to_address'))
                amount = self._decode_amount(parameter.get('data'))
                
                # Verify recipient is our wallet
                if to_address != self.wallet_address:
                    return {
                        'verified': False,
                        'error': 'Payment sent to wrong address',
                        'to_address': to_address
                    }
                
                # Verify amount
                if amount < expected_amount:
                    return {
                        'verified': False,
                        'error': f'Insufficient amount. Expected {expected_amount}, got {amount}',
                        'amount': amount
                    }
                
                # Success!
                return {
                    'verified': True,
                    'amount': amount,
                    'from_address': self._decode_address(parameter.get('owner_address')),
                    'to_address': to_address,
                    'confirmations': tx_data.get('blockNumber', 0),
                    'timestamp': tx_data.get('block_timestamp', 0)
                }
        
        return {'verified': False, 'error': 'Not a USDT transfer'}
    
    def _decode_address(self, address_hex: str) -> str:
        """Decode hex address to base58"""
        # Implementation for TRON address decoding
        # Use tronpy or similar library in production
        return address_hex  # Simplified
    
    def _decode_amount(self, data_hex: str) -> float:
        """Decode USDT amount from contract data"""
        # USDT has 6 decimals
        # Implementation depends on data format
        return 0.0  # Simplified
```

### Admin Notification

```python
# When user submits TX hash
async def handle_tx_hash(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = str(update.message.from_user.id)
    tx_hash = update.message.text.strip()
    
    # Verify transaction
    verifier = PaymentVerifier(USDT_WALLET_ADDRESS)
    result = await verifier.verify_transaction(tx_hash, expected_amount=10.0)
    
    if result['verified']:
        # Auto-approve (optional)
        await update.message.reply_text(
            "✅ Payment verified! Now let's set up your bot...\n\n"
            "What AI provider will you use?\n"
            "(OpenAI / Anthropic / Bailian / Other)"
        )
        # Update user state to onboarding
        # Continue deployment flow
        
    else:
        # Manual review needed
        await update.message.reply_text(
            "⏳ Payment received! Please wait for verification.\n\n"
            f"TX Hash: `{tx_hash}`\n\n"
            "I'll notify you once verified (usually 5-30 minutes).",
            parse_mode='Markdown'
        )
        
        # Notify admin (you)
        await context.bot.send_message(
            chat_id=ADMIN_TELEGRAM_ID,
            text=f"🔔 New Payment Verification Needed\n\n"
                 f"User: @{update.message.from_user.username} ({user_id})\n"
                 f"TX Hash: `{tx_hash}`\n"
                 f"Status: {result.get('error', 'Unknown')}\n\n"
                 f"Reply /approve {user_id} or /reject {user_id}",
            parse_mode='Markdown'
        )
        
        # Store payment as pending
        db.save_payment(user_id, tx_hash, amount=10.0, status='pending')
```

---

## 🚀 Deployment on Hetzner

### Server Setup Script

```bash
#!/bin/bash
# scripts/setup.sh

set -e

echo "🚀 Setting up NanoClaw Bot Service..."

# Update system
sudo apt update && sudo apt upgrade -y

# Install Python 3.11
sudo apt install -y python3.11 python3.11-venv python3.11-pip

# Install Nginx
sudo apt install -y nginx

# Install SQLite
sudo apt install -y sqlite3

# Create user
sudo useradd -m -s /bin/bash nanoclaw
sudo usermod -aG sudo nanoclaw

# Create directories
sudo mkdir -p /home/nanoclaw/bot
sudo mkdir -p /home/nanoclaw/data
sudo mkdir -p /home/nanoclaw/data/logs
sudo chown -R nanoclaw:nanoclaw /home/nanoclaw

# Switch to nanoclaw user
sudo -u nanoclaw bash << 'EOF'
cd /home/nanoclaw

# Create virtual environment
python3.11 -m venv venv
source venv/bin/activate

# Install dependencies
pip install --upgrade pip
pip install python-telegram-bot==20.7
pip install sqlalchemy==2.0.23
pip install cryptography==41.0.7
pip install aiohttp==3.9.1
pip install fastapi==0.109.0
pip install uvicorn==0.27.0

# Create .env file
cat > .env << 'ENVEOF'
TELEGRAM_BOT_TOKEN=YOUR_BOT_TOKEN_HERE
USDT_WALLET_ADDRESS=YOUR_USDT_ADDRESS_HERE
ENCRYPTION_MASTER_PASSWORD=GENERATE_SECURE_PASSWORD_HERE
DATABASE_PATH=/home/nanoclaw/data/nanoclaw.db
LOG_LEVEL=INFO
ADMIN_TELEGRAM_ID=YOUR_TELEGRAM_ID
ENVEOF

chmod 600 .env

# Initialize database
python3.11 -c "from core.database import init_db; init_db()"

echo "✅ Setup complete!"
EOF

# Install systemd services
sudo cp /home/nanoclaw/systemd/nanoclaw-bot.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable nanoclaw-bot
sudo systemctl start nanoclaw-bot

# Setup Nginx (if using webhooks)
sudo cp /home/nanoclaw/nginx/nanoclaw.conf /etc/nginx/sites-available/
sudo ln -sf /etc/nginx/sites-available/nanoclaw.conf /etc/nginx/sites-enabled/
sudo systemctl restart nginx

echo "🎉 NanoClaw Bot Service is running!"
echo "Check status: sudo systemctl status nanoclaw-bot"
echo "View logs: sudo journalctl -u nanoclaw-bot -f"
```

### Systemd Service File

```ini
# systemd/nanoclaw-bot.service
[Unit]
Description=NanoClaw Telegram Bot Service
After=network.target

[Service]
Type=simple
User=nanoclaw
Group=nanoclaw
WorkingDirectory=/home/nanoclaw
Environment="PATH=/home/nanoclaw/venv/bin"
ExecStart=/home/nanoclaw/venv/bin/python3.11 -m bot.main
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal
SyslogIdentifier=nanoclaw-bot

# Security hardening
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

---

## 📊 Monitoring & Logging

### Logging Configuration

```python
# utils/logging.py
import logging
import sys
from logging.handlers import RotatingFileHandler
from datetime import datetime

def setup_logging(log_file: str = '/home/nanoclaw/data/logs/bot.log'):
    """
    Setup logging with rotation.
    """
    # Create formatter
    formatter = logging.Formatter(
        '%(asctime)s - %(name)s - %(levelname)s - %(message)s',
        datefmt='%Y-%m-%d %H:%M:%S'
    )
    
    # Console handler
    console_handler = logging.StreamHandler(sys.stdout)
    console_handler.setFormatter(formatter)
    console_handler.setLevel(logging.INFO)
    
    # File handler (rotating)
    file_handler = RotatingFileHandler(
        log_file,
        maxBytes=10*1024*1024,  # 10 MB
        backupCount=5
    )
    file_handler.setFormatter(formatter)
    file_handler.setLevel(logging.DEBUG)
    
    # Root logger
    logging.basicConfig(
        level=logging.DEBUG,
        handlers=[console_handler, file_handler]
    )
    
    # Reduce noise from libraries
    logging.getLogger('httpx').setLevel(logging.WARNING)
    logging.getLogger('telegram').setLevel(logging.WARNING)
    
    logger = logging.getLogger('nanoclaw')
    logger.info("NanoClaw Bot Service starting...")
    
    return logger
```

### Key Metrics to Track

```python
# utils/metrics.py
from prometheus_client import Counter, Gauge, Histogram
import time

# Metrics
user_signups = Counter('nanoclaw_user_signups_total', 'Total user signups')
payments_received = Counter('nanoclaw_payments_total', 'Total payments', ['status'])
active_bots = Gauge('nanoclaw_active_bots', 'Number of active bots')
messages_processed = Counter('nanoclaw_messages_total', 'Total messages processed', ['bot_id'])
response_time = Histogram('nanoclaw_response_seconds', 'AI response time')

# Usage
def track_signup():
    user_signups.inc()

def track_payment(status: str):
    payments_received.labels(status=status).inc()

def track_message(bot_id: int):
    messages_processed.labels(bot_id=bot_id).inc()

def track_response(func):
    """Decorator to track response time"""
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        response_time.observe(time.time() - start)
        return result
    return wrapper
```

---

## 🎯 Development Phases

### Phase 1: MVP (Days 1-3)
- [ ] Project structure setup
- [ ] Database models
- [ ] Basic bot commands (/start, /pricing, /deposit)
- [ ] Payment verification (manual)
- [ ] Bot deployment logic
- [ ] Encryption for API keys
- [ ] Systemd service
- **Launch with first test user**

### Phase 2: Polish (Days 4-7)
- [ ] /status command
- [ ] Admin notifications
- [ ] Error handling
- [ ] Logging
- [ ] Backup script
- [ ] Documentation
- **Launch publicly**

### Phase 3: Scale (Week 2-4)
- [ ] Usage tracking
- [ ] Rate limiting
- [ ] Admin dashboard
- [ ] Automated tests
- [ ] Monitoring (Prometheus/Grafana)
- **Goal: 50 paying users**

---

## 💸 Cost Breakdown

| Item | Monthly Cost |
|------|--------------|
| Hetzner Server | ~$20 (you already have) |
| Domain (optional) | $1.50 |
| Payment Fees | 0% (direct wallet) |
| **Total** | **~$21.50** |

**Break-even:** 3 users ($30 revenue - $21.50 cost = $8.50 profit)

**At 50 users:** $500 revenue - $21.50 cost = **$478.50 profit/month**

**At 100 users:** $1,000 revenue - $21.50 cost = **$978.50 profit/month**

---

## 🔥 Next Steps

1. **Create Telegram bot** via @BotFather → Get token
2. **Generate USDT wallet address** (TRC20)
3. **Clone project structure** on your Hetzner server
4. **Run setup script**
5. **Test with your own account**
6. **Launch!**

Ready to start coding? I can scaffold the entire project for you right now. Just say go! 🚀
