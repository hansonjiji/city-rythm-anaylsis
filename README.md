# The Rhythm of NYC's Night

A data analysis project exploring when and where New York City gets loud,
using 200,000 real noise complaints from NYC's 311 service (Dec 2025 - Jun 2026).

## What I found

- **10pm-midnight** is the loudest window across all boroughs
- **Sunday at 1am** is the single noisiest hour of the entire week - Saturday night spilling over
- **The Bronx and Brooklyn** generate the most complaints; Staten Island is the quietest by far
- Every borough follows the same U-shaped curve - loud at night, quiet at dawn, building through evening

## Visualizations

### Complaints by Hour of Day
![Hourly](visuals/hourly_noise.png)

### Complaints by Borough
![Borough](visuals/borough_hourly_noise.png)

### Heatmap - Day vs Hour
![Heatmap](visuals/heatmap_noise.png)

## Data source

[NYC Open Data - 311 Service Requests](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9)

## Tools used

- Python, Pandas, Matplotlib, Seaborn
- Jupyter Notebook

## How to run

Install dependencies and launch Jupyter:
pip install pandas matplotlib seaborn jupyter
jupyter notebook notebooks/
