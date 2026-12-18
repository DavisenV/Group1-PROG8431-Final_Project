# Final Group Presentation – Transcript (15 minutes)

**Group 1 · PROG8431** · Davisen Veerasamy · Carlos Gutierrez · Nnamdi Ikengah

This script covers only the 🎤 **PRESENT** sections of `Final_Project_v2.ipynb`. Skip every 📎 **BACKUP** section; it stays in the notebook for the marker and for questions.

| Presenter | Sections | Time | Words (about) |
|---|---|---|---|
| Davisen | Title, story in 60 s, 2, 3, 4 | 0:00 – 5:00 | 660 |
| Carlos | 5, 6, 7.1 | 5:00 – 10:00 | 550 |
| Nnamdi | 7.2, 7.3, 8 | 10:00 – 14:00 | 585 |

At a normal speaking pace (about 130 words per minute), this runs about 14 minutes, which leaves room for scrolling and a question.

**Before you start:** run **Restart & Run All**, collapse the code cells if possible, and scroll to the top.

`[Text in brackets]` = what to show on screen. Do not read it out.

---

## Part 1 – Davisen (0:00 – 5:00) · *Background + Aha 1*

`[Title cell: names table and the Core message box]`

Good evening, everyone. We are Group 1: I'm Davisen, and with me are Carlos and Nnamdi. Our project is about predictive maintenance: **when and why do milling machines fail?**

Our core message is in this box: **machine failures are not bad luck.** They are written in the machine's own load, tool wear and heat, and a simple model that reads those signals can catch about half of them before they happen, and more with a tuned alarm.

We answer two questions. First, when and why do the machines fail? Second, can we catch a failure before it happens, using only the machine's readings?

`[Scroll to "The story in 60 seconds" and the storyboard table]`

This table is our plan for the next fifteen minutes. Like a story, it has three parts. I'll set the **background**: the data, our hypothesis, and our first "aha" moment from the statistical tests. Carlos will show how we combined data sources, reduced the variables, and found where failures happen. Nnamdi will finish with the prediction models and the **solution**: what a plant should actually do.

`[Skip Section 1 Setup (BACKUP). Scroll to Section 2, "The data in one minute" table]`

**The data in one minute.** We used the AI4I 2020 dataset from the UCI repository: 10,000 runs of a milling machine. It is synthetic, which means a simulation generated it to behave like a real machine. For each run we have the product quality type (Low, Medium or High), two temperatures, the spindle speed, the torque, and how many minutes the cutting tool has been used. Then we have the outcome: did the run fail? Five flags also tell us how it failed.

The key fact is that only **339 runs failed, which is 3.4%**. That's about one run in thirty, so finding failures is a needle-in-a-haystack problem. Keep that in mind, because it shapes every decision we make later.

`[Scroll to Section 3, the "Final hypothesis" box]`

The full use case summary is written above for reading, so I'll go straight to our **final hypothesis**. It grew out of our first project, where we only asked "will the machine fail?"

Our hypothesis says failures are **not random**. They are driven by the machine's own condition: **load, tool wear and heat**. So a model built from the machine's readings should find failing runs **far better than chance**, while the **outside conditions** (weather and electricity) should add **nothing**. The null hypothesis says failed and healthy runs look the same, and no model can beat chance.

`[Scroll to 4.1, the failure-mode bar chart]`

Let's start the analysis. As the title says, **heat, overstrain and power cause most failures, not tool wear.** Tool wear, the usual suspect, causes only 46. So one yes/no failure label actually hides five different causes, and for a technician the cause is what tells them what to fix.

`[Skip 4.2 (BACKUP). Scroll to 4.3, the boxplots and scatter plot]`

Here is our **first "aha" moment**. Failed runs work harder, use older tools and spin slower. Failed runs have a median torque of about 54 Nm against 40 for healthy runs, and their tools are about an hour older. In the scatter plot on the right, the orange failures sit at the **edges**: most are in the top-left corner, slow and heavy, and a smaller group is in the bottom-right, very fast and very light.

`[Skip tests a–e (BACKUP). Scroll to the "Summary of the tests" table]`

Pictures can fool us, so we confirmed this with five statistical tests. The details are in the notebook; here is the summary.

