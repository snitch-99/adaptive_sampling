# Adaptive Sampling for Lake Temperature Mapping

This repository implements a data-driven approach to **adaptive water sampling** using **Gaussian Process Regression (GPR)**. The goal is to reduce redundant exploration by learning the **normalized spatial temperature gradient** of a lake and using it to select a minimal set of high-value sampling locations.

---

## 🧠 Core Idea

Instead of performing a full lawnmower sweep of the lake during every mission, this method:

1. **Trains a GPR model offline** using historical lake data (latitude, longitude, depth → normalized temperature)
2. **Normalizes the temperature** field to focus on spatial structure, not absolute scale
3. **Uses a few anchor samples** during deployment to recalibrate the model to current conditions
4. **Selects key sampling locations** based on predicted structure
5. **Skips redundant exploration** if predictions are trustworthy

---

## 📦 Repository Structure

```bash
adaptive_sampling/
├── data/           # Raw CSV files and sensor data
├── src/            # Core code: GPR model, scaler, utilities
├── scripts/        # CLI scripts to train or run predictions
├── models/         # Saved model files (optional)
├── plots/          # Visualizations of temperature fields
├── notebooks/      # (Optional) Jupyter notebooks for analysis
├── README.md
├── requirements.txt
└── .gitignore
