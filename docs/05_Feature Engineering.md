# Phase 05 – Forecasting Feature Engineering

## 1. Phase Overview

**Phase Name:** Forecasting Feature Engineering  
**Project Title:** AI-Enhanced Hyperlocal Food Demand Forecasting and Surge Intelligence Using Machine Learning, Deep Learning, and Time-Series Foundation Models

### Objective

The objective of Phase 05 is to analyze the integrated contextual demand dataset, understand the relationships between demand and contextual variables, engineer historical forecasting features, evaluate feature relevance and redundancy, audit potential data leakage, and prepare a validated dataset for subsequent forecasting model development.

This phase transforms the integrated hourly demand dataset into a forecasting-oriented feature dataset while preserving the original observations and maintaining chronological integrity.

### Study Configuration

| Parameter | Description |
|---|---|
| Study location | Hyderabad, India |
| Number of zones | 5 |
| Time granularity | Hourly |
| Time zone | IST |
| Start date | 2023-01-01 |
| End date | 2026-07-31 |
| Input dataset | `Integrated_Contextual_Demand_Final.csv` |
| Target variable | `order_count` |
| Final feature dataset | `data/final_forecasting_features.csv` |
| Dataset type | Synthetic proxy dataset |

### Hyperlocal Zones

| Zone ID | Zone Name |
|---|---|
| Z01 | Kondapur |
| Z02 | Hitech City |
| Z03 | Gachibowli |
| Z04 | Madhapur |
| Z05 | Kukatpally |

**Important:** The dataset represents a synthetic proxy of food delivery demand. Its patterns and relationships should not be interpreted as verified real-world food delivery statistics or causal effects.

---

## 2. Phase 05 Workflow

Phase 05 was organized into nine subphases.

1. 05.1 – Integrated Dataset Inspection
2. 05.2 – Contextual Exploratory Data Analysis
3. 05.3 – Contextual Demand Relationship Analysis
4. 05.4 – Zone-Wise Contextual Analysis
5. 05.5 – Temporal and Contextual Interaction Analysis
6. 05.6 – Feature Relationship and Redundancy Analysis
7. 05.7 – Forecasting Feature Engineering
8. 05.8 – Feature Selection and Leakage Audit
9. 05.9 – Final Feature Dataset Validation and Handover

---

## 3. Phase 05.1 – Integrated Dataset Inspection

### Objective

Inspect the integrated dataset to understand its structure, data types, completeness, consistency, and overall quality before performing exploratory analysis or feature engineering.

### Input Dataset

`Integrated_Contextual_Demand_Final.csv`

### Dataset Structure

| Parameter | Result |
|---|---:|
| Total records | 156,960 |
| Total columns | 34 |
| Number of zones | 5 |
| Records per zone | 31,392 |
| Time granularity | Hourly |
| Duplicate records | 0 |
| Duplicate zone-timestamp combinations | 0 |
| Invalid timestamps | 0 |
| Missing target values | 0 |
| Negative demand values | 0 |

### Target Variable Inspection

The target variable is `order_count`.

| Statistic | Value |
|---|---:|
| Minimum | 0 |
| Maximum | 672 |
| Mean | 107.01 |
| Standard deviation | 76.49 |
| Zero-demand observations | 5 |

No missing or negative demand values were identified.

### Missing Value Assessment

The inspection identified missing values in the holiday-related columns.

| Column | Missing Values | Observation |
|---|---:|---|
| `holiday_category` | 156,960 | Entirely empty |
| `holiday_name` | 136,680 | Partially populated |
| `holiday_calendar_class` | 136,680 | Partially populated |
| `holiday_record_count` | 136,680 | Partially populated |

Other identified observations:

- Weather variables were complete.
- Weather values were shared across all five zones for the same timestamp.
- `is_festival` contained only zero values despite some populated holiday names.
- `is_international_series` contained only zero values.
- Cricket, sporting, and local event indicators had varying levels of coverage.

