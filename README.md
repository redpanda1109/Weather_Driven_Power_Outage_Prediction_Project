# 📊 Probability Power Outage Project (2026)

## 📁 Project Structure

## 📂 Folder Details

### 🔹 data/
Contains **processed CSV files** generated from Python scripts.  
These datasets are cleaned and used for analysis and modeling.

---

### 🔹 plots_matlab/
Contains all **visualizations generated using MATLAB scripts**.

- Files starting with **`PRED`**:
  - Represent the **final result dashboard for each state**
  - Generated using:
    ```matlab
    predict_outage.m
    ```

- Other files:
  - Generated using:
    ```matlab
    markov_analysis.m
    ```
  - Includes intermediate analysis and Markov model visualizations

---

### 🔹 power_outage_project/
Contains **all source code**:
- Python scripts (data preprocessing and optional modeling)
- MATLAB scripts (analysis and prediction)

---

### 🔹 plots/
Contains **HTML heatmaps** for visualization.

---

### 🔹 models and results/
Contains outputs generated from **optional Python scripts**
---

## 📈 Dashboard Explanation

For detailed explanation of all graphs:

👉 Refer to **"About Dashboard Graphs"** document available on OneDrive

---

## ⚙️ How to Run Predictions

Run the following command in MATLAB terminal:
predict_outage('Haryana', '2026-04-18')
