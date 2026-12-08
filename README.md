# European Electricity Demand, Wind and Solar Analysis (BigQuery SQL)

A SQL analysis in Google BigQuery of hourly electricity demand, wind and solar generation, day-ahead prices and demand forecasts for 32 European countries, from 31 December 2014 to 30 September 2020. The project loads the data unchanged, validates every table, screens out readings that look like errors, documents every decision, and answers five business questions.

This is project 5 of my data analytics portfolio. The first four use MySQL, Python and Excel. This one is built to learn BigQuery: its cost model, loading, reshaping wide data, time zones and checking results at scale. My degree is in Electrical and Electronics Engineering, which is why I chose electricity data.

## At a glance

**What I built.** A BigQuery SQL project: a 300-column file loaded unchanged, reshaped into 13,686,403 rows (one per hour and measure), validated against the original at every step, with 208 suspect hours flagged and left out. It answers five business questions, and every query and all 25 decisions are in this repository.

**What I found.**
- **Demand:** in January to September 2020, average hourly demand was lower than in the same months of 2019 in 27 of the 31 countries that have both years, by 2.2% to 10.2%.
- **Wind and solar:** together they met 46.0% of Denmark's demand, 29.1% of Germany's and 2.2% of Slovenia's (average wind and solar output divided by average demand).
- **Prices:** in the nine price zones I could test (three countries), prices tended to be lower in hours when wind and solar output was high.
- **Forecasts:** the day-ahead demand forecast typically missed the actual demand by less than 2% in 12 of 22 countries, and by 9.54% in the Netherlands and 7.40% in Switzerland.

**What should change.** Anyone relying on the day-ahead forecast should hold larger margins for the Netherlands and Switzerland, and extra margin in the afternoon and evening hours, when forecasts are worst. Three load series (the Netherlands, the United Kingdom and Switzerland) show a one-year step that I could not explain and should be checked with the data owners before use. The full list is in "What should change" below.

## How to read the numbers

- **MW (megawatt)** is the rate at which electricity is used or produced. An hourly reading of 55,000 MW means demand averaged 55,000 MW during that hour.
- **Mean load, or average hourly demand,** is the average of a country's hourly readings over a period, in MW. It is an average, not a total, so a country with missing hours is not understated.
- **Share of demand met by wind and solar** is average wind output plus average solar output, divided by average demand, over the hours in which all three are recorded. It does not mean the electricity was used when it was produced, because imports, exports and storage are not in the data.
- **Correlation** is a number from -1 to +1 that describes how two series move together. +1 means they rise and fall together, -1 means one rises when the other falls, and 0 means no link. It does not show cause, and values around 0.4 are moderate.
- **Day-ahead forecast error** for an hour is the gap between the forecast and the actual demand, divided by the actual demand. The median error is the middle value, so half of the hours have a smaller error.
- **January to September:** the data ends on 30 September 2020, so every year is compared over January to September.
- **Suspect hour:** an hour with a load far outside the country's normal range (more than twice or less than a quarter of its median), plus the hours between the first and last flagged hour of a run. They are left out of the analysis and kept in a separate table.
- **Country total:** each country's own two-letter code (and GB_UKM for the United Kingdom). Sub-areas are not added to it, because the total already contains them.

## Results: the five business questions

Each question has a full write-up with tables, interpretation and limitations in docs/findings.md. The table numbers refer to it.

| No. | Business question | What I found |
| --- | --- | --- |
| 1 | How much electricity does each country use, and how did demand change from year to year, including 2020? (Tables 1.1 and 1.2) | In January to September 2019, average hourly demand ranged from 391.5 MW in Montenegro to 55,786.3 MW in Germany. From 2019 to 2020 it fell in 27 of the 31 countries with both years, by 2.2% to 10.2% (for example Italy, from 34,086.2 MW to 30,861.6 MW, a fall of 9.5%). |
| 2 | At what hours and on which days is demand highest, and does the daily shape change between winter and summer and between years? (Tables 2.1 to 2.5) | In the 19 countries on Central European Time, demand peaked at midday (10:00 to 13:00 local) in 12 and in the evening (17:00 to 20:00) in 7. Sunday was the quietest day in 18, and Wednesday the busiest in 13. Sunday demand was 27.1% below the busiest day in Italy and 23.1% in Germany. |
| 3 | How much of demand is met by wind and solar generation? (Tables 3.1 to 3.5) | Over 2015 to 2020, wind and solar met 46.0% of Denmark's demand, 29.1% of Germany's, 25.2% of Spain's and 2.2% of Slovenia's. In spring 2020 the share was higher than in earlier springs in all 15 countries with both, partly because demand fell. |
| 4 | Do prices rise with demand and fall when wind and solar output is high? (Tables 4.1 to 4.4) | In nine price zones in three countries, prices tended to be higher when demand was higher (positive in all 54 zone-years) and lower when wind and solar output was high (a correlation of -0.06 or lower in 52 of 54 zone-years, after removing the daily cycle). The size of the effect in euros was not measured. |
| 5 | How accurate is the day-ahead load forecast? (Tables 5.1 to 5.6) | Across 22 countries, the typical forecast error (the median) ranged from 0.71% in Denmark to 9.54% in the Netherlands, and was below 2% in 12 countries. Switzerland's was 7.40%. Norway's was 0.00% in most years, which is too exact for a forecast made a day ahead, so I treat it with caution. |

