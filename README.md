# GNSS Guardian: GPS Jamming & Spoofing Detection

🎓 **Academic project** – Introduction to Data Science final project, Reichman University
👥 **Joint project with Omri** ([@Omrilevi123 on Hugging Face](https://huggingface.co/Omrilevi123)). The original Space and datasets are published on his profile.

**Live app:** [huggingface.co/spaces/Omrilevi123/gnss-attack-detector](https://huggingface.co/spaces/Omrilevi123/gnss-attack-detector)

GNSS Guardian detects GPS/GNSS cyber-attacks (**jamming** and **spoofing**) from satellite-signal features and classifies each signal window as Normal, Jamming or Spoofing.

## Dataset

- A physics-informed synthetic dataset: **14,850 samples** (450 scenarios × 33 time-steps), with 3 balanced classes
- Features: C/N0 statistics, AGC level, number of satellites, elevation, position jumps, per-constellation C/N0 (GPS, Galileo, GLONASS, BeiDou) and attack-direction geometry
- Data was simulated for urban, open-sky and near-airport environments

## Modeling

- Feature engineering in Python, with mutual-information feature ranking
- A classical classifier compared with a **1D CNN** (TensorFlow/Keras)
- **Validated on real GPS data** from a phone (Google GNSSLogger). The first model misread clean real-world signals as jamming because real devices report a different feature scale. We fixed this by sampling device baselines over a wide range and adding auto-calibration in the app.

## App

A Gradio app with attack detection, direction finding, similar-case retrieval, an AI-generated threat report and Telegram alerts.

## Files

| Path | What it is |
|---|---|
| `notebooks/GNSS_Guardian_EDA.ipynb` | Exploratory data analysis |
| `notebooks/GNSS_Guardian_model.ipynb` | Cleaning, features and models |
| `data/gnss_dataset.csv` | The dataset |
| `app/` | Gradio app, trained model and demo CSVs |
| `_hf_dataset_README.md` | Original dataset card |

## Tech

Python · pandas · scikit-learn · TensorFlow/Keras · Gradio
