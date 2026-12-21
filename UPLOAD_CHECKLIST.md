# Repo upload checklist

Tick a box when the file is pushed, and add your name after it.
File names are placeholders, so rename them to suit the project.

## Root
- [ ] `README.md` (problem, setup, data, run commands, results, citation)
- [ ] `requirements.txt` with exact versions
- [ ] `.gitignore`
- [ ] `LICENSE`
- [ ] `CITATION.cff`
- [ ] `environment.yml` (Python and CUDA versions)

## .github/workflows/
- [ ] `ci.yml` (runs the tests on each push)

## configs/
- [ ] `default.yaml` (hyperparameters, seeds, paths)

## data/
- [ ] `README.md` (source, version, download steps, terms of use)
- [ ] Dataset files, or a download script if large or not redistributable
- [ ] `splits/` (exact train/validation/test IDs used in the paper)

## src/
- [ ] `__init__.py` in `src/` and each subfolder
- [ ] `data/loader.py`
- [ ] `data/preprocess.py`
- [ ] `data/split.py`
- [ ] `data/features.py` (graph building or other feature code)
- [ ] `models/components.py`
- [ ] `models/architectures.py`
- [ ] `training/trainer.py`
- [ ] `training/evaluate.py`
- [ ] `utils/seed.py`
- [ ] `utils/plotting.py`

## scripts/
- [ ] `train.py`
- [ ] `evaluate.py`
- [ ] `run_baselines.py`
- [ ] `run_ablation.py`
- [ ] `reproduce_paper.sh` (regenerates every table and figure)

## notebooks/
- [ ] `01_data_exploration.ipynb`
- [ ] `02_training.ipynb`
- [ ] `03_explainability.ipynb`
- [ ] `04_uncertainty.ipynb`

## tests/
- [ ] `conftest.py`
- [ ] `test_data.py`
- [ ] `test_components.py`
- [ ] `test_architectures.py`

## results/
- [ ] Per-fold and per-seed metrics (CSV)
- [ ] Baseline and ablation tables
- [ ] Trained weights, or a download link to them

## docs/
- [ ] `ARCHITECTURE.md`
- [ ] `EDA.md`
- [ ] `TRAINING_AND_EVALUATION.md`
- [ ] `RESULTS.md`
- [ ] `INTERPRETABILITY.md`
- [ ] `HARDWARE_AND_REPRODUCIBILITY.md`
- [ ] `SUPPLEMENTARY_FIGURES.md`
- [ ] `assets/` (figures)

## Before submitting
- [ ] Fresh clone installs and runs on another machine
- [ ] README numbers match the paper
- [ ] No passwords, API keys, private data or personal file paths
- [ ] Manuscript drafts are NOT in the repo unless the venue allows it
- [ ] If review is double-blind, remove names and use an anonymous copy
- [ ] Release tagged and archived (e.g. Zenodo) for a DOI
