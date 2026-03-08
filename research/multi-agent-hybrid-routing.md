# Multi-Agent Hybrid Routing System

**Created:** 2026-03-08
**Status:** 📋 Proposed Design
**Priority:** High

---

## 🎯 Goal

Enable seamless interaction with multiple specialized AI agents through a **hybrid routing system** — explicit routing when user knows the category, automatic routing when context is mixed or unclear.

---

## 🎭 Agent Personas

| Agent | Command | Expertise | Tone |
|-------|---------|-----------|------|
| **Project Manager** | `/pm` | GitHub, Kanban, sprints, tasks, documentation | Professional, structured |
| **Secretary** | `/sec` | Calendar, reminders, habits, journal, personal admin | Friendly, proactive |
| **Trading Analyst** | `/trade` | EURUSD, crypto, wallets, market analysis | Analytical, data-driven |
| **DevOps Engineer** | `/dev` | VPS, Docker, deployments, monitoring, logs | Technical, precise |
| **Research Assistant** | `/research` | Web search, competitive analysis, documentation | Curious, thorough |

---

## 🔄 Routing Modes

### Mode 1: Explicit Routing (User-Initiated)

**Syntax:** `/<agent> <message>`

**Examples:**
```
/pm "Move S1-09 to Done on the Kanban board"
/sec "Schedule dentist appointment for next Tuesday 3pm"
/trade "Analyze EURUSD 4H candle close"
/dev "Check disk usage on the VPS"
```

**Behavior:**
- Bypass intent detection
- Route directly to specified agent
- Agent responds in its persona

---

### Mode 2: Automatic Routing (System-Initiated)

**Syntax:** Natural language (no prefix)

**Examples:**
```
"Update the project board and remind me to call mom"
"Check my wallet balance and log today's journal entry"
```

**Behavior:**
1. **Intent Detection** — AI classifier analyzes message
2. **Single Intent** → Route to one agent
3. **Mixed Intents** → Split and route to multiple agents
4. **Aggregate Responses** → Combine into coherent reply

---

## 🧠 Intent Detection System

### Classifier Prompt
```
Analyze this user message and detect intents:

Message: "{user_message}"

Available Agents:
- project_manager: GitHub, Kanban, sprints, tasks, documentation
- secretary: Calendar, reminders, habits, journal, personal admin
- trading_analyst: EURUSD, crypto, wallets, market analysis
- devops: VPS, Docker, deployments, monitoring, logs
- research: Web search, competitive analysis, documentation

Output JSON:
{
  "intents": [
    {"agent": "project_manager", "confidence": 0.95, "task": "..."},
    {"agent": "secretary", "confidence": 0.87, "task": "..."}
  ],
  "is_mixed": true
}
```

### Confidence Thresholds
| Confidence | Action |
|------------|--------|
| > 0.80 | Auto-route (high confidence) |
| 0.50 - 0.80 | Ask for confirmation |
| < 0.50 | Default to main agent (Yodchai) |

---

## 📦 Message Flow

### Single Intent Flow
```
User → "Check EURUSD 4H candle"
       ↓
Intent Detector → trading_analyst (0.92)
       ↓
Trading Analyst → Analyzes chart, responds
       ↓
User ← "EURUSD 4H closed bullish at 1.0850..."
```

### Mixed Intent Flow
```
User → "Update Kanban board and remind me to pay bills"
       ↓
Intent Detector → [project_manager (0.94), secretary (0.89)]
       ↓
Parallel Execution:
  - Project Manager: Updates board
  - Secretary: Creates reminder
       ↓
Response Aggregator → Combines responses
       ↓
User ← "✅ Board updated! Also set bill payment reminder..."
```

---

## 🗂️ Context Management

### Per-Agent Memory
Each agent maintains separate context:
```
/project_manager/context.md  → Work projects, GitHub, sprints
/secretary/context.md        → Personal tasks, calendar, habits
/trading_analyst/context.md  → Trading positions, watchlist, wallets
/devops/context.md           → Server configs, deployments, logs
```

### Shared Context (When Needed)
```
/shared/context.md → User preferences, timezone, communication style
```

---

## 💬 Response Aggregation

For mixed intents, combine responses coherently:

**Template:**
```
{agent1_response}

---

{agent2_response}

---

{agent3_response}

---
📋 Summary:
- ✅ {task1}
- ✅ {task2}
- ⏳ {task3}
```

---

## 🛠️ Implementation Options

### Option A: openProse-Based
```prose
agent project_manager:
  model: opus
  persona: "Professional PM, GitHub expert"

agent secretary:
  model: sonnet
  persona: "Friendly personal assistant"

# Router
session "Detect intents"
if **work related**: resume: project_manager
if **personal**: resume: secretary
```

**Pros:** Declarative, zero lock-in
**Cons:** Requires openProse skill installation

### Option B: Custom Router (Node.js)
```javascript
class AgentRouter {
  async route(message) {
    const intents = await this.detectIntents(message);
    if (intents.is_mixed) {
      return await this.parallelExecute(intents);
    }
    return await this.executeSingle(intents[0]);
  }
}
```

**Pros:** Full control, customizable
**Cons:** More code to maintain

### Option C: OpenClaw Native
Use OpenClaw's session routing + subagents

**Pros:** Integrated with existing infrastructure
**Cons:** May need OpenClaw modifications

---

## 📋 Implementation Checklist

### Phase 1: Foundation
- [ ] Define agent personas and contexts
- [ ] Create intent detection prompt
- [ ] Set up per-agent memory structure
- [ ] Test with explicit routing (`/pm`, `/sec`, etc.)

### Phase 2: Auto-Routing
- [ ] Implement intent classifier
- [ ] Add confidence thresholds
- [ ] Handle single-intent routing
- [ ] Test with natural language messages

### Phase 3: Mixed Intents
- [ ] Implement parallel execution
- [ ] Build response aggregator
- [ ] Handle conflicts/dependencies
- [ ] Test with complex multi-intent messages

### Phase 4: Polish
- [ ] Add Telegram commands (`/pm`, `/sec`, `/trade`)
- [ ] Create agent switch UI (inline buttons)
- [ ] Document usage for user
- [ ] Performance optimization

---

## 🎯 Success Metrics

| Metric | Target |
|--------|--------|
| Intent Detection Accuracy | > 90% |
| Response Time (single) | < 5 seconds |
| Response Time (mixed) | < 15 seconds |
| User Satisfaction | > 4/5 rating |

---

## 🔗 Related

- openProse Research: `/research/openprose-notes.md`
- MEMORY.md: Technologies & Frameworks section
- GitHub Project: Add as new epic/issue

---

*Last updated: 2026-03-08*
