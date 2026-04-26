# Skill: Detect Pay Gap

## Purpose
Identify statistically significant compensation gaps across employee groups within a defined scope, and classify the risk level of each gap found.

## Input Fields Required
| Field | Source |
|-------|--------|
| Employee compensation data (base, bonus, total) | HRIS / Payroll |
| Job family and level | HRIS |
| Location | HRIS |
| Demographic dimension to analyze | HR system (gender, ethnicity — aggregated only) |
| Scope filter (optional) | User input (department, region, job family) |

## Analysis Steps

### Step 1: Control for legitimate pay differences
Build a comparison group that controls for:
- Job family and level (only compare like-for-like roles)
- Location (apply geographic pay differentials)
- Tenure in role (adjust for experience within level)
- Performance rating (last full cycle)

### Step 2: Calculate raw gap
```
Raw Gap (%) = ((Group A median salary − Group B median salary) / Group A median salary) × 100
```

### Step 3: Calculate adjusted gap (after controls)
Run multivariate regression controlling for job family, level, location, tenure, performance. The residual gap is the adjusted (unexplained) gap.

### Step 4: Test for statistical significance
- Run t-test or Mann-Whitney U test on the gap
- Report p-value and confidence interval
- Flag as significant if p < 0.05 and gap > 2%

### Step 5: Classify risk
| Adjusted Gap | Statistical Significance | Classification |
|-------------|------------------------|----------------|
| > 5% | p < 0.05 | Legal Risk |
| 3–5% | p < 0.05 | Reputational Risk |
| 2–3% | p < 0.05 | Internal Fairness Issue |
| Any | p ≥ 0.05 | Monitor — insufficient evidence |
| < 2% | Any | No significant gap |

### Step 6: Calculate remediation cost
- Identify employees in the disadvantaged group below the median of the control group
- Calculate cost to bring each to the control group median
- Sum total remediation cost

## Output
For each flagged gap:
- Dimension analyzed (e.g. gender within Software Engineering L4)
- Raw gap % and adjusted gap %
- P-value and confidence interval
- Risk classification
- Affected employee count (never individual names in output)
- Estimated remediation cost range

## Edge Cases
- Group size < 30: do not report gap (insufficient statistical power); flag for qualitative review
- All employees in same job family are one demographic: cannot analyze — flag as structural concern
- Multiple gaps found: rank by risk classification, then by adjusted gap size
