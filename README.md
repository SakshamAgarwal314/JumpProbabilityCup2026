# Probability Cup

Probability Cup is a Python project for forecasting international football. I built matchup-specific models for the competition, then turned the core forecasting workflow into a reusable notebook. The notebook estimates regulation results, knockout advancement, and events such as goal totals, shots on target, corners, cards, and offsides.

The included Northbridge–Southport demo uses 72 synthetic fixtures across four fictional teams. It runs offline with Python 3.12.

## Run the demo

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Start JupyterLab with `python -m jupyterlab`, open `forecasting.ipynb`, and choose **Run All Cells**. For a terminal run from the repository root, export and run the same notebook as Python.

```sh
python -m nbconvert --to python forecasting.ipynb --output-dir outputs
MPLBACKEND=Agg python outputs/forecasting.py
```

The default demo produces 16 prices. Each run writes the following forecast exports to `outputs/`.

| File suffix | Contents |
| --- | --- |
| `_prices.csv` | Probabilities, fair decimal odds, and model assumptions for each outcome |
| `_rates.csv` | Estimated team rates, sample sizes, effective sample sizes, and pooled means |
| `_settings.json` | Forecast date, input path, and model settings |

## How it works

1. Deduplicate team-fixture records and keep completed 90-minute fixtures dated before the forecast cutoff.
2. For each statistic, take equal numbers of complete, recent observations per team. Weight recent matches more heavily and shrink estimates toward the pooled mean.
3. Combine each team's production rate with its opponent's allowance rate. Use a Dixon–Coles score grid for goals and Poisson or negative-binomial distributions for other counts.
4. Estimate advancement by combining regulation, extra time, and a configurable shootout probability. Compute fair decimal odds as the reciprocal of each positive probability.

The notebook checks probability normalization, the forecast cutoff, and sample balance. Model settings such as the recency half-life and low-score adjustment are configurable. Forecast accuracy and calibration would require a separate evaluation on observed outcomes.

## Use your own data

Place your CSV under `data/local/` and set `CACHE_PATH`, `TEAM_A`, `TEAM_B`, and `FORECAST_DATE` in the first code cell. Include one row per team per fixture with `fixture_id`, `team_name`, `date`, `goals_for`, `goals_against`, and either `status` or `status_short`. Use `FT` for fixtures completed in regulation and follow the [example CSV](data/example_matches.csv) for additional count columns. The notebook expects the input to contain the competition and team population you intend to model.

Edit `PROP_LINES` to change thresholds. To price player events, supply a player log with `player`, `team`, `fixture_id`, `date`, `minutes`, and a column for the requested statistic, then fill in `PLAYER_LINES` with the player's expected minutes.