### Outcome

The integrated dataset passed the principal structural and demand-quality checks. Data limitations were documented for subsequent analysis and feature selection.

---

## 4. Phase 05.2 – Contextual Exploratory Data Analysis

### Objective

Understand the distribution, variation, and temporal patterns of contextual variables, and explore their unadjusted relationships with food demand.

### 4.1 Weather Analysis

The following weather variables were examined:

- Temperature
- Relative humidity
- Apparent temperature
- Precipitation
- Rain
- Wind speed
- Wind gusts
- Cloud cover
- Surface pressure

### Weather Descriptive Statistics

| Weather Variable | Mean | Minimum | Maximum |
|---|---:|---:|---:|
| Temperature | 25.945 | 10.6 | 41.3 |
| Relative humidity | 61.786 | 11 | 100 |
| Apparent temperature | 27.292 | 8.1 | 43.3 |
| Precipitation | 0.111 | 0 | 13 |
| Rain | 0.111 | 0 | 13 |
| Wind speed | 10.286 | 0 | 32.8 |
| Wind gusts | 22.334 | 1.1 | 65.2 |
| Cloud cover | 53.886 | 0 | 100 |
| Surface pressure | 944.834 | 933.3 | 955.7 |

*Units should be interpreted according to the original weather data source metadata.*

### Key Observations

- Temperature generally increased during March–May.
- Rainfall and humidity were higher during June–September in the dataset.
- Precipitation and rain exhibited strong right-skewness.
- Many observations had zero rainfall.
- Weather outliers were retained rather than automatically removed.
- Weather observations were identical across the five zones at each timestamp, representing a spatial-resolution limitation.

### 4.2 Weather and Demand Relationships

Demand was aggregated across the five zones for each unique timestamp to avoid counting shared weather observations five times.

There were 31,392 unique hourly weather observations.

| Weather Variable | Pearson Correlation |
|---|---:|
| Temperature | 0.3417 |
| Apparent temperature | 0.3238 |
| Wind gusts | 0.1001 |
| Surface pressure | 0.0968 |
| Precipitation | 0.0093 |
| Rain | 0.0093 |
| Cloud cover | 0.0062 |
| Wind speed | 0.0008 |
| Relative humidity | -0.2884 |

The corresponding Spearman correlations were also examined.

### 4.3 Holiday and Event Analysis

The analysis covered:

- Public holidays
- Fixed holidays
- Optional holidays
- Cricket events
- IPL events
- World Cup events
- Other sporting events
- Hyderabad local events

Selected descriptive comparisons:

| Category | Mean Demand |
|---|---:|
| Holiday observations | 106.82 |
| Non-holiday observations | 107.03 |
| Fixed holidays | 107.79 |
| Fixed and optional holidays | 101.89 |
| Optional holidays | 106.46 |
| Cricket events | 102.43 |
| Non-cricket events | 107.12 |
| IPL events | 100.91 |
| World Cup events | 108.38 |
| Sporting events | 110.62 |
| Local events | 119.57 |

These are descriptive, unadjusted comparisons. They do not establish that holidays, sports, or local events caused changes in demand.

### Outcome

The contextual EDA identified potential predictive variables and data limitations. Weather, calendar, holiday, and event variables were retained for further evaluation rather than being selected solely on the basis of descriptive differences.

---

## 5. Phase 05.3 – Contextual Demand Relationship Analysis

### Objective

Evaluate the relationship between contextual variables and food demand while controlling for major temporal patterns.

### 5.1 Weather Relationship Analysis

An Ordinary Least Squares (OLS) regression model was estimated using:

- Hour
- Day of week
- Month
- Year
- Weather variables

Heteroskedasticity and autocorrelation consistent (HAC) standard errors were used with a maximum lag of 24.

**Observations:** 31,392 hourly records.

