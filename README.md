# Turku Tourism Intelligence

[Power BI dashboard (PDF)](turku_tourism_dashboard.pdf) · [Русская версия](https://github.com/YaraBykova/turku-tourism-intelligence)

## Project goal

When do hotels in Turku record the most overnight stays, and which months are worth considering for a trip outside the peak? I compared months within each year, then looked at how stays changed in Turku, Tampere, and Oulu and which groups of guests accounted for the increase.

The project uses Python, PostgreSQL, SQL, dbt, Airflow, Docker Compose, Matplotlib, and Power BI.

## Data

I downloaded the Statistics Finland data on November 19, 2026. The table has one row per city and month. All three cities are covered from January 2019 through September 2026. A guest who spends three nights at a hotel counts as three overnight stays.

The 2026 figures are provisional. The hotel classification changed in 2025, which affects comparisons with earlier years. [StatFin 11lm data source, CC BY 4.0](https://pxdata.stat.fi/PXWeb/pxweb/en/StatFin/StatFin__matk/11lm.px)

## When are overnight stays highest in Turku?

I first compared the months within each full year to see which month kept coming out on top. To compare May and September with July, I used 2025, the latest complete year in the data.

![Hotel overnight stays in Turku by month and year](reports/turku_hotel_nights_seasonality.png)

I then looked separately at guests from Finland and guests from abroad. For each group, I divided its overnight stays in each month by its own annual total.

![Each month's share of annual overnight stays for guests from Finland and abroad](reports/turku_hotel_nights_segment_seasonality.png)

## How overnight stays changed in the three cities

To account for seasonality, I compared the same months in both years, from January through September. I then calculated how many additional nights came from each group of guests.

| City | Nights in 2025 | Nights in 2026 | Growth |
| --- | ---: | ---: | ---: |
| Turku | 646,423 | 689,463 | 6.66% |
| Tampere | 1,018,180 | 1,023,197 | 0.49% |
| Oulu | 396,702 | 449,842 | 13.40% |

The chart below compares each month in Turku with the same month in the previous year.

![Month-by-month change in hotel overnight stays in Turku compared with the previous year](reports/turku_hotel_nights_monthly_change.png)

[Three-city comparison and detailed calculations](reports/city_comparison.md)

## How the data is refreshed

Python fetches data from StatFin and saves the original response and a CSV. Before loading it, I check that all three cities have data for the same months and that the counts for the two groups of guests add up to the total.

PostgreSQL stores one row per city and month. When Statistics Finland revises a figure, a newer extract updates the row. dbt prepares the seasonal and city comparisons, Matplotlib builds the charts, and Airflow runs the refresh on a schedule.

I tested reloading the same extract and then loading an older one. In both cases, the figures in the database stayed the same. I checked the Power BI report against SQL. [Pipeline validation](reports/verification.md#three-city-pipeline) · [Power BI report documentation](reports/powerbi_dashboard.md)

## Run the project

On Windows, use Python 3.14 and start Docker Desktop. Create a `.env` file in the project root and set your PostgreSQL password in `TURKU_POSTGRES_PASSWORD`.

```powershell
py -3.14 -m pip install matplotlib==3.11.2 "psycopg[binary]==3.3.9" python-dotenv==1.2.4
docker compose up -d --build
py -3.14 ingestion/refresh_statfin.py
```

The charts are saved in `reports/`. To update the report, open `turku_tourism_dashboard.pbip` in Power BI Desktop and select **Refresh**.

## Results and conclusions

**For a trip outside the hotel peak, I would consider May or September.** July was Turku’s peak month in every complete year from 2019 through 2025. In 2025, May had about 38% fewer overnight stays than July, and September had about half as many. Choosing a neighbourhood or comparing prices would require neighbourhood-level data and hotel rates.

**July gives hotels a month to plan for when preparing for the peak.** Almost two-thirds of overnight stays in 2025 fell outside summer. The monthly pattern also helps with planning for the rest of the year.

**Guests from Finland and from abroad each accounted for about half of Turku’s growth.** In Oulu, guests from Finland made up around three-quarters of the increase. This shows where the additional nights came from. Establishing what drove the growth would take a separate study.
