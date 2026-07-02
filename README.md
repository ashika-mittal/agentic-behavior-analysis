# Behavioral Analysis of Sequential Decision Logs for Agentic Systems Using Data Mining Techniques

This repository contains the research paper and accompanying Jupyter/Colab notebook for a behavior-aware data mining framework that analyzes IT incident event logs as ordered execution sequences — treating agentic system behavior, not just outcomes, as the object of analysis.

## Authors

- Dibyanshu Jain — Manipal Institute of Technology, MAHE
- Kedarnath Chowdary — Manipal Institute of Technology, MAHE
- Ashika Mittal — Manipal Institute of Technology, MAHE
- G. Pradeep Reddy — Manipal Institute of Technology, MAHE
- U. Shivani Sri Varshini — Manipal Institute of Technology, MAHE

## Abstract

Most existing IT incident log analysis treats execution records as flat tables for classification, or as inputs to process mining, without exploiting the sequential behavior information in state transition traces. This work proposes a behavior-aware framework that treats incident event logs as ordered execution sequences, combining four analytical layers: behaviorally-derived feature engineering, K-Means clustering, Isolation Forest anomaly detection, temporal drift analysis, and supervised SLA violation prediction.

Applied to 119,998 event records across 20,769 unique incidents, the framework groups execution behavior into three clusters (efficient, moderate, unstable), flags ~5% of traces as anomalous, tracks daily drift in execution complexity, and predicts SLA violations — with Random Forest reaching 0.82 accuracy / 0.8787 AUC on the holdout set, and Decision Tree reaching the highest cross-validation AUC (0.8906). The number of system modifications and behaviorally-derived features (sequence length, instability score) emerge as the strongest predictors of SLA failure, supporting the case that execution sequence structure carries predictive signal beyond an incident's static attributes.

## Contents

- **`Behavioral_Analysis_of_Agentic_Systems.pdf`** — full paper: introduction, literature survey, methodology, results, and conclusion
- **`Agentic_Behaviour_Analysis.ipynb`** — notebook implementing the full pipeline:
  - Data preprocessing and sequence construction from incident event logs
  - Feature engineering (sequence length, unique actions, repetitions, instability score)
  - K-Means clustering into behavioral classes
  - Isolation Forest anomaly detection
  - Heuristic loop-type and failure-reason classification
  - Temporal drift analysis of execution behavior
  - Supervised SLA violation prediction (Logistic Regression, KNN, Decision Tree, Random Forest)
  - LSTM-based sequence modeling as a control/comparison
  - Visualizations for all of the above

## Methodology Overview

1. **Behavioral Sequence Modeling** — incident logs are transformed into ordered execution traces per incident.
2. **Feature Engineering** — sequence length, unique actions, repetition count, and an instability score (`2 × repetitions + length`) are computed per trace.
3. **Clustering & Anomaly Detection** — K-Means (k=3, via elbow method) categorizes behavior into efficient/moderate/unstable; Isolation Forest (contamination=0.05) flags anomalous traces.
4. **Drift Analysis** — daily averages of sequence length and repetition are tracked across a 75-day observation window.
5. **SLA Prediction** — behavioral and contextual features (reassignment count, reopen count, system modification count, priority) feed four classifiers, benchmarked with an LSTM as a sequence-order-only control.

## Dataset

The dataset used is the **Incident Management Process Enriched Event Log** (ServiceNow-based), publicly available on Kaggle under CC0 Public Domain license:
https://www.kaggle.com/datasets/vipulshinde/incident-response-log

The notebook expects this CSV to be available (originally loaded from Google Drive in Colab); update the data-loading cell with your own path if running elsewhere.

## Running the Notebook

The notebook was developed in Google Colab. To run it:

1. Download the dataset from the Kaggle link above.
2. Open `Agentic_Behaviour_Analysis.ipynb` in Colab or Jupyter.
3. Update the data path (originally `/content/drive/MyDrive/Agentic_Project/incident_event_log.csv`) to point to your local copy.
4. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn tensorflow prefixspan`
5. Run all cells in order.

## Key Results

| Model               | Accuracy | F1     | AUC    |
|---------------------|----------|--------|--------|
| Logistic Regression | 0.8357   | 0.7827 | 0.8831 |
| KNN                  | 0.7857   | 0.7471 | 0.8480 |
| Decision Tree        | 0.8322   | 0.7829 | 0.8906 |
| Random Forest        | 0.8314   | 0.7783 | 0.8861 |

*(5-fold cross-validation results; Random Forest was selected for the holdout evaluation for its stability and interpretable feature importances — holdout AUC 0.8787.)*

## License

Not currently specified for the paper/notebook. The underlying dataset (Kaggle) is CC0 Public Domain.
