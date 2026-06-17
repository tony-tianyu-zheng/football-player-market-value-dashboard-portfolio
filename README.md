# Football Player Market Value App

Interactive analytics app and end-to-end machine learning pipeline for estimating football player market values across Europe's Big 5 leagues.

Live demo: [sa-football-player-market-value-app.vercel.app](https://sa-football-player-market-value-app.vercel.app/)

## Overview

This project combines data engineering, predictive modeling, and frontend analytics into one workflow:

- collect player-season performance data from API-Football and Understat
- align it with Transfermarkt valuation history
- train position-specific models to estimate end-of-season market value
- publish the results in a Next.js dashboard for player and squad analysis

The app lets users explore historical market values, projected 2025-26 values, percentile-based player comparisons, and squad-level value movement.

For the full methodology, modeling decisions, and results discussion, see [README_METHODS_AND_RESULTS.md](README_METHODS_AND_RESULTS.md).

## Key Features

- Player explorer with search, league filters, club filters, and historical value trends
- Position-specific percentile views for comparing players against their cohort
- Squad and league overview page with projected risers, fallers, and value distribution
- Position-aware regression pipeline with benchmarking and feature importance exports
- DuckDB-backed analytics layer used directly by the web app

## Tech Stack

- Frontend: Next.js 16, React 19, TypeScript, Tailwind CSS, Recharts
- Data layer: DuckDB
- Modeling: Python, pandas, NumPy, scikit-learn, LightGBM
- Data sources: API-Football, Understat, Transfermarkt snapshot

## Repository Structure

- `app/`, `components/`, `lib/`: web application and API routes
- `scripts/`: data collection, dataset construction, modeling, and DuckDB build steps
- `notebooks/`: exploratory analysis and results notebooks
- `data/`: prepared datasets, reports, predictions, and analytics database

## Running The App

### Prerequisites

- Node.js 20+ recommended
- npm

### Start locally

```bash
npm install
npm run dev
```

Then open `http://localhost:3000`.

## Data And Modeling Pipeline

### 1. Collect football data

Use one of the API-Football ingestion scripts:

- `scripts/api_football_players_flow.py`
- `scripts/api_football_fixture_players_flow.py`

Set your API key before running either script:

```bash
export API_FOOTBALL_KEY=your_key_here
```

### 2. Build the merged regression dataset

```bash
python scripts/build_player_value_regression_dataset.py
```

Outputs:

- `data/merged/player_season_regression_dataset.csv`
- `data/merged/player_season_regression_dataset_all3.csv`

### 3. Prepare model-ready tables

Run:

- `notebooks/regression_data_prep.ipynb`

Expected outputs:

- `data/merged/player_value_modeling_2015_16_to_2024_25.csv`
- `data/merged/player_stats_2025_26_null_market_value.csv`

### 4. Train position-specific models and generate predictions

```bash
python scripts/model_player_market_values_by_position.py
```

Outputs:

- `data/merged/player_market_value_model_comparison.csv`
- `data/merged/player_market_value_predictions_2025_26.csv`
- `data/merged/player_market_value_feature_importance_top10.csv`

### 5. Build the analytics database used by the app

```bash
python scripts/build_player_analytics_duckdb.py
```

Output:

- `data/merged/player_analytics.duckdb`

## Project Highlights

- Built a full pipeline from raw sports data ingestion to deployable analytics product
- Modeled player value by position instead of using a single global estimator
- Exposed model outputs through an interactive UI instead of leaving them in notebooks
- Structured the data in DuckDB so the app could query fast, app-ready analytics tables

## Notes

- The repository includes prepared datasets and generated outputs so the dashboard can be explored without rerunning the full pipeline.
- API collection requires your own `API_FOOTBALL_KEY`.
- Historical values in the app are actual observed values; the `2025-26` row is a projected end-of-season estimate.
