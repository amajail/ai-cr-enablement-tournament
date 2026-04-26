# Plan: Retention Risk & Compensation Alert System
**AI Enablement Tournament — Compensation & Rewards**
*Date: 2026-04-25*

---

## 1. Problem Statement
Regrettable attrition is expensive — replacing an employee costs 50–200% of their annual salary. Yet most companies only react after someone resigns. The root cause is often a compensation gap that widened slowly over time and went unnoticed until it was too late:
- Market rates shift faster than annual review cycles
- Managers don't have real-time visibility into pay positioning
- HR learns about flight risk from exit interviews — too late to act

---

## 2. Vision
A predictive early-warning system that continuously monitors compensation positioning, market data, and behavioral signals — and alerts HR and managers before an employee starts looking elsewhere.

---

## 3. Target Users
| User | Need |
|------|------|
| C&R Team | "Which roles are most underpaid vs. market right now?" |
| HR Business Partner | "Who on my client group is at risk of leaving in the next 90 days?" |
| Manager | "Does my team's pay reflect their performance and market value?" |
| CHRO / Finance | "What is our projected attrition cost, and where should we invest in retention?" |

---

## 4. Solution Architecture

### 4.1 Data Inputs

**Internal signals:**
- Compensation data: current salary, last increase date, increase %, salary band position
- Performance ratings: last 2–3 cycles
- Tenure and time-in-role
- Promotion history
- Engagement survey scores (eNPS, satisfaction)
- Absenteeism / PTO usage patterns
- Internal mobility applications (applied to another role?)
- Manager relationship score (if available)

**External signals:**
- Market salary benchmarks (via APIs: Radford, Mercer, Levels.fyi, Glassdoor, LinkedIn Salary)
- Industry turnover rates by role/level
- Local labor market conditions (unemployment rate, competitor hiring activity)
- Economic indicators (inflation rate — impacts real wage perception)

### 4.2 AI / ML Components
| Component | Purpose | Technique |
|-----------|---------|-----------|
| Flight Risk Scorer | Probability of leaving in next 90 days per employee | Gradient Boosting / XGBoost classification |
| Pay Positioning Monitor | Real-time comparison of employee pay vs. market P50/P75 | Regression + market API integration |
| Compensation Gap Calculator | How far below market is this employee? Projected gap in 12 months? | Time-series forecasting |
| Signal Aggregator | Combine internal + external signals into unified risk score | Weighted feature model |
| Alert Engine | Trigger notifications when risk threshold crossed | Rule-based triggers on model output |
| Scenario Simulator | "If I give this employee a 7% raise, how does their risk score change?" | Counterfactual inference |

### 4.3 Risk Score Dimensions
Each employee gets a composite score built from:
- **Compensation Risk (40%):** pay gap vs. market, time since last raise, compa-ratio
- **Career Risk (25%):** time in role without promotion, performance vs. pay alignment
- **Engagement Risk (20%):** survey scores, absenteeism trends
- **Market Pull Risk (15%):** how hot is the external market for this role/skill set?

### 4.4 Output / Interface
- **Alert dashboard:** Red/Amber/Green risk tiers by employee, team, department
- **Risk detail card:** Per employee — what's driving the score, what's the recommended action
- **Scenario planner:** Simulate compensation adjustments and see projected risk reduction
- **Executive summary:** Monthly attrition cost-at-risk report for CHRO and Finance
- **Integration:** Slack/Teams alert to HRBP when employee crosses risk threshold

---

## 5. Implementation Roadmap

### Phase 1 — Data & Baseline (Weeks 1–3)
- [ ] Audit internal data sources: compensation history, performance, engagement
- [ ] Identify and contract external benchmark data provider (or use free sources for MVP)
- [ ] Define flight risk: validate against historical attrition data — who left in the past 2 years?
- [ ] Establish data governance and access controls (compensation data is highly sensitive)
- [ ] Build labeled dataset: "left within 90 days = 1, stayed = 0" from historical records

### Phase 2 — Model Development (Weeks 4–7)
- [ ] Feature engineering: create composite variables (compa-ratio, months since raise, etc.)
- [ ] Train and validate flight risk classification model on historical data
- [ ] Build market benchmark integration pipeline (automated data pull + refresh schedule)
- [ ] Build compensation gap calculator with 12-month projection
- [ ] Model explainability layer (SHAP values) — HR needs to understand WHY someone is flagged
- [ ] Bias audit: ensure model doesn't systematically flag protected demographic groups

