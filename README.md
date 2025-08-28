# AQI-Prediction-LSTM-GRU-CNN

I experimented with predicting **Dhaka’s hourly AQI (2016–2022)** using three deep learning models: **LSTM, GRU, and 1D-CNN**.  
All work was done in a **Kaggle Notebook** (so no manual `pip install` on my PC).

---

## Steps I followed

- **Data collection**
  - Loaded yearly CSV files (2016–2022) from Kaggle dataset.
  - Concatenated them into one dataframe.

- **Cleaning & preprocessing**
  - Parsed `datetime`, ensured unique & sorted timestamps.
  - Kept only valid rows (`qc_name = "Valid"`, `conc_unit` = µg/m³).
  - Converted AQI-related fields (`nowcast_conc`, `raw_conc`, `aqi`) to numeric.
  - Forward-filled `aqi_category` and dropped missing values.
  - Removed unnecessary columns (`qc_name`, `conc_unit`).
  - Set `datetime` as index.

- **Exploratory checks**
  - Verified missing values.
  - Counted unique AQI categories and their distributions.
  - Plotted basic graphs for quick insights.

- **Feature preparation**
  - Selected features: `hour`, `nowcast_conc`, `raw_conc`, `aqi`.
  - Removed invalid values (negatives, placeholders).
  - Handled outliers using **IQR method**.
  - Applied **MinMaxScaler**.
  - Created **24-hour sliding sequences** (past 24 hrs → next AQI).

- **Train/Test split**
  - 80% training, 20% testing (time-ordered, no shuffling).

- **Models I trained**
  - **LSTM** → Sequential time series learning.  
  - **GRU** → Lighter, faster alternative to LSTM.  
  - **CNN (1D)** → For comparison on sequence data.

- **Training setup**
  - Loss: **MSE**
  - Optimizer: **Adam (lr=1e-3)**
  - Batch size: **64**
  - Epochs: **30**
  - Callbacks:  
    - `EarlyStopping(patience=5, restore_best_weights=True)`  
    - `ReduceLROnPlateau(patience=3)`

- **Evaluation**
  - Made predictions on the test set.
  - Inverse-scaled AQI values.
  - Mapped predictions to AQI categories.
  - Plotted comparisons: actual vs predicted, metric curves, category distribution, scatter plots.

---

## How I ran it

- I did everything in **Kaggle Notebook**.  
- You can open the `.ipynb` file, attach the dataset, and just run all cells.  
- No need to install anything locally.

---

## Dataset source

👉 [Dhaka Bangladesh Hourly Air Quality (2016–2022) – Kaggle](https://www.kaggle.com/datasets/shawkatsujon/dhaka-bangladesh-hourly-air-quality-20162022?fbclid=IwY2xjawMdeLBleHRuA2FlbQIxMABicmlkETFqdkRVSVJ4em5LUXg1NFh3AR5UWK47_1d-9S0dynGcDYGQCtMl65xUvJn_wbWxjgJ3UJ-pD1L0qCmOk0lokg_aem_Z3-IZ4njtwiA42AFHi9a2g)

---

## Files included

- `aqi-prediction-lstm-gru-cnn.ipynb` → main notebook  
- `data/` → all AQI dataset files
