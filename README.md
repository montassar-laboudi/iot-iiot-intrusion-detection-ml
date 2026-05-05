# IoT/IIoT Intrusion Detection System using Machine Learning

This repository contains a machine learning-based **Intrusion Detection System (IDS)** for detecting and classifying cyber-attacks in **IoT** and **Industrial IoT (IIoT)** networks.

The project uses the **Edge-IIoT-2022 cybersecurity dataset** and compares several machine learning and deep learning models, including **Random Forest**, **Gaussian Naive Bayes**, **XGBoost**, **LSTM**, and **CNN Conv1D**.

## Project Context

This project was developed as a **2nd End-of-Year Project (PFA)** during the academic year **2023/2024**.

- Institution: National Engineering School of Tunis (ENIT)
- University: University of Tunis El Manar
- Department: Information and Communication Technologies
- Program: 2nd Year Telecommunications
- Supervisor: Mr. ESCHEIKH Mohamed

## Authors

- Montassar Laboudi
- Mohamed Omar Ben Makhlouf

> This repository is a personal portfolio version of a collaborative academic project developed in 2024.  
> The original implementation was pushed to GitHub by Mohamed Omar Ben Makhlouf.  
> This version keeps proper attribution and preserves the original MIT license.

## Project Objective

The main objective of this project is to improve security in IoT and IIoT networks by building a **multiclass Intrusion Detection System** capable of identifying and classifying different types of network attacks.

The project combines:

- IoT and IIoT cybersecurity concepts
- Attack and vulnerability analysis
- Exploratory Data Analysis
- Data preprocessing
- Machine learning model training
- Deep learning model training
- Performance comparison between several IDS models

## Project Overview

The work is divided into two main parts.

### 1. IoT/IIoT Security Study

The first part introduces the cybersecurity context of IoT and IIoT networks, including:

- IoT and IIoT architectures
- Security goals: confidentiality, integrity, and availability
- Vulnerabilities in IoT/IIoT systems
- Common cyber-attacks targeting connected devices and industrial networks
- Intrusion Detection Systems as a security solution
- Related work on machine learning-based IDS

### 2. Machine Learning-based IDS Implementation

The second part focuses on building and evaluating an IDS using the Edge-IIoT-2022 dataset.

The workflow includes:

- Dataset exploration
- Attack distribution analysis
- Data cleaning
- Duplicate removal
- Class imbalance handling using oversampling
- Feature filtering
- Feature normalization
- Stratified train/validation/test split
- Training multiple ML/DL models
- Comparing models using several evaluation metrics

## Dataset

The dataset used in this project is the **Edge-IIoT-2022 Cyber Security Dataset**.

Dataset link:

```text
https://www.kaggle.com/datasets/mohamedamineferrag/edgeiiotset-cyber-security-dataset-of-iot-iiot
```

The dataset contains network traffic data from IoT and IIoT environments and includes normal traffic as well as multiple cyber-attack categories.

## Attack Categories

The dataset includes attacks grouped into several families.

### Denial-of-Service and Distributed Denial-of-Service Attacks

These attacks attempt to make a service unavailable by overwhelming the target system with traffic or requests.

Examples:

- DDoS_UDP
- DDoS_ICMP
- DDoS_TCP
- DDoS_HTTP

### Information Gathering Attacks

These attacks aim to collect information about the target network, devices, services, or vulnerabilities.

Examples:

- Port Scanning
- Fingerprinting
- Vulnerability Scanner

### Man-in-the-Middle Attacks

These attacks intercept or manipulate communication between two parties.

Example:

- MITM

### Injection Attacks

These attacks exploit input validation weaknesses in systems or applications.

Examples:

- SQL Injection
- XSS
- Uploading attacks

### Malware Attacks

These attacks involve malicious software or unauthorized access mechanisms.

Examples:

- Backdoor
- Password attacks
- Ransomware

## Attack Labels

The project works with the following attack labels:

