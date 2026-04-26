# Skill: Calculate Compa-Ratio

## Purpose
Calculate an employee's compa-ratio — their salary relative to the market midpoint (P50) — to assess pay positioning.

## Formula
```
Compa-Ratio = (Employee Current Salary / Market P50) × 100
```

## Interpretation Guide
| Compa-Ratio | Positioning | Typical Meaning |
|-------------|-------------|-----------------|
| < 80 | Significantly below market | High flight risk; equity concern |
| 80–90 | Below market | Moderate risk; review warranted |
| 90–110 | At market | Healthy positioning |
| 110–120 | Above market | Senior/high performer premium |
| > 120 | Significantly above market | Review for role/level alignment |

## Steps
1. Retrieve employee's current base salary (annualized, local currency)
2. Fetch market P50 for the employee's role, level, and location using fetch-market-benchmarks skill
3. Convert to same currency if needed (use monthly average exchange rate)
4. Apply formula above
5. Return compa-ratio, positioning label, and recommended action

## Additional Outputs
- Time-in-band: how long has the employee been at this compa-ratio?
- Projected compa-ratio in 12 months if no action taken (assuming 4% average market movement)
- Cost to bring to P50 / P75 (absolute $ and % of current salary)

## Edge Cases
- Part-time employees: annualize salary before calculation
- Employees on leave: use pre-leave salary
- Employees with variable pay: calculate base compa-ratio; flag total comp analysis separately
