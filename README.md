# Power System Load Type Prediction

## Project Overview
This project focuses on predicting the **Load Type** of a power system using historical energy consumption and environmental data. The `Load_Type` can be categorized into:

- **Light_Load**
- **Medium_Load**
- **Maximum_Load**

The goal is to build a **machine learning classification model** capable of accurately predicting the load type, which can help in **energy management, forecasting, and optimization**.

---

## Dataset
The dataset contains the following features:

| Feature | Description | Type |
|---------|-------------|------|
| Date_Time | Timestamp of observation | Datetime |
| Usage_kWh | Energy consumption in kilowatt-hour | Continuous |
| Lagging Current | Reactive power lagging | Continuous (kVarh) |
| Leading Current | Reactive power leading | Continuous (kVarh) |
| CO2(tCO2) | CO2 emission | Continuous |
| NSM | Number of seconds from midnight | Continuous |
| Load_Type | Target variable: Light, Medium, Maximum | Categorical |

**Source:** Provided as `load_data.csv`.

---

## Project Structure
```
PowerSystemLoadPrediction/
│
├── load_data.csv # Dataset
├── notebook.ipynb # Jupyter notebook with EDA, preprocessing, modeling
├── README.md # Project description (this file)
```

---

## Methodology

### 1. Data Exploration (EDA)
- Visualized **Load_Type distribution** using count plots.
- Checked **feature distributions** using boxplots.
- Studied **feature correlations** with a heatmap.
- Performed **time-series analysis** for `Usage_kWh` and `CO2` trends over time.
- Plotted **separate trends** for each Load_Type to understand patterns.

### 2. Feature Engineering & Preprocessing
- Converted `Date_Time` to datetime format and extracted the **month**.
- Split the dataset so that the **last month is used as the test set**.
- Handled missing values using **mean imputation**.
- Scaled features using **StandardScaler** for model training.

### 3. Model Training
- **Logistic Regression** as a baseline model.
- **Random Forest Classifier** for higher accuracy and interpretability.

### 4. Model Evaluation
- Evaluated models using:
  - **Accuracy**
  - **Precision, Recall, F1-score**
  - **Confusion Matrix**
- Random Forest feature importance visualized to interpret key features affecting predictions.

---

## Key Findings

- `Usage_kWh` and `CO2(tCO2)` are strongly correlated with Load_Type.
- Random Forest outperformed Logistic Regression in accuracy and overall metrics.
- Feature importance revealed which variables have the most impact on load prediction:
  - Example: `Usage_kWh` and `Lagging Current` were most important.

---

## Visualizations

- **Load Type Distribution**
- **Boxplots of Usage and CO2 by Load Type**
- **Correlation Heatmap**
- **Time Series Plots for Usage and CO2**
- **Separate Trends for Each Load Type**
- **Confusion Matrix**
- **Feature Importance Bar Chart**

---

## How to Run

1. Clone the repository:
```bash
git clone <repository_url>
```

2. Install required packages:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open the Jupyter notebook:
```bash
jupyter notebook notebook.ipynb
```

4. Execute all cells sequentially to reproduce the analysis, visualizations, and model training.