## What should change

| Action | Who would act | Evidence | Scale estimate (approximate) |
| --- | --- | --- | --- |
| Hold larger margins when relying on the day-ahead forecast for the Netherlands and Switzerland | Grid operators and traders | The typical error was 9.54% of actual demand in the Netherlands and 7.40% in Switzerland, against below 2% in 12 countries. | In MW, a typical miss is about 1,220 MW in the Netherlands, 480 MW in Switzerland and 27 MW in Denmark. Germany's 2.49% is about 1,390 MW because it is a much larger country (see the table below). |
| Plan extra margin for the afternoon and evening hours | Grid operators and traders | The hour with the largest typical error fell in the afternoon (11:00 to 16:00 UTC) in 11 of 22 countries and in the evening (20:00 to 23:00 UTC) in 7. | Not applicable. |
| Expect lower prices when wind and solar output is high, and measure the effect in euros before using it | Traders and energy planners | In nine zones, the correlation between price and wind and solar output was between -0.19 and -0.37 over the whole period (after removing the daily cycle). | Not applicable. The size of the effect was not measured. |
| Check three load series with the data owners before using them | Anyone using this data | Average demand in the Netherlands rose 16.2% from 2015 to 2016 and stayed there, the United Kingdom's fell 7.4% from 2016 to 2017, and Switzerland's rose 7.6% from 2015 to 2016. I could not explain any of them. | Not applicable. |
| Read the 2020 wind and solar shares with care | Anyone using this data | The share is generation divided by demand, and demand fell in 2020. A share can rise when demand falls even if generation does not change. | Not applicable. |

How the approximate sizes in MW were worked out (median forecast error multiplied by average demand in January to September 2019). It mixes two periods, so treat it as a rough guide.

| Country | Median forecast error (share of actual demand) | Average hourly demand in January to September 2019 (MW) | Approximate typical miss (MW) |
| --- | --- | --- | --- |
| Netherlands | 9.54% | 12,814.9 | about 1,220 |
| Switzerland | 7.40% | 6,501.2 | about 480 |
| Germany | 2.49% | 55,786.3 | about 1,390 |
| Denmark | 0.71% | 3,753.7 | about 27 |

## The data

- **Source:** the Open Power System Data time series package, version 2020-10-06, compiled from the ENTSO-E Transparency Platform and the transmission system operators of each country. Attribution: Open Power System Data. 2020. Data Package Time series. Version 2020-10-06. https://doi.org/10.25832/time_series/2020-10-06. (Primary data from various sources, for a complete list see URL).
- **Licence:** I could not confirm the exact licence terms for this package, and the terms of the primary sources apply. The data is not stored in this repository, and only the queries, the decision log and the findings are published. How to get the data and load it is in data/README.md.
- **The data ends on 30 September 2020,** and 2020 includes the COVID-19 pandemic, when demand fell. Figures for 2020 are not read as a trend.
- **Many measures are incomplete.** 205 of the 298 measures have a value in at least 50,000 of the 50,401 hours. The other 93 start late, stop early or have gaps.

| Measure | Value |
| --- | --- |
| Hours in the file | 50,401 |
| Columns in the source file | 300 (two timestamps and 298 measures) |
| Countries | 32 |
| Rows in the reshaped table | 13,686,403 |

## How the project is built

| Step | What it does | Scripts |
| --- | --- | --- |
| Load | Loads the file unchanged, in two parts, with every column as text | data/README.md |
| Profile | Counts rows, blanks, hours and measure types, and how complete each measure is | sql/01 to sql/03 |
| Reconcile | Tests whether each country total equals the sum of its sub-areas | sql/04 |
| Reshape and validate | Builds a typed table with one row for each hour and measure, and checks it against the raw table | sql/05 to sql/07 |
| Screen | Finds hours with demand far outside a country's normal range, groups them into episodes and flags them | sql/08 to sql/14 |
| Names | Adds a table of country names | sql/15 and sql/16 |
| Coverage | Checks which countries have generation, price and forecast data | sql/17 to sql/21 |
| Analyse | Answers the five business questions | sql/analysis |

