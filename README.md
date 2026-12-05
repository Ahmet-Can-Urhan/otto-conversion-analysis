# E-Commerce Customer Behavior and Purchase Conversion Analysis

## Overview

This project analyzes e-commerce customer behavior using the [OTTO Recommender Systems Dataset](https://github.com/otto-de/recsys-dataset).

The objective is to identify behavioral patterns associated with purchase conversion and derive actionable business recommendations.

## Research Objectives

- Analyze user interactions during e-commerce sessions.
- Compare purchased and non-purchased sessions.
- Investigate the click-to-cart-to-purchase funnel.
- Examine associations between session behavior and purchase conversion.
- Develop data-driven business recommendations.

## Dataset

The project uses the OTTO Recommender Systems Dataset, which contains anonymized e-commerce session events:

- Clicks
- Cart additions
- Orders

Dataset source: [OTTO Recommender Systems Dataset](https://github.com/otto-de/recsys-dataset).

### Data organization

Dataset files are organized under `data/`:

| Directory | Description |
|---|---|
| `data/raw/` | Original dataset files, kept unchanged |
| `data/processed/` | Cleaned, transformed, and analysis-ready datasets |

Large dataset files are versioned with [Git Large File Storage (Git LFS)](https://git-lfs.com/). Git LFS must be installed and initialized before cloning or pulling the large data files.

See [data/README.md](data/README.md) for additional details.

## Methodology

The project follows the six stages of the CRISP-DM process:

1. Business Understanding
2. Data Understanding
3. Data Preparation
4. Modeling
5. Evaluation
6. Deployment / Recommendations

The analysis is documented in the Jupyter notebook:

[`notebooks/OTTO_Conversion_Analysis.ipynb`](notebooks/OTTO_Conversion_Analysis.ipynb).

## Repository Structure

```text
otto-conversion-analysis/
├── data/
│   ├── raw/          # Original, unmodified dataset files
│   ├── processed/    # Cleaned and transformed datasets
│   └── README.md
├── notebooks/
│   └── OTTO_Conversion_Analysis.ipynb
├── .gitattributes    # Git LFS tracking rules
├── .gitignore
├── README.md
├── requirements.txt
└── LICENSE
```

## Setup

Clone the repository and install the Python dependencies:

```bash
git clone https://github.com/Ahmet-Can-Urhan/otto-conversion-analysis.git
cd otto-conversion-analysis
pip install -r requirements.txt
```

Install and initialize Git LFS before downloading the large dataset files:

```bash
git lfs install
git lfs pull
```

## Team

- Ahmet Can Urhan — Computer Engineering
- Acheampong Adu Yeboah — Computer Engineering
- Ediz Ketenci — International Trade and Finance
