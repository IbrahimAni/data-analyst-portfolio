# MOT Test Quality Dashboard

**Tools:** Power BI, Power Query, DAX
**Data:** [DfT Anonymised MOT tests and results](https://www.data.gov.uk/dataset/e3939ef8-30c7-4ca8-9c7c-ad9475cc9b2f/anonymised_mot_test), with [DVSA MOT test centres](https://www.data.gov.uk/dataset/87de9bf8-b936-44ff-89c4-f69f8f9bb9c1/mot-test-centres) as a lookup
**Status:** Planned (weeks 4–6)

## Questions

1. How do failure rates vary by vehicle make, age and mileage?
2. Which failure reasons are most common?
3. How often do vehicles come back for a retest, and how quickly do they pass?
4. Where is the data incomplete or odd, and does it affect the results?

## Approach

- [ ] Load and clean the MOT results in Power Query
- [ ] Build a star-schema model (tests as the fact table, vehicle, date and test centre as dimensions)
- [ ] Write DAX measures: tests, failure rate, retest rate, average mileage at test
- [ ] Design report pages with slicers and drill-through
- [ ] Add a data-quality page
- [ ] Publish to the Power BI service and link it here

## Dashboard pages

1. **Overview:** total tests, pass and fail rates, trend over time
2. **Failures:** failure rate by make, age and mileage; top failure reasons
3. **Retests:** retest patterns and time to pass
4. **Data quality:** missing, duplicate or implausible values

## Key findings

_To be added once the dashboard is built._

## Files

```
02-mot-test-dashboard/
├── README.md
├── powerbi/       # .pbix file
├── data/          # sample or link to source
└── images/        # screenshots of each page
```

## Live report

_Link to be added after publishing._

## Screenshots

_To be added._