| Weather Variable | Coefficient | Robust Standard Error | p-value |
|---|---:|---:|---:|
| Temperature | -0.44847 | 0.26313 | 0.08831 |
| Relative humidity | 0.06521 | 0.04455 | 0.14329 |
| Rain | -0.13742 | 0.65825 | 0.83463 |
| Wind speed | 0.16557 | 0.09165 | 0.07083 |
| Cloud cover | -0.01749 | 0.01337 | 0.19089 |

The model reported an R-squared value of 0.9818. This value is substantially influenced by the temporal control variables and should not be interpreted as evidence that weather alone explains demand.

None of the listed weather coefficients was statistically significant at the 5% level.

### 5.2 Event Relationship Analysis

Event relationships were evaluated at zone-hour level.

The analysis used clustered standard errors by timestamp.

| Event Variable | Coefficient | Clustered Standard Error | p-value |
|---|---:|---:|---:|
| Cricket event | -0.15877 | 0.34233 | 0.64279 |
| Local event | 0.75453 | 0.92904 | 0.41670 |

Neither listed event coefficient was statistically significant at the 5% level.

### Outcome

The regression analysis did not establish statistically significant adjusted relationships for the listed weather and event variables.

Contextual features were retained as candidate predictors because predictive usefulness must ultimately be evaluated through chronological forecasting experiments, not inferred from regression coefficients alone.

---

## 6. Phase 05.4 – Zone-Wise Contextual Analysis

### Objective

Evaluate how demand and contextual patterns differ across the five hyperlocal zones.

The analysis covered:

1. Zone-wise demand patterns.
2. Weather and demand relationships.
3. Holiday and festival observations.
4. Cricket and sporting event patterns.
5. Local event observations.
6. Cross-zone comparisons.

### Key Findings

- Demand patterns were examined separately for all five zones.
- Weather observations were shared across zones at the same timestamp.
- Demand remained zone-specific.
- Holiday and event coverage was not uniform across all observations.
- Local events were relatively sparse and unevenly distributed.
- Zone-level differences should be considered during forecasting model development.

### Outcome

Zone-wise analysis reinforced the need for zone-aware forecasting. Models should preserve zone identity and avoid treating all five zones as having identical demand behavior.

*Note: No additional numerical zone-specific results are asserted here beyond the recorded Phase 05 analysis findings.*

---

## 7. Phase 05.5 – Temporal and Contextual Interaction Analysis

### Objective

Examine temporal demand patterns and the potential interaction between contextual variables and time-related characteristics.

The analysis was intended to assess how contextual information should be interpreted alongside:

- Hour of day
- Day of week
- Weekend indicators
- Month
- Year
- Seasonal patterns
- Holiday and event timing
- Zone-level demand patterns

### Relevance to Forecasting

Food demand can exhibit different patterns at different hours, days, and periods. Therefore, contextual variables should not be interpreted independently of temporal demand patterns.

The temporal and contextual analysis informed the construction of forecasting features in Phase 05.7.

### Outcome

The subphase was completed as part of the contextual and temporal analysis workflow. Its role was to support feature design and later model evaluation.

---

## 8. Phase 05.6 – Feature Relationship and Redundancy Analysis

### Objective

Identify highly correlated or potentially redundant predictors before finalizing the candidate forecasting feature set.

Pearson and Spearman correlations were examined.

### 8.1 Identified Relationships

| Feature Pair | Pearson Correlation | Spearman Correlation |
|---|---:|---:|
| Precipitation – Rain | 1.0000 | 1.0000 |
| Temperature – Apparent temperature | 0.9357 | 0.9247 |
| Cricket event – IPL | 0.8993 | 0.8993 |
| Wind speed – Wind gusts | 0.8948 | 0.8609 |
| Day of week – Weekend indicator | 0.7904 | 0.7901 |

### 8.2 Interpretation

**Precipitation and rain**

The two columns contain identical values in the dataset. They therefore provide duplicate information.

**Temperature and apparent temperature**

These variables have a strong positive relationship but represent different weather concepts. Both were retained provisionally.

