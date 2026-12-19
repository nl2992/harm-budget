# A Pathwise Harm Budget for Reversible Model Promotion

Code, data and manuscript for "A Pathwise Harm Budget for Reversible Model Promotion under Delayed, Missing and Scarce Feedback".

A team replacing a deployed model with a challenger must decide when to switch while labels arrive late, are bought for some rounds only, or are still pending. The shield wraps any promotion rule and keeps the realised harm (excess loss against never switching, plus switching fees) below a budget R at every round with probability at least 1 - delta. Under full sampling delta is 0.

CPU only, Python 3.11 or later.

## Setup

```bash
python -m venv .venv && . .venv/bin/activate
pip install -e .
```

## Rebuild the paper

```bash
sh paper/manuscript/build.sh
```

This regenerates every table and number from the committed result files and compiles `paper/manuscript/main.pdf` (needs a LaTeX installation with `latexmk`). The script stops at the first error.

## Check the headline comparison

The paced shield keeps a median 80% of Wald's gain against 24% for the worst-case reserve on the 191 gainful low-exposure factorial cells. The paired cell-level results are in `docs/study/protocols/results/analysis/reserve_paired_cells.csv`; this recomputes both bootstrap intervals from them:

```bash
python scripts/study/experiments/reproduce_reserve_intervals.py
```

## Try the shield

The Harm Budget Sandbox runs the shield on synthetic tapes (details in `src/harmbudget/sandbox/README.md`):

```bash
python -m harmbudget.sandbox list
python -m harmbudget.sandbox serve
```

## Layout

| path | contents |
|---|---|
| `src/harmbudget/study/shield/` | the shield, the selector, the comparators, the simulation harness, exact coin-path enumeration |
| `src/harmbudget/sandbox/` | the Harm Budget Sandbox |
| `scripts/study/experiments/` | one runner and one analysis script per study; the appendix "Reproducibility and compute" names the script for each result |
| `configs/` | frozen arm specifications, seed registry, regime design, registered protocols (`configs/extension/`) |
| `docs/study/protocols/` | protocol documents, run ledger, and the result files that the table generators read |
| `data/*_losses/` | cached 0/1 losses of each model pair, the input of every real-stream run |
| `outputs/` | run outputs read by the figures and the screen tables |
| `paper/manuscript/` | LaTeX sources, table generators and figure scripts |

## Rerunning a study

Each study has a `run_*.py` script and an `analyze_*.py` script under `scripts/study/experiments/`. The confirmation streams are built from public files that this repository does not redistribute. Place them as listed below and run `build_confirmation.py`, or skip that step and use the cached losses in `data/confirmation_losses*/`.

- Steel industry energy consumption (UCI id 851); MetroPT-3 air compressor (UCI id 791); CTU-13 captures 42, 50, 51 (Stratosphere Lab); Amazon Reviews 2023 (All_Beauty, Gift_Cards, Magazine_Subscriptions); NYC TLC yellow taxi trips, 2024-01 to 2024-03. Place under `data/raw/confirmation/<source>/`.
- First extension: hotel booking demand (Antonio, Almeida and Nunes, 2019), Chicago crimes (ijzp-q8t2, 2023), NYC 311 requests (erm2-nwe9, March 2024). Place under `data/raw/confirmation_w2/<source>/`; the files and queries are in `configs/extension/confirmation_ext1.json`.
- Second extension: UCI gas sensor array drift (id 270), UNSW-NB15. Third extension: CIC-IDS2017 labelled flows. Place under `data/raw/wave3/<source>/`; see `configs/extension/confirmation_ext2.json`.
- Natural-delay replay: `build_natural_delay.py` derives release times from the hotel and NYC 311 files.

The raw-data folders under `data/raw/` keep their original spelling (`confirmation_w2`, `wave3`, `wave4`), because the protocol configs, whose hashes are recorded in `docs/study/protocols/extension_progress.md`, refer to them. `NAMES.md` maps the old file names to the current ones.

## License

MIT, see `LICENSE`.
