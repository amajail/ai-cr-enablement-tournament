# Deploying to Microsoft 365 Copilot
**How to bring the C&R Multi-Agent System to Microsoft 365 Copilot**

---

## How the System Maps to M365 Copilot

| This Project | Microsoft 365 Copilot Equivalent |
|-------------|----------------------------------|
| `orchestrator.md` | Declarative Agent manifest + instructions |
| `agents/*.md` | Separate Declarative Agents, each with its own instructions |
| `skills/*.md` | Actions (API plugins or Power Automate flows) |
| Plain English HR request | Copilot chat in Teams / Microsoft 365 |

---

## Two Deployment Paths

### Path 1 — Declarative Agents (closest to this architecture)
Microsoft lets you define a custom Copilot agent with a JSON manifest + a markdown instruction file.

**Folder structure:**
```
my-risk-scorer-agent/
├── manifest.json        ← agent metadata, name, description
├── instructions.md      ← content from agents/risk-scorer.md
└── actions/             ← API plugin connecting to HRIS
```

**How to deploy:**
1. Create the manifest.json (see format below)
2. Copy the relevant `agents/*.md` content into `instructions.md`
3. Package as a Teams App (.zip)
4. Upload via Teams App Catalog or Microsoft 365 Admin Center
5. HR opens Teams, types a question — your agent answers

**manifest.json format:**
```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/copilot/declarative-agent/v1.0/schema.json",
  "version": "v1.0",
  "name": "C&R Risk Scorer",
  "description": "Predicts employee flight risk and recommends retention actions",
  "instructions": "$[file('instructions.md')]",
  "capabilities": [
    {
      "name": "WebSearch"
    }
  ],
  "actions": [
    {
      "id": "hris-connector",
      "file": "actions/hris-plugin.json"
    }
  ]
}
```

---

### Path 2 — Copilot Studio (recommended for tournament demo)
Microsoft Copilot Studio is a visual low-code builder. No code required, working demo in hours.

**Steps:**
1. Go to [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com)
2. Create a new agent
3. Paste `orchestrator.md` content as the agent's system instructions
4. Add **Knowledge Sources:**
   - Upload all `agents/*.md` files
   - Upload all `skills/*.md` files
   - Or store in SharePoint and connect the library
5. Add **Actions:**
   - Connect to Workday / SAP SuccessFactors via pre-built connectors
   - Or use an Excel file with synthetic employee data for the demo
6. Publish to Microsoft Teams
7. HR types questions in Teams chat — agent responds using your markdown logic

**Why Copilot Studio for the tournament:**
- No code, no deployment pipeline — live in the same day
- Visual interface makes the demo easy to explain to judges
- Pre-built connectors for HR systems (Workday, ServiceNow, etc.)
- Easy to show the "edit a markdown file → behavior changes" story

---

## Tournament Demo Script

**The pitch:**
> "We defined every agent's behavior in a markdown file — version-controlled in GitHub.
> We published it to Microsoft 365 Copilot in one click.
> HR can now edit agent behavior by editing a text file, committing it, and it's live in Teams."

**Live demo flow:**
1. Open Teams — show the C&R Copilot agent in the chat sidebar
2. Type: *"Who on the engineering team is at highest risk of leaving?"*
   → Agent returns ranked risk list with drivers (powered by `risk-scorer.md` + `score-flight-risk.md`)
3. Type: *"Draft a retention letter for the top risk employee with a 7% raise"*
   → Agent hands off to comms-writer, returns a ready-to-send letter
4. Open GitHub — show the `agents/risk-scorer.md` file
   → "This is the entire brain of that agent. Any HR professional can read and edit it."
5. Edit one line in the markdown, show the change in git, redeploy in Copilot Studio (2 clicks)
   → "This is how you maintain and evolve the system — no engineers needed."

---

## Data Connections for Production

| Data Need | Connector |
|-----------|-----------|
| Employee profiles, salary, tenure | Workday / SAP SuccessFactors connector in Copilot Studio |
| Performance ratings | SuccessFactors / Cornerstone connector |
| Engagement survey scores | Glint / Viva Engage connector |
| Market benchmarks | Custom API plugin (Radford, Mercer, or Glassdoor API) |
| Benefits enrollment | Benefitfocus / Businessolver connector |

For demo purposes, all of the above can be replaced with a single Excel file uploaded to SharePoint.

---

## Recommended Architecture for Production

```
GitHub (source of truth)
    └── agents/*.md + skills/*.md
           │
           ▼ (CI/CD sync)
    SharePoint Knowledge Library
           │
           ▼ (knowledge source)
    Copilot Studio Agent
           │
           ▼ (published to)
    Microsoft Teams — HR Chat Interface
           │
           ├── Actions → HRIS API (Workday/SAP)
           ├── Actions → Market Benchmark API
           └── Actions → Power Automate (for approvals/alerts)
```

**Key benefit of this architecture:**
- GitHub is the single source of truth for agent behavior
- Changes to `.md` files flow automatically to Copilot via SharePoint sync
- No separate deployment pipeline — edit markdown, push to git, SharePoint syncs, agent updates

---

## Prerequisites
- Microsoft 365 Copilot license (for declarative agents)
- Copilot Studio license (or included in M365 Copilot E3/E5)
- Teams Admin access (to publish the agent to your organization)
- SharePoint site (for knowledge source hosting)

---

*Reference: [Microsoft Declarative Agents Docs](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/declarative-agent-manifest)*
*Reference: [Copilot Studio Docs](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)*
