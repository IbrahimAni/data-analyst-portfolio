# Test-Results Analytics

**Tools:** Python, pandas, matplotlib/seaborn, pytest, Jupyter
**Data:** My own [jest-e2e](https://www.npmjs.com/package/jest-e2e) or CI run history, exported as JSON or CSV (or the public MOT data if preferred)
**Status:** Planned (weeks 7–9)

This project brings my QA background into analytics. It turns automated test run history into insights an engineering manager can act on.

## Questions

1. Which tests are flaky (pass and fail on the same code), and how much do they cost?
2. Which suites fail most often, and are failures rising or falling?
3. How has the pass rate changed over time?
4. Which tests or suites take longest to run?

## Approach

- [ ] Export run results and load them into pandas
- [ ] Clean and standardise test names, statuses and timestamps
- [ ] Write pytest checks for data quality
- [ ] Analyse flakiness, failure trends, pass rate and duration
- [ ] Build charts and write a short findings summary

## Data quality checks (pytest)

- [ ] Required columns are present and no required values are missing
- [ ] No duplicate run/test records
- [ ] Status values are only from the expected set
- [ ] Durations are non-negative and within a sensible range

## Key findings

_To be added once the analysis is done._

## Files

```
03-test-results-analytics/
├── README.md
├── data/          # exported run results
├── notebooks/     # analysis notebook
├── tests/         # pytest data-quality checks
└── images/        # charts
```

## Screenshots

_To be added._