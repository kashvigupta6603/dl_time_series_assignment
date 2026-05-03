# 📊 UCS761 Sequence Modeling Assignment

## 👤 Student Details

* **Roll Number:** 102303768

---

## ⚙️ Personalized Parameters

The following parameters were computed using the roll number:

* **window_size = 8**
* **prediction_horizon = 3**
* **hidden_size = 14**

---

## 📂 Dataset Used

* Electricity Consumption Dataset (as provided in lab)
* Additional dataset used for experimentation (time-series based)

---

## 🔄 Data Preprocessing

* Selected a single time-series column
* Normalized data using mean and standard deviation
* Converted raw sequence into supervised learning format using sliding window technique

### Windowing Logic:

* Input: Past `window_size` values
* Output: Next `prediction_horizon` values

---

## 🧠 Models Implemented

### 1. MLP (Baseline)

* Fully connected neural network
* No sequence awareness
* Treats input as independent features

### 2. Custom RNN (From Scratch)

* Implemented manually (without using `nn.RNN`)
* Uses hidden state to carry sequential information
* Processes data step-by-step

### 3. LSTM (Prebuilt)

* Handles long-term dependencies using gating mechanisms

### 4. Transformer (Prebuilt)

* Uses attention mechanism
* Captures global dependencies across sequence

---

## 📊 Evaluation Metrics

The following metrics were used:

* Mean Squared Error (MSE)
* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)

---

## 📈 Model Performance

| Model       | RMSE  |
| ----------- | ----- |
| MLP         | 0.678 |
| RNN         | 0.673 |
| LSTM        | 0.842 |
| Transformer | 0.531 |

---

## 🔍 Observations

* **MLP** performs poorly due to lack of temporal understanding
* **RNN** shows slight improvement but struggles with complex patterns
* **LSTM** underperforms due to higher complexity and limited data
* **Transformer** achieves best performance by capturing global dependencies

---

## 🧪 Ablation Study (Window Size Impact)

| Window Size | RMSE |
| ----------- | ---- |
| 4           | 1.01 |
| 8           | 0.99 |
| 16          | 0.80 |

### Key Insight:

* Smaller window → insufficient context
* Larger window → better performance due to more historical information
* Increasing window size improves results but increases model complexity

---

## 📉 Model Limitations

* Difficulty in capturing sudden spikes in data
* Predictions tend to be smoother than actual values
* Performance depends heavily on window size and data characteristics

---

## 🧠 Conclusion

This project demonstrates how sequence models utilize past information for forecasting.
It highlights the importance of temporal context, model selection, and architectural differences in time-series prediction.

---
