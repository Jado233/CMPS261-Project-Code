# Machine-Learning Network Intrusion Detection (CIC-IDS2017)

CMPS 261 course project, Track B (student-proposed).

Group members: Bryan Chahla, Jad Ataya, Hazem Idilbi

## Research question

How well can machine-learning models distinguish normal from malicious network traffic, do more advanced models give a meaningful improvement over classical methods, and can a model (including an anomaly detector trained only on normal traffic) detect an attack family it never saw during training?

To test the last part, every PortScan flow is withheld from training and validation and appears only in the test set.

## Repository contents

| Path | Description |
|---|---|
| `Project-Code.ipynb` | The full project notebook: data cleaning, training, tuning, model selection, diagnosis, failure analysis, complexity analysis and conclusions, with outputs from the final run |
| `models/final_model.joblib` | Final supervised model (XGBoost) |
| `models/kmeans_anomaly_detector.joblib` | K-Means anomaly detector trained on benign traffic only |
| `models/feature_list.txt` | The 66 input features, in the order the models expect |
| `models/experiment_info.json` | Seed, selected models and decision thresholds |
| `requirements.txt` | Pinned package versions |

## Setup

The notebook was run with Python 3.13.

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows (use source .venv/bin/activate on macOS/Linux)
pip install -r requirements.txt
```

## Data

The dataset is not included in this repository because of its size (about 1 GB after cleaning).

1. Download `MachineLearningCSV.zip` from the CIC-IDS2017 page of the Canadian Institute for Cybersecurity: https://www.unb.ca/cic/datasets/ids-2017.html
2. Place the ZIP file in the project folder.
3. In the first code cell of the notebook, set `PROJECT_DIR` to that folder (for example `Path(".")` if the ZIP sits next to the notebook).

On the first run, Section 2 of the notebook cleans the raw data and writes the train, validation and test splits to `prepared_v2/`. Later runs reuse these files. Trained models and result tables are written to `results_supervised/`.

## Running

Open `Project-Code.ipynb` and run all cells. With `prepared_v2/` already built, a full run takes roughly 5 to 10 minutes on a 16 GB laptop. Building `prepared_v2/` from the raw ZIP adds several minutes.

Run switches at the top of the notebook (`RUN_MLP`, `RUN_ANOMALY_DETECTION`, `RUN_FINAL_TEST`, and so on) allow parts of the experiment to be skipped.

## Method

Data cleaning (2,830,743 raw flows to 2,516,489 clean flows, 66 features): removal of missing, infinite and impossible negative values, exact duplicates and conflicting labels, constant and duplicated columns (decided on the training split only), followed by a stratified 70 / 15 / 15 split with PortScan placed only in the test set.

Models:

* Level 1, classical baselines: Logistic Regression, Random Forest and XGBoost, each tuned on the validation set.
* Level 2, more sophisticated methods: an MLP neural network (three architectures compared) and a K-Means anomaly detector trained only on benign traffic.

Models are trained on a stratified 200,000-flow sample, class imbalance is handled with class weights, and the test set is used once, after model selection.

## Results

Validation results at a 0.50 threshold:

| Model | F1 | False-positive rate | Training time |
|---|---|---|---|
| XGBoost | 0.9971 | 0.08% | about 6 s |
| Random Forest | 0.9959 | 0.07% | about 18 s |
| MLP (128, 64, 32) | 0.9878 | 0.10% | about 45 s |
| Logistic Regression | 0.8782 | 3.93% | about 7 s |

Key findings:

* XGBoost is the final model. At its validation-tuned threshold of 0.88 it reaches a test F1 of 0.9978 on known attacks with a 0.02% false-positive rate.
* The MLP does not justify its extra cost: it is less accurate than the tree ensembles, about 8 times slower to train than XGBoost, and misses most Bot and web-attack flows.
* All supervised models detect less than 1% of the unseen PortScan family. The benign-only anomaly detector does not fix this (0.4% detected at a 1% false-positive rate), although it does catch some rare attacks the supervised models miss (Heartbleed and Infiltration).
* Removing Destination Port barely changes performance, so the model is not relying on a port shortcut.

The notebook contains the full results, failure analysis and discussion.

## Using the trained models

```python
import json
import joblib
import pandas as pd

features = open("models/feature_list.txt").read().splitlines()
info = json.load(open("models/experiment_info.json"))

flows = pd.read_csv("flows.csv")          # CICFlowMeter features, cleaned as in Section 2
X = flows[features].astype("float32")

# Supervised detector (XGBoost)
model = joblib.load("models/final_model.joblib")
attack_probability = model.predict_proba(X)[:, 1]
is_attack = attack_probability >= info["final_model_tuned_threshold"]

# Anomaly detector: distance to the nearest benign cluster
detector = joblib.load("models/kmeans_anomaly_detector.joblib")
anomaly_score = detector.transform(X).min(axis=1)
is_anomaly = anomaly_score >= info["anomaly_threshold"]
```

The two indicator columns `Init_Win_fwd_missing` and `Init_Win_bwd_missing` are created during cleaning (Section 2.3 of the notebook) and must be added to new data before prediction.
