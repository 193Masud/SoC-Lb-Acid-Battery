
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
