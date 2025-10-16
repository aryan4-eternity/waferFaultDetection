#waferFaultDetection

## 🧠 Overview

In semiconductor manufacturing, wafers are monitored by sensors that measure physical and chemical parameters during production.  
Even minor deviations can lead to defects. This project aims to build a model that can flag **faulty wafers** before they proceed further.

---

## 🎯 Objectives

- Classify wafers into **faulty (1)** or **non-faulty (0)**  
- Deal robustly with missing / noisy sensor data  
- Provide a pipeline to train, evaluate, and deploy a prediction model  

---

## 📊 Dataset

The repository expects data in CSV format with columns such as:

- **Wafer ID** (or sample index)  
- Sensor features (Sensor1, Sensor2, …, SensorN)  
- **Label** (0 or 1)  

Example:

| Wafer_ID | Sensor1 | Sensor2 | … | SensorN | Label |
|----------|---------|---------|---|---------|-------|
| W1       | 0.54    | 1.23    | … | 0.76    | 0     |
| W2       | 0.22    | 1.01    | … | 0.88    | 1     |

Place training data under `data/train.csv` and test/unseen data under `data/test.csv`.

---

## 🧼 Preprocessing & Feature Engineering

Steps typically include:

1. Loading CSV data via `pandas`  
2. Handling missing values (mean/median imputing or dropping)  
3. Removing constant or duplicate columns  
4. Feature scaling (e.g. `StandardScaler`)  
5. Splitting into training & validation sets  

These steps should happen within `src/train_model.py` (or `utils.py`) prior to passing data to models.

---

## 🤖 Model Training

The `train_model.py` should:

- Load & preprocess the data  
- Train multiple candidate models (e.g. Random Forest, SVM, XGBoost)  
- Evaluate them using metrics (accuracy, precision, recall, F1)  
- Save the best model to disk (e.g. with `joblib` or `pickle`)

Example usage:

```bash
python src/train_model.py --data_path data/train.csv --model_out models/best_model.pkl
