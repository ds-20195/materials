# Walkability Optimizer

Student microproject for Data and the State (DATA 20195/30195), Spring 2026.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ds-20195/materials/blob/main/S26-projects/WalkOpt/WalkOpt.ipynb)

A tool for finding census tracts that match your priorities for walking, biking, and transit within a rent budget, plus a regression on what drives walkability scores in Chicago.

![Figure from the notebook](figure.png)

## Data

- Walk Score API scores (not included here)
- USDA RUCA codes
- Chicago Data Portal bus stops, grocery stores, parks, and schools
- ACS (via the Census API)

## Running it

**This notebook will not run from this folder alone**: the saved Walk Score results are not included, so it needs a Walk Score API key and a Census API key.
