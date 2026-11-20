# CMPS 261: Network Intrusion Detection on CIC-IDS2017

Group 14: Bryan Chahla, Jad Ataya, Hazem Idilbi

We classify network flows as benign or attack, compare classical models with neural networks, and test whether any model can detect an attack type it never saw in training (PortScan).

## Setup

Use Python 3.11.9. Install PyTorch first, then the rest:

```
pip install torch==2.9.1 --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

For an NVIDIA GPU, use `/whl/cu126` instead of `/whl/cpu`.

## Data

Download `MachineLearningCSV.zip` from the [CIC-IDS2017 page](https://www.unb.ca/cic/datasets/ids-2017.html) and put it next to the notebooks.

## Run

Run the notebooks in order, each in a fresh kernel:

1. `00_Data_Preparation.ipynb` cleans the raw data and creates `prepared_v2/`
2. `01_Supervised_Classification.ipynb` trains Logistic Regression, Random Forest, XGBoost and an MLP
3. `02_Anomaly_Detection.ipynb` trains Isolation Forest and an autoencoder on benign traffic only
4. `03_Advanced_Supervised_Learning.ipynb` compares balanced XGBoost, three MLPs and a tabular ResNet, and exports the final model

Results are saved in `results/` and the final model in `final_model/`.

## Final model

XGBoost (250 trees, depth 6, learning rate 0.05). It expects the 66 prepared features from Step 00 as float32 and uses a 0.5 threshold. It does not reliably detect the unseen PortScan attacks.
