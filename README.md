# NeuroDyads GSoC 2026 -- Pre-test Submission

## What this repo contains

This repository is my pre-test submission for the **NeuroDyads** GSoC 2026 project. It implements an EEG preprocessing and CEBRA embedding pipeline for a two-participant (Speaker/Listener) dyad experiment.

The full submission -- code, inline figures, and written answers for Parts 1-4 -- is in a single Jupyter notebook:

    notebooks/neurodyads_pretest.ipynb

## Repository structure

```
README.md
requirements.txt
notebooks/neurodyads_pretest.ipynb   # full pipeline + written answers
figures/                             # generated plots and metrics.json
.gitignore
```

## Data setup

The raw EEG files (`Listener.edf` and `Speaker.edf`) are **not tracked in git** due to their size. To run the notebook locally, place them in the repository root:

```
Neurodyad/
  Listener.edf
  Speaker.edf
  notebooks/
  figures/
  ...
```

## Installation

```bash
pip install -r requirements.txt
```

Dependencies: `mne`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, `cebra`.

## Running the notebook

1. Place `Listener.edf` and `Speaker.edf` in the repo root (see above).
2. Open `notebooks/neurodyads_pretest.ipynb` in Jupyter.
3. Run all cells top to bottom.

The ICA component exclusions are already filled in with justifications -- no manual intervention is needed for a clean top-to-bottom run.

## Pipeline summary

1. Load Listener.edf and Speaker.edf
2. Extract DIN1 markers and segment positive/negative affect blocks
3. Drop VREF channel (65th channel)
4. Fit ICA on 1 Hz high-pass filtered copies, apply to unfiltered data
5. Build a T x 128 matrix by stacking both participants (64 channels each)
6. Run 3D CEBRA embedding with true labels and a shuffled-label control
7. Evaluate with KNN accuracy and neighbor consistency

## Notes

- The notebook contains the full submission with inline figures and written answers for Parts 3 and 4.
- Results discussion acknowledges that block-structured labels are confounded with time, and that near-perfect accuracy likely reflects temporal autocorrelation rather than purely affect-specific neural differences.
