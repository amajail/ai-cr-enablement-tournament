# Plan: Multi-Agent C&R Assistant — Markdown-Driven
**AI Enablement Tournament — Compensation & Rewards**
*Date: 2026-04-26*

---

## 1. Inspiration
Tools like **Claude Code** (`CLAUDE.md`) and **GitHub Copilot** (`.github/copilot-instructions.md`) prove that defining AI behavior in markdown files is powerful: it's human-readable, version-controlled, and editable without code. This plan applies that same philosophy to a multi-agent system for Compensation & Rewards.

---

## 2. Core Concept
A multi-agent orchestration system where every agent and every skill is defined in a `.md` file. An **orchestrator agent** reads these files at runtime, understands what each agent can do, and routes HR requests to the right agent + skill combination. HR professionals interact in plain English — the system figures out the rest.

---

## 3. Why Markdown-Driven?
| Property | Benefit |
|----------|---------|
| Human-readable | HR can understand exactly what each agent does |
| Version-controlled | Git history tracks how agent behavior evolves over time |
| Non-technical editable | HR or C&R team can tune agent behavior without engineering support |
| Auditable | No black box — all logic is reviewable in plain text |
| Composable | Skills can be mixed and matched across agents |
| Familiar pattern | Mirrors Claude Code and GitHub Copilot — battle-tested concept |

---

## 4. Folder Structure
```
cr-agent-system/
│
├── orchestrator.md              ← Master agent: reads all agents & skills, routes requests
│
├── agents/
│   ├── market-analyst.md        ← Pulls and interprets external salary benchmark data
│   ├── risk-scorer.md           ← Calculates flight risk score per employee
│   ├── rewards-advisor.md       ← Generates personalized total rewards recommendations
│   ├── equity-auditor.md        ← Detects pay gaps and compliance issues
│   └── comms-writer.md          ← Drafts compensation letters and HR communications
│
└── skills/
    ├── fetch-market-benchmarks.md
    ├── calculate-compa-ratio.md
    ├── score-flight-risk.md
    ├── generate-reward-recommendation.md
    └── detect-pay-gap.md
```

---

## 5. How Each File Works

### orchestrator.md
Defines the meta-agent that:
- Loads all agent and skill definitions at startup
- Parses HR requests in natural language
- Selects which agent(s) to invoke and which skill(s) to apply
- Coordinates multi-step tasks across agents (e.g. risk-scorer + comms-writer working together)
- Returns a unified response to the HR user

### Agent Files (agents/*.md)
Each agent file defines:
- **Role:** What this agent's job is
- **Expertise:** Domain knowledge it applies
- **Available skills:** Which skill files it can invoke
- **Input format:** What data/context it expects
- **Output format:** What it returns
- **Constraints:** What it must never do (guardrails)
- **Tone/style:** How it communicates (e.g. comms-writer is empathetic, equity-auditor is precise)

### Skill Files (skills/*.md)
Each skill file defines:
- **Purpose:** What this skill does
- **Steps:** The logic or algorithm, written in plain English
- **Data inputs:** What data sources or fields are needed
- **Computation:** Formulas, rules, or model calls
- **Output:** What the skill returns
- **Edge cases:** How to handle missing data or anomalies

---

## 6. Example Agent File

**`agents/risk-scorer.md`**
```markdown
# Agent: Risk Scorer

## Role
Predict the probability that an employee will voluntarily leave within the next 90 days.

## Expertise
- Compensation benchmarking
- Employee engagement signals
- Attrition pattern analysis

## Available Skills
- skills/score-flight-risk.md
- skills/calculate-compa-ratio.md
- skills/fetch-market-benchmarks.md

## Input
- Employee ID or profile (tenure, salary, band, last raise date, performance rating, engagement score)

## Output
- Risk score: 0–100
- Risk tier: Low / Medium / High / Critical
- Top 3 drivers of risk (explained in plain English)
- Recommended action for HRBP

## Constraints
- Never expose individual risk scores to the employee's direct manager without HRBP approval
- Never use protected class attributes (gender, ethnicity, age) as direct scoring inputs
- Always include an explainability summary with every score

## Tone
Precise, factual, action-oriented.
```

---

## 7. Example Skill File

**`skills/score-flight-risk.md`**
```markdown
# Skill: Score Flight Risk

## Purpose
Calculate a composite flight risk score for an employee based on internal and external signals.

## Data Inputs
- Current salary and salary band position (compa-ratio)
- Months since last salary increase
- Last performance rating
- Engagement survey score (most recent)
- Tenure in current role
- Market P50 salary for this role/level/location

## Computation
1. Calculate compa-ratio: (current salary / market P50) × 100
2. Score compensation risk: if compa-ratio < 85 → high risk; 85–95 → medium; >95 → low
3. Score career risk: if tenure in role > 24 months without promotion → elevated
4. Score engagement risk: map survey score to risk tier using defined thresholds
5. Aggregate: weighted sum (comp 40%, career 25%, engagement 20%, market pull 15%)
6. Normalize to 0–100 scale

## Output
- Raw score (0–100)
- Component breakdown (comp, career, engagement, market)

## Edge Cases
- Missing engagement score: use team average as fallback, flag as estimated
- New hire (<6 months): suppress score, return "insufficient data"
- Recent raise (<3 months ago): apply 10-point risk reduction modifier
```

