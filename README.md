# IPL Cricket Analytics

## Project Overview

IPL Cricket Analytics is an end-to-end data engineering and business intelligence project built using real IPL ball-by-ball cricket data from Cricsheet.

The project transforms raw JSON match data into clean, structured and analysis-ready datasets and presents important cricket insights through an interactive Power BI dashboard.

The project follows a layered data processing approach consisting of Bronze, Silver and Gold layers.

## Project Objectives

- Process IPL ball-by-ball match data.
- Clean and transform raw JSON data.
- Perform data quality checks and validation.
- Create fact tables, dimension tables and analytical summary tables.
- Export analytical datasets in Parquet format.
- Build an interactive Power BI dashboard.
- Analyse team, player, season and venue performance.

## Technology Stack

- Python
- Pandas
- PySpark
- PyArrow
- Parquet
- JupyterLab
- Power BI Desktop
- Git and GitHub

## Data Architecture

### Bronze Layer
Contains the original IPL JSON match files downloaded from Cricsheet.

### Silver Layer
Contains structured and cleaned datasets after parsing, transformation and validation.

### Gold Layer
Contains analytical fact tables, dimension tables and summary tables prepared for reporting.

### Power BI Layer
Uses the Gold datasets to create an interactive dashboard for IPL performance analysis.

## Project Structure

```text
IPL_Cricket_Analytics/
│
├── data/
│   ├── bronze/
│   ├── silver/
│   └── gold/
│       └── parquet/
│
├── reports/
│   ├── spark_analysis/
│   └── IPL_Cricket_Analytics_Dashboard.pbix
│
├── README.md
└── .gitignore
```

## Dataset Information

The project uses 1,243 IPL JSON match files from Cricsheet.

### Silver Layer

| Dataset | Records |
|---|---:|
| Deliveries | 295,732 |
| Matches | 1,243 |
| Players | 807 |
| Historical Teams | 19 |

### Gold Layer

| Dataset | Records |
|---|---:|
| fact_deliveries | 295,732 |
| dim_matches | 1,243 |
| dim_players | 807 |
| dim_teams | 19 |
| dim_date | 6,618 |
| gold_batting_summary | 738 |
| gold_bowling_summary | 577 |
| gold_season_summary | 19 |
| gold_team_summary | 15 |
| gold_venue_summary | 46 |

## Data Quality Results

- Total delivery records: 295,732
- Total IPL runs: 401,738
- Missing values in checked required delivery fields: 0
- Duplicate delivery records: 0

## Power BI Dashboard

![IPL Cricket Analytics Dashboard](reports/IPL_Dashboard_Screenshot.png)

The dashboard includes the following KPI cards:

- Total Matches
- Total Runs
- Total Wickets
- Highest Score
- Most Wins
- Total IPL Seasons
- Total IPL Teams

### Visualisations

- Team Performance – Total Runs
- Season-wise Runs Trend
- Toss Decision Analysis
- Top 10 Run Scorers
- Top 10 Wicket Takers

### Interactive Filters

- Season
- Team / Franchise
- Venue
- Player

## Key Analytical Findings

- Total IPL runs: 401,738
- Top run scorer: V Kohli – 9,346 runs
- Top wicket taker: YS Chahal – 233 wickets
- Matches where teams chose to field after winning the toss: 810
- Matches where teams chose to bat after winning the toss: 408

**Metric clarification:** The dashboard's Total Wickets KPI counts 14,705 recorded dismissals. Bowler-credited wickets are 13,482; these are different measures.

## Tools and Implementation Notes

The project was developed in a local Windows environment using Python, Pandas, PySpark, PyArrow and Power BI Desktop.

The Gold datasets were exported in Parquet format using Pandas/PyArrow after a local Windows Hadoop utility restriction prevented the Spark write process from working.

This project was not deployed to Microsoft Fabric and does not implement Delta Lake transaction logs.

## Future Enhancements

- Add automated data quality testing.
- Improve pipeline orchestration.
- Add more advanced cricket performance metrics.
- Explore cloud-based data engineering deployment.
- Enhance dashboard functionality.

## Data Source

Cricsheet IPL Data: https://cricsheet.org/

---

**Project Name:** IPL Cricket Analytics  
**Domain:** Sports Analytics  
**Focus:** Data Engineering and Business Intelligence