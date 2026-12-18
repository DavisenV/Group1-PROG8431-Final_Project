# Predictive Maintenance: When and Why Do Milling Machines Fail?

**PROG8431 – Final Group Presentation · Group 1**

| Name | Student ID |
|---|---|
| Davisen Veerasamy | 8899632 |
| Carlos Gutierrez | 9118309 |
| Nnamdi Ikengah | 9085175 |

This repository holds our final project. It combines everything we did this term (the first group project,
Workshops A, B and C, and Group Presentation 2) into **one notebook that tells a single story**: from the raw data, through
statistical tests and data cleanup, to clustering, regression and classification models.

> **Core message:** machine failures are not bad luck. They are written in the machine's own load, tool wear and heat, and a
> simple model that reads those signals catches about half of them before they happen (more with a tuned alarm).

---

## The two questions we answer

1. **When and why do milling machines fail?**
2. **Can we catch a failure before it happens, using only the machine's readings?**

### Final hypothesis

- **H₁:** Machine failures are **not random**. They are driven by the machine's own operating condition (**load, tool wear and
  heat**), so a model built from the machine's readings can identify failing runs **far better than chance**, while **external
  conditions** (weather and electricity) **add no real predictive value**.
- **H₀:** Failed and healthy runs operate under the same conditions, and no model can identify failing runs better than chance.

**Verdict: H₁ is supported and H₀ is rejected** (see Section 8 of the notebook).

---

## Repository contents

```
Group1-PROG8431-Final_Project/
├── Final_Project.ipynb              # The final notebook (run this)
├── requirements.txt                 # Python packages
├── README.md
└── data/
    ├── predictive_maintenance.csv   # AI4I 2020 dataset (UCI)
    ├── product_type_specs.csv       # Product specifications from the dataset documentation
    ├── final_study_dataset.csv      # Final 21-column dataset (created by the notebook)
    └── external/
        ├── weather_kitchener_waterloo_hourly.csv   # Environment Canada hourly weather
        ├── ieso_hoep_hourly.csv                    # IESO hourly electricity price (HOEP)
        └── ieso_ontario_demand_hourly.csv          # IESO hourly Ontario demand
```

All data files are included, so the notebook runs **without an internet connection**. The code only downloads a file if it is
missing.

---

## How to run the notebook

1. Clone the repository:

   ```bash
   git clone https://github.com/DavisenV/Group1-PROG8431-Final_Project.git
   ```

2. Go to the project folder:

   ```bash
   cd Group1-PROG8431-Final_Project
   ```

3. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

4. Activate it on **Windows (PowerShell)**:

   ```bash
   .\.venv\Scripts\Activate.ps1
   ```

   or on **macOS / Linux**:

   ```bash
   source .venv/bin/activate
   ```

5. Install the packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

6. Open `Final_Project.ipynb`, select the `.venv` kernel, and use **Restart & Run All**.

The results are reproducible: every split and model uses a fixed `random_state`, so a re-run gives the same numbers. The notebook
works with both older and newer versions of scikit-learn (it uses `alpha=0` on scikit-learn 1.10+ and `C=np.inf` before that for
an unpenalized logistic regression).

---

## Data sources