**Cricket event and IPL**

IPL observations are represented within the broader cricket event information. Their overlap should be considered during model-specific feature evaluation.

**Wind speed and wind gusts**

These variables are strongly related but are not necessarily interchangeable.

**Day of week and weekend**

The weekend indicator is derived from the day-of-week information. Both can be retained provisionally and evaluated during model development.

### Outcome and Retention Decision

Correlation alone was not used as an automatic reason to remove a feature. The analysis documented redundant and highly related pairs for subsequent model-specific evaluation.

A specific decision was made for the identical rain and precipitation columns during final handover:

- Retain `precipitation` as the canonical candidate predictor.
- Exclude `rain` from the model predictor list.
- Preserve both columns in the original saved dataset.

---

## 9. Phase 05.7 – Forecasting Feature Engineering

### Objective

Create historical, temporal, rolling, and contextual features to support hourly zone-level demand forecasting.

The original integrated dataset was copied into a working DataFrame named `forecasting_features`. Feature engineering was performed on this working copy.

### 9.1 Temporal Feature Engineering

The following seven temporal features were generated:

| Feature | Description |
|---|---|
| `hour` | Hour of the day |
| `day_of_week` | Day of the week |
| `day_of_month` | Day of the month |
| `month` | Month of the year |
| `year` | Calendar year |
| `is_weekend` | Weekend indicator |
| `week_of_year` | Week number of the year |

**Output:** 156,960 rows × 38 columns.

No missing values were identified in the generated temporal features.

### 9.2 Lag Feature Engineering

Historical demand was used to create lag features separately for each zone.

| Feature | Meaning |
|---|---|
| `lag_1` | Demand one hour earlier |
| `lag_2` | Demand two hours earlier |
| `lag_3` | Demand three hours earlier |
| `lag_6` | Demand six hours earlier |
| `lag_12` | Demand twelve hours earlier |
| `lag_24` | Demand twenty-four hours earlier |
| `lag_48` | Demand forty-eight hours earlier |
| `lag_168` | Demand 168 hours earlier |

Eight lag features were created.

**Output:** 156,960 rows × 46 columns.

Initial missing values were expected because historical observations were unavailable at the beginning of each zone's time series.

### 9.3 Rolling Feature Engineering

Rolling features were calculated using historical demand only.

A one-hour shift was applied before rolling calculations so the current target observation was excluded.

The rolling features were:

| Feature | Window |
|---|---|
| `rolling_mean_3` | Previous 3 hours |
| `rolling_mean_6` | Previous 6 hours |
| `rolling_mean_12` | Previous 12 hours |
| `rolling_mean_24` | Previous 24 hours |
| `rolling_mean_168` | Previous 168 hours |
| `rolling_std_24` | Previous 24 hours |

The calculation used full-window minimum periods.

Conceptually:

`shift(1).rolling(window, min_periods=window)`

This ensured that the current target value was not included in its own historical rolling features.

### Rolling Feature Missing Values

| Feature | Missing Values |
|---|---:|
| 3-hour rolling mean | 15 |
| 6-hour rolling mean | 30 |
| 12-hour rolling mean | 60 |
| 24-hour rolling mean | 120 |
| 168-hour rolling mean | 840 |
| 24-hour rolling standard deviation | 120 |
| **Total** | **1,185** |

**Output:** 156,960 rows × 52 columns.

### 9.4 Contextual Feature Retention

Fifteen contextual features were retained for the initial forecasting feature design.

**Weather features**

1. `temperature_2m`
2. `relative_humidity_2m`
3. `apparent_temperature`
4. `precipitation`
5. `rain`
6. `wind_speed_10m`
7. `wind_gusts_10m`
8. `cloud_cover`
9. `surface_pressure`

**Holiday and event features**

10. `is_holiday`
11. `is_cricket_event`
12. `is_ipl`
13. `is_world_cup`
14. `is_sporting_event`
15. `is_local_event`

