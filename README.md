# Hotel Revenue Insights Dashboard

A 7-page Power BI report that analyzes hotel booking performance across properties, cities, room classes and booking platforms. It tracks revenue and the main hospitality KPIs (RevPAR, ADR, Occupancy %, Realisation %, Cancellation % and Average Rating) on a star-schema data model.

![Overview page](screenshots/01-overview.png)

## Business Questions

- How much revenue is each hotel category and property generating?
- How do occupancy, ADR and RevPAR change week by week and month by month?
- Which booking platforms bring in the most value, and how do they differ on realisation?
- How do customer ratings compare across hotel categories over time?

## Dashboard Pages

| Page | Content |
|---|---|
| 1. Overview | KPI cards (Revenue, RevPAR, DSRN, Average Rating, Occupancy %), revenue by hotel category (donut), Realisation % and ADR by booking platform (100% stacked column), ADR by week (waterfall), a property-level table with all KPIs, and slicers |
| 2. Revenue Trend | Weekly revenue by hotel category (line chart) |
| 3. Occupancy Trend | Weekly Occupancy % by hotel category (line chart) |
| 4. Rating Trend | Weekly Average Rating by hotel category (line chart) |
| 5. ADR Trend | Monthly ADR by hotel category (line chart) |
| 6. RevPAR Trend | Monthly RevPAR (line chart) |
| 7. Room Nights | DSRN by hotel category across months (column chart) |

**Interactive filters (slicers):** month, week number, booking platform, city and room class.

## Data Model

The report uses a star schema with a dedicated measures table.

| Table | Type | Purpose |
|---|---|---|
| `fact_bookings` | Fact | Booking-level records, including booking platform |
| `fact_aggregated_bookings` | Fact | Aggregated booking data |
| `dim_date` | Dimension | Date, week number and month |
| `dim_hotels` | Dimension | Property ID, name, city and category |
| `dim_rooms` | Dimension | Room class |
| `key_measure` | Measures | All KPI measures used in the report |

## KPI Measures

| Measure | Meaning |
|---|---|
| Revenue | Total revenue |
| RevPAR | Revenue per available room |
| ADR | Average daily rate |
| Occupancy % | Share of available room nights that were occupied |
| Realisation % | Share of bookings that turned into realised revenue |
| Cancellation % | Share of bookings that were cancelled |
| DBRN / DSRN / DURN | Daily booked / sellable / utilized room nights |
| Average Rating | Average customer rating |

## Tools Used

- Power BI Desktop
- DAX (measures)
- Data modeling (star schema, relationships)

## How to Open

1. Download `revenue_insights.pbix` from this repository.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
3. Use the slicers on the Overview page to explore the data.

## Screenshots

Add your screenshots to the `screenshots/` folder and update the paths below.

| | |
|---|---|
| ![Overview](screenshots/01-overview.png) | ![Revenue trend](screenshots/02-revenue-trend.png) |
| ![Occupancy trend](screenshots/03-occupancy-trend.png) | ![RevPAR trend](screenshots/06-revpar-trend.png) |

## Data Source

[Add the dataset name and link here, and give credit to the original author or course if the data is from a public dataset or guided project.]

## Key Insights

[Add 2-3 findings from your own review of the dashboard. Example format: "Hotel category X generated the highest revenue share, while category Y had the highest Average Rating." Only include what you can see in your dashboard.]

## Repository Structure

```
hotel-revenue-insights/
├── revenue_insights.pbix
├── screenshots/
└── README.md
```

## Author

**Pranjal Giri**
Final-year Computer Engineering student, Khwopa College of Engineering (Tribhuvan University)

