## Anonymised artifact for: Calibrated Until Tomorrow: Continual Intrusion Detection under Daily Drift and the Post-Quantum TLS Shift
## Anonymised artifact for: Remembering, Calibrating, Migrating: Continual Intrusion Detection under Traffic Drift and Post-Quantum TLS

Code, protocol and run outputs for submissions:

* **Paper J** (journal): Remembering, Calibrating, Migrating: Continual Intrusion Detection under Traffic Drift and Post-Quantum TLS.

* **Paper C** (conference): Calibrated Until Tomorrow: Continual Intrusion Detection under Daily Drift and the Post-Quantum TLS Shift.

## Layout

| Path | Contents |
|---|---|
| `pqc_safe_cl/data.py` | Leak-free stream: time ordering, day tasks, class-aware blocked split with purge, first-day scaler, column removal |
| `pqc_safe_cl/models.py` | Selective SSM, S4D, GRU, LSTM, Transformer (matched size) |
| `pqc_safe_cl/fisher.py` | Per-sample scores; diagonal, per-channel, per-layer and low-rank Fisher penalties; off-diagonal ratio |
| `pqc_safe_cl/lora.py` | Low-rank adapters |
| `pqc_safe_cl/conformal.py` | Split-conformal and adaptive (ACI) alarm thresholds with delayed feedback |
| `pqc_safe_cl/run_cl.py` | One continual run -> one JSON |
| `pqc_safe_cl/sweep.py` | The run grids (`e1` ... `e4`) |
| `pqc_safe_cl/pqc_shift.py` | Post-quantum handshake experiments (real captures; backbone traffic with injection) |
| `server/grid_runner.py` | Runs a grid in parallel, skips finished runs |
| `server/preflight.py` | Data checks used to design the protocol (timestamp parsing, time order, leaking columns) |
| `paper/make_assets.py`, `paper/make_assets_c.py` | Rebuild every figure and the numbers files (all numbers in the tables) from the JSONs |
| `results/ids2018/` | Output of every continual run (one JSON per run) |
| `results/pqc/` | Output of the post-quantum experiments, with the data summary and run log |

## Rebuild the figures and numbers (no GPU, about one minute)

```bash
pip install -r requirements.txt
```

```bash
python paper/make_assets.py --ids results/ids2018 --pqc results/pqc --out paper/out && python paper/make_assets_c.py --ids results/ids2018 --pqc results/pqc --out paper/out
```

## Re-run the experiments

Data (all public):

* CSE-CIC-IDS2018 flow CSVs with a timestamp column. The paper uses a 2.9-million-flow subset; the
  exact file will be linked after review. Any CSE-CIC-IDS2018 CSV with timestamps runs through the same loader.
* ArielCyber post-quantum TLS captures: `all-files-with-100-pcaps-with-20-packets.csv`.
* CESNET-TLS22: the daily `flows-YYYYMMDD.csv` files.

Daily-drift benchmark (one stage at a time: `e2`, `e2r`, `e2rx`, `e2a`, `e2f`, `e1`, `e3`, `e4`):

```bash
python server/grid_runner.py e2 --data_dir <folder> --csvs <ids2018 csv> --stream temporal --nrows 0 --extra="--time_col timestamp --period D --min_task_rows 20000" --seeds 5 --out results_new
```

Post-quantum experiments:

```bash
python -m pqc_safe_cl.pqc_shift --ariel <ariel csv> --cesnet_dir <cesnet folder> --seeds 5 --out results_new/pqc
```

One continual run takes 6-9 minutes on one GPU. The full grid is about 780 runs; the post-quantum
stage takes about one hour on one GPU plus about 20 minutes to read the CESNET files.

## Result file naming

`<data>_<stream>_<arch>_<method>_lam<lambda>_<fisher>[ _r<replay> | _rank<r> ][_dg][_cp]_s<seed>.json`

`_r0` = no replay buffer, `_dg` = with Fisher diagnostics, `_cp` = with conformal evaluation.
Method names: `ft` fine-tuning, `replay`, `joint`, `diag`, `chblock` (per-channel), `layerblock`
(per-layer), `lowrank` (low-rank full Fisher), `lora` (adapters).
