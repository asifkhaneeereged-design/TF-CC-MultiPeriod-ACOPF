# Trajectory-Feasible Learning Surrogates for Multi-Period AC-OPF

Code for the paper *Trajectory-Feasible Learning Surrogates for Multi-Period AC Optimal Power Flow in Renewable–Battery Networks under Forecast Uncertainty*.

The framework (TF-CC) predicts 24-h dispatch schedules with machine-learning surrogates, repairs them with feasibility layers (L1 BESS reachable-set projection, device limits, L2-R AC power-flow repair with a safety margin) and certifies the margin with Learn-then-Test (L3). Test systems: IEEE 33-bus feeder and PGLib IEEE 118-bus.

## Notebooks

| Notebook | Content |
|---|---|
| `1_data_opf_ieee33_surrogates.ipynb` | OPSD data, multi-period AC-OPF datasets (IEEE 33 and 118), ISO-week split, backbone surrogates, augmentation, feasibility layers and certification on IEEE 33 |
| `2_baselines_ieee118_figures.ipynb` | statistical tests, PNN / DC3 / BiLSTM baselines, IEEE 118 surrogates and layers, sensitivity studies, paper figures and tables |

Run both notebooks in order from the repository root. Each notebook writes its Python modules to `code/` (`%%writefile` cells) and its outputs to `00_env/`, `01_data_raw/`, `02_data_split/`, `03_models/`, `04_results/`, `05_figures/` and `06_paper/tables/`.

## Requirements

Python 3.10+, IPOPT (installed through `amplpy`, see Notebook 1) and the packages in `requirements.txt`:

```
pip install -r requirements.txt
```

The IEEE 118-bus dataset generation and the 118-bus layer evaluation are long runs; they run in the background, are resumable and use 5 worker processes by default.

## Data

- Open Power System Data, time series (60 min, single index), 2015–2019 — downloaded by Notebook 1.
- IEEE 33-bus case: `pandapower.networks.case33bw`.
- IEEE 118-bus case: PGLib-OPF `pglib_opf_case118_ieee.m` — downloaded by Notebook 1.
