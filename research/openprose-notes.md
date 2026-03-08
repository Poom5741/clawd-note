# openProse - Research Notes

**Discovered:** 2026-03-08
**Repo:** https://github.com/openprose/prose (857★)
**Website:** https://prose.md

---

## What is openProse?

> A long-running AI session is a Turing-complete computer. OpenProse is a programming language for it.

OpenProse is a **declarative orchestration language** for multi-agent AI workflows. Instead of writing explicit coordination code, you declare agents and control flow, and an AI session wires them up.

---

## Key Innovations

### 1. Session as Runtime (Intelligent IoC)
Traditional frameworks orchestrate agents from outside. OpenProse runs **inside** the agent session—the session itself is both interpreter and runtime. It understands context and intent, not just matching names.

### 2. The Fourth Wall (`**...**`)
Semantic conditions that let you speak directly to the OpenProse VM:

```prose
loop until **the code is production ready**:
  session "Review and improve"
```

The VM evaluates `**...**` semantically—deciding what "production ready" means based on context.

### 3. Open Standard, Zero Lock-in
Runs on any **Prose Complete** system:
- Claude Code + Opus
- OpenCode + Opus
- Amp + Opus

Your `.prose` files work everywhere. Switch platforms anytime.

### 4. Structure + Flexibility
- **Structure where it matters:** Control flow, agent definitions, parallel execution
- **Flexibility where you want it:** Natural language conditions, context passing

---

## Language Features

| Feature | Example |
|---------|---------|
| Agents | `agent researcher: model: sonnet` |
| Sessions | `session "prompt"` or `session: agent` |
| Persistent Agents | `agent captain: persist: true` / `resume: captain` |
| Parallel | `parallel:` blocks with join strategies |
| Variables | `let x = session "..."` |
| Context | `context: [a, b]` or `context: { a, b }` |
| Fixed Loops | `repeat 3:` and `for item in items:` |
| Unbounded Loops | `loop until **condition**:` |
| Error Handling | `try`/`catch`/`finally`, `retry` |
| Pipelines | `items \| map: session "..."` |

---

## Example Workflow

```prose
# Research and write workflow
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

---

## Installation

```bash
npx skills add openprose/prose
```

Update:
```bash
npx skills update openprose/prose
```

> **Note:** By installing, you agree to their Privacy Policy and Terms of Service.

---

## Relevance to Our Projects

### Clawdbot
- Could replace custom orchestration logic
- Multi-skill coordination becomes declarative
- Persistent agent sessions for ongoing tasks

### NanoClaw Portal
- Agent deployment could use `.prose` specs
- Customer workflows defined in open standard
- Easy to share/export agent configurations

### Carbon Credit DEX
- Research agent + design agent parallel workflow
- Automated user flow validation
- Contract spec analysis pipeline

---

## Next Steps / Experiments

- [ ] Install openProse skill: `npx skills add openprose/prose`
- [ ] Create a simple `.prose` workflow for Clawdbot
- [ ] Test parallel agent execution
- [ ] Experiment with semantic loop conditions
- [ ] Document findings in knowledge graph

---

## Links

- **GitHub:** https://github.com/openprose/prose
- **Website:** https://prose.md
- **Language Spec:** `skills/open-prose/compiler.md`
- **Examples:** `skills/open-prose/examples/`

---

*Last updated: 2026-03-08*
