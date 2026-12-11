# What drives developer burnout?

Exploratory data analysis and machine learning on 7,000 software developers, to find which work and lifestyle factors are linked to burnout and whether the burnout level can be predicted.

**Tools:** Python, pandas, seaborn, matplotlib, scikit-learn · **Context:** study project, University of Graz

## Questions
1. How do work hours, meetings, sleep, screen time etc. differ between low, medium and high burnout?
2. Can a model predict a developer's burnout level, and which factors matter most?

## Approach
1. **Data quality:** checked missing values (~2% per column) and value ranges; rows without a target were dropped, other gaps filled with the median inside the model pipeline.
2. **Exploration:** group means, box plots and a correlation heatmap.
3. **Modelling:** logistic regression and random forest, 80/20 stratified split, trained **with and without** `stress_level` (stress is closely tied to burnout itself and would inflate the results).
4. **Explanation:** permutation importance.

## Key findings
![Key factors by burnout level](images/factors_by_burnout.png)

- Developers with high burnout work **11.2 h/day vs. 6.7 h** (low burnout), have **5.7 vs. 3.1 meetings** a day and fix more than twice as many bugs. Age, experience and commits make almost no difference.
- Without the stress score, logistic regression predicts the burnout level with **~78% accuracy** (baseline: 51%). The most important factors are **work hours, bugs per day and meetings**.
- Screen time looks important on its own, but it is almost a copy of work hours (correlation 0.93), so it adds no new information to the model.
- With the stress score, accuracy rises to 96–99%, but that model mainly "reads" burnout from stress and is less useful.

![Feature importance](images/feature_importance.png)

## Limitations
The data is most likely synthetic, and correlation is not causation. See the end of the notebook for details and next steps.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/burnout_analysis.ipynb
```

## Structure
```
data/        dataset + data description
notebooks/   analysis notebook (run top to bottom)
images/      charts used in this README
```
