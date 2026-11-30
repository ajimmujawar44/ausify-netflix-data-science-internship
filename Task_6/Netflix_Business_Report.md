
# Netflix Content Strategy – Data Science Report

**Developed by:** Ajim Sikandar Mujawar  
**Programme:** Auspify Technologies  
**Date:** October 2026

## 1. Executive summary
Analysis of **8,790 titles** (6,126 movies, 2,664 TV shows) shows a catalogue that grew very quickly until
**2019** (2,016 titles added that year) and has since slowed. About 63% of titles have a non-US main country. The
mix is tilted towards movies (70%), and Mature-rated content is the largest audience segment (46%). Two predictive models were built:
an audience-maturity classifier (**Random Forest**, accuracy **74.1%**, ROC-AUC **0.827**) and a monthly
additions forecast (best method **Random Forest (trend + month)**, hold-out error about **38 titles/month**).

## 2. Methodology
1. **Data preparation** – converted hidden "Not Given" values to missing, parsed dates, split duration into minutes / seasons,
   grouped ratings into audiences, extracted genres and main country.
2. **Exploratory analysis** – content mix, growth, geography, genres, ratings, duration, release-to-addition lag, genre trends.
3. **Modelling** – (A) classification with Logistic Regression, Decision Tree, Random Forest and Gradient Boosting using a stratified 80/20
   split and 5-fold cross-validation; (B) time-based hold-out forecasting with baselines and regression models.
4. **Visualisation** – static executive dashboard plus a standalone interactive HTML dashboard.

## 3. Key findings
| Area | Finding |
|---|---|
| Volume | Peak of 2,016 additions in 2019; 1,879 in 2020; 1,498 in 2021 to date |
| Format | Movies 70% / TV 30%; TV share of additions 41% (2016) → 32% (2020) |
| Geography | 63% non-US main country; top markets: United States, India, United Kingdom, Pakistan, Canada |
| Genres | Most common: International Movies, Dramas, Comedies; rising: Comedies, Romantic Movies, Children & Family Movies |
| Audience | Mature 46%; Kids + Family 23% |
| Length | Median movie 98 min; 67% of TV shows have one season |
| Freshness | Median lag release→Netflix 1 year(s); 63% added within 2 years |

## 4. Model results
* **Maturity classifier** – best model **Random Forest**: accuracy 74.1% (majority baseline 54.4%),
  F1 0.720, ROC-AUC 0.827. Main drivers (Gradient Boosting): Children Family Movies, Kids TV, country: India, Independent Movies.
* **Forecast** – best approach **Random Forest (trend + month)**, MAE 38 titles/month (MAPE 23%). Next 6 months projected at about
  200 titles/month (1201 in total).

## 5. Recommendations (summary)
1. **Shift from volume to quality**
2. **Rebuild momentum in TV series**
3. **Double down on international content**
4. **Follow the genre momentum**
5. **Balance the audience portfolio**
6. **Rebalance new vs library content**
7. **Design content around typical formats**
8. **Fix metadata quality**

## 6. Limitations and next steps
* The data has no viewing/engagement metrics, so "success" cannot be measured – add watch-time, ratings and cost data.
* 2021 is a partial year and the monthly series is short; treat the forecast as a planning range and retrain regularly.
* Maturity is derived from the rating and some metadata is missing; richer text features (descriptions, cast) would improve the model.
* Next steps: add a recommender system, NLP on descriptions, and deploy the dashboard (Streamlit / Power BI).