| Quality check | Result |
| --- | --- |
| Filled cells in the raw table compared with rows in the reshaped table | 13,686,403 and 13,686,403 |
| Readings or timestamps that failed to convert | 0 |
| Local time derived from UTC compared with the file's local time | 0 mismatches in 50,401 hours |
| Total wind compared with onshore plus offshore wind, mean gap | 0.0 to 0.3 MW in 12 areas |
| Country demand total compared with the sum of its sub-areas, mean gap as a share of the total | 0.02% or less in 7 comparisons |
| Hours flagged as suspect | 208 in 67 episodes, left out and kept in a separate table |

The decision log (docs/decision-log.md) holds 25 decisions, each with what was found, what was decided, why, and the limit of the decision.

## What I learned about BigQuery

- **Cost is set by the data a query reads.** Naming three columns instead of all of them cut a query's estimate from 314.01 MB to 84.97 MB, a fall of 72.9%. The reshaped table holds 1.09 GB by BigQuery's count and 73.19 MB when stored, so every query selects only the columns it needs and filters on the columns the table is clustered by.
- **Loading is its own skill.** The file was over the console's 100 MB limit, so it was split in two and loaded as text, and the load was checked against the file.
- **Wide data needs reshaping.** The country is part of each column name, so the 298 measure columns were reshaped into rows with UNPIVOT before anything could be grouped by country.
- **Time zones and windows need care.** Local hours were derived with a time zone, calendar years were compared over the same months, and 2020 was kept apart from earlier springs.
- **Check every result.** A one-line summary showed a single reading of 2,170,811 MW in Slovakia, and a coverage table showed that a plain country code is the total of its sub-areas, so adding them would have counted the same electricity twice.
- **Say what was decided after seeing the data.** The screening limits and the choice to rank forecast errors by the median were made after the extreme values were seen, and the log says so.

## Repository structure

    european-power-system-analysis/
    ├── data/
    │   └── README.md
    ├── docs/
    │   ├── decision-log.md
    │   └── findings.md
    ├── sql/
    │   ├── 01_profile_measure_columns_detail.sql
    │   ├── 02_profile_measure_columns_summary.sql
    │   ├── 03_profile_by_measure_type.sql
    │   ├── 04_reconcile_load_totals_to_sub_areas.sql
    │   ├── 05_build_long_table.sql
    │   ├── 06_validate_long_table.sql
    │   ├── 07_check_local_time.sql
    │   ├── 08_check_country_load_coverage.sql
    │   ├── 09_mean_load_by_country_before_screening.sql
    │   ├── 10_screen_extreme_load_hours.sql
    │   ├── 11_list_extreme_load_hours.sql
    │   ├── 12_group_extreme_load_hours_into_episodes.sql
    │   ├── 13_build_suspect_load_hours_table.sql
    │   ├── 14_check_suspect_load_hours_table.sql
    │   ├── 15_build_country_names_table.sql
    │   ├── 16_check_country_names_table.sql
    │   ├── 17_check_generation_measure_coverage.sql
    │   ├── 18_compare_wind_total_with_onshore_and_offshore.sql
    │   ├── 19_check_generation_coverage_by_country.sql
    │   ├── 20_check_price_zone_coverage.sql
    │   ├── 21_check_forecast_coverage_by_country.sql
    │   └── analysis/
    │       ├── q01_electricity_demand_by_country_and_year.sql
    │       ├── q02_peak_hour_and_weekday_by_country.sql
    │       ├── q02_daily_shape_by_season_and_year.sql
    │       ├── q03_wind_and_solar_share_of_demand.sql
    │       ├── q04_price_relationship_with_load_and_generation.sql
    │       ├── q05_forecast_error_by_country_and_period.sql
    │       └── q05_forecast_error_by_hour_of_day.sql
    ├── .gitignore
    └── README.md

## Skills shown

- **BigQuery SQL:** loading, UNPIVOT, CREATE TABLE AS with clustering, temporary functions, window functions, time zones, CORR and APPROX_QUANTILES.
- **Data quality:** profiling, reconciliation of totals to their parts, screening for extreme values, and validation of every table I built.
- **Cost awareness:** reading the estimate before each run and designing queries to read less.
- **Communication:** a decision log and plain-English findings with every figure traceable to a table.

## Limitations

- The results are associations. The data does not show why demand, generation, prices or forecast errors differ.
- The data ends on 30 September 2020, and 2020 includes the pandemic.
- Price results cover three countries, and the nine zones are three markets. The size of the price effect was not measured.
- Three series (the Netherlands, the United Kingdom and Switzerland) show one-year steps in demand that I could not explain, and Norway's forecast error is close to zero for reasons I did not test.
- The sizes in MW in "What should change" are approximate and mix two periods.
- I could not confirm the licence terms of the primary data.
- The BigQuery sandbox deletes tables after 60 days, so the scripts are the lasting record. To rebuild the tables, follow data/README.md.

## Author

Friday Onojah. GitHub: [HonourJAH](https://github.com/HonourJAH). LinkedIn: [linkedin.com/in/friday-onojah-9a5698219](https://www.linkedin.com/in/friday-onojah-9a5698219).