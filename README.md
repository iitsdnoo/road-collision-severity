# Road Collision Severity in Great Britain (2023)

**Course:** ISE 291 – Introduction to Data Science (Term 261)
**Team:** Danah Alamri (202436700), Raniya Alzahrani (202465980), Najla Albalawi (202449460)

## Overview

This project studies police-reported personal-injury road collisions in Great Britain during 2023. It asks two questions:

1. Are recorded road, time and environmental conditions linked to how severe a collision is?
2. Can collision severity (Fatal, Serious, Slight) be predicted from those conditions?

## Files

| File | Description |
|---|---|
| `ISE_Road_Collision_Project.ipynb` | The full project notebook: data audit, cleaning, EDA, modeling, discussion and conclusions |
| `road_collisions_2023.csv` | Raw 2023 collision data from the UK Department for Transport (104,258 rows, 44 columns) |
| `requirements.txt` | Python packages needed to run the notebook |

## Dataset

- **Source:** UK Department for Transport (DfT), STATS19 road safety open data, 2023 collision-level file
- **Target:** `collision_severity` (1 = Fatal, 2 = Serious, 3 = Slight)
- **Inputs:** 16 variables (4 numerical, 12 categorical), including speed limit, number of vehicles, road type, light, weather and road surface conditions, month and hour
- **Class balance:** Slight 76.1%, Serious 22.5%, Fatal 1.5%

## Project Steps

1. **Data discovery:** problem definition, objective and scope
2. **Data quality:** duplicates, missing values, coded missing values (`-1`), and outliers (IQR rule)
3. **Data preparation:** derived `month` and `hour`, removed outliers, handled missing values, recoded the target (102,246 rows after cleaning)
4. **Exploratory data analysis:** statistical summaries, univariate, bivariate, multivariate and correlation analysis
5. **Modeling:** Decision Tree, Random Forest and Naive Bayes, with a 70/30 train/test split
6. **Evaluation:** confusion matrices, per-class sensitivity and precision, and balanced accuracy

## Results

| Model | Training accuracy | Test accuracy | Balanced accuracy | Fatal sensitivity |
|---|---|---|---|---|
| Decision Tree | 0.998 | 0.642 | 0.362 | 0.040 |
| Random Forest | 0.998 | 0.750 | 0.345 | 0.000 |
| **Naive Bayes** | 0.723 | 0.721 | **0.403** | **0.166** |

**Selected model: Naive Bayes.** It has the best balanced accuracy, finds the most fatal collisions (74 of 445), and does not overfit. The Random Forest has the highest raw accuracy only because it predicts "Slight" for almost every collision.

## Key Findings

- Fatal collisions occur more often on roads with higher speed limits (median about 50 mph, against 30 mph for the other classes).
- Single-vehicle collisions are more often fatal.
- Even the best model misses most severe collisions. Road, time and weather conditions alone are not enough to predict severity well.

## Limitations

- The data is very imbalanced (only 1.5% fatal).
- There is no vehicle or casualty information (vehicle type, age, seatbelt use).
- Collisions with more than three vehicles were removed as outliers.
- The models were not tuned with cross-validation.
- The results show associations, not causes.

## How to Run

1. Download or clone this repository.
2. Install the requirements:
   ```
   pip install -r requirements.txt
   ```
3. Open `ISE_Road_Collision_Project.ipynb` in Jupyter and run all cells. Keep `road_collisions_2023.csv` in the same folder as the notebook. If the file is missing, the notebook downloads it from the DfT website.

The notebook saves a cleaned file, `road_collisions_2023_prepared_person1.csv`, which the modeling section then uses.

## Sources

- Department for Transport, [Road safety open data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data)
- Department for Transport, [2023 collision data (CSV)](https://data.dft.gov.uk/road-accidents-safety-data/dft-road-casualty-statistics-collision-2023.csv)
