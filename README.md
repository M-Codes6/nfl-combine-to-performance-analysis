# NFL Combine to NFL Performance Analysis

## Overview

This project investigates whether movement characteristics captured through NFL Combine tracking data can provide additional insights into players' future NFL performance.

The project is being conducted as an exploratory, research-oriented analysis using data from the **NFL Big Data Bowl 2027** competition.

Rather than immediately building predictive models, the approach focuses on understanding the datasets, validating data quality, exploring patterns, engineering meaningful features, and conducting statistical investigations before drawing conclusions.

## Research Question

> Do sensor-derived movement characteristics from NFL Combine drills provide additional information about future NFL performance beyond traditional Combine measurements?

## Objectives

- Understand and validate datasets before analysis.
- Explore traditional Combine measurements and career-performance variables.
- Analyze player movement characteristics using tracking data.
- Develop meaningful movement-based features.
- Investigate relationships between Combine movement profiles and future NFL performance.
- Examine data distributions, unusual observations, and potential inconsistencies.
- Establish a data-driven foundation for subsequent statistical analysis and machine learning.

## Datasets

The competition provides several datasets covering players, Combine measurements, tracking observations, games, and NFL performance.

Datasets explored so far include:

- `players.csv` — Player identification, position, and draft-related information.
- `combine_results.csv` — Traditional NFL Combine measurements.
- `player_career_successes.csv` — NFL career-performance variables.
- `combine_tracking.csv` — Combine sensor-tracking observations.
- `player_play.csv` — Player-level information associated with NFL plays.
- `games.csv` — Game identifiers, seasons, weeks, game types, and team information.

## Research & Analysis Progress

### 1. Data Understanding and Validation

- Examined dataset structures, dimensions, data types, and missing values.
- Investigated player identifiers and uniqueness.
- Explored player-position distributions.
- Examined missing data across draft years and positions.
- Investigated the availability of traditional Combine measurements.
- Matched player records across datasets using player identifiers.
- Examined differences between Combine and NFL position classifications.

### 2. Wide Receiver Subgroup Analysis

- Selected Wide Receivers (WRs) as an initial subgroup for focused investigation.
- Explored the availability of traditional sprint measurements.
- Investigated 10-yard split and 40-yard dash times.
- Derived the remaining 30-yard sprint time.
- Examined distributions and relationships between early and later sprint performance.
- Investigated missing measurements and established a valid sprint-analysis sample.

### 3. Combine Tracking Data Exploration

Focused initially on the 40-yard dash tracking data.

- Investigated tracking data structure and drill types.
- Examined players, events, attempts, and observation counts.
- Validated event identifiers.
- Matched tracking records with the selected Wide Receiver subgroup.
- Examined individual sprint attempts.
- Explored speed, acceleration, trajectories, direction, and recorded distance.
- Compared individual player attempts to understand movement profiles.

### 4. Event-Level Feature Engineering

Converted observation-level tracking data into event-level features.

Features explored include:

- Average speed
- Maximum speed
- Average acceleration
- Maximum acceleration
- Direction-related measurements
- Recorded distance
- Coordinate-derived path distance

This reduced thousands of tracking observations into a more compact event-level dataset for further investigation.

### 5. Tracking Distance Validation

Investigated the relationship between recorded tracking distance and distance calculated from consecutive X/Y coordinates.

- Compared event-level distance measurements.
- Examined observation-level distance differences.
- Visualized the relationship using scatter plots.
- Investigated the distribution of differences.
- Explored whether distance discrepancies varied across speed ranges.

### 6. Acceleration Investigation

- Examined maximum acceleration across tracking events.
- Identified unusually high acceleration observations.
- Investigated individual event acceleration profiles.
- Cross-checked acceleration patterns against speed profiles.
- Avoided automatically removing unusual observations without sufficient evidence.

### 7. NFL Play-Level Analysis

Explored completed passing plays and the relationship between pass length and receiving yards.

Investigations included:

- Pass-length distribution.
- Short, medium, and long pass groups.
- Linear regression between pass length and receiving yards.
- Slope and intercept interpretation.
- R-squared evaluation.
- Predicted receiving yards.
- Residual analysis.
- Residual distribution and residuals versus predicted values.
- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- Comparison with a baseline prediction model.
- Directional bias across pass-length groups.
- Error distribution across short, medium, and long passes.
- Investigation of unusually large prediction errors.
- Statistical comparison of residual distributions across groups using the Kruskal-Wallis test.

### 8. Games Dataset Exploration

Investigated `games.csv` containing 1,002 records and 7 columns.

- Examined dimensions, data types, and missing values.
- Investigated unique values and season distribution.
- Compared game-type distributions across seasons.
- Explored weekly game distribution.
- Investigated home-team and visitor-team frequencies.
- Checked whether home and visitor teams were identical within a game.
- Checked for duplicate records.

Initial validation found no missing values, no identical home/visitor team records, and no duplicate rows.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook
- Git & GitHub

## Approach

The project follows an iterative investigative workflow:

1. Ask a research question.
2. Understand why the investigation is necessary.
3. Explore and validate the relevant data.
4. Visualize patterns.
5. Investigate statistical relationships.
6. Interpret results cautiously.
7. Document observations.
8. Identify the next research question.

The emphasis is on learning, reproducibility, statistical reasoning, and understanding the data rather than blindly applying machine-learning algorithms.

## Current Status

🚧 **Work in Progress**

Data exploration, validation, feature engineering, and statistical investigations are ongoing. Research directions and methodology may evolve as new patterns and questions emerge.

## Competition

**NFL Big Data Bowl 2027 — Kaggle**

