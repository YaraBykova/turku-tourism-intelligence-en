# Turku Tourism Intelligence

## Project goal

I wanted to see how hotel overnight stays in Turku changed compared with Tampere and Oulu. I looked at how much of the increase came from guests from Finland and from abroad, and which months recorded the most overnight stays.

I built a pipeline that fetches data from Statistics Finland, checks it, and updates the views behind the charts and the Power BI report.

**Stack** includes Python, PostgreSQL, SQL, dbt, Airflow, Docker Compose, Matplotlib, and Power BI.

[View the dashboard as a PDF](turku_tourism_dashboard.pdf) · [Русская версия](https://github.com/YaraBykova/turku-tourism-intelligence)

## Data

I used the StatFin snapshot from November 19, 2026. It contains 93 months of data for each city, from January 2019 through September 2026. One guest staying at a hotel for three nights counts as three overnight stays.

The 2026 figures are provisional. Statistics Finland revised the hotel classification in 2025, which affects comparisons with earlier years. [StatFin 11lm data source, CC BY 4.0](https://pxdata.stat.fi/PXWeb/pxweb/en/StatFin/StatFin__matk/11lm.px)

## How I compared the cities

To account for seasonality, I compared January through September 2026 with the same months in 2025. For each city, I calculated the change in overnight stays and expressed it as a percentage of the total for the same months in 2025. Then I counted how many additional nights came from each group of guests.

The chart shows the change for Turku month by month. Each month is compared with the same month a year earlier.

![Month-by-month change in hotel overnight stays in Turku compared with the previous year](reports/turku_hotel_nights_monthly_change.png)

[Three-city comparison and detailed calculations](reports/city_comparison.md)

## How I measured seasonality

I first looked at the monthly totals for Turku and found the busiest month in each full year.

![Hotel overnight stays in Turku by month and year](reports/turku_hotel_nights_seasonality.png)

Then I compared guests from Finland with guests from abroad. For each group, I divided the number of overnight stays in each month by that group's annual total. This shows how much of each group's annual activity falls in the summer. The chart uses the latest year with all 12 months available.

![Each month's share of annual overnight stays for guests from Finland and abroad](reports/turku_hotel_nights_segment_seasonality.png)

## How the data is refreshed

Python fetches data from the StatFin API, saves the original JSON, and prepares a CSV. Before loading the data, I check that all three cities have data for the same months, that each city and month appears only once, and that the counts for the two groups of guests add up to the total.

PostgreSQL stores one row per city and month. If StatFin revises a previously published figure, the next load updates that row. dbt builds views for comparing cities and measuring seasonality, and Matplotlib generates the three charts. Airflow runs the pipeline on a schedule while the local containers are running.

I built three pages in Power BI. The first two cover Turku's trends and seasonality. The third compares all three cities. [Power BI project](turku_tourism_dashboard.pbip) · [Dashboard documentation](reports/powerbi_dashboard.md)

## Run the project

On Windows, you need Python 3.14 and Docker Desktop. Create a `.env` file in the project root and set your PostgreSQL password in `TURKU_POSTGRES_PASSWORD`. Run the following commands from that directory.

```powershell
py -3.14 -m pip install matplotlib==3.11.2 "psycopg[binary]==3.3.9" python-dotenv==1.2.4
docker compose up -d --build
py -3.14 ingestion/refresh_statfin.py
```

The script downloads the data, updates the views, and saves the charts in `reports/`. To see the latest data in the dashboard, open the `.pbip` file in Power BI Desktop and select **Refresh**.

## Results and conclusions

Turku recorded **689,463 overnight stays** from January through September 2026, up 43,040 from the same months in 2025. Overnight stays rose by **6.66%** in Turku, **0.49%** in Tampere, and **13.40%** in Oulu.

Turku's increase was split almost evenly. Guests from Finland accounted for 21,354 additional nights and guests from abroad accounted for 21,686. In Oulu, most of the increase came from guests from Finland. The reasons the cities grew at different rates are a question for further analysis.

**July** was the busiest month for hotel overnight stays in Turku in every full year from 2019 through 2025. In 2025, June through August accounted for 35.36% of the annual nights spent by guests from Finland and 38.94% of those spent by guests from abroad.

I tested the pipeline using data for all three cities. Reloading the same snapshot and then trying an older one both produced zero database changes. All seven Airflow tasks passed in a manual run, and I checked the figures in the final PDF against SQL. [Pipeline validation](reports/verification.md#three-city-pipeline)
