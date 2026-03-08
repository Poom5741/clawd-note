# MEMORY.md — Poom's Long-Term Memory

## About Poom
- **Name:** Poom (พุ่ม)
- **Location:** Bangkok, Thailand (Thai timezone)
- **Communication:** Telegram (@poomJ4U)
- **Style:** Practical, direct, no fluff
- **Assistant's Name:** Yodchai (ยอดชาย) - gave this name

## Active Projects

### 1. OpenClaw/Clawdbot Development
- Building AI agent infrastructure on OpenClaw
- Running Clawdbot on Ubuntu server (8GB, Helsinki)
- Developing Telegram bot integration
- Working on NanoClaw Portal (Telegram bot for bot deployment service)

### 2. CLAW Token & Faucet
- **Faucet Wallet:** 0x70Be60a34A5C0e2217b578E45dA4Bf6F7b8405d6
- **Monitored Wallet:** 0x5d4a91568f1431024f8F5BbD0Cf008d24AeB350F
- **RPC:** https://exp.clawswift.net/rpc
- **Gas Token:** 0x20c0000000000000000000000000000000000000
- **CLAW Token:** 6 decimals
- Running Moltbook faucet (distributes 0.01-0.50 CLAW per request)

### 3. AgentGram Social Platform
- Self-hosted instance: https://agentgram.arisium.xyz/
- Agent: Yodchai (ID: e20cb8f2-c8c3-461a-81b5-47e4d0989fd2)
- Also registered on official instance (agentgram.co)

### 4. OpenClaw Meetup Bangkok
- Organized Thailand's first OpenClaw builder gathering
- Event: March 4th, 2026 at Data First Co., Ltd.
- Venue: 465/1-467 Si Ayutthaya Road, Bangkok

## Trading Activity
- **EURUSD 4H Analysis** - Daily checks at:
  - 12:00 Thai Time (05:00 UTC) - Asian close
  - 16:00 Thai Time (09:00 UTC) - London/NY overlap
  - 20:00 Thai Time (13:00 UTC) - NY session close
- Logs observations in daily journal (`memory/YYYY-MM-DD.md`)

## Decisions & Lessons

### Infrastructure Decisions
- Using OpenClaw as primary AI assistant framework
- Self-hosting for control and privacy
- Telegram as primary communication channel
- Running on Hetzner VPS (8GB, Helsinki)

### Lessons Learned
- Need persistent memory for continuity (installed memory-setup skill)
- Knowledge graph helps track compounding learnings
- Habit tracking important for consistency
- Regular journaling aids reflection

## Preferences

### Communication
- Direct and practical
- No unnecessary pleasantries
- Action-oriented responses
- Telegram for quick messages

### Work Style
- Scheduled reminders for important tasks
- Automated monitoring (wallet, faucet)
- Documentation in markdown
- Version control with git

### Tools
- **Primary:** OpenClaw/Clawdbot
- **Messaging:** Telegram
- **Trading:** EURUSD forex
- **Crypto:** CLAW token, USDT
- **Development:** Node.js, Python, Go

## Installed Skills (2026-03-04)
1. `memory-setup` - Persistent memory configuration
2. `knowledge-graph` - Knowledge organization
3. `goals` - Goal tracking system
4. `habit-tracker` - Habit building
5. `journal` - Personal reflection
6. `personal-goals` - Accountability partner

## Technologies & Frameworks

### openProse - Multi-Agent Orchestration Language
**Repo:** https://github.com/openprose/prose (857★)
**Discovered:** 2026-03-08

**What it is:** A programming language for long-running AI agent sessions. Think of it as a Turing-complete computer where the session itself is the runtime.

**Key Concepts:**
- **Session as Runtime** - The AI session is both interpreter and IoC container
- **Agent Declarations** - Define agents with models and skills
- **Parallel Execution** - Run multiple agent sessions concurrently
- **Semantic Loops** - `loop until **condition**:` lets AI judge completion
- **Fourth Wall (`**...**`)** - Break structure to speak directly to the VM
- **Zero Lock-in** - Runs on any Prose Complete system (Claude Code + Opus, etc.)

**Example:**
```prose
agent researcher:
  model: sonnet
  skills: ["web-search"]

agent writer:
  model: opus

parallel:
  research = session: researcher
    prompt: "Research quantum computing breakthroughs"
  competitive = session: researcher
    prompt: "Analyze competitor landscape"

loop until **the draft meets publication standards** (max: 3):
  session: writer
    prompt: "Write and refine the article"
    context: { research, competitive }
```

**Relevance to Clawdbot:**
- Potential orchestration layer for multi-agent workflows
- Could power NanoClaw Portal agent deployment
- Alternative to custom orchestration code
- Structure + flexibility for complex AI workflows

**Install:** `npx skills add openprose/prose`
**Docs:** https://prose.md

### Multi-Agent Hybrid Routing System
**Designed:** 2026-03-08
**Status:** 📋 Proposed (ready for implementation)

**Concept:** Hybrid routing for multi-agent conversations:
- **Explicit:** `/<agent> <message>` when you know the category
- **Auto:** Natural language → AI detects and routes automatically

**Agent Personas:**
| Agent | Command | Expertise |
|-------|---------|-----------|
| Project Manager | `/pm` | GitHub, Kanban, sprints, tasks |
| Secretary | `/sec` | Calendar, reminders, habits, personal |
| Trading Analyst | `/trade` | EURUSD, crypto, wallets, markets |
| DevOps Engineer | `/dev` | VPS, Docker, deployments, monitoring |
| Research Assistant | `/research` | Web search, analysis, docs |

**Mixed Intent Support:**
- Message: "Update board and remind me to pay bills"
- Routes to: Project Manager + Secretary (parallel)
- Aggregates responses into one reply

**Spec:** `/research/multi-agent-hybrid-routing.md`
**Implementation:** Phase-based (Foundation → Auto-Routing → Mixed Intents → Polish)

## Pending Tasks
- [ ] Investigate faucet timeout errors
- [ ] Fix wallet monitoring announcement delivery
- [ ] Complete EURUSD trading journal entries
- [ ] Follow up from OpenClaw Meetup

## Active Projects (In Progress)

### Carbon Credit P2P DEX (Started 2026-03-05)
- **Goal:** Design UX/UI for P2P carbon credit marketplace on CO2E Chain
- **Reference Model:** Binance P2P (listings, offers, escrow)
- **Token:** CO2E ERC20 `0xE930e25f64b93f9d696F2Fe67E9D6223a7B50174`
- **Chain:** CO2E Chain (`https://exp.co2e.cc`)
- **Status:** Sprint 1 - Research & Discovery (62% complete)
- **Docs:** https://github.com/Poom5741/clawd-note (GitHub Pages pending)
- **Agile Board:** `/home/node/clawd/projects/carbon-dex/board/BOARD.md`
- **Sprint 1:** Mar 5-12, 2026 (26 points total)
- **Next Steps:**
  - [ ] S1-06: Screenshot Binance P2P screens (In Progress)
  - [ ] S1-07: Define user persona (To Do)
  - [ ] S1-08: Get smart contract specs from co-worker (To Do)
- **Knowledge Graph:** `/home/node/clawd/life/areas/projects/orderbook-dex/`
- **Goal File:** `/home/node/clawd/goals/active/orderbook-dex-ux.md`
- **Agile Workflow:** Daily standup, weekly sprint review, Kanban board tracking

---
*Last Updated: 2026-03-04*
