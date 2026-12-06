# Ukrainian Car Market Analytics

![Dashboard 1 — Ukrainian Car Market Analytics, 2023–2025](dashboard-1.png)

An interactive Ukrainian–English Tableau dashboard for exploring vehicle registration records in Ukraine from 2023 through 2025. It brings regional patterns, registration trends, popular models, fuel types, model years, and import share into one view.

## How to explore the dashboard

- Set an inclusive registration-date range, then click one of the 27 areas on the map to filter the charts and KPIs. Click the map background to clear the region.
- Select a fuel category or a model to examine its registration mix. The top-model KPI recalculates for the filtered selection.
- Switch between Ukrainian and English. The map metric selector changes the map measure independently of the dashboard KPIs.

## Validation against the source extract

| Period | Registration records | Mapped records | Online / Other | Import share |
| --- | ---: | ---: | ---: | ---: |
| 2023–2025 | 6,659,046 | 5,881,271 | 777,775 | 11.8% |
| 2025 | 2,198,211 | 1,901,155 | 297,056 | 14.2% |
| Jan–Jun 2025 | 1,065,272 | 925,481 | 139,791 | 13.3% |

The unit of analysis is one registration record. Import share is the number of records classified in the workbook’s `Import` group divided by all records in the selection. The top model is ranked by number of records after filtering. `Online / Other` contributes to the total but has no geographic polygon, so it is shown separately below the total KPI.

As a filter check, selecting petrol for January–June 2025 produced 433,211 records. Both the KPI and the chart ranked Volkswagen Golf first, with 11,620 records.

## Tools and data

- **Tableau Desktop and Hyper** for the dashboard, calculated fields, and filter actions.
- **GeoJSON** for Ukraine’s ADM1 boundaries from [geoBoundaries](https://www.geoboundaries.org/).
- **Registration data** from the project’s cleaned extract. This case study shares aggregated results only.
