# Data Directory

This directory stores the datasets used throughout the project.

## Structure

### `raw/`

Contains the original OTTO dataset files obtained from the official dataset source.

- Preserve these files without modification.
- Use them as the source for all preprocessing steps.
- Large files are tracked using Git LFS.

### `processed/`

Contains datasets produced during data preparation, including cleaned, transformed, aggregated, and feature-engineered data used for analysis and modeling.

- Generate these files from the raw data through the documented workflow.
- Keep processing steps reproducible through the project notebook.
- Track large files using Git LFS as well.

## Data Versioning

Large dataset files are stored with [Git Large File Storage (Git LFS)](https://git-lfs.com/).

Install Git LFS and run `git lfs install` before pulling the dataset files. The repository's `.gitattributes` file defines which file types are managed by LFS.

Do not place credentials, API keys, or other secrets in this directory.
