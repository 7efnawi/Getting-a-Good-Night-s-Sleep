# Getting a Good Night's Sleep

How do lifestyle factors relate to sleep quality? An exploratory analysis of survey and tracking data for a fictional client (SleepInc), looking at exercise, stress, occupation, and BMI against sleep duration, quality, and disorders.

![insomnia](insomnia.jpg)

## Questions Explored

- How do **sleep duration and quality** differ by gender and occupation?
- How do **physical activity and stress levels** relate to sleep outcomes?
- Is **BMI category** associated with sleep quality or sleep disorders (insomnia, sleep apnea)?

## Highlights

- Data sanity checks: dimensions, missing values, distributions
- Group comparisons (gender, occupation) for sleep duration and quality
- Relationship analysis across activity, stress, and sleep metrics
- Visualizations with Seaborn/Matplotlib: histograms, boxplots, violin plots, pairplots, heatmaps

## Dataset

`sleep_health_data.csv` — **374 individuals** with anonymized sleep and lifestyle metrics, including:

`Gender` · `Age` · `Occupation` · `Sleep Duration` (hours/day) · `Quality of Sleep` (1–10) · `Physical Activity Level` (min/day) · `Stress Level` (1–10) · `BMI Category` · `Blood Pressure` · `Heart Rate` (bpm) · `Daily Steps` · `Sleep Disorder` (None / Insomnia / Sleep Apnea)

## Tech Stack

- **Python 3.9+** — Pandas
- **Visualization** — Seaborn, Matplotlib
- **Jupyter Notebook** — analysis and visuals in one place

## How to Run

```bash
pip install pandas seaborn matplotlib jupyter
jupyter notebook notebook.ipynb
```

Run all cells to reproduce the exploration and charts.
