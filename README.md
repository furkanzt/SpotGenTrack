# DI 501 Term Project — SpotGenTrack Analysis

Interim deliverable for METU DI 501 (Introduction to Data Informatics), Spring 2026.

## Research questions

- **RQ1 (hypothesis test).** Does mean `energy` differ significantly across Latin / Pop / Rock tracks on Spotify? Tested with one-way ANOVA.
- **RQ2 (machine learning).** Predict `popularity` (0–100) from 10 high-level Spotify audio features using regression.

## Repository layout

```
Data Sources/          Raw SpotGenTrack CSVs (artists, albums, tracks)
Features Extracted/    Raw SpotGenTrack feature CSVs (unused in Phase 1)
data/processed/        Cleaned parquet files produced by the profiling notebook
notebooks/             Jupyter notebooks (numbered by pipeline stage)
reports/               IEEE paper sources
reports/figures/       Generated figures (.pdf + .png at 300 dpi)
requirements.txt       Python dependencies
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Reproducing Phase 1

1. `notebooks/02_data_quality_and_descriptives.ipynb` — Step 3: profiling + descriptives.

Generated artifacts:
- `reports/table1_descriptive_stats.csv` — Table I (descriptive stats)
- `reports/table2_naive_baseline.csv` — Table II (median-baseline MAE/RMSE)
- `reports/figures/fig1_energy_by_bucket.{pdf,png}` — Figure 1
- `reports/figures/fig2_correlation_heatmap.{pdf,png}` — Figure 2 (referenced in text)
- `data/processed/{tracks_labeled,rq1_dataset,rq2_dataset}.parquet`

## Final paper

`reports/interim_report.docx` — IEEE conference format, 2–3 pages.

## Raw data

The `Data Sources/` and `Features Extracted/` folders are **not included** in this replication package due to size (~750 MB combined). They can be downloaded from the SpotGenTrack Popularity Dataset reference cited in the paper and placed in the project root with their original folder names.
