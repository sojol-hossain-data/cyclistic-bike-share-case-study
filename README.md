# Cyclistic Bike-Share: How Do Members and Casual Riders Differ?

**Google Data Analytics Capstone, Case Study 1** | Python, pandas, Matplotlib | Md Sojol Hossain

Cyclistic, a fictional Chicago bike-share company, wants to convert casual riders into annual members. I analysed **439,223 cleaned rides from November 2026** to find out how the two groups ride differently.

> **Short answer:** casual riders ride proportionally more on weekends and near the lakefront. Members follow a weekday commuting pattern. The typical ride length is almost the same.

<img src="images/00_summary.png" alt="One-page summary: key findings, weekday hourly chart and three recommendations" width="620">

## Key findings

| | Members | Casual riders |
|---|---:|---:|
| Share of all rides | 71.7% | 28.3% |
| Share of weekday rides | 75.5% | 24.5% |
| Share of weekend rides | 62.0% | 38.0% |
| Median ride | 7.7 min | 8.4 min |
| Rides over 30 minutes | 4.0% | 7.5% |
| Weekday rides in commuter hours* | 50.8% | 40.6% |
| E-bike share | 72.7% | 81.2% |

*Starts from 7:00 to 9:59 am and 4:00 to 6:59 pm.

**Members ride most on Tuesday, casual riders on Saturday**

![Average rides per day by day of week](images/01_rides_by_day.png)

**Members have much sharper commuter peaks on weekdays**

![Rides by hour](images/02_rides_by_hour.png)

**Casual riders concentrate around the lakefront and museums**

![Stations with the highest casual share](images/04_casual_stations.png)

**Most rides are short; casual riders take more long ones**

![Ride length](images/03_ride_length.png)

## Top three recommendations

1. **Target casual riders who already ride in weekday commuter hours.** That is 31,422 rides, one in four casual rides. Show a pass-versus-membership cost comparison in the app and measure conversion against a control group.
2. **Test a weekend-focused membership offer**, promoted Friday to Sunday. Track sign-ups and whether new members are still riding after 90 days, and check that existing members do not simply downgrade.
3. **Run location-based campaigns at lakefront stations**, starting with Navy Pier, DuSable Lake Shore Dr & Monroe St, Shedd Aquarium and Millennium Park. Many riders there may be visitors, so ask for a home postcode before investing further.

These are hypotheses to test. Trip data shows what riders do, not why they buy.

## Business task

Identify how annual members and casual riders use Cyclistic bikes differently, so the marketing team can design a campaign to convert casual riders. The audience is Lily Moreno (Director of Marketing) and the Cyclistic executive team.

## Data and cleaning

The source is public [Divvy system data](https://divvybikes.com/system-data) for November 2026: 448,494 rides and 13 columns, with no personal identifiers.

| Step | Rides |
|---|---:|
| Raw rides | 448,494 |
| Test station or warehouse removed | 128 |
| Under 1 minute removed | 8,908 |
| 24 hours or more removed | 235 |
| **Clean rides (97.9% kept)** | **439,223** |

Three data issues that would have changed the results:

- **Clock change:** 249 rides ended before they started. All began between 1 and 2 am on 1 November, when daylight saving ended, so I repaired them instead of deleting them.
- **Missing stations:** every missing start station is an e-bike ride. Deleting those rows would bias the results, so I excluded them only from station analysis.
- **Uneven calendar:** the month had five Sundays and Mondays but four of every other day. I compared average rides per day, not totals.

## Limitations

- **One month only**, so there is no seasonal view. November is cool and includes Thanksgiving. The weekend finding holds when 23 to 30 November is excluded.
- The data records rides, not riders, so repeat customers and tourists cannot be identified.
- 17 to 18% of rides have no start station name.
- There is no price or trip-purpose data, so commuting is inferred from time of day.

**Next step:** run the notebook on 12 months of data. It already accepts multiple monthly files.

## Run it yourself

```bash
pip install -r requirements.txt
# Add the CSV to data/ (see data/README.md)
jupyter notebook notebooks/cyclistic_case_study.ipynb
```

```
├── data/          Download instructions (raw data not included)
├── images/        Charts
├── notebooks/     Full analysis, from Ask to Act
├── outputs/       Aggregated summary tables
└── requirements.txt
```

## Licence note

Data is provided under the [Divvy Data License Agreement](https://divvybikes.com/data-license-agreement). This is an independent, non-commercial educational project with no affiliation to or endorsement by the operator.
