# Embedded-System-Network-Anomaly-Detection-Using-Machine-Learning
Machine learning-based detection of anomalous network traffic in embedded systems using unsupervised learning techniques.

## Project Overview

Embedded systems and IoT devices generate network traffic that can contain normal as well as potentially suspicious or anomalous communication patterns.

This project develops a machine learning pipeline to classify network traffic using packet-level, timing, protocol, IP, and TCP flag features.

The project uses an XGBoost classifier and evaluates its performance using standard classification metrics and 5-fold cross-validation.

## Key Features

- Network traffic data analysis
- Exploratory data analysis
- Feature and label separation
- Stratified train-test splitting
- Feature standardization
- XGBoost classification
- Classification metrics
- Confusion matrix analysis
- 5-fold cross-validation
- Network feature visualization
- Trained model persistence using Joblib

## Dataset

The project uses:

`embedded_system_network_security_dataset.csv`

The dataset contains:

- 1,000 records
- 18 columns
- No missing values
- Binary target variable: `label`

### Dataset Features

The dataset contains the following features:

- `packet_size`
- `inter_arrival_time`
- `src_port`
- `dst_port`
- `packet_count_5s`
- `mean_packet_size`
- `spectral_entropy`
- `frequency_band_energy`
- `protocol_type_TCP`
- `protocol_type_UDP`
- `src_ip_192.168.1.2`
- `src_ip_192.168.1.3`
- `dst_ip_192.168.1.5`
- `dst_ip_192.168.1.6`
- `tcp_flags_FIN`
- `tcp_flags_SYN`
- `tcp_flags_SYN-ACK`

The target variable is:

`label`

> Note: The original source and licensing information of the dataset are not documented in the notebook. Verify the dataset's redistribution permissions before uploading the CSV publicly.

## Machine Learning Model

The project uses:

### XGBoost Classifier

The main model configuration includes:

```text
n_estimators = 300
learning_rate = 0.05
max_depth = 6
subsample = 0.9
colsample_bytree = 0.9
random_state = 42
