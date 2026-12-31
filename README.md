# Causal Signal Decomposition for Interpretable State-of-Charge Estimation: A Lead-Acid Battery Case Study

Code and saved results for paper ID 1454, ICEEICT 2027.

The study estimates the state of charge (SOC) of lead-acid batteries. It combines two methods:

- **Empirical mode decomposition (EMD).** It splits the voltage into simple waves. Only past samples are used.
- **Gene expression programming (GEP).** It searches for an equation that gives SOC from six measured features.

![Methodology](figures/fig1_method.png)

## Main results

All values are root-mean-square errors (RMSE) in percentage points (pp) of SOC.

| Test | EMD–GEP | GEP, raw voltage | MLP, raw voltage | GBT, raw voltage |
|---|---|---|---|---|
| 100 Ah battery (D1), blocked cross-validation | 7.97 ± 1.70 | 8.14 ± 2.16 | 6.66 | 7.23 |
| 40 Ah battery (D2), held-out cycles | 7.50 ± 1.09 | 6.49 ± 0.82 | 3.83 | 5.30 |
| 18 Ah battery (D2), held-out cycles | 10.26 ± 1.16 | 6.97 ± 0.76 | 7.76 | 10.30 |
| Variable load (D3), blocked cross-validation | 14.05 ± 1.58 | 13.96 ± 0.75 | 16.27 | 13.84 |

EMD–GEP has the lowest mean RMSE of the six models that use EMD features on D1. MLP and GBT are more accurate with raw voltage on D1. GEP gives an equation that can be read and checked.

## Folders

| Folder | Content |
|---|---|
| `src/` | All Python code |
| `data/` | Empty. Each subfolder says where to download the data |
| `results/runs/` | Saved predictions and models of every run (`.pkl`) |
| `results/tables/` | Tables II–IV and all 500 GEP equations on D1 as `.csv`. There are 100 for each input |
| `figures/` | Figures 1–6 of the paper |

## How to run

1. Install Python 3.13. Then install the packages:

   ```
   pip install -r requirements.txt
   ```

2. Download the data. See the `README.md` file in each subfolder of `data/`.

3. Check the data, then run the scripts from the `src` folder:

   ```
   cd src
   python check_data.py
   ```

| Step | Command | Paper |
|---|---|---|
| 1 | `python build_features.py` | Section III |
| 2 | `python run_main.py`, then `python analyse_main.py` | Table II, Fig. 4 |
| 3 | `python run_external.py`, then `python analyse_external.py` | Table IV |
| 4 | `python run_recalibration.py` | Section V-G |
| 5 | `python run_noise.py` | Section V-D |
| 6 | `python run_sensitivity.py`, then `python make_table3.py` | Table III |
| 7 | `python run_ekf.py` | Section V-F |
| 8 | `python run_reference_uncertainty.py` | Section V-E |
| 9 | `python diagnose_endpoint.py` | Section V-B |
| 10 | `python check_equation.py` | Eq. (4) |
| 11 | `python run_timing.py` | Section V-H |
| 12 | `python make_figures.py`, then `python make_figure5.py` | Figs. 1–6 |
| 13 | `python export_tables.py` | `results/tables/` |

**Saved runs are not repeated.** Steps 2, 3, 5, and 6 read `results/runs/` first. They finish quickly because the runs are already there. To train every model again, delete the `.pkl` files in `results/runs/` first. This takes about 2 to 3 hours on two CPU cores.

## Names used in the code

| Name | Meaning |
|---|---|
| `raw` | Measured voltage |
| `emd` | EMD voltage. This is the input of EMD–GEP |
| `emdg` | Endpoint test. The EMD endpoint is replaced by the measured voltage where the two differ too much |
| `ma`, `sg` | Trailing moving average and trailing Savitzky–Golay filter |
| `loco` | One cycle is held out at a time |

Seeds are fixed. GEP uses seeds 0–19 on D1 and seeds 0–9 in the other tests.

## Limits

- D1 has one charge and discharge cycle only.
- The reference SOC comes from coulomb counting. Its 95% uncertainty is ±3.5 pp on average.
- The computing time depends on the computer.

## Data sources

| Record | Source |
|---|---|
| D1 | vmehra813, <https://github.com/vmehra813/lead_acid_battery_data> |
| D2 | M. S. I. Syah and B. H. Rusanto, Zenodo, 2026, <https://doi.org/10.5281/zenodo.25166485> |
| D3 | claudinoac, <https://github.com/claudinoac/lead-battery-predictor-esp32-edge-impulse> |

The data belong to their owners. They are not copied here.

## Safety note

Python can run hidden code when it opens a `.pkl` file. Open `.pkl` files only from a source that you trust. The `.csv` tables are safe to open.

## Citation

Please cite the paper if you use this code. See `CITATION.cff`.
