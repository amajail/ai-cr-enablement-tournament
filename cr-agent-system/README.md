# C&R Multi-Agent System

A markdown-driven multi-agent AI system for Compensation & Rewards. Every agent and every skill is defined in a plain `.md` file — human-readable, version-controlled, and editable by HR professionals without writing code.

Inspired by [Claude Code's `CLAUDE.md`](https://docs.anthropic.com/en/docs/claude-code) and [GitHub Copilot Instructions](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot).

---

## How It Works

An **orchestrator** reads all agent and skill files at startup. When an HR professional asks a question in plain English, the orchestrator routes the request to the right agent(s), applies the appropriate skill(s), and returns a unified response.

```
HR Question (plain English)
        │
        ▼
  orchestrator.md
  (routes the request)
        │
   ┌────┴─────┐
   ▼          ▼
Agent A    Agent B    (one or many agents collaborate)
   │          │
   ▼          ▼
Skill(s)   Skill(s)   (each agent applies relevant skills)
        │
        ▼
  Unified Response → HR
```

---

## Folder Structure

```
cr-agent-system/
├── README.md                        ← you are here
├── orchestrator.md                  ← master routing agent
├── copilot365-integration.md        ← deployment guide for Microsoft 365 Copilot
│
├── agents/
│   ├── market-analyst.md            ← salary benchmarking & market data
│   ├── risk-scorer.md               ← employee flight risk prediction
│   ├── rewards-advisor.md           ← personalized total rewards recommendations
│   ├── equity-auditor.md            ← pay gap detection & compliance
│   └── comms-writer.md              ← HR communication drafting
│
└── skills/
    ├── fetch-market-benchmarks.md   ← retrieve external salary data
    ├── calculate-compa-ratio.md     ← compare employee pay to market midpoint
    ├── score-flight-risk.md         ← compute weighted flight risk score
    ├── generate-reward-recommendation.md  ← personalized benefits logic
    └── detect-pay-gap.md            ← statistical pay equity analysis
```

---

## Agents

| Agent | What It Does |
|-------|-------------|
| `market-analyst` | Retrieves P25/P50/P75/P90 benchmarks for any role, level, and location |
| `risk-scorer` | Predicts probability of an employee leaving within 90 days with explained drivers |
| `rewards-advisor` | Recommends the best benefits mix for each employee based on life stage and utilization |
| `equity-auditor` | Detects statistically significant pay gaps and classifies compliance risk |
| `comms-writer` | Drafts compensation letters, retention guides, and total rewards statements |

---

## Skills

| Skill | What It Does |
|-------|-------------|
| `fetch-market-benchmarks` | Pulls salary data from Radford, Mercer, Glassdoor, LinkedIn Salary |
| `calculate-compa-ratio` | Computes an employee's pay position relative to market P50 |
| `score-flight-risk` | Weighted composite score across compensation, career, and engagement signals |
| `generate-reward-recommendation` | Life-stage segmentation + utilization gap analysis to surface top 3 benefits |
| `detect-pay-gap` | Multivariate regression + statistical significance testing for equity gaps |

---

## Example Interactions

**Retention risk:**
> *"Who on the engineering team is at highest risk of leaving?"*
→ `orchestrator` → `risk-scorer` + `fetch-market-benchmarks` + `score-flight-risk`
→ Ranked list with risk tiers and top drivers per employee

**Personalized rewards:**
> *"What benefits should we offer Maria to improve her engagement?"*
→ `orchestrator` → `rewards-advisor` + `generate-reward-recommendation`
→ Top 3 personalized recommendations with cost impact

**Pay equity:**
> *"Are there pay gaps in the LATAM region?"*
→ `orchestrator` → `equity-auditor` + `detect-pay-gap`
→ Flagged gaps with statistical significance, risk classification, and remediation cost

**End-to-end retention action:**
> *"Maria is at high flight risk — what should I do?"*
→ `orchestrator` → `risk-scorer` + `rewards-advisor` + `comms-writer` (multi-agent pipeline)
→ Risk explanation + recommended package adjustment + draft retention conversation guide

---

## Deployment

### Microsoft 365 Copilot (recommended)
See [`copilot365-integration.md`](./copilot365-integration.md) for full instructions.

**Quick path via Copilot Studio:**
1. Create a new agent at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com)
2. Paste `orchestrator.md` as the agent system instructions
3. Upload `agents/` and `skills/` files as knowledge sources
4. Connect your HRIS via a pre-built connector (Workday, SAP SuccessFactors)
5. Publish to Microsoft Teams

### Claude API
Each `.md` file maps directly to a system prompt. Use the orchestrator as the top-level system prompt and pass agent/skill files as context when routing.

### Any LLM Orchestration Framework
Compatible with LangGraph, CrewAI, AutoGen, or any framework that supports agent definitions via text/structured prompts.

---

## Extending the System

**Add a new agent:** create a new file in `agents/` following this structure:
```markdown
# Agent: [Name]
## Role
## Expertise
## Available Skills
## Input
## Output
## Constraints
## Tone
```

**Add a new skill:** create a new file in `skills/` following this structure:
```markdown
# Skill: [Name]
## Purpose
## Data Inputs
## Steps
## Output
## Edge Cases
```

Then reference the new agent or skill in `orchestrator.md`. No other changes needed.

---

## Design Principles

- **Readable by anyone** — HR professionals can understand and edit agent behavior without engineering support
- **Version-controlled** — git history shows exactly how agent logic evolved over time
- **Auditable** — no black box; every decision can be traced back to a markdown file
- **Composable** — skills are reusable across agents; mix and match as needed
- **Responsible** — every agent file includes explicit ethical constraints and guardrails

---

*Part of the AI Enablement Tournament — Compensation & Rewards | 2026*
