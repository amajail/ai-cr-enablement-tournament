# Skill: Generate Reward Recommendation

## Purpose
Produce a personalized top-3 rewards recommendation for an employee based on their profile, life stage, and benefits utilization history.

## Input Fields Required
| Field | Source |
|-------|--------|
| Age | HRIS |
| Family status (single / partnered / parent) | HRIS or self-declared |
| Tenure | HRIS |
| Job level | HRIS |
| Location (urban / suburban / remote) | HRIS |
| Current benefits enrollment | Benefits platform |
| Benefits utilization last 12 months | Benefits platform |
| Optional: preference survey responses | Survey platform |

## Life Stage Segmentation
First, assign the employee to a life stage segment:

| Segment | Profile | Top Priorities |
|---------|---------|----------------|
| Early Career | Age < 30, no dependents | Student loan support, learning budget, flexibility |
| Family Builder | Parent or expecting, any age | Childcare, parental leave top-up, health coverage |
| Mid-Career Optimizer | 30–45, stable family | Retirement match, equity/LTI, career development |
| Senior Stabilizer | > 45, established | Retirement, health, reduced hours options |
| Remote Native | Location: remote, any age | Home office stipend, async flexibility, wellness |

## Recommendation Logic
1. Assign life stage segment from table above
2. Identify the top 5 benefits for that segment from the catalog
3. Cross-reference with current enrollment: remove already-enrolled benefits unless utilization is <20%
4. Cross-reference with utilization: prioritize benefits with high segment-average usage that this employee is missing
5. Score each candidate benefit: (segment fit × 0.5) + (utilization gap × 0.3) + (cost efficiency × 0.2)
6. Return top 3 with scores

## Output
For each recommendation:
- Benefit name
- Why it fits this employee (1 sentence, personalized)
- Estimated perceived value lift (Low / Medium / High)
- Cost to company (Neutral / Low / Medium / High)
- Enrollment action required

## Edge Cases
- All top benefits already enrolled AND utilized: recommend increasing an existing benefit (e.g. higher retirement match contribution)
- No utilization data available: fall back to segment defaults, flag as estimated
- Employee in multiple segments: apply weighted blend of top two segments
