# 🚆 Smart Railway Resource Planning System

## 📌 Overview

The **Smart Railway Resource Planning System** is a data-driven application designed to help railway planners optimize the allocation of trains, coaches, and platforms using historical and operational data.

The system analyzes passenger demand patterns, predicts future demand, and provides actionable recommendations to improve resource utilization and passenger experience.

---

# 🎯 Problem Statement

Railway networks often face challenges such as:

* Overcrowded trains during peak hours
* Inefficient coach allocation
* Poor platform utilization
* Lack of data-driven scheduling decisions

These issues can lead to delays, passenger discomfort, and inefficient use of railway resources.

---

# 💡 Proposed Solution

This project provides a **smart planning dashboard** that:

1. Analyzes passenger demand patterns
2. Predicts passenger demand for upcoming travel times
3. Identifies overcrowded routes
4. Recommends optimal resource allocation (e.g., adding coaches)

The system enables railway planners to **make proactive and informed decisions**.

---

# 🚀 Features

### 📊 Data Visualization

* Passenger demand by route
* Passenger demand by time of day
* Platform utilization analysis

### 🤖 Demand Prediction

Uses a **Machine Learning model (Random Forest)** to predict passenger demand based on:

* Hour of travel
* Number of coaches
* Platform number
* Holiday indicator
* Seat capacity

### ⚙️ Resource Recommendation

The system suggests actions such as:

* Adding additional coaches
* Monitoring near-capacity trains
* Maintaining optimal capacity usage

### 📈 Interactive Dashboard

A **Streamlit web dashboard** allows users to:

* Explore railway demand patterns
* Predict passenger demand
* View recommended resource adjustments

---

# 🏗 System Architecture

```
Railway Dataset
      ↓
Data Processing
      ↓
Demand Prediction Model
      ↓
Recommendation Engine
      ↓
Interactive Dashboard
```

---

# 🧰 Tech Stack

**Programming Language**

* Python

**Libraries**

* Pandas
* NumPy
* Scikit-learn
* Plotly
* Streamlit
* Joblib

---

# 📂 Project Structure

```
railway-smart-planner/
│
├── data/
│   └── railway_data.csv
│
├── models/
│   └── demand_model.pkl
│
├── src/
│   ├── train_model.py
│   └── recommendation_engine.py
│
├── dashboard/
│   └── app.py
│
├── requirements.txt
└── README.md
```

---

# ▶️ How to Run the Project

## 1️⃣ Clone the repository

```
git clone https://github.com/vishishta2805/railway-smart-planner.git
cd railway-smart-planner
```

## 2️⃣ Create virtual environment

```
python3 -m venv venv
source venv/bin/activate
```

## 3️⃣ Install dependencies

```
pip install -r requirements.txt
```

## 4️⃣ Train the model

```
python src/train_model.py
```

## 5️⃣ Run the dashboard

```
streamlit run dashboard/app.py
```

The dashboard will open in your browser.

---

# 📊 Example Output

### Input

```
Hour: 18
Coaches: 15
Platform: 3
Holiday: 1
```

### Output

```
Predicted Passenger Count: 1100
Recommendation: Add 4 additional coaches
```

---

# 📈 Future Improvements

* Real-time railway data integration
* Route-specific demand forecasting
* Advanced time-series prediction models
* Platform optimization algorithms
* Integration with railway scheduling systems

---

# 👨‍💻 Authors

Developed as part of a **Smart Railway Resource Planning Hackathon Project**.

---

# 📜 License

This project is intended for educational and demonstration purposes.
