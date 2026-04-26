# Skill: Fetch Market Benchmarks

## Purpose
Retrieve external salary benchmark data for a given role, level, and location from available data sources.

## Data Sources (in priority order)
1. Internal licensed survey data (Radford / Mercer — if available)
2. Glassdoor Salary API
3. LinkedIn Salary Insights
4. Levels.fyi (for tech roles)
5. Government labor statistics (BLS, Eurostat) as fallback

## Steps
1. Normalize the job title to a standard job family and level using internal job architecture mapping
2. Identify the correct geographic scope (city / metro / country / remote)
3. Query available data sources in priority order
4. If multiple sources available, calculate a weighted average (licensed surveys weighted 60%, public sources 40%)
5. Return P25, P50, P75, P90 values in local currency
6. Attach metadata: source name, survey date, sample size, job match confidence score

## Output
```
{
  "role": "Senior Software Engineer",
  "level": "L5",
  "location": "São Paulo, Brazil",
  "currency": "BRL",
  "p25": 180000,
  "p50": 220000,
  "p75": 270000,
  "p90": 320000,
  "source": "Radford 2025 + Glassdoor",
  "survey_date": "2025-Q3",
  "match_confidence": "High"
}
```

## Edge Cases
- Job title not found in mapping: flag as low confidence, use nearest equivalent and note the assumption
- Location has insufficient data (<30 data points): roll up to country level and flag
- Data older than 18 months: flag as stale, apply 3–5% annual escalation estimate
