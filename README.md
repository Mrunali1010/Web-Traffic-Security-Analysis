🛡️ Cybersecurity Web Traffic Threat Analysis
📌 Project Overview

This project analyzes suspicious web traffic data collected from AWS CloudWatch logs.
The goal is to identify abnormal or potentially malicious web interactions using data analysis and simple machine learning techniques.

The project follows a complete data workflow:

Raw log data → cleaning → exploration → suspicious behavior detection → insights

It is designed as a beginner-friendly cybersecurity + data analysis project.

🎯 Objectives

Understand suspicious web traffic patterns
Analyze traffic volume and behavior
Identify abnormal sessions using rules and ML
Generate security insights from web interaction logs
Build an end-to-end analysis pipeline in Jupyter Notebook

📂 Project Structure
web-traffic-security-analysis/

├── data/
│   ├── raw/
│   │   └── CloudWatch_Traffic_Web_Attack.csv
│   │
│   └── processed/
│       └── cleaned_web_traffic.csv

├── notebooks/
│   ├── 01_data_overview.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_analysis.ipynb
│   └── 04_attack_insights.ipynb

├── dashboard/
│   └── Cyber_Threat_Dashboard.pbix
     |
     └── Screenshots/
          └── 01.png
          └── 02.png
          └── 03.png
          └── cyber threat dashboard.png
          └── overview.png
     
├── reports/
│   └── Cyber-Threat-Intelligence-Report.pdf

└── README.md


Dataset Description

The dataset contains web traffic records flagged as suspicious by security monitoring rules.
Each record represents one web interaction and includes:

Incoming and outgoing traffic size
Session timestamps
Source country
Protocol and port
Detection rule references
The data simulates suspicious or abnormal web behavior.

⚙️ Tools & Libraries Used

Python
Jupyter Notebook
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn (Isolation Forest)

🔍 Analysis Steps

✅ Data Overview

Loaded raw AWS web traffic logs
Understood structure and fields

✅ Data Cleaning

Removed duplicates
Converted timestamps
Standardized fields
Saved processed dataset

✅ Exploratory Analysis

Traffic distributions (log scale)
Country-wise traffic patterns
Protocol and port usage
Time-based traffic spikes
Outlier detection using boxplots

✅ Attack & Anomaly Insights

Created session duration feature
Created total traffic feature
Rule-based suspicious detection
ML-based anomaly detection (Isolation Forest)
Combined suspicious labeling

🚨 Key Findings

Most sessions are short and low-traffic (normal behavior)
A small number of sessions show very high traffic or duration
Traffic spikes occur in short time windows
Some geographic regions generate repeated high-volume requests
ML anomaly detection helps identify unusual traffic automatically

🧠 Detection Methods Used

Rule-Based Detection
Simple thresholds based on:
Session duration
Total traffic
Machine Learning Detection
Isolation Forest used to detect abnormal patterns without manual labels.

📊 Outputs

Cleaned dataset
Visual traffic analysis
Suspicious session flags
Anomaly detection model output
Security insight conclusions

📊 Power BI Interactive Dashboard

This project includes an interactive Power BI dashboard built on the processed web traffic data
to visually analyze cybersecurity threats and suspicious web behavior.

The dashboard enables:
- Country-wise traffic analysis
- Suspicious vs Normal traffic comparison
- Time-based traffic trend analysis
- Identification of high-risk sources
- Interactive filtering and drill-down exploration

▶️ How to View the Power BI Dashboard

Due to Power BI Service access limitations, the interactive dashboard is provided as a `.pbix` file.

Steps to explore:
1. Download `Cyber_Threat_Dashboard.pbix` from the dashboard folder
2. Open it using Power BI Desktop
3. Use slicers, filters, and drill-down icons to explore the data interactively

Screenshots are included for quick visual reference.
