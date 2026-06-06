# 🚗 AI Powered Vehicle Predictive Maintenance using Databricks, PySpark & Machine Learning

## 📌 Project Overview

Predictive maintenance is one of the most important applications of Machine Learning in the automotive industry. Instead of waiting for a vehicle component to fail, predictive maintenance systems analyze telemetry sensor data and identify potential failures before they occur.

This project develops an end-to-end predictive maintenance solution using Databricks, PySpark, Spark SQL, and Machine Learning. The model analyzes vehicle telemetry data including engine temperature, oil pressure, RPM, battery health, vehicle speed, and other sensor readings to predict imminent vehicle failures.

The project follows a complete machine learning lifecycle including data ingestion, exploratory data analysis (EDA), feature engineering, model training, evaluation, and prediction generation.

---

# 🎯 Business Problem

Vehicle failures can lead to:

* Increased maintenance costs
* Unexpected downtime
* Reduced vehicle reliability
* Safety concerns
* Customer dissatisfaction

Traditional maintenance schedules are often based on fixed intervals and may not accurately reflect the actual condition of a vehicle.

Using predictive maintenance techniques, organizations can:

* Detect failures before they occur
* Reduce maintenance costs
* Improve fleet utilization
* Increase vehicle reliability
* Improve operational efficiency

---

# 🎯 Project Objective

Build a machine learning classification model capable of predicting whether a vehicle is likely to experience an engine failure based on telemetry sensor data.

Target Variable:

```text
engine_failure_imminent
```

Classification Labels:

```text
0 → No Failure Expected

1 → Failure Expected
```

---

# 🏭 Industry Use Cases

This project is applicable to:

* Automotive Manufacturing
* Fleet Management Companies
* Logistics & Transportation
* Connected Vehicles
* Telematics Systems
* Smart Vehicle Monitoring Platforms
* Predictive Maintenance Systems

---

# 🛠️ Technology Stack

| Technology             | Purpose                                      |
| ---------------------- | -------------------------------------------- |
| Databricks             | Data Engineering & Machine Learning Platform |
| PySpark                | Data Processing & ML Pipeline                |
| Spark SQL              | Data Analysis & Reporting                    |
| Delta Tables           | Data Storage                                 |
| Python                 | Data Cleaning & Model Building               |
| Random Forest          | Classification Model                         |
| Gradient Boosted Trees | Classification Model                         |
| MLflow                 | Experiment Tracking                          |
| GitHub                 | Version Control                              |

---

# 📂 Dataset Information

The dataset contains vehicle telemetry sensor readings generated from automotive systems.

### Key Features

#### Vehicle Information

* vehicle_id
* brand
* model

#### Engine Sensors

* engine_temp_c
* engine_rpm
* oil_pressure_psi
* coolant_temp_c
* engine_load_percent
* throttle_pos_percent
* air_flow_rate_gps
* exhaust_gas_temp_c
* vibration_level
* engine_hours

#### Fuel Sensors

* fuel_level_percent
* fuel_consumption_lph

#### Battery Sensors

* battery_voltage_v
* battery_current_a
* battery_temp_c
* battery_charge_percent
* battery_health_percent

#### Vehicle Sensors

* vehicle_speed_kph
* odometer_reading

#### Environmental Sensors

* ambient_temp_c
* humidity_percent

---

# 📊 Project Architecture

```text
Vehicle Telemetry CSV
            │
            ▼
     Databricks Volume
            │
            ▼
     PySpark Ingestion
            │
            ▼
      Delta Table
            │
            ▼
       SQL EDA
            │
            ▼
   Data Cleaning
            │
            ▼
 Feature Engineering
            │
            ▼
 Machine Learning Models
            │
            ▼
 Random Forest / GBT
            │
            ▼
      Evaluation
            │
            ▼
   Prediction Table
            │
            ▼
 Dashboard & Reporting
```

---

# 🔄 Project Workflow

## Step 1: Data Ingestion

Vehicle telemetry data is uploaded to Databricks Volume and read using PySpark.

Tasks:

* Upload CSV file
* Read CSV into Spark DataFrame
* Validate schema
* Store data as Delta Table

---

## Step 2: Exploratory Data Analysis (SQL)

Spark SQL is used for business analysis.

Key analyses performed:

### Failure Distribution

Understanding the proportion of vehicles likely to fail.

### Brand-wise Failure Analysis

Identifying manufacturers with higher failure counts.

### Engine Temperature Analysis

Comparing engine temperature between failed and healthy vehicles.

### Oil Pressure Analysis

Analyzing pressure behavior during failures.

### Battery Health Analysis

Understanding battery degradation impact.

---

## Step 3: Data Cleaning

Tasks:

* Remove null values
* Remove duplicate records
* Verify data types
* Validate sensor ranges

---

## Step 4: Feature Engineering

Selected features:

* Engine temperature
* Engine RPM
* Oil pressure
* Coolant temperature
* Fuel level
* Battery health
* Vehicle speed
* Engine load
* Environmental conditions

Categorical features are encoded using StringIndexer.

---

## Step 5: Machine Learning Model Training

### Random Forest Classifier

Advantages:

* Handles nonlinear relationships
* Robust against overfitting
* Easy feature importance interpretation

### Gradient Boosted Tree Classifier

Advantages:

* Higher predictive accuracy
* Captures complex patterns
* Strong classification performance

---

# 📈 Evaluation Metrics

The models are evaluated using:

### Accuracy

Measures overall prediction correctness.

### F1 Score

Balances precision and recall.

### Area Under ROC Curve (AUC)

Measures model discrimination capability.

### Confusion Matrix

Shows:

* True Positives
* True Negatives
* False Positives
* False Negatives

---

# 📊 Visualizations

The following visualizations are created in Databricks.

### Failure Distribution

X-Axis:

```text
engine_failure_imminent
```

Y-Axis:

```text
COUNT(*)
```

---

### Brand-wise Failure Analysis

X-Axis:

```text
brand
```

Y-Axis:

```text
SUM(engine_failure_imminent)
```

---

### Engine Temperature Analysis

X-Axis:

```text
engine_failure_imminent
```

Y-Axis:

```text
AVG(engine_temp_c)
```

---

### Oil Pressure Analysis

X-Axis:

```text
engine_failure_imminent
```

Y-Axis:

```text
AVG(oil_pressure_psi)
```

---

### Prediction Distribution

X-Axis:

```text
prediction
```

Y-Axis:

```text
COUNT(*)
```

---

# 📁 Repository Structure

```text
vehicle-predictive-maintenance-databricks/

│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── 01_data_ingestion.py
│   ├── 02_sql_eda.sql
│   ├── 03_data_cleaning.py
│   ├── 04_feature_engineering.py
│   ├── 05_model_training.py
│   ├── 06_model_evaluation.py
│   └── 07_predictions.py
│
├── results/
│   ├── metrics.csv
│   └── prediction_sample.csv
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 🚀 Future Improvements

* Real-time streaming using Kafka
* Model deployment using REST APIs
* Power BI integration
* Hyperparameter tuning
* XGBoost implementation
* MLflow Model Registry
* Predictive maintenance alerts

---

# 💡 Key Learnings

* Distributed data processing using PySpark
* Spark SQL analytics
* Databricks workflow management
* Feature engineering for telemetry data
* Classification model development
* Predictive maintenance use cases
* Automotive analytics

---


