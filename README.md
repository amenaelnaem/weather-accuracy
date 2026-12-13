# Who Forecasts Best?

### Validating UK weather providers against observed conditions

This project answers one question: **which weather forecast is actually most accurate for UK locations, how quickly does each one get worse further ahead, and why?**

It compares the consumer apps people use every day (Apple Weather, BBC Weather, Met Office, OpenWeatherMap) against the raw forecast models they are built on (ECMWF, GFS, UKMO, ICON), scoring every forecast against what weather stations actually recorded. Most of the work is in turning several messy vendor feeds into one clean, validated dataset before any scoring happens.

The project runs on two tracks:

* **Track A, backtest:** two years of archived raw model forecasts scored against station observations.
* **Track B, live collection:** the consumer apps polled on a schedule for around 8 weeks, since none of them publish their past forecasts.

## Providers and their upstream sources

Most apps do not run their own physics: they take one or more national models and post process them. Knowing who feeds whom is what makes the "why" answerable.

| Provider | What it is built on | How the data is collected |
| --- | --- | --- |
| [Apple Weather](https://developer.apple.com/weatherkit/data-source-attribution) | Apple's own forecast since iOS 16, drawing on models from NOAA, Met Office/ECMWF, DWD, Météo France and others | WeatherKit REST API |
| BBC Weather | MeteoGroup/DTN from 2018; BBC announced a return to the Met Office in July 2025 | Public forecast pages |
| [Met Office](https://datahub.metoffice.gov.uk/docs/f/category/site-specific/overview) | Met Office UKV and global models, blended into site forecasts | Weather DataHub Global Spot API |
| OpenWeatherMap | Its own blend of public models | One Call API |
| [Raw models via Open Meteo](https://open-meteo.com/en/docs/historical-forecast-api) | ECMWF IFS, NOAA GFS, UKMO, DWD ICON, Météo France | Open Meteo APIs, archived forecasts from 2022 onwards |

### Hypotheses

1. BBC and Met Office forecasts should now look almost identical, since BBC switched back to Met Office data.
2. Apple's errors should correlate most strongly with whichever raw model it leans on most for the UK, which can be estimated from the data rather than guessed.

## Data collection

**Locations:** around 20 UK sites that each have an official weather station, chosen to cover different conditions: city (London, Manchester, Leeds), coastal (Plymouth, Aberdeen), upland (Aviemore) and so on. Using station locations means every forecast is checked against a real measurement rather than a modelled one.

**Variables:** hourly temperature, daily max and min temperature, rainfall amount, chance of rain and wind speed.

**Ground truth:** hourly station observations from [Meteostat](https://meteostat.net), cross checked against Met Office MIDAS Open where it overlaps, since MIDAS is quality controlled but published with a delay.

**Track A, backtest:** Open Meteo's [Previous Runs API](https://open-meteo.com/en/docs/previous-runs-api) gives what each model predicted 1, 2, 3 or more days before a given hour, which is exactly what scoring by lead time needs. The [Single Runs API](https://open-meteo.com/en/docs/single-runs-api) keeps individual ECMWF runs from March 2024, used as a clean check with no look ahead bias.

**Track B, live collection:** a scheduled GitHub Actions job polls each consumer provider every 6 hours and saves the raw response untouched, stamped with when it was fetched. Raw files are never edited; every cleaning step reads from them and writes somewhere new, so any number in the results can be traced back to the exact response it came from.

## Normalisation and validation

Every provider describes the same weather differently, so nothing can be compared until it is all in one shape. Everything lands in a single long table with one row per forecast value:

| Column | Example |
| --- | --- |
| provider | met_office |
| site_id | manchester_ringway |
| issued_at_utc | 2027-01-10 06:00 |
| valid_at_utc | 2027-01-12 15:00 |
| lead_hours | 57 |
| variable | temp_c |
| value | 4.2 |

### Normalisation problems solved

* **Units:** Kelvin, Celsius and Fahrenheit; m/s, km/h and mph; mm versus inches.
* **Time:** some feeds are UTC, some are UK local time, and the clocks changing in March and October creates duplicate or missing hours if handled naively.
* **Issue time vs valid time:** a forecast is only useful with both, so lead time can be worked out. Some feeds only say when they were fetched, not when the model ran.
* **Definition of a day:** the UK climate record measures daily max and min from 09:00 to 09:00, not midnight to midnight, so daily figures from apps are matched to the same window or rebuilt from hourly values.
* **Chance of rain:** one provider's "40%" can mean per hour, another's per day. These are mapped to one definition or kept apart.
* **Location:** model grid points are several km wide and sit at a different height to the station, so temperatures get a height correction before scoring.

### Validation layer

Each check is a [Pandera](https://pandera.readthedocs.io) schema or a polars expression, and every rejected row is logged with its reason rather than silently dropped.

* Schema and type checks on every raw file
* Physical range checks (no 60°C in Leeds, no negative rainfall)
* Duplicates from the same forecast being fetched twice
* Stale data: a provider returning an identical forecast to the previous fetch means it has not updated
* Gaps: missed collection runs and station outages
* Observation checks: sudden spikes and stations stuck on one value

The output is a **data quality report** per provider: how many rows arrived, how many failed and why. That report is a result in its own right, because how reliable a provider's feed is matters as much as how accurate its forecasts are.

## Accuracy analysis and the why

Every score is calculated by lead time (day 1 to day 7), because "most accurate" changes depending on how far ahead you look.

| Variable | Score | What it tells you |
| --- | --- | --- |
| Temperature | MAE and bias | Typical size of the miss, and whether a provider runs warm or cold |
| Rain yes/no | Hit rate and false alarm rate | Whether it cries wolf or misses rain |
| Chance of rain | Brier score and reliability plot | Whether "40%" really rains about 40% of the time |
| Everything | Skill vs a naive baseline | Whether it beats "tomorrow will be like today" or the seasonal average |

**Rigour:** differences between good providers are small and the data is noisy, so every ranking gets a bootstrap confidence interval on paired forecasts (same site, same hour, same lead time). If two intervals overlap, the honest answer is "no clear winner".

**Answering the why:**

* Test both hypotheses: how closely BBC tracks the Met Office, and which raw model Apple's forecasts move with most (correlation of errors, then a simple regression of Apple's forecast on the raw models).
* Break results down by site type and season to see where each provider struggles, for example coastal wind or upland temperature.
* Check whether apps that blend several models beat any single model.

## Roadmap

1. Pick sites, set up API keys and get the Track B collector running on a schedule.
2. Pull Track A backtest data and station observations; build the canonical table.
3. Build the validation layer, tests and the first data quality report.
4. Score the raw models by lead time with confidence intervals.
5. Score the consumer apps, run the why analysis and write up findings.

## Stack

Python, polars (pandas only where a library needs it), Pandera, httpx, Parquet files queried with DuckDB, pytest, matplotlib and GitHub Actions.

## Repo layout

```
weather-accuracy/
  collectors/      one module per provider, saves raw responses
  normalise/       units, time, sites, canonical schema
  validate/        Pandera schemas, checks, quality report
  score/           metrics, baselines, bootstrap
  notebooks/       analysis and charts
  tests/
  data/raw/        never edited
  data/clean/
  README.md
```

## Results

Coming soon: error by lead time per provider, data quality reports and findings on the two hypotheses.

## Sources

* [Apple WeatherKit data sources](https://developer.apple.com/weatherkit/data-source-attribution)
* [Met Office DataHub site specific forecasts](https://datahub.metoffice.gov.uk/docs/f/category/site-specific/overview)
* [Open Meteo Historical Forecast API](https://open-meteo.com/en/docs/historical-forecast-api)
* [Meteostat](https://meteostat.net)