| # | Source | What it adds |
|---|---|---|
| 1 | [AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset) (UCI Machine Learning Repository) | 10,000 runs of a simulated CNC milling machine: product type, temperatures, speed, torque, tool wear, failure and 5 failure modes |
| 2 | Product specifications and failure rules (from the same dataset documentation) | Tool wear per process and overstrain limit for each product type; the thresholds behind the heat, power and overstrain failures |
| 3 | [Environment Canada historical climate data](https://climate.weather.gc.ca/) – Kitchener-Waterloo (station 48569), hourly | Outdoor temperature, humidity, precipitation, wind speed, pressure |
| 4 | [IESO public reports](https://reports-public.ieso.ca/public/) – hourly HOEP price and Ontario demand | Electricity price and grid demand |

**Joining assumption:** AI4I has no date or time, so we assume the 10,000 runs happened in order, **one run per hour, starting
2024-01-01 00:00**. The notebook tests this assumption and shows that the weather match is a coincidence (a spurious correlation).

---

## The story (notebook structure)

The notebook follows a **Background → Insight → Solution** storyline. Each section is marked 🎤 **PRESENT** (shown in the
presentation) or 📎 **BACKUP** (detail kept for the marker and for questions).

| Section | Content | Key point |
|---|---|---|
| 1. Setup | Installation, imports | – |
| 2. The data in one minute | AI4I dataset overview | 10,000 runs, only 339 (3.4%) fail: a needle in a haystack |
| 3. Use case and hypothesis | ~500-word use case summary, H₁ and H₀ | Failures are driven by load, wear and heat |
| 4. EDA and statistical tests | Failure modes, distributions, Shapiro-Wilk, F-test, Welch's t-test, Chi-square, ANOVA | Failed runs have +10.5 Nm torque and +37 min tool wear, from two failure mechanisms |
| 5. Combining data sources | Specifications, failure rules, weather, electricity, feature engineering, Tukey's ladder | The documentation recreated every failure flag; the weather only matched by coincidence |
| 6. Cleanup and reduction | Leakage removal, correlations, PCA, final dataset | 42 candidate variables → 19; the machine's information fits in 3 components |
| 7.1 Clustering | K-means on speed and torque (k = 4) | 88% of failures happen in two extreme zones that hold 32% of the runs |
| 7.2 Regression | SLR → Tukey → MLR → backward selection → assumption checks | Speed explains 85% of torque; an unexpectedly high torque is a warning sign |
| 7.3 Classification | Logistic regression vs Gaussian Naive Bayes (60/40 split) | Naive Bayes catches 63 of 130 test failures; logistic regression with a 0.2 cut-off catches 74 |
| 8. Conclusions | Hypothesis verdict, lessons, recommendations, limitations | Failures are not bad luck |

---

## Key results

| Model | Result |
|---|---|
| **Statistical tests** | Failed runs: 50.2 vs 39.6 Nm torque (p ≈ 4e-27) and 143.8 vs 106.7 min tool wear (p ≈ 2e-18); Low-quality products fail 3.9% vs 2.1% for High (p = 0.001) |
| **Clustering** | *Slow & Heavy Load* zone fails 10.0% of the time and holds 77% of all failures; the two middle zones fail under 1% |
| **Regression** | torque = −142.78 + 0.0282 × speed + 212.05 × (1000 ÷ speed); R² = 0.848, test RMSE = 3.88 Nm; backward selection removed all 7 external variables |
| **Classification (test set)** | Logistic regression: AUC 0.923, 37 of 130 failures caught. Naive Bayes: AUC 0.908, 63 of 130. Logistic regression at a 0.2 cut-off: 74 of 130 |
| **External data** | Adds no real predictive value in either the regression or the classification |

### Recommendations for a plant

1. Monitor **speed and torque together** and treat the two extreme operating zones as high-risk.
2. Replace tools **before about 200 minutes** of wear.
3. Use a **classifier as the alarm** and set its cut-off from the cost of an inspection vs a breakdown.
4. Flag runs whose torque is **far above** the regression's expected value.

### Limitations

- AI4I is **synthetic** data, so the results need to be confirmed on a real machine.
- The **timeline is an assumption**, so the external data did not get a fully fair test.
- Failures are **rare** (339), so every percentage is based on few events.

---

## Tools and methods

Python · pandas · NumPy · Matplotlib · seaborn · SciPy (Shapiro-Wilk, F-test, Levene, Welch's t-test, Chi-square, ANOVA) ·
scikit-learn (K-means, PCA, logistic regression, Gaussian Naive Bayes, pipelines) · statsmodels (OLS, backward selection,
Breusch-Pagan)

---

## References

- Matzka, S. (2020). *AI4I 2020 Predictive Maintenance Dataset*. UCI Machine Learning Repository.
  https://doi.org/10.24432/C5HS5C
- Environment and Climate Change Canada. *Historical Climate Data*. https://climate.weather.gc.ca/
- Independent Electricity System Operator (IESO). *Public Reports*. https://reports-public.ieso.ca/public/
- PROG8431 class demos (K-means, linear regression and classification).
