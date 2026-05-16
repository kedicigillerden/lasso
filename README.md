# Electricity Demand Forecasting – LASSO and OLS Models

This repository contains a reproducible Python project for hourly electricity demand modelling.

## Purpose

The project estimates electricity consumption models using weather, calendar and macroeconomic variables. It is designed to avoid the main identification problem in single-year hourly models: monthly macro variables such as PMI, interest rate and capacity utilization cannot be interpreted as pure main effects when full month fixed effects are included.

## Model logic

The script separates the analysis into model families:

1. **Seasonal baseline model**
   - Uses HDD, CDD, night, weekend and month fixed effects.
   - Does not include PMI, IR or CUR as main effects.

2. **Macro interaction model**
   - Keeps month fixed effects.
   - Uses macro variables only through interactions with variables that vary within month, such as HDD, CDD, night, weekend and hour_z.

3. **Macro robustness model**
   - Removes month fixed effects.
   - Includes PMI, IR and CUR as main effects.
   - Results should be interpreted as macro-augmented associations rather than pure causal effects.

## Important modelling corrections

- `month` is not used as a numeric continuous/polynomial variable.
- `hour` is not used raw as 0–23 in interactions.
- `hour_z` is created as a standardized hour variable and used in interaction terms.
- Full month dummy models do not include PMI, IR and CUR as main effects.

## Expected data structure

Place raw files under:

```text
data/raw/consumption/
data/raw/temperature/
data/raw/economic/
```

Expected file names can be edited inside `talep_tahmin_tek_dosya.py`.

## Outputs

Model reports are written to:

```text
outputs/reports/
```

Figures are written to:

```text
outputs/figures/
```

## Run locally

```bash
pip install -r requirements.txt
python talep_tahmin_tek_dosya.py
```