These contextual features had no missing values in the engineered dataset.

The `is_holiday` column was stored as a Boolean variable. This is not a data-quality failure; conversion can be handled within model-specific preprocessing if required.

### 9.5 Feature Assembly

The selected feature structure was organized into:

| Feature Group | Number of Columns |
|---|---:|
| Identifiers and target | 3 |
| Temporal features | 7 |
| Lag features | 8 |
| Rolling features | 6 |
| Contextual features | 15 |
| **Total** | **39** |

The 39-column selected structure consists of the target, identifiers, and 36 candidate predictors.

The working DataFrame retained additional original columns, resulting in 52 columns overall.

### 9.6 Saved Dataset

**File:** `data/final_forecasting_features.csv`

| Parameter | Result |
|---|---:|
| Rows | 156,960 |
| Columns | 52 |
| File size | Approximately 44.25 MB |
| Zones | 5 |
| Candidate predictors before redundancy decision | 36 |

The dataset was saved without overwriting an existing file.

---

## 10. Phase 05.8 – Feature Selection and Leakage Audit

### Objective

Evaluate candidate feature relevance, examine redundancy, detect direct and temporal leakage, and verify that the selected forecasting predictors are structurally valid.

### 10.1 Feature Relevance Analysis

Correlation between candidate predictors and `order_count` was examined.

Selected Spearman correlation results:

| Feature | Spearman Correlation |
|---|---:|
| `lag_168` | 0.9918 |
| `lag_24` | 0.9818 |
| `lag_48` | 0.9653 |
| `lag_1` | 0.8572 |
| `hour` | 0.8003 |
| `rolling_mean_3` | 0.6188 |
| `temperature_2m` | 0.4018 |
| `relative_humidity_2m` | -0.3206 |

These are unadjusted correlations. High correlation does not guarantee better out-of-sample forecasting performance.

### 10.2 Redundancy Review

The feature relationships identified in Phase 05.6 were reviewed.

All 36 candidate predictors were initially retained provisionally during the audit. The later final handover decision excludes the duplicated `rain` predictor.

### 10.3 Direct Target Leakage Audit

The following checks were performed:

- `order_count` was excluded from the predictor list.
- Target and predictor columns were kept separate.
- Identifier columns were excluded from the predictor list.
- Duplicate predictor names were checked.
- No exact duplicate predictor columns were identified.

The direct target leakage checks passed.

### 10.4 Temporal Leakage Audit

The temporal audit checked:

- Chronological ordering within each zone.
- Correct lag alignment.
- Correct rolling feature alignment.
- Use of historical observations only.
- Exclusion of the current target from rolling calculations.

The generated lag and rolling features were recomputed independently using historical data.

**Result:** Zero mismatches were identified in the audited lag and rolling features. Chronological ordering was valid across all five zones.

### 10.5 Missing Value Assessment

| Feature Group | Missing Values |
|---|---:|
| Temporal | 0 |
| Lag | 1,320 |
| Rolling | 1,185 |
| Contextual | 0 |
| Target | 0 |
| **Total** | **2,505** |

The 2,505 missing values are historical warm-up values generated because sufficient past observations were unavailable.

No imputation or row removal was performed during feature engineering.

### 10.6 Feature Retention

The original audit identified 36 candidate predictors.

The final handover review identified one exact duplicate pair:

- `precipitation`
- `rain`

The final model-input recommendation is therefore to retain 35 candidate predictors, excluding `rain`.

### Outcome

The direct target leakage and temporal leakage checks passed. Missing historical warm-up values were documented and left unchanged for downstream modelling decisions.

---

## 11. Phase 05.9 – Final Feature Dataset Validation and Handover

### Objective

Perform the final structural, temporal, data type, missing value, and feature readiness checks before transferring the dataset to the forecasting model development phase.

### 11.1 Final Dataset Structure