- **Welch's t-test:** failed runs have **10.5 Nm more torque** and **37 more minutes of tool wear**. Both p-values are far below 0.05.
- **Chi-square:** Low-quality products fail 3.9% of the time, almost **twice** as often as High-quality products.
- **ANOVA:** tool wear splits the failures into **two mechanisms**. Some are wear-driven, where an old tool breaks. Others are load or heat-driven and can happen with any tool.

So failed runs are not a random sample, and we reject the null for the first part of our hypothesis. I'll hand over to Carlos.

---

## Part 2 – Carlos (5:00 – 10:00) · *Insight: data, reduction, Aha 2*

`[Scroll to Section 5, the four-sources table]`

Thanks, Davisen. The AI4I file only has twelve usable variables, so to understand the machine better we **added four sources**:

1. The **product specifications** from the dataset documentation.
2. The **failure rules** from the same documentation.
3. Real **hourly weather** for Kitchener-Waterloo from Environment Canada.
4. **Electricity price and demand** from the IESO.

`[Scroll to the rule-check result, "10,000 of 10,000"]`

The documentation was the **most valuable source**. When we rebuilt the power, heat and overstrain rules from it, they matched **all 10,000 runs**, so we know exactly how failures are defined. It also explains the earlier Chi-square result: all three product types run at the same torque, but Low products have a **lower overstrain limit**, so they fail sooner.

`[Skip the merge code (BACKUP). Scroll to the weather coincidence chart]`

The weather data taught us a different lesson. AI4I has no dates, so we had to assume **one run per hour, starting January 1st, 2024**. With that timeline, the machine's air temperature has a **0.77** correlation with the outdoor temperature, which looks strong.

But look at the chart. When there is a cold snap or a heat wave, the blue line doesn't react at all. The correlation of the **day-to-day changes is 0.00**. The 0.77 is a **coincidence**, because both lines happen to peak in the middle. This is a spurious correlation, so we expected the external data to add nothing, and we tested that later.

`[Scroll briefly past feature engineering to the Tukey's ladder chart]`

One quick point from our new variables: **Tukey's ladder**. Taking one divided by speed turns the curved torque–speed relationship into a **straight line**, with the correlation going from −0.88 to +0.92. That matters for the regression Nnamdi will show.

`[Scroll to Section 6, the cleanup table]`

Next, **cleanup and reduction**. There were no missing values in AI4I. The 505 missing weather values were filled by interpolation, there were no duplicates, and we dropped the ID columns.

`[Scroll to the Step 1 result]`

The study file now had 44 variables, so we reduced it in three steps. **Step one** removed **leakage**: the failure flags and the rule margins *are* the answer, so a model must never see them. We also removed copies and calculated variables. That leaves **19 variables**.

`[Skip the heatmap (BACKUP). Scroll to the PCA scree plot and the "What PCA tells us" table]`

**Step three** used **PCA**. The eight machine variables collapse into just **three components: load, temperature and wear**, which are exactly the three mechanisms in our hypothesis. The external variables **don't compress**, because each weather variable is its own unrelated piece of information.

We didn't replace our variables with the components. PC1 is built partly from torque, so it would leak into the regression, and "torque is high" means much more to an engineer than "PC1 is high".

`[Scroll to "The final study dataset" table]`

So our **final dataset** is 10,000 runs by 21 columns, and this table shows which variables each model uses.

`[Scroll to 7.1, the elbow chart, then the zones chart]`

Now our **second "aha" moment: clustering**. We ran k-means on speed and torque, and **we never gave it the failure column**. The elbow flattens after k = 4, which explains 83% of the variation.

`[Point at the zones chart and table]`

When we then coloured in the failures, they landed almost entirely in the two **orange extreme zones**. Those zones hold only **32% of the runs** but **88% of the failures**. The Slow & Heavy zone fails 10% of the time, while the two middle zones fail less than 1%. For a plant, the rule is simple: **watch speed and torque together.** Over to Nnamdi.

---

## Part 3 – Nnamdi (10:00 – 14:00) · *Aha 3 + Solution*

`[Scroll to 7.2, the model-building table]`

Thanks, Carlos. For **regression**, we predicted **torque**, because it was our strongest warning sign and it is bell-shaped. The idea is that if we know the *expected* torque, a run with a much higher torque is suspicious.

