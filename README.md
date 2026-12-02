
# AI-Based Intrusion Detection System (IDS)

## Project Overview
An AI-based Intrusion Detection System developed to classify network traffic and detect cyberattacks using machine learning.

The project involved building an isolated virtual cybersecurity lab, generating normal and malicious network traffic, preparing a network traffic dataset, training multiple machine learning models, and implementing a real-time IDS with a monitoring dashboard.

## Project Objectives
- Detect and classify normal and malicious network traffic.
- Identify DDoS and brute-force attacks.
- Apply machine learning to network intrusion detection.
- Compare multiple classification models.
- Implement and validate a real-time detection system.

## Lab Environment
An isolated host-only virtual network consisting of:
- Kali Linux – Attack machine
- Windows 10 – Normal traffic client
- Windows Server 2022 – Target server
- Ubuntu Server – IDS monitoring workstation

## Attack Scenarios
The dataset included six traffic classes:
- Normal
- ICMP Flood
- UDP Flood
- HTTP Slowloris
- SMB Brute Force
- SSH Brute Force

## Dataset Preparation
- Captured network traffic using Wireshark.
- Converted PCAP files into CSV using CICFlowMeter.
- Performed feature engineering and data preprocessing.
- Applied feature scaling and Principal Component Analysis (PCA).
- Prepared a dataset containing 180,505 network traffic samples.

## Machine Learning Models
Seven models were trained and evaluated:
- XGBoost
- Random Forest
- Decision Tree
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- LightGBM
- Logistic Regression

## Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve

XGBoost achieved the highest reported accuracy of 96.66% and was selected for the real-time IDS implementation.

## Real-Time IDS Implementation
A real-time Intrusion Detection System was developed using:
- Python
- Scapy
- Streamlit
- XGBoost
- StandardScaler
- Principal Component Analysis (PCA)

The system captures network packets, extracts traffic features, processes them through the trained machine learning pipeline, and displays detection results and alerts through a Streamlit dashboard.

## Technologies & Tools
- Python
- Scapy
- Wireshark
- CICFlowMeter
- Google Colab
- Pandas and NumPy
- Scikit-learn
- XGBoost and LightGBM
- Kali Linux
- Streamlit

## Project Validation
The real-time IDS was tested against normal traffic and multiple attack scenarios, including ICMP Flood, UDP Flood, Slowloris, SMB Brute Force, and SSH Brute Force.

The system successfully detected and classified the tested attack traffic and displayed alerts through the dashboard.

## My Contributions
- Designed the isolated virtual lab topology.
- Captured network traffic using Wireshark.
- Generated normal and malicious network traffic.
- Contributed to the traffic data labeling process.
- Contributed to project documentation and formatting.

## Project Type
Academic Group Project
