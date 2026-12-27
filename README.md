# Parsi Handwritten Digits Recognition (Hoda Dataset)

A clean, compact Multi-Layer Perceptron (MLP) neural network notebook for recognizing **Persian (Parsi) handwritten digits (`۰`–`۹`)** on the **Hoda** dataset (`60,000` samples).

---

## Overview

- **Dataset:** Hoda Persian Handwritten Digits (`Data_hoda_full.mat`, `60,000` variable-size binary/grayscale digit images across 10 classes `0–9`)
- **Preprocessing:**
  - Train / Test split: `45,000` training samples · `15,000` test samples
  - Resized with OpenCV (`cv2.resize`) to `5 × 5` pixels, flattened to `25`-dimensional normalized `[0, 1]` feature vectors, with one-hot encoded targets
- **Architecture (Keras `Sequential`):**
  - `Dense(50, activation='relu', input_shape=(25,))`
  - `Dense(50, activation='relu')`
  - `Dense(50, activation='relu')`
  - `Dense(10, activation='softmax')`
  - Optimizer: `Adam` · Loss: `categorical_crossentropy` · Batch size: `512` · Epochs: `100`
- **Results:** **>95.0% test accuracy** (`~96.8%` training accuracy) using only a `5 × 5` (`25`-feature) representation.

---

## Quick Start

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Place the Hoda `.mat` file** at `data/Data_hoda_full.mat`.
3. **Run the notebook:**
   ```bash
   jupyter notebook "Simple Neural Network for Recognizing Farsi Handwritten Digits.ipynb"
   ```

---

## Author

**Ehsan Paydar** — AI & Robotics Engineer · Founder of [EPSOFT](https://epsoft.ir/about)
