# Getting a Good Night's Sleep

![insomnia](insomnia.jpg)

A concise, professional data analysis project exploring relationships between lifestyle factors and sleep quality. As a data science consultant to a fictional client (SleepInc), you analyze anonymized survey and tracking data to uncover patterns related to exercise, gender, occupation, and sleep health.

## Project Structure
- **`notebook.ipynb`**: Main exploratory analysis and visualizations.
- **`sleep_health_data.csv`**: Dataset with 374 rows of anonymized sleep and lifestyle metrics.
- **`insomnia.jpg`**: Illustration used in the notebook/README.

## Dataset
- **File**: `sleep_health_data.csv`
- **Rows**: ~374 individuals (aggregated over the past 6 months)
- **High-level columns**:
  - `Person ID` — individual identifier
  - `Gender` — Male/Female
  - `Age` — years
  - `Occupation` — profession
  - `Sleep Duration` — hours per day
  - `Quality of Sleep` — scale 1–10
  - `Physical Activity Level` — minutes/day
  - `Stress Level` — scale 1–10
  - `BMI Category` — Underweight/Normal/Overweight/Obese
  - `Blood Pressure` — systolic/diastolic
  - `Heart Rate` — bpm
  - `Daily Steps` — steps/day
  - `Sleep Disorder` — None/Insomnia/Sleep Apnea

Note: Column names are normalized in the CSV header; consult the header for exact strings.

## Requirements
This project is notebook-first. Recommended environment:
- Python 3.9+
- Jupyter (Lab or Notebook)
- Common data stack:
  - pandas
  - seaborn
  - matplotlib

## Analysis Outline (what you can expect)
- Data preview and sanity checks (dimensions, missing values, distributions)
- Feature understanding and basic transformations (types, scaling of ratings, categorical encodings as needed)
- Exploratory analysis:
  - Sleep duration/quality by demographic groups (e.g., gender, occupation)
  - Relationships among activity, stress, and sleep outcomes
  - BMI category associations with sleep quality and disorders
- Visualization with `seaborn`/`matplotlib` (histograms, boxplots, violin plots, pairplots, heatmaps)
- Insights and takeaways summarizing notable patterns

## Acknowledgments
- Data scenario inspired by a fictional client (SleepInc). Dataset fields adapted from common sleep-tracking and survey schemas.
- Thanks to the open-source Python data community (pandas, seaborn, matplotlib, Jupyter).