| Validation Item | Result |
|---|---|
| Total rows | 156,960 |
| Total columns | 52 |
| Required selected structure | 39 columns |
| Candidate predictors before redundancy decision | 36 |
| Zones | 5 |
| Records per zone | 31,392 |
| Duplicate zone-timestamp combinations | 0 |
| Missing target values | 0 |
| Missing identifier values | 0 |
| Missing required columns | 0 |

### 11.2 Study Period Validation

| Parameter | Result |
|---|---|
| Start timestamp | 2023-01-01 00:00:00 |
| End timestamp | 2026-07-31 23:00:00 |
| Granularity | Hourly |
| Missing hourly intervals | 0 |
| Unexpected intervals | 0 |

All five zones contained 31,392 hourly records.

The chronological continuity checks passed.

### 11.3 Additional Retained Columns

The 52-column saved dataset includes 13 additional columns outside the 39-column selected structure:

1. `zone_id`
2. `date`
3. `is_festival`
4. `holiday_category`
5. `holiday_name`
6. `holiday_calendar_class`
7. `holiday_record_count`
8. `is_fixed_holiday`
9. `is_optional_holiday`
10. `is_international_series`
11. `sporting_event_count`
12. `local_event_count`
13. `temperature_category`

These columns were retained in the saved CSV for traceability and possible future analysis. They are not automatically included in the 36-predictor selection.

### 11.4 Final Data Quality Decisions

**A. Empty holiday category**

`holiday_category` contains 156,960 missing values.

Decision:

- Do not use it as a model predictor.
- Do not invent or impute holiday categories.
- Preserve the original column in the saved CSV.
- Record it as an unavailable source feature.

**B. Identical rain and precipitation values**

`rain` and `precipitation` have identical values, with Pearson and Spearman correlations of 1.0000.

Decision:

- Retain `precipitation` as the canonical predictor.
- Exclude `rain` from the final candidate model-input list.
- Preserve both original columns in the CSV.

**C. Boolean holiday indicator**

`is_holiday` is Boolean.

Decision:

- Retain it as a candidate predictor.
- Apply conversion only if a particular model or preprocessing pipeline requires it.

**D. Historical warm-up missing values**

There are 2,505 missing historical feature values:

- Lag features: 1,320
- Rolling features: 1,185

Decision:

- Do not modify or impute these values in the saved feature dataset.
- Handle them according to the model's training and validation requirements.
- Avoid using future information to fill historical values.

### 11.5 Forecast Target Alignment

The current saved dataset aligns each row's historical features with the `order_count` at the same timestamp.

For example:

- Features available through hour `t` can predict demand at hour `t`.
- If the operational objective is to forecast the next hour, the modelling dataset must align features available through `t` with the target `order_count` at `t+1`.

The forecast horizon must be explicitly defined during model preparation.

Any target shifting or horizon-specific dataset creation should be performed in a separate modelling dataset. The saved Phase 05 CSV should remain unchanged.

### 11.6 Future Context Availability

For a realistic forecasting evaluation, contextual inputs must be available at the forecast origin.

Historical observed weather and event information for a future timestamp cannot automatically be assumed to be known in advance.

For future forecasting, the modelling workflow should distinguish:

- Historical observed contextual variables.
- Contextual variables known in advance, such as calendar information.
- Forecasted variables, such as future weather.
- Contextual variables unavailable at the forecast origin.

This distinction is important to prevent future-information leakage.

---

## 12. Final Feature Dataset Summary

### Dataset Artifact

`data/final_forecasting_features.csv`

### Dataset Structure

| Component | Count |
|---|---:|
| Total rows | 156,960 |
| Total saved columns | 52 |
| Identifiers and target | 3 |
| Temporal features | 7 |
| Lag features | 8 |
| Rolling features | 6 |
| Contextual features | 15 |
| Selected structure | 39 |
| Additional retained columns | 13 |
| Candidate predictors before redundancy decision | 36 |
| Candidate predictors after excluding `rain` | 35 |