---

## 8. Example User Interactions

**HR asks:** *"Who on the engineering team is at highest risk of leaving?"*
→ Orchestrator invokes **risk-scorer** agent with **score-flight-risk** + **fetch-market-benchmarks** skills
→ Returns ranked list with risk tiers and drivers

**HR asks:** *"Draft a compensation adjustment letter for Maria Silva with a 8% increase."*
→ Orchestrator invokes **comms-writer** agent
→ Returns a professional, empathetic letter ready to send

**HR asks:** *"Are there any pay equity issues in the LATAM region?"*
→ Orchestrator invokes **equity-auditor** agent with **detect-pay-gap** skill
→ Returns flagged cases with statistical significance and recommended actions

**HR asks:** *"Maria is at high flight risk — what should I do?"*
→ Orchestrator invokes **risk-scorer** (explain drivers) + **rewards-advisor** (recommend package adjustment) + **comms-writer** (draft retention conversation guide)
→ Multi-agent pipeline, single unified response

---

## 9. Implementation Roadmap

### Phase 1 — Define the Schema (Week 1–2)
- [ ] Design the markdown schema for agent and skill files (fields, format, conventions)
- [ ] Write all 5 agent files and 5 skill files as plain markdown
- [ ] Define orchestrator routing logic in orchestrator.md
- [ ] Review with C&R team for domain accuracy

### Phase 2 — Build the Orchestrator (Week 3–5)
- [ ] Build orchestrator that parses agent/skill `.md` files at startup
- [ ] Implement natural language router (LLM-based intent classification)
- [ ] Connect orchestrator to individual agent runners
- [ ] Implement skill executor: reads skill `.md` and applies logic (LLM + rules engine)

### Phase 3 — Connect Data (Week 6–8)
- [ ] Integrate HRIS data feed (employee profiles, compensation, performance)
- [ ] Integrate market benchmark API
- [ ] Build data privacy layer (anonymization, role-based access)
- [ ] Connect agents to live data sources

### Phase 4 — Interface & Demo (Week 9–11)
- [ ] Build HR chat interface (web app or Teams bot)
- [ ] Implement response formatting (tables, risk cards, letter templates)
- [ ] Run end-to-end tests with synthetic employee data
- [ ] Pilot with 1–2 HRBPs

### Phase 5 — Tournament Prep (Week 12)
- [ ] Package demo with synthetic data
- [ ] Prepare live demo walkthrough script
- [ ] Build "under the hood" slide showing how markdown files drive agent behavior
- [ ] Prepare ROI and scalability narrative

---

## 10. Tech Stack Options
| Layer | Option A (Lightweight) | Option B (Production-Grade) |
|-------|----------------------|----------------------------|
| Orchestrator | Claude API with function calling | LangGraph / CrewAI |
| Agent runtime | Claude API (one call per agent) | Separate microservices per agent |
| Skill execution | LLM interprets skill `.md` | Hybrid: LLM + deterministic code |
| Interface | Streamlit / Teams bot | Custom React app |
| Data | CSV / Excel files | HRIS API integration |
| Hosting | Local / Replit (demo) | Azure / AWS (production) |

---

## 11. Team & Roles
| Role | Responsibility |
|------|---------------|
| C&R Analyst (you) | Author all agent and skill `.md` files; validate domain logic |
| AI Engineer | Build orchestrator, agent runners, skill executor |
| Data Engineer | HRIS integration, data pipeline, privacy layer |
| UX Designer | Chat interface, response formatting |
| HRBP (pilot user) | Validate agent outputs, test real-world scenarios |

---

## 12. Success Metrics
| Metric | Target |
|--------|--------|
| Tasks handled correctly by orchestrator | >85% accuracy on test scenarios |
| Time to add a new agent or skill | <30 minutes (edit a `.md` file) |
| HR user satisfaction with responses | >4/5 score |
| Reduction in manual HR report generation time | -50% |
| Tournament judges' comprehension of system | Can explain it in 1 sentence after demo |

---

## 13. Why This Wins the Tournament
- **Novel architecture** — nobody else will bring a markdown-driven multi-agent system
- **Immediately recognizable** — judges who know Claude or Copilot will get it instantly
- **Covers both Option 2 and Option 3** — this system subsumes the personalization engine and the retention risk alerter as individual agents
- **Extensible** — adding a new capability means writing one `.md` file, not re-architecting the system
- **Democratizes AI** — HR team can own and evolve the agents without depending on engineering
- **Great demo story** — show the markdown file, show the chat, show the output — the "aha" moment is instant
