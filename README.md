# NETWORK-INTRUSION-DETECTION
A machine learning model that detects whether a network connection is:NORMAL/INTRUSION(OR ATTACK)
Network Intrusion Detection System (NIDS)

Overview

This project presents a machine learning-based Network Intrusion Detection System designed to classify network traffic as either normal or malicious. The objective is to enhance cybersecurity by identifying potential threats within network data using supervised learning techniques.

The system is trained on benchmark intrusion detection data and evaluates multiple classification models to determine the most effective approach for detecting various types of cyber attacks.


Dataset

The model is trained and evaluated using the NSL-KDD dataset, a refined version of the KDD Cup 1999 dataset that addresses redundancy and imbalance issues present in the original data.

Dataset access:
https://www.kaggle.com/datasets/sampadab17/network-intrusion-detection

The dataset consists of 41 features representing different characteristics of network connections, including both categorical and numerical attributes, along with labeled classes indicating normal or attack behavior.

Methodology

The project follows a structured machine learning pipeline beginning with data preprocessing, where categorical features are encoded and the dataset is prepared for training. Exploratory data analysis is performed to understand feature distributions and class imbalance.

Multiple classification algorithms are implemented, including Logistic Regression, Decision Tree, and Random Forest, to compare performance. The dataset is split into training and testing sets, and model performance is evaluated using standard metrics such as accuracy, precision, recall, and confusion matrix analysis.

Results

Among the implemented models, the Random Forest classifier demonstrates superior performance in accurately detecting network intrusions. The results highlight the effectiveness of ensemble learning techniques in cybersecurity applications.

(This section can be updated with actual evaluation metrics and visualizations.)
