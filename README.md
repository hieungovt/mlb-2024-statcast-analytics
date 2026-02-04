# MLB 2024 Season Baseball Analytics Dashboard

An interactive R Flexdashboard analyzing pitching and hitting statistics from the 2024 Major League Baseball season using various machine learning techniques.

## 📊 Dataset Overview

This project analyzes pitching and hitting statistics from the 2024 MLB season sourced from [Baseball Savant](https://baseballsavant.mlb.com/). The data includes pitchers with a minimum of 75 plate appearances.

### Data Files

| File | Description |
|------|-------------|
| `4seamfastball.csv` | 4-seam fastball data for Naive Bayes classification |
| `loess.csv` | Fastball speed and swing/miss data for LOESS regression |
| `multStats.csv` | Pitching statistics for multiple regression analysis |
| `knnstats.csv` | ERA and pitching metrics for kNN classification |
| `logistic.csv` | Pitch type data for logistic regression |
| `ridge.csv` | Hitter statistics for ridge regression |

### Key Variables

**Pitching Metrics:**
- 4-Seam Fastball % & Average MPH
- Zone Swing & Miss %
- Earned Run Average (ERA)
- Strikeout & Walk Percentages
- xwOBA (Expected Weighted On-Base Average)
- Barrel Rate & Hard Hit %
- Whiff & Swing Percentages

**Hitting Metrics:**
- Plate Appearances (PA)
- Isolated Power (ISO)
- Sprint Speed
- Strikeout & Walk Rates

## 🛠️ Tech Stack

### Programming Language
- **R** (version 4.x recommended)

### Dashboard Framework
- **flexdashboard** - Interactive R Markdown dashboards

### Key Libraries

| Category | Libraries |
|----------|-----------|
| **Visualization** | ggplot2, plotly, viridis, gridExtra |
| **Data Manipulation** | dplyr, tidyr, data.table |
| **Reporting** | knitr, kableExtra, broom |
| **Machine Learning** | e1071 (Naive Bayes), FNN (kNN), glmnet (Ridge/Lasso), caret |
| **Statistical Analysis** | car (VIF), pROC (ROC curves), statmod, gmodels |

## 📈 Results Summary

### 1. Naive Bayes Classification
**Research Question:** Can we predict a pitcher's handedness using 4-seam fastball statistics?

| Metric | Right-Handed | Left-Handed |
|--------|--------------|-------------|
| Classification Rate | ~97% | ~4% |

**Finding:** The model excels at predicting right-handed pitchers but struggles with left-handed pitchers due to class imbalance. This highlights why left-handed pitchers are highly valued in MLB—they're rare and harder to categorize.

---

### 2. LOESS Regression
**Research Question:** Can we model the relationship between zone swing-and-miss percentage and fastball speed?

| Parameter | Best Value | MSE |
|-----------|------------|-----|
| Span | 0.25 | Lowest |
| Degree | 2 | Best fit |

**Finding:** An upward trend exists—as fastball speed increases, zone swing-and-miss percentage also increases. The faster the pitch, the harder it is to hit.

---

### 3. Multiple Linear Regression
**Research Question:** Can we predict a pitcher's strikeout rate using quality-of-contact metrics?

| Metric | Value |
|--------|-------|
| R² | **83.6%** |
| RMSE | 0.404 |

**Key Predictors:** Player age, xwOBA, swing speed, squared-up swings, zone swing-and-miss %, hard hit %, barrel rate

**Finding:** The model explains 83.6% of variance in strikeout percentage with normally distributed residuals.

---

### 4. k-Nearest Neighbors Classification
**Research Question:** Can we classify pitchers into low, medium, or high ERA categories?

| Metric | Value |
|--------|-------|
| Best k | 10 |
| Accuracy | **81.29%** |

**Finding:** The kNN model with k=10 successfully classifies ERA categories with similar performance across all three classes.

---

### 5. Logistic Regression
**Research Question:** Can we classify pitch types (4-seam fastball vs. slider) using pitch metrics?

| Metric | Value |
|--------|-------|
| AUC | **0.964** |
| Optimal Threshold | 0.48 |

**Key Finding:** A 1% increase in whiff rate reduces odds of 4-seam fastball by ~23%, reflecting that sliders generate more whiffs than fastballs.

---

### 6. Ridge Regression (Poisson)
**Research Question:** Can we predict a hitter's plate appearances using power and speed metrics?

| Metric | Value |
|--------|-------|
| Pseudo-R² | ~35% |
| β (ISO) | 0.0226 |
| β (Sprint Speed) | 0.00935 |

**Finding:** Isolated power has approximately 2.4x more impact on plate appearances than sprint speed. Power hitters tend to get more playing time.

## 🚀 Getting Started

### Prerequisites
```r
install.packages(c(
  "flexdashboard", "ggplot2", "plotly", "knitr", "kableExtra",
  "dplyr", "tidyr", "data.table", "broom",
  "e1071", "gmodels", "FNN", "caret", "car",
  "glmnet", "pROC", "statmod", "viridis", "gridExtra"
))
```

### Running the Dashboard
1. Clone or download this repository
2. Open `FinalProject-1 (1).Rmd` in RStudio
3. Ensure all CSV data files are in the same directory
4. Click "Knit" or run:
```r
rmarkdown::render("FinalProject-1 (1).Rmd")
```

## 👥 Contributors

| Name | Role | Background |
|------|------|------------|
| **Jacob Bloedorn** | Naive Bayes & LOESS Analysis | CMDA Senior, Northern Virginia |
| **Leo Annett** | kNN Classification & Multiple Regression | CMDA Junior, Yorktown, VA |
| **Hieu Ngo** | Logistic Regression & Ridge Regression | CMDA Junior, Vietnam |

## 📚 Data Sources

- [Baseball Savant Custom Leaderboard](https://baseballsavant.mlb.com/leaderboard/custom?year=2024&type=pitcher&filter=&min=q&selections=pa%2Ck_percent%2Cbb_percent%2Cwoba%2Cxwoba%2Csweet_spot_percent%2Cbarrel_batted_rate%2Chard_hit_percent%2Cavg_best_speed%2Cavg_hyper_speed%2Cwhiff_percent%2Cswing_percent&chart=false&x=pa&y=pa&r=no&chartType=beeswarm&sort=1&sortDir=desc)
- [Project Data Files (Google Drive)](https://drive.google.com/drive/folders/1HM_x03ytwR1sQvwsBv_Ps0pcQMci27Xd?usp=sharing)

## 📄 License

This project was created for educational purposes as part of a CMDA (Computational Modeling and Data Analytics) course project.

---

*Last Updated: February 2026*