### Target Variable

`order_count`

The target represents the hourly food demand for each synthetic hyperlocal zone.

### Candidate Input Features

The final recommended candidate predictor groups are:

**Temporal features**
- `hour`
- `day_of_week`
- `day_of_month`
- `month`
- `year`
- `is_weekend`
- `week_of_year`

**Historical demand features**
- `lag_1`
- `lag_2`
- `lag_3`
- `lag_6`
- `lag_12`
- `lag_24`
- `lag_48`
- `lag_168`

**Rolling features**
- `rolling_mean_3`
- `rolling_mean_6`
- `rolling_mean_12`
- `rolling_mean_24`
- `rolling_mean_168`
- `rolling_std_24`

**Contextual features**
- `temperature_2m`
- `relative_humidity_2m`
- `apparent_temperature`
- `precipitation`
- `wind_speed_10m`
- `wind_gusts_10m`
- `cloud_cover`
- `surface_pressure`
- `is_holiday`
- `is_cricket_event`
- `is_ipl`
- `is_world_cup`
- `is_sporting_event`
- `is_local_event`

`rain` is excluded from this recommended list because it duplicates `precipitation`.

The recommended candidate predictor count is **35**, with `order_count` maintained separately as the target.

---

## 13. Phase 05 Completion Checklist

| Subphase | Description | Status |
|---|---|---|
| 05.1 | Integrated Dataset Inspection | Completed |
| 05.2 | Contextual Exploratory Data Analysis | Completed |
| 05.3 | Contextual Demand Relationship Analysis | Completed |
| 05.4 | Zone-Wise Contextual Analysis | Completed |
| 05.5 | Temporal and Contextual Interaction Analysis | Completed |
| 05.6 | Feature Relationship and Redundancy Analysis | Completed |
| 05.7 | Forecasting Feature Engineering | Completed |
| 05.8 | Feature Selection and Leakage Audit | Completed |
| 05.9 | Final Feature Dataset Validation and Handover | Validation completed; modelling decisions documented |

### Overall Phase Outcome

Phase 05 transformed the integrated contextual demand dataset into a forecasting-oriented dataset containing historical demand, temporal, rolling, and contextual information.

The final dataset contains 156,960 hourly zone-level observations and 52 saved columns. The selected feature structure contains 36 candidate predictors before the final redundancy decision. After excluding the duplicated `rain` variable, 35 candidate predictors are recommended for downstream model preparation.

The dataset passed the principal structural, chronological, and historical feature leakage checks. Known limitations, including the empty holiday category, duplicate rainfall variables, and historical warm-up missing values, have been documented.

No original observations were removed or imputed during feature engineering. The saved CSV remains unchanged.

---

## 14. Handover to Phase 06 – Forecasting Model Development

The following items are ready for the next phase:

1. Final forecasting feature dataset.
2. Target variable definition.
3. Candidate predictor list.
4. Temporal and historical demand features.
5. Contextual variables.
6. Feature redundancy decisions.
7. Data quality and missing value assessment.
8. Direct target and temporal leakage audit results.
9. Zone-wise chronological continuity validation.

### Required Decisions During Phase 06

Before model training:

- Define the forecasting horizon, such as one-hour-ahead forecasting.
- Create a separate modelling dataset with correct target alignment.
- Decide how to handle initial warm-up rows for each model.
- Apply model-specific preprocessing for Boolean or categorical variables when required.
- Establish chronological training, validation, and testing periods.
- Ensure all future contextual variables are genuinely available at the forecast origin.
- Evaluate candidate features using rolling-origin backtesting.

### Recommended Next Phase

**Phase 06 – Forecasting Model Development and Comparative Evaluation**

The next phase will use the validated candidate features to develop and compare statistical, machine learning, deep learning, and time-series foundation models.

The evaluation should focus on out-of-sample forecasting performance rather than relying only on correlations or in-sample regression statistics.

---

**End of Phase 05 Documentation**