```text
DDoS_UDP
DDoS_ICMP
SQL_injection
DDoS_TCP
Vulnerability_scanner
Password
DDoS_HTTP
Uploading
Backdoor
Port_Scanning
XSS
Ransomware
Fingerprinting
MITM
```

## Notebooks

### Exploratory Data Analysis

```text
notebooks/intrusion-detection-eda.ipynb
```

This notebook focuses on understanding the dataset and analyzing the different attack types.

It includes:

- Dataset loading
- Basic statistics
- Attack distribution analysis
- Data visualization
- Identification of class imbalance
- Understanding the structure of IoT/IIoT traffic data

### Model Training and Evaluation

```text
notebooks/intrusion-detection-models.ipynb
```

This notebook includes:

- Data preprocessing
- Feature preparation
- Model training
- Model evaluation
- Comparison between algorithms

## Data Preprocessing

The preprocessing phase includes several important steps.

### Missing Values

The dataset was checked for missing values.

### Duplicate Removal

Duplicated rows were removed to avoid bias and reduce the risk of overfitting.

### Dataset Shuffling

The dataset was shuffled to reduce ordering bias before training.

### Class Imbalance Handling

Some attack classes were underrepresented, such as:

- Port Scanning
- XSS
- Ransomware
- Fingerprinting
- MITM

Oversampling was applied to increase the representation of minority classes and improve the fairness of model training.

### Feature Selection

Features with only one unique value were removed because they do not provide useful information for classification.

Examples of removed features include:

```text
icmp.unused
http.tls_port
dns.qry.type
dns.retransmit_request_in
mqtt.msg_decoded_as
mbtcp.len
mbtcp.trans_id
mbtcp.unit_id
```

### Normalization

Min-Max normalization was applied to scale the features and avoid bias caused by different value ranges.

### Stratified Splitting

The dataset was split into training, validation, and test sets while preserving the proportional distribution of attack classes.

## Models Implemented

The project compares both machine learning and deep learning approaches.

### Gaussian Naive Bayes

GaussianNB was used as a simple and fast baseline model.

It is computationally efficient and useful for quick comparisons, although it is less powerful than ensemble and deep learning models.

### Random Forest

Random Forest is an ensemble learning model based on multiple decision trees.

It helps reduce overfitting and provides strong performance on tabular data.

### XGBoost

XGBoost is a gradient boosting algorithm that builds trees sequentially.

Each new tree corrects the errors of previous trees, making XGBoost highly effective for structured datasets.

### LSTM

LSTM is a recurrent neural network architecture designed to capture temporal dependencies in sequential data.

It was used to test the ability of recurrent deep learning models to detect attacks in IoT/IIoT traffic.

### CNN Conv1D

The CNN model uses one-dimensional convolutional layers to extract local patterns from structured network traffic features.

It achieved the best overall performance in this project.

## CNN Conv1D Architecture

The CNN model includes:

- Input layer
- Conv1D layer with 32 filters
- MaxPooling1D
- Conv1D layer with 64 filters
- MaxPooling1D
- Conv1D layer with 128 filters
- MaxPooling1D
- Flatten layer
- Dense layer with 64 units
- Dense layer with 32 units
- Output layer with softmax activation

## LSTM Architecture

The LSTM model includes:

- Input layer
- LSTM layer with 256 units
- LSTM layer with 128 units
- Dense output layer
- Softmax activation for multiclass classification

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Error rate
- Recall
- Precision
- F1-score
- Training time

## Why Recall Matters

Recall is especially important in intrusion detection systems.

A false negative means that a real attack was not detected. In cybersecurity, missing a real intrusion can lead to serious consequences such as unauthorized access, service disruption, data leakage, or system compromise.

For this reason, a strong IDS should maximize recall while maintaining good precision and overall accuracy.

## Results

