# Data Directory

This directory stores the datasets used throughout the project.

## Structure

### `raw/`

Contains the original OTTO dataset sample used by the notebook.

- Preserve the raw JSONL file without modification.
- Use it as the source for preprocessing.
- Large files are tracked using Git LFS.

### `processed/`

Contains datasets produced during data preparation.

The notebook writes the session-level feature dataset to:

`data/processed/session_features.csv`

It contains one row per session and the following fields:

- `session_id`
- `click_count`
- `cart_count`
- `order_count`
- `unique_products`
- `session_time_span_ms`
- `converted`

The file is generated in the **Data Preparation** phase of `notebooks/OTTO_Conversion_Analysis.ipynb`. Run that phase to regenerate it from the raw JSONL sample.

## Data Versioning

Raw and processed dataset files are intended to be versioned with [Git Large File Storage (Git LFS)](https://git-lfs.com/) where their size requires it.

Install Git LFS and run `git lfs install` before pulling large dataset files. The repository's `.gitattributes` file defines the tracked file patterns.

Do not place credentials, API keys, or other secrets in this directory.