### Phase 3 — Alert System & Dashboard (Weeks 8–10)
- [ ] Build HR dashboard: risk tiers, filters by department/location/job family
- [ ] Build employee risk detail card with recommended action
- [ ] Implement alert engine: email/Slack notification to HRBP on threshold breach
- [ ] Build scenario simulator (compensation adjustment → risk score change)
- [ ] Pilot with 1–2 HR Business Partners on a subset of population

### Phase 4 — Validation & Iteration (Weeks 11–12+)
- [ ] Measure model accuracy: do flagged employees actually leave at higher rates?
- [ ] Gather HRBP feedback on alert relevance and action quality
- [ ] Refine risk weights based on feedback
- [ ] Build ROI case: retention actions taken + estimated cost savings
- [ ] Present at tournament with real or simulated case study

---

## 6. Team & Roles
| Role | Responsibility |
|------|---------------|
| C&R Analyst (you) | Compensation logic, market benchmark interpretation, action recommendations |
| Data Scientist | Flight risk model, feature engineering, explainability, bias audit |
| Data Engineer | Data pipeline, HRIS integration, benchmark API |
| HRIS / IT | Data access, system security, notification integration |
| HR Business Partner (pilot) | Validate alert relevance, test scenario simulator |
| Legal / Privacy | Ensure compliant use of employee behavioral data |

---

## 7. Success Metrics (KPIs)
| Metric | Baseline | Target (6 months) |
|--------|----------|-------------------|
| Regrettable attrition rate | Current % | -20% |
| Model precision (flagged employees who actually left) | N/A | >70% |
| Model recall (% of leavers who were flagged in advance) | N/A | >60% |
| Avg time between alert and retention action | Reactive (post-resignation) | 60+ days proactive |
| Cost of regrettable attrition avoided | Baseline TBD | Quantified ROI |
| HRBP satisfaction with alert quality | N/A | >4/5 score |

---

## 8. Risks & Mitigations
| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| Employee privacy / "surveillance" perception | High | Strict data governance; results visible only to HR, not managers; clear policy |
| Legal risk: using protected class data in model | Medium | Exclude protected attributes as direct features; bias audit mandatory |
| Model false positives: flagging loyal employees | Medium | Tune recall vs. precision tradeoff; require HRBP review before action |
| Manager overreaction to alerts | Medium | Train managers on how to interpret and use alerts; no auto-actions |
| Benchmark data cost / availability | Medium | Start with free/public sources (Glassdoor, LinkedIn Salary) for MVP |
| Historical attrition data too small to train model | Medium | Supplement with synthetic data or industry benchmarks; use rule-based fallback |

---

## 9. Ethical Guardrails
This system handles sensitive data and can affect people's careers. Non-negotiable principles:
- **Transparency:** Employees should know the company uses AI to support compensation decisions (disclosed in HR policy)
- **Human in the loop:** All alerts require HRBP review — no automated compensation changes
- **Fairness:** Regular bias audits; model cannot treat employees differently based on protected characteristics
- **Data minimization:** Use only data necessary for the prediction; no keyloggers, email monitoring, or surveillance-style inputs
- **Right to explanation:** If an employee asks why they received or didn't receive a raise, HR can explain (SHAP-based reasoning)

---

## 10. Tournament MVP Scope
For a tournament demo, a compelling MVP could include:
1. **Synthetic dataset** of 50–100 fictional employees with realistic compensation and engagement data
2. **Live risk scoring demo:** show the model flagging 3–5 high-risk employees with explained reasons
3. **Dashboard mockup:** risk tier visualization, department heatmap
4. **Scenario simulator:** adjust salary for one employee and watch the risk score drop in real time
5. **ROI calculator:** input current attrition rate → model outputs projected cost savings

**Wow factor:** Show a timeline — "Employee X's risk score started climbing 4 months before they resigned. With this system, HR would have been alerted in month 1." Retrospective storytelling with synthetic data is very powerful for demos.

---

## 11. Why This Wins the Tournament
- Directly quantifiable ROI (attrition cost is well-documented: 50–200% of salary)
- Solves a problem leadership already feels acutely — regrettable attrition hurts morale and productivity
- Proactive vs. reactive — flips the paradigm from exit interviews to early intervention
- Scenario simulator is highly interactive and demo-friendly
- Scales globally across all business units with the same model
- Responsible AI guardrails make it enterprise-ready and trustworthy