| Algorithm | Accuracy | Error | Recall | Precision | F1-score | Training Time |
|---|---:|---:|---:|---:|---:|---:|
| Random Forest | 93.5% | 6.4% | 93.5% | 95.7% | 93.6% | 9 min |
| GaussianNB | 90.0% | 10.0% | 90.0% | 90.5% | 89.0% | < 1 min |
| XGBoost | 93.4% | 6.6% | 93.6% | 95.6% | 94.5% | 5 min |
| LSTM | 93.9% | 6.0% | 93.9% | 93.6% | 92.9% | 56 min |
| CNN Conv1D | 94.9% | 5.1% | 94.9% | 95.4% | 94.6% | 11 min |

## Model Comparison

### GaussianNB

GaussianNB achieved acceptable results and had the shortest training time, making it useful when computational resources are limited.

However, its simplicity made it less competitive compared with the other models.

### Random Forest

Random Forest achieved strong performance with a good balance between accuracy and training time.

It performed well due to the robustness of ensemble decision trees.

### XGBoost

XGBoost achieved strong performance and a high F1-score.

It showed the effectiveness of boosting methods for intrusion detection on structured data.

### LSTM

The LSTM model achieved competitive results but required the longest training time.

Its ability to capture temporal dependencies is useful, but it requires more computational resources.

### CNN Conv1D

CNN Conv1D achieved the best overall performance.

It reached:

- Accuracy: 94.9%
- Recall: 94.9%
- Precision: 95.4%
- F1-score: 94.6%
- Training time: 11 minutes

This makes it the best-performing model in this project.

## Best Model

The best model in this project is **CNN Conv1D**.

It achieved the highest accuracy, recall, and F1-score while maintaining a reasonable training time.

This result shows that convolutional models can effectively extract relevant patterns from IoT/IIoT network traffic data.

## Repository Structure

```text
iot-iiot-intrusion-detection-ml/
├── README.md
├── LICENSE
├── requirements.txt
├── notebooks/
│   ├── intrusion-detection-eda.ipynb
│   └── intrusion-detection-models.ipynb
└── docs/
    └── PFA2_Final.pdf
```

## Installation

Clone the repository:

```bash
git clone https://github.com/montassar-laboudi/iot-iiot-intrusion-detection-ml
cd iot-iiot-intrusion-detection-ml
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Requirements

The project uses Python and Jupyter Notebook.

Recommended libraries:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
xgboost
tensorflow
keras
jupyter
```

## Dataset Setup

The dataset is not included in this repository because of its size.

Download it from Kaggle:

```text
https://www.kaggle.com/datasets/mohamedamineferrag/edgeiiotset-cyber-security-dataset-of-iot-iiot
```

Then place it in a local folder such as:

```text
data/
└── Edge-IIoTset/
```

## How to Run

Open Jupyter Notebook or JupyterLab:

```bash
jupyter notebook
```

Then run the notebooks in this order:

```text
1. notebooks/intrusion-detection-eda.ipynb
2. notebooks/intrusion-detection-models.ipynb
```

## Academic Report

The full academic report is available for download here:

[Download the PFA2 Final Report](docs/PFA2_Final.pdf)

The report includes:

- IoT and IIoT background
- Network security concepts
- IoT/IIoT vulnerabilities
- Attack categories
- IDS concepts
- Related work
- Dataset selection
- Preprocessing methodology
- Model implementation
- Results and discussion
- Future work

## Future Work

Possible future improvements include:

- Building a real-time IDS dashboard
- Testing the system on live IoT/IIoT network traffic
- Developing industry-specific intrusion detection models
- Deploying the IDS in edge or cloud environments
- Exploring federated learning for privacy-preserving IDS
- Improving deep learning architectures for better efficiency

## License

This project is licensed under the MIT License.

Original license copyright:

```text
Copyright (c) 2024 Mohamed Omar Ben Makhlouf
```

The original license is preserved to respect the initial repository and attribution.

## Acknowledgement

This project was completed as part of the 2nd End-of-Year Project at the National Engineering School of Tunis.

Special thanks to our supervisor, Mr. ESCHEIKH Mohamed, for his guidance and support.