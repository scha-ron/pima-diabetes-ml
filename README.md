# Predicting Diabetes from Medical Measurements

An end-to-end classification project on the Pima Indians Diabetes Database: 768 female patients, 8 routine medical measurements, and the question of whether each patient has diabetes. The model is built for **screening**, where missing a real case is worse than raising a false alarm.

**Result:** a logistic regression with a lowered decision threshold catches **53 of the 54 diabetes cases** in the held-out test set, with a test F2 score of **0.831**. A simple glucose cut-off scores 0.781 and random guessing 0.379. The price is about 50 false alarms among 100 healthy patients, so the model decides who should be tested further rather than diagnosing anyone.

**[Open the notebook](diabetes_project.ipynb)**

![Project workflow: eight steps from goal and metric to the test set evaluation](assets/workflow.svg)

## Approach

1. **Goal and metric:** F2 score, which counts a missed diabetes case as worse than a false alarm.
2. **Load the data:** no values are formally missing, but impossible zeros hide missing measurements.
3. **Train-test split:** 80 / 20, stratified by outcome, before any exploration.
4. **Explore and clean (training set only):** zeros in five columns replaced with the training median. Three hypotheses (insulin, glucose, BMI) were tested with one-sided Mann-Whitney U tests and a Bonferroni correction. All three were supported.
5. **Baselines:** random guessing and a glucose cut-off, with the cut-off chosen on the training data.
6. **Logistic regression:** all 8 columns, scaled in a pipeline.
7. **Class imbalance:** class balancing, a lower decision threshold, and both combined, all tuned on the training data.
8. **Evaluation:** every model scored once on the test set, which is cleaned with the training medians.

## Results on the test set

| Model                                                 |        F2 train |         F2 test |
| :---------------------------------------------------- | --------------: | --------------: |
| Random baseline                                       |           0.342 |           0.379 |
| Glucose cut-off baseline (≥ 100)                     |           0.768 |           0.781 |
| Logistic regression                                   |           0.622 |           0.517 |
| Logistic regression, balanced                         |           0.695 |           0.681 |
| **Logistic regression, lower threshold (0.12)** | **0.800** | **0.831** |
| Logistic regression, balanced + threshold (0.21)      |           0.807 |           0.820 |

Only the two models with a tuned threshold beat the glucose cut-off baseline. Combining balancing with a lower threshold made no meaningful difference. Glucose is by far the most useful predictor: the full model improves on the glucose cut-off by one missed case and about 15 fewer false alarms.

## My contributions

- **Metric:** chose F2 because a missed diagnosis costs more than a false alarm.
- **Hypotheses and research question:** formulated before exploring the data.
- **Cleaning:** treated impossible zeros as missing values and filled them with training medians, which are reused for the test set.
- **Scaling:** standardised the columns because they are measured in very different units.
- **Insulin puzzle:** investigated why insulin gets a negative weight in the model although it is clearly higher in patients with diabetes. The cause is its overlap with glucose.
- **Imbalance:** tested whether combining class balancing with a lower threshold improves F2, before touching the test set.
- **Model choice:** chose the lower-threshold model as a screening tool and accepted the false alarms.

## Limitations and next steps

- **Small dataset:** 154 test patients, of whom 54 have diabetes. One or two patients can move the scores.
- **Single split:** all results come from one random train-test split. **Cross-validation** would give more reliable scores and a better way to choose the threshold.
- **Narrow, old dataset:** women of Pima Indian heritage aged 21 or older, from a 1988 study. The model needs validating on newer, more diverse data before any real-world use.
- **Other models**, such as random forests or gradient boosting, and a **precision-recall curve** to let a clinic choose its own threshold.

## Repository contents

| File / Folder                                                                     | Description                                                           |
| :-------------------------------------------------------------------------------- | :-------------------------------------------------------------------- |
| [diabetes_project.ipynb](diabetes_project.ipynb)                                   | The full project notebook                                             |
| [data/](data/)                                                                     | `diabetes.csv`: one row per patient, with `Outcome` as the target |
| [assets/](assets/)                                                                 | The workflow diagram                                                  |
| [paper_on_diabetes_mellitus_data_set.pdf](paper_on_diabetes_mellitus_data_set.pdf) | Background paper on the dataset                                       |
| [pyproject.toml](pyproject.toml), [uv.lock](uv.lock)                                | Dependencies                                                          |

## How to run

Requires Python 3.13 and [uv](https://docs.astral.sh/uv/).

```bash
git clone <repo-url>
cd <repo-folder>
uv sync
```

Then open `diabetes_project.ipynb`, select the `.venv` environment as the kernel, and run all cells.

**Tools:** Python, pandas, NumPy, scikit-learn, SciPy, Matplotlib, seaborn

## Use of AI tools

This project was developed with the support of an agentic AI coding assistant, [Claude Code](https://claude.com/claude-code) by Anthropic. It was used to:

- refactor and simplify code, and bring it in line with PEP 8
- write plotting and evaluation code, such as the coefficient plots, the results table and the summary chart
- explain statistical and machine learning concepts while I worked through them
- draft and edit explanatory text, and structure the notebook for presentation

The analytical decisions are my own and are marked *My decision*, *My question* or *My idea* in the notebook: the choice of metric, the hypotheses, the cleaning approach, scaling, the questions I investigated and the final choice of model. Some methodological refinements were suggested by the assistant, for example testing the insulin hypothesis only on patients whose insulin was actually measured. I reviewed, ran and checked all code and results.

## Acknowledgements

- **Project template and data:** [neuefische](https://github.com/neuefische/amle-project-diabetes), used with permission for this project.
- **Dataset:** [Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database), originally from the National Institute of Diabetes and Digestive and Kidney Diseases
- **Original study:** Smith, J.W., Everhart, J.E., Dickson, W.C., Knowler, W.C., & Johannes, R.S. (1988). Using the ADAP learning algorithm to forecast the onset of diabetes mellitus. *Proceedings of the Symposium on Computer Applications and Medical Care*, 261–265.
