# Where We Look Is What We Buy

**Comparing EEG and eye tracking to predict purchase decisions**
ADAN7430 final project · Boston College · Chiara Saladini · December 2026

## Question

Which biometric signal best predicts whether someone buys a product: brain activity (EEG), eye tracking, or both together?

## Data

[NeuMa](https://doi.org/10.1038/s41597-023-02392-9) (Georgiadis et al., 2023, *Scientific Data*): 42 people browsed a digital supermarket brochure (144 products) and clicked what they would buy, while EEG (19 sensors) and eye tracking were recorded.

- **One row = one person × one product**, y = bought (1) or not (0)
- 3,328 rows, 21.6% bought
- **Eye features (3):** look time, number of looks, pupil size (z-score within each person)
- **Brain features (76):** 19 sensors × 4 bands (theta, alpha, beta, gamma), each as a share of total activity, from the first second of looking
- Only products looked at for at least 1 second are kept

The raw NeuMa files are **not included** in this repository. See *How to run* below.

## Methods

- **Models:** lasso logistic regression, random forest (500 trees), neural network (sigmoid)
- **Feature sets:** Eye (3), Brain (76), Eye + Brain (79)
- **Split by person:** 34 people for training, 8 for testing, so models are always tested on people they have never seen
- **Tuning:** 5-fold cross-validation grouped by person (114 candidate models)
- **Unbalanced classes:** bought products weighted more in training. Models compared with **balanced error** (0.50 = always saying "not bought")
- **Uncertainty:** bootstrap over the 8 test people (1,000 resamples) for 95% confidence intervals, plus a paired comparison of Eye + Brain vs Eye

## Results

| Model | Eye | Brain | Eye + Brain |
|---|---|---|---|
| Lasso logistic | 0.285 | 0.481 | 0.285 |
| Random forest | 0.276 | 0.483 | 0.298 |
| Neural network | **0.257** | 0.506 | 0.341 |

*Test balanced error (lower is better, 0.50 = guessing).*

- **Eye tracking predicts buying.** All eye models clearly beat 0.50.
- **The brain alone does not.** All brain models are at chance level.
- **Adding the brain never helped.** No change for the lasso, worse for the random forest and the neural network.
- Given all 79 features, the lasso kept **only look time**.

## Files

| File | What it does |
|---|---|
| `Building_the_dataset.ipynb` | Builds the feature table from the raw NeuMa files |
| `models.ipynb` | Splits the data, tunes and tests the models, makes the tables and figures |
| `neuma_features.csv` | The final feature table (3,328 rows), derived from NeuMa |
| `results/` | Saved results and figures |

## How to run

**Option A: from the feature table (quickest)**
Run `models.ipynb` with `neuma_features.csv` in the same folder.

**Option B: from the raw data**
1. Download the preprocessed NeuMa files `S01.mat`–`S44.mat` from figshare (linked in Georgiadis et al., 2023).
2. Put them in a folder called `data` next to the notebooks.
3. Run `Building_the_dataset.ipynb`, then `models.ipynb`.

**Requirements:** Python 3.11 with numpy, pandas, scipy, scikit-learn, matplotlib and joblib.

## Reference

Georgiadis, K., Kalaganis, F. P., Riskos, K., et al. (2023). NeuMa – the absolute Neuromarketing dataset en route to an holistic understanding of consumer behaviour. *Scientific Data, 10*, 508. https://doi.org/10.1038/s41597-023-02392-9