We split the data **80/20** and followed the class steps. Speed alone explained 76% of torque. Tukey's one-over-speed refinement raised that to 84%. Then we built the full model with 16 variables, and **backward selection removed 14 of them, including all 7 external ones**.

The final model has just **speed and one-over-speed** and explains **85% of torque**. Train and test errors are both about 3.9 Nm, so there is no overfitting. We also checked leakage: adding power gives 99.9%, but only because power is calculated from torque, so we rejected it.

`[Scroll to the warning-signal paragraph]`

The useful part is the **warning signal**. Runs whose torque is more than 7.8 Nm above the expected value fail **30% of the time**, about **eleven times** the normal rate. It only flags 18 of the 72 test failures, though, so it's a first check, not a full predictor.

`[Scroll to 7.3, the "failures caught" bar chart]`

That brings us to our **third "aha" moment: classification**. Here we split **60/40**, as in the class demo, because failures are rare and the test set needs enough of them, in this case 130.

This chart tells the story.

- A model that always says "no failure" catches **zero** of them.
- **Logistic regression** at the default 0.5 cut-off catches **37**.
- **Naive Bayes** catches **63**, almost twice as many.
- When we lowered logistic regression's cut-off to **0.2**, chosen on the training data, it caught **74 of 130**.

`[Skip the matrices (BACKUP). Scroll to the results table]`

Two lessons from this table. First, **accuracy is misleading**: the do-nothing baseline is 96.8% accurate, better than Naive Bayes, but it catches nothing. That's why we focus on **sensitivity** and **balanced accuracy**. Second, both models have an AUC of about **0.92**, far above chance at 0.5.

Two more findings support our hypothesis. Tool wear failures are almost never caught, because the tool breaks at a random time between 200 and 240 minutes. And when we removed the external data, the results only changed by a few runs, in opposite directions. **The external data adds nothing.**

`[Scroll to Section 8, the hypothesis verdict table]`

So, our **conclusion**. All four parts of our hypothesis are **supported**:

- failures are not random;
- they are driven by load, wear and heat;
- they are predictable far better than chance;
- and the external data adds nothing.

**We reject the null hypothesis.**

`[Scroll to "Recommendations for a plant"]`

What should a plant actually do?

1. **Monitor speed and torque together**, and treat the two extreme zones as high-risk.
2. **Replace tools before about 200 minutes**, since wear failures can't be predicted run by run.
3. **Use a classifier as the alarm**, and set its cut-off from the cost of an inspection against the cost of a breakdown.
4. **Flag runs whose torque is far above expected**, as a simple extra check.

`[Scroll to "Limitations" and the one-sentence summary]`

Our main limitation is that this is **synthetic data** with an **assumed timeline**, so the next step is to test it on a real machine with real timestamps.

To finish in one sentence: **failures in this milling process are not bad luck.** They are written in the machine's load, tool wear and heat, and a simple model reading those signals can catch between half and 70% of them before they happen.

Thank you. We're happy to take any questions.

---

## Likely questions (answers are in the BACKUP sections)

| Question | Who | Short answer | Where |
|---|---|---|---|
| Why Welch and not a normal t-test? | Davisen | The F-test showed failed torque is 3× more spread out (p ≈ 4e-63) | 4.4 b |
| Why is failed torque not normal? | Davisen | It's a mix of two groups: low-torque power failures and high-torque overstrain | 4.4 a |
| Why one run per hour? | Carlos | AI4I has no time column; we stated the assumption and then tested it | 5 |
| Why is summer significant in the Chi-square? | Carlos | 114 of 115 heat failures fall mid-file, where our timeline puts summer. It's a coincidence | 5 (Tukey/season) |
| Why not model with the PCA components? | Carlos | Leakage into the torque regression, hard to interpret, and PCA ignores the rare failures | 6 Step 3 |
| Why k = 4? | Carlos | The elbow flattens after 4 (83% explained), and it separates risk best (Workshop B) | 7.1 |
| Regression assumptions? | Nnamdi | Residuals centred and close to normal; spread not constant (Breusch-Pagan), but robust HC3 errors kept all terms significant | 7.2 |
| Why 60/40 for classification? | Nnamdi | Imbalanced data: 130 test failures instead of about 68 | 7.3 |
| Isn't 0.2 cut-off cheating? | Nnamdi | No. It was chosen on the training rows only, then applied once to the test set | 7.3 details |
