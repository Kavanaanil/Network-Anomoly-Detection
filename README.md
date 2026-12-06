# IoT Network Anomaly Detection Using Machine Learning

## Project Overview

The Internet of Things (IoT) ecosystem connects devices through sensors, software, and network infrastructure, enabling real-time communication and data exchange. However, the growing number of connected devices introduces security vulnerabilities and increases exposure to cyberattacks.

This project explores machine learning techniques to detect anomalous network traffic and distinguish between normal and malicious activities in IoT environments.

Multiple classification algorithms were implemented and evaluated to identify the most effective model for network intrusion and anomaly detection. The objective was to develop an accurate and scalable approach that can support proactive IoT network security.

## Objectives

- Analyze network traffic data to identify abnormal communication patterns.
- Convert raw PCAP network traffic into structured machine learning datasets.
- Perform data preprocessing, feature engineering, and feature selection.
- Train and evaluate multiple supervised machine learning algorithms.
- Compare model performance using accuracy, precision, recall, and F1-score.
- Identify the best-performing model for IoT network anomaly detection.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Machine Learning | Scikit-learn, XGBoost |
| Algorithms | Logistic Regression, Naive Bayes, Decision Tree, Random Forest, SVM, MLP, XGBoost |
| Network Analysis | Wireshark, CICFlowMeter |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Data Format | PCAP, CSV |

## Dataset

The project uses the **IoT Environment Dataset**, which contains network traffic captured from different IoT environments.

The original dataset consists of PCAP files containing network-level information, including:

- Source and destination IP addresses
- Packet lengths and byte sizes
- Network protocols
- Timestamps and packet intervals
- Network traffic characteristics

CICFlowMeter was used to extract more than 82 network traffic features and convert the PCAP files into structured CSV datasets.

The target variable was converted into a binary classification label:

- **Normal:** Legitimate network traffic.
- **Anomaly:** Malicious or suspicious network traffic.

**Dataset Sources:**

- Original Dataset: https://ocslab.hksecurity.net/Datasets/iot-environment-dataset
- Processed Dataset: [OneDrive - Transformed CSV Files](https://sjsu0-my.sharepoint.com/:f:/g/personal/eshita_gupta_sjsu_edu/EiHofOROEeBMtwQWZ2kyRNMBAC9X7zoHPp5WFgm1xpDTsg?e=y8Qtaa)
- Code Walkthrough: https://youtu.be/nMrNFKnjgoE

## Methodology

The project followed a structured machine learning pipeline, from raw network traffic processing to model evaluation.

### 1. Data Collection and Preprocessing

- Captured network traffic in PCAP format using Wireshark.
- Separated normal and malicious traffic for analysis.
- Extracted 82+ network traffic features using CICFlowMeter.
- Converted extracted network features into CSV format.
- Combined individual datasets into a unified dataset with binary classification labels.

### 2. Feature Engineering and Selection

To improve model performance and reduce unnecessary computational overhead:

- Removed low-impact features such as timestamps, IP addresses, ports, and UDP protocol data.
- Scaled numerical features.
- Analyzed outliers and feature distributions.
- Used correlation analysis to identify and remove highly correlated features.
- Applied the Shapiro-Wilk test to evaluate feature distributions. Approximately 45% of the features followed a normal distribution.

### 3. Model Development

The dataset was divided into three subsets:

| Dataset | Split |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

The following machine learning algorithms were trained and evaluated:

1. Naive Bayes
2. Logistic Regression
3. Support Vector Machine (SVM)
4. Decision Tree
5. Random Forest
6. Multi-Layer Perceptron (MLP)
7. XGBoost

Grid search was used for hyperparameter optimization where applicable.

### 4. Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC curves
- Precision-Recall curves
- True Positive Rate (TPR)
- False Positive Rate (FPR)

## Model Performance and Results

The following table summarizes the reported model performance.

| Algorithm | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Naive Bayes | 89.65% | 0.850 | 0.996 | 0.916 |
| Logistic Regression | 97.91% | 0.967 | 0.997 | 0.982 |
| SVM | 96.98% | 0.952 | 0.996 | 0.974 |
| Decision Tree | 99.73% | 0.997 | 0.998 | 0.998 |
| Random Forest | 99.79% | 0.998 | 0.998 | 0.998 |
| MLP | 91.97% | 0.998 | 0.859 | 0.924 |
| XGBoost | 99.80% | 0.998 | 0.998 | 0.998 |

### Key Findings

- **XGBoost** achieved the highest reported baseline accuracy of 99.80%.
- **Random Forest** achieved 99.79% accuracy with balanced precision, recall, and F1-score.
- **Decision Tree** achieved 99.73% accuracy.
- Logistic Regression achieved 97.91% accuracy following hyperparameter optimization.
- Naive Bayes and MLP demonstrated different precision-recall trade-offs.

Based on the reported experimental results, XGBoost was identified as the best-performing baseline model for IoT network anomaly detection.

## Conclusion

This project demonstrates how machine learning can be applied to network traffic analysis for identifying potential security threats in IoT environments.

By combining network traffic preprocessing, feature selection, and multiple classification algorithms, the study evaluated different approaches to distinguishing normal and malicious network behavior.

XGBoost achieved the highest reported accuracy of 99.80%, demonstrating strong classification performance on the evaluated dataset.

The findings highlight the potential of machine learning-based anomaly detection for improving IoT network security.

## Future Enhancements

Potential areas for further development include:

- Testing models against additional IoT network traffic datasets.
- Exploring advanced feature engineering techniques.
- Applying Bayesian optimization for hyperparameter tuning.
- Investigating lightweight models suitable for resource-constrained edge devices.
- Developing a real-time network anomaly detection pipeline.
- Implementing continuous model monitoring and retraining to adapt to evolving attack patterns.

## Project Resources

- Dataset: [IoT Environment Dataset](https://ocslab.hksecurity.net/Datasets/iot-environment-dataset)
- Code Walkthrough: [YouTube Video](https://youtu.be/nMrNFKnjgoE)
