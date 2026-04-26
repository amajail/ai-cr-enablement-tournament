# Skill: Score Flight Risk

## Purpose
Calculate a composite flight risk score (0–100) for an employee based on weighted internal and external signals.

## Input Fields Required
| Field | Source | Weight |
|-------|--------|--------|
| Compa-ratio vs. market P50 | HRIS + market data | 40% |
| Months since last salary increase | HRIS | 15% |
| Last performance rating | Performance system | 10% |
| Time in current role (months) | HRIS | 15% |
| Engagement / eNPS score | Survey platform | 20% |

## Scoring Steps

### Step 1: Score each dimension (0–100)
**Compensation Risk (40%)**
- Compa-ratio < 80 → 90 pts
- Compa-ratio 80–90 → 70 pts
- Compa-ratio 90–100 → 40 pts
- Compa-ratio > 100 → 10 pts

**Recency of Raise (15%)**
- > 18 months since last raise → 90 pts
- 12–18 months → 60 pts
- 6–12 months → 30 pts
- < 6 months → 0 pts (apply -10 modifier to final score)

**Performance vs. Pay Alignment (10%)**
- High performer + below-market pay → 90 pts
- High performer + at-market pay → 20 pts
- Average performer + any pay → 30 pts

**Time in Role (15%)**
- > 36 months without promotion → 80 pts
- 24–36 months → 50 pts
- 12–24 months → 20 pts
- < 12 months → 5 pts

**Engagement Score (20%)**
- eNPS < 0 or satisfaction < 3/5 → 85 pts
- Satisfaction 3–3.5/5 → 55 pts
- Satisfaction 3.5–4/5 → 25 pts
- Satisfaction > 4/5 → 5 pts

### Step 2: Calculate weighted composite
```
Score = (comp × 0.40) + (raise_recency × 0.15) + (perf_align × 0.10) + (time_in_role × 0.15) + (engagement × 0.20)
```

### Step 3: Apply modifiers
- Recent raise (< 3 months): −10 pts
- Recent promotion (< 6 months): −15 pts
- Pending compensation review: −5 pts

### Step 4: Clamp to 0–100

## Output
- Final score (0–100)
- Risk tier: Low / Medium / High / Critical
- Top 3 scoring dimensions
- Plain-English explanation of the top driver

## Edge Cases
- Tenure < 6 months: return "insufficient data"
- Missing engagement score: substitute team average, flag as estimated
- Missing performance rating: use "average" as neutral assumption, flag
