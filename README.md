# Supervised, Semi-Supervised and Unsupervised Intrusion Detection on 5G and O-RAN Datasets

Code for my BCS Honours thesis, *Comparative Analysis of Supervised, Semi-Supervised and Unsupervised Learning for Network Intrusion Detection on 5G and O-RAN Datasets* (Dalhousie University, 2026).

**Note:** a full run from scratch takes more than a day. The thesis run recorded about 26 hours of tuning, training and testing alone, on an Intel Core Ultra 9 285H with 32 GB RAM. Most of it is the grid search for the supervised classifiers. Trained models are saved to `models/`, so later runs reuse them and are much faster. The Kaggle `archive.zip` is about 23 GB. Keep it as it is: the notebook reads the radio data straight from it.
## Requirements
- Python 3.14.5 (the version used for the thesis results)
- The libraries included in requirements.txt

```
pip install -r requirements.txt
```

## Datasets (not included)
- 5G-NIDD (IEEE Dataport): https://doi.org/10.21227/xtep-hv36
- NetsLab-5GORAN-IDD (Kaggle): https://doi.org/10.34740/kaggle/ds/7416931
- Open Ireland (Mendeley Data): https://doi.org/10.17632/t2rzh9y4mp.1

Put the files in the same folder as the notebook:

```
./thesis.ipynb
./5G-NIDD/BTS1_BTS2_fields_preserved.csv
./NetsLab/Network_Dataset.csv
./NetsLab/archive.zip
./OpenIreland/dtst.csv
```

Keep the NetsLab `archive.zip` from Kaggle as it is. The notebook reads the radio data straight from it.

## Running
Start Jupyter (or VS Code) from this folder, so that it is the working directory, then run `thesis.ipynb` from top to bottom.

To reproduce the per-attack results instead of reusing the saved ones, first delete `tables/per_attack_*.csv`.

## What the notebook creates
- `models/`: trained models, `results.csv`, the feature rankings and `environment.json`. If a model is already saved here, the notebook loads it instead of training it again. Delete this folder to retrain everything.
- `NetsLab/netslab_radio.csv`: the radio measurements extracted from `archive.zip`, reused on later runs.
- `figures/` and `tables/`: the figures and tables used in the thesis. They are overwritten on each run.

## Saved results in this repository
- `results/`: a copy of `results.csv` and the feature rankings from the thesis run.
- `figures/` and `tables/`: the outputs of the thesis run.
