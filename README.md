# Wrangling Life Expectancy and GDP per Capita Data

Do people in richer countries live longer, and has the life expectancy gap between the poorest and richest countries narrowed since 2000?

## Key findings

- In 2023, GDP per capita and life expectancy had a Spearman rank correlation of 0.86 across 203 countries.
- Median life expectancy was 64.1 years in the 37 countries under $2,000 GDP per capita, and 82.4 years in the 34 countries above $40,000.
- Median life expectancy in the poorest quarter of countries rose from 55.5 years in 2000 to 65.8 in 2023. In the richest quarter it rose from 77.9 to 82.2.
- The gap between those two groups fell from 22.4 years to 16.3 years, but it is still large.
- The notebook notes this is an association, not proof that income causes longer lives.

## What I did

- Gathered life expectancy data by downloading a CSV from Our World in Data, and GDP per capita from the World Bank API (17,556 records).
- Found and documented two data quality issues (15.6% of GDP values missing; rows for regions and groups mixed in with countries) and two tidiness issues (nested dictionary columns; one observation split across two tables).
- Cleaned each issue, checked each fix with code, and explained each choice.
- Joined the sources on country code and year into one table of 11,353 rows covering 213 countries, then stored raw and cleaned files separately.

## Tools

Python, pandas, requests, Matplotlib, seaborn, Jupyter Notebook.

## Files

| File | What it is |
|---|---|
| `Data_Wrangling_Project_Starter.ipynb` | Gathering, assessing, cleaning and analysis, with written justifications |

The raw datasets are NOT included in this public repo. They come from Our World in Data (life expectancy) and the World Bank API (GDP per capita and country list).

## How to run

1. Install Python with pandas, requests, Matplotlib, seaborn and Jupyter.
2. Open the notebook and run all cells. It downloads the data into a `data` folder, and reuses files already there.

## About this project

Completed for the Udacity Data Analyst Nanodegree (passed project review, November 2026). Starter materials and project specifications belong to Udacity. The analysis and write-up are my own. See NOTICE.md. If you are a current Udacity student, do not copy this work; submitting it is a violation of the Udacity Honor Code.
