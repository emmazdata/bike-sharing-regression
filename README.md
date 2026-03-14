# 🚲 Bike Sharing Demand — Multiple Linear Regression in R

> Academic project · M1 MIDO, 2024–2025 · Linear Models Course  
> Authors: Alexandre Zenou, Emma Zouari, Elie Levy

[![R](https://img.shields.io/badge/R-4.x-276DC3?style=flat&logo=r&logoColor=white)](https://www.r-project.org/)
[![Status](https://img.shields.io/badge/Status-Complete-success)](.)

---

## 📌 Overview

Bike-sharing systems are now present in over 3,000 cities worldwide. Predicting rental demand is key for fleet management and urban mobility planning. This project models the number of bike rentals (`velos`) as a function of weather, temporal, and contextual variables using multiple linear regression.

**Dataset:** 1,817 observations · 13 variables · daily aggregated records from a city's bike-sharing system

**Response variable:** `velos` — number of bike rentals per time slot

---

## 🎯 Objectives

- Explore the distribution of all variables and their associations with bike rentals
- Build and compare multiple linear regression models
- Apply variable selection (stepwise AIC) and non-linear transformations
- Evaluate out-of-sample predictive performance (MSE, RMSE)

---

## 🗂️ Repository Structure

```
bike-sharing-regression/
│
├── projet.csv               # Raw dataset (1 817 observations)
├── Projet_final_MGL.Rmd     # R Markdown source — reproducible analysis
├── Project_MGL-final.pdf    # Rendered report
└── README.md
```

---

## 📐 Methods

### Exploratory Data Analysis
- Distribution of all categorical variables (season, month, hour slot, weather, working day)
- Distribution of quantitative variables (temperature, humidity, wind speed)
- Correlation matrix with significance tests — strong positive association between temperature and rentals (r = 0.577), negative association with humidity (r = −0.287)
- Log transformation of `velos` justified by its right-skewed distribution

### Modelling Strategy

Three candidate models were built and compared:

| Model | Description | RMSE (train) | RMSE (test) | MSE (test) |
|-------|-------------|-------------|------------|------------|
| `mod` | Full linear model — all predictors | 0.509 | 0.547 | 0.283 |
| **`mod_opt`** | **Stepwise AIC selection (backward)** | **0.515** | **0.539** | **0.268** |
| `mod2_opt` | `mod_opt` + quadratic term for wind | 0.719 | 0.730 | 0.539 |

**Final model: `mod_opt`** — selected by stepwise backward AIC, retaining `saison`, `mois`, `horaire`, `meteo`, `humidite`, `vent`, `temperature1`.

### Key findings
- **Time slot** (`horaire`) is the strongest predictor — rentals peak between 11h–19h
- **Temperature** has a strong positive association with demand
- **Humidity** shows a significant negative association
- **Weather conditions** matter: clear weather drives markedly higher rentals
- Adding a quadratic term for wind improves fit slightly but reduces out-of-sample performance

### Model Diagnostics
- Residuals vs. Fitted: minor non-linearity detected
- Q–Q plot: normality assumption broadly satisfied
- Cook's distance: influential observations identified but not overly distorting
- Breusch-Pagan: mild heteroskedasticity noted

---

## 📊 Results

The final model (`mod_opt`) achieves an adjusted R² of approximately **0.75**, explaining 75% of the variance in bike rentals. The model generalises well — RMSE on train (0.515) and test (0.539) are very close, indicating no overfitting.

Assuming a Gaussian distribution for `velos` further reduces the MSE to **0.248**, confirming the model's robustness.

---

## 🛠️ Tools & Packages

| Tool | Purpose |
|------|---------|
| R 4.x | Statistical computing |
| `tidyverse` | Data wrangling & visualisation |
| `MASS` | Stepwise AIC (`stepAIC`) |
| `GGally` | Correlation matrix visualisation |
| R Markdown | Reproducible report |

---

## 📝 Note

This is an observational dataset. All estimated effects are interpreted as **associations**, not causal relationships.
