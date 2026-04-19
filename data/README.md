# Data directory

This folder holds the project's datasets.

## `processed/`

Cleaned artifacts produced by `notebooks/02_data_quality_and_descriptives.ipynb`.
Ship with the replication package so that downstream steps can run without
re-downloading the 750 MB raw dataset.

- `tracks_labeled.parquet` — unique Spotify tracks joined to genre-bucket labels
- `rq1_dataset.parquet` — Latin / Pop / Rock tracks with `energy` values (input for ANOVA in Phase 2)
- `rq2_dataset.parquet` — ten audio features + `popularity` target (input for regression in Phase 2)

## Raw data (not shipped — 750 MB total)

The raw CSVs live in two folders at the project root:

```
Data Sources/
    spotify_artists.csv      (6.2 MB)
    spotify_albums.csv       (76 MB)
    spotify_tracks.csv       (256 MB)
Features Extracted/
    low_level_audio_features.csv  (409 MB)
    lyrics_features.csv           (6.2 MB)
```

They are excluded from this replication package (and from git via `.gitignore`)
because of their size. To reproduce the pipeline end-to-end:

1. Download the **SpotGenTrack Popularity Dataset** from the original Mendeley page:
   <https://data.mendeley.com/datasets/4m2x4zngny/1>
2. Unzip so that the two folders above sit at the project root.
3. Run `notebooks/02_data_quality_and_descriptives.ipynb` top-to-bottom.

The `data/processed/*.parquet` files will then be regenerated identically.
