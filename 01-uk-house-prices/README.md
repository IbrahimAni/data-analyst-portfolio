# UK House Prices: Greater Manchester vs England

**Tools:** Excel, Power Query, SQL (SQLite or DuckDB)
**Data:** [HM Land Registry Price Paid Data](https://www.gov.uk/government/statistical-data-sets/price-paid-data-downloads)
**Status:** In progress (weeks 1–3)

## Questions

1. How have house prices and sale volumes in Greater Manchester moved compared with England overall?
2. Which property types (detached, semi-detached, terraced, flat) changed most?
3. How do new builds compare with existing properties?

## Approach

- [ ] Download Price Paid data for the chosen years
- [ ] Clean and shape it in Power Query (types, missing values, duplicates, Greater Manchester filter)
- [ ] Build pivot tables and charts in Excel
- [ ] Load the same data into SQLite or DuckDB and answer the questions with SQL
- [ ] Compare Excel and SQL results as a check on each other

## Data quality checks

- [ ] Missing postcodes, prices or dates
- [ ] Duplicate transaction IDs
- [ ] Implausible prices (for example £1 or extremely high values) and how they were handled
- [ ] Row counts before and after cleaning

## Key findings

_To be added once the analysis is done._

## Files

```
01-uk-house-prices/
├── README.md
├── data/          # source or sample data (or a link if the file is too large)
├── excel/         # workbook with Power Query steps and pivot tables
├── sql/           # queries used, one file per question
└── images/        # screenshots of charts and outputs
```

## Screenshots

_To be added._