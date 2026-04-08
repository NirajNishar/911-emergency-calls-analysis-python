# 📊 911 Emergency Calls Data Analysis (Python)

## 📌 Overview

This project performs an in-depth **Exploratory Data Analysis (EDA)** on 911 emergency call data using Python.

The goal is to uncover **patterns, trends, and operational insights** from emergency calls based on:
- Time (hour, day, month)
- Emergency type (EMS, Traffic, Fire)
- Call volume distribution

This project focuses on **real-world analytical thinking**, not just code.

---

## 🎯 Objectives

- Understand the distribution of emergency call types  
- Identify peak hours for emergency calls  
- Analyze weekday vs weekend patterns  
- Discover monthly trends in call volume  
- Generate insights useful for **resource planning & staffing**

---

## 🧰 Tools & Technologies

- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

---

## 📂 Project Structure

```text
911-emergency-calls-analysis-python/
├── data/
│   └── 911.csv
├── images/
│   └── charts/
│       ├── calls_by_day_of_week.png
│       ├── calls_by_hour.png
│       ├── calls_by_reason.png
│       ├── heatmap_dow_hour.png
│       └── monthly_trend.png
├── notebooks/
│   └── 911 Emergency Calls Data Analysis.ipynb
└── README.md
````

---

## 📊 Key Visualizations & Insights

### 🚨 Calls by Emergency Type

![Calls by Reason](images/charts/calls_by_reason.png)

* EMS (medical emergencies) has the highest call volume
* Traffic incidents are the second most common
* Fire-related calls are relatively lower

---

### 📅 Calls by Day of Week

![Calls by Day](images/charts/calls_by_day_of_week.png)

* Call volume is fairly consistent across weekdays
* Slight variation exists but no extreme spikes
* Helps in planning **weekly staffing distribution**

---

### ⏰ Calls by Hour of Day

![Calls by Hour](images/charts/calls_by_hour.png)

* Calls increase during daytime hours
* Peak activity occurs during working hours
* Late night hours show reduced activity

---

### 🔥 Heatmap (Day vs Hour)

![Heatmap](images/charts/heatmap_dow_hour.png)

* Combines weekday and hourly patterns
* Clearly highlights **peak demand windows**
* Useful for **shift scheduling and resource allocation**

---

### 📈 Monthly Trend

![Monthly Trend](images/charts/monthly_trend.png)

* Call volume varies across months
* Some months show noticeable increases
* Indicates potential **seasonal patterns**

---

## 🔍 Key Insights

* EMS dominates emergency calls → **medical response is critical**
* Peak demand occurs during **daytime hours**
* Traffic-related calls are higher during weekdays
* Emergency demand is **not uniform across time**
* Data-driven insights can improve **dispatch efficiency**

---

## ▶️ How to Run This Project

1. Clone the repository:

   ```bash
   git clone https://github.com/NirajNishar/911-emergency-calls-analysis-python.git
   ```

2. Navigate to the project folder:

   ```bash
   cd 911-emergency-calls-analysis-python
   ```

3. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open:

   ```
   notebooks/911 Emergency Calls Data Analysis.ipynb
   ```

5. Run all cells

---

## ⚙️ Installation

Install required libraries:

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

---

## 🧠 Conclusion

This project demonstrates how raw emergency call data can be transformed into meaningful insights using Python.

It highlights:

* When emergencies happen
* What type of emergencies dominate
* How data can support better decision-making

---

## 👤 Author

**Niraj Nishar**
