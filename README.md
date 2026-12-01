# Hybrid fermentation model: optimal temperature for a batch wine fermenter

My part of a CHE 440 (Chemical Reaction Engineering, University of Nevada, Reno, Fall 2026) group project. The project finds the fermentation temperature that makes the most ethanol per hour of tank time while keeping fusel alcohols under an aroma limit. This repository holds the predictive models and the temperature optimization. My teammates' parts of the project are not included here.

## The question

Warm fermentations finish sooner and make more fusel alcohols. Which constant temperature between 12 and 25 °C gives the highest ethanol productivity, with the batch finishing (sugar below 2 g/L) and isoamyl alcohol + isobutanol at or under 300 mg/L?

## Data

Published wine fermentation data from Minebois and Querol (Zenodo record 15260916): 216 batch runs, 9 yeast strains, 12, 18 and 25 °C, two starting sugar levels, about 9 samples per run. I use the VIN13 strain. The data files are not stored here. Download `Zenodo_15260916_Complete_DataSet.xlsx` from https://doi.org/10.5281/zenodo.15260916 into `data/` and run notebook 01 to rebuild the tidy table. One cell in notebook 01 checks that table against a teammate's version, which is not included, so skip that cell.

## Notebooks

| Notebook | What it does |
|---|---|
| `01_data.ipynb` | Cleans the raw spreadsheet into one tidy table: cells, sugar and ethanol in g/L. |
| `02_models.ipynb` | Model 1, a mechanistic batch model (Monod growth, ethanol inhibition, Luedeking-Piret ethanol formation, Arrhenius temperature dependence) fitted by least squares. Model 2, gradient-boosted trees. |
| `03_hybrid.ipynb` | Model 3, a hybrid in the style of Psichogios and Ungar (1992): the same balances, with a small neural network that corrects the cell activity term. Written in PyTorch with a hand-coded RK4 integrator, trained as an ensemble of 5 networks. |
| `04_lag_baseline.ipynb` | A control experiment: Model 1 with a Baranyi-Roberts lag term. |
| `05_optimization.ipynb` | Temperature scan with Model 1 and with the hybrid, the fusel alcohol limit, and a check of predicted finish times against the data. |

## Method

All models train on the 12 and 25 °C runs and are tested once on the 18 °C runs, a temperature they never saw. The hybrid's stopping point is chosen on a held-out replicate at the training temperatures, so the 18 °C runs stay untouched until the final score.

## Results

Sugar error (RMSE) on the held-out 18 °C runs:

| Model | Sugar RMSE (g/L) |
|---|---|
| Model 1, mechanistic | 46.7 |
| Model 1 + lag term | 46.7 |
| Gradient-boosted trees | 23.2 |
| Hybrid, ensemble of 5 | 22.0 |

- The trees score well only by predicting 18 °C the same as 12 °C, and they break the mass balance.
- The lag term does not help: the fit drives it to zero lag.
- The optimum is 23.5 °C at a 300 mg/L fusel limit (22.3 to 25.0 °C for limits of 280 to 360 mg/L). The fusel limit sets it, since productivity rises all the way to 25 °C.

## Limits

- The data have three temperatures. Between 18 and 25 °C no model can be checked.
- The hybrid fits the held-out curves better than Model 1, but its predicted finish times fall outside the measured windows, so Model 1 gives the productivity estimate (0.598 g/L/h, a 169 h batch at 23.5 °C).
- One strain, sparse sampling near the end of each batch, and a fusel curve interpolated from three measured points.

## Run it

```
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter lab
```

Run the notebooks in order. `data/mech_params.json` (Model 1 parameters) and `data/hybrid_R3_models.pt` (the 5 trained networks) are included so notebook 05 runs without retraining.

## References

- Psichogios DC, Ungar LH. A hybrid neural network-first principles approach to process modeling. AIChE J 1992;38:1499-1511.
- de-la-Fuente-Blanco A, Sáenz-Navajas MP, Ferreira V. Levels of higher alcohols inducing aroma changes and modulating experts' preferences in wine model solutions. Aust J Grape Wine Res 2017;23:162-169.
