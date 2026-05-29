# Harvard Hack Rare — Seizure Detection

EEG seizure-detection prototype built during the Harvard *Hack Rare Disease* hackathon, using the [CHB-MIT Scalp EEG Database](https://physionet.org/content/chbmit/1.0.0/) from Children's Hospital Boston / MIT.

This was the original hackathon prototype. The follow-on work — a CNN model trained on the same dataset, with patient-level cross-validation and ML baselines — lives in [**seizurenet**](https://github.com/hollyakt/seizurenet).

## View the notebook

- [Open on nbviewer](https://nbviewer.org/github/hollyakt/Harvard-Hack-Rare/blob/main/seizure_detection.ipynb)
- [Open in Colab](https://colab.research.google.com/github/hollyakt/Harvard-Hack-Rare/blob/main/seizure_detection.ipynb)

Cell outputs are stripped to keep the repo lightweight — run the notebook to regenerate the figures.

## Dataset

CHB-MIT contains:
- 23 pediatric patients with intractable seizures
- 916 hours of continuous scalp EEG
- 198 labeled seizures across 23 channels at 256 Hz

Download instructions are in the first few cells of the notebook (PhysioNet, free account required).

## Run

```bash
pip install -r requirements.txt
jupyter notebook seizure_detection.ipynb
```
