# Federated Learning for Intrusion Detection in 6G-Enabled IoT

## Project Overview

This research project investigates the application of Federated Learning (FL) for intrusion detection in 6G-enabled Internet of Things (IoT) environments.

The study focuses on evaluating the performance and robustness of federated learning approaches under heterogeneous (Non-IID) data distributions, particularly when malicious clients are present in the network.

A key research concern is whether poisoning-defense mechanisms can distinguish genuinely malicious clients from honest but statistically atypical clients without incorrectly rejecting legitimate participants.

## Research Objectives

The main objectives of this research are:

- To investigate Federated Learning for intrusion detection in IoT environments.
- To evaluate model performance under IID and Non-IID data distributions.
- To analyze the impact of malicious clients on federated learning.
- To investigate whether robust aggregation and poisoning-defense mechanisms incorrectly reject honest but atypical clients.
- To compare different federated learning approaches in terms of detection performance and robustness.

## Dataset

This research uses the **N-BaIoT (Network-based Detection of IoT Botnet Attacks)** dataset.

The dataset contains network traffic associated with nine commercial IoT devices and includes:

- Benign network traffic
- Mirai botnet traffic
- Gafgyt botnet traffic

The dataset provides a basis for evaluating intrusion detection approaches in IoT environments.

## Methodology

The research follows a Federated Learning framework in which multiple simulated clients train local models using their respective data partitions.

The clients communicate model updates to a central server for aggregation. Raw training data remains at the client side.

The experimental framework considers:

- IID and Non-IID data distributions.
- Honest and malicious clients.
- Data poisoning and model-update manipulation scenarios.
- Different proportions of malicious clients.
- Robust aggregation and poisoning-defense mechanisms.

## Approaches Under Investigation

The research considers the following approaches:

- FedAvg (Federated Averaging)
- Median-based aggregation
- Median Absolute Deviation (MAD)-based anomaly detection
- Personalized Federated Learning approaches
- WeiDetect

These approaches are investigated to understand their effectiveness in maintaining reliable intrusion detection while handling malicious and heterogeneous clients.

## Evaluation Metrics

The evaluation considers the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- False Rejection Rate (FRR) for honest clients

Particular attention is given to the rejection of honest but atypical clients under Non-IID data distributions.


## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Federated Learning

## Experimental Status

This repository is part of ongoing research. Initial pilot experiments have been conducted to explore federated aggregation and anomaly detection. The full N-BaIoT-based experimental evaluation and comparative analysis are subject to implementation and verification.

## Research Significance

This research aims to contribute to more reliable and robust Federated Learning-based intrusion detection systems for heterogeneous IoT environments, particularly by addressing the challenge of distinguishing malicious clients from honest clients with atypical data distributions.

## Author

**Maria Riaz**

MS Computer Science  
COMSATS University Islamabad, Attock Campus

## Disclaimer

This repository is intended for academic and research purposes. It focuses on detecting malicious network traffic and evaluating federated learning security mechanisms rather than reproducing real-world cyberattacks.
