# Manufacturing Equipment Failure Prediction

### Predictive Maintenance | Machine Learning | Generative AI

![KNIME](https://img.shields.io/badge/KNIME-Analytics-FFD800)
![OpenAI](https://img.shields.io/badge/OpenAI-Generative_AI-412991)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-Classification-2563EB)
![Predictive Maintenance](https://img.shields.io/badge/Industry-Predictive_Maintenance-008080)
![Status](https://img.shields.io/badge/Status-Proof_of_Concept-success)

---

## Executive Summary

An intelligent predictive maintenance system combining machine learning and Generative AI to identify manufacturing equipment failure risks and generate actionable maintenance alerts.

Developed using KNIME Analytics Platform, the project compares Decision Tree and Random Forest classifiers to determine which model is better suited to the operational requirements of predictive maintenance.

## Project at a Glance

| Indicator | Result |
|---|---:|
| Manufacturing records analyzed | 10,000 |
| Equipment failure cases | 339 |
| Dataset failure rate | 3.39% |
| Machine learning models | 2 |
| Best classification accuracy | 98.27% |
| AI-generated maintenance alerts | 25 |

[View Full Project Presentation (PDF)](manufacturing-failure-portfolio.pdf)

---

## Business Problem

Unexpected equipment failures can lead to production interruptions, increased maintenance costs and operational inefficiencies.

This project explores how machine learning and Generative AI can support proactive maintenance decisions by identifying equipment failure risks and translating predictions into understandable maintenance recommendations.

### Business Objectives

- Identify equipment at risk of failure.
- Support preventive maintenance planning.
- Compare predictive models based on operational priorities.
- Minimize missed equipment failure predictions.
- Generate actionable AI-powered maintenance alerts.

---

## System Architecture

```mermaid
flowchart TD
    A[Manufacturing Sensor Data] --> B[Data Preprocessing]
    B --> C[Exploratory Data Analysis]
    B --> D[Training and Test Partition]
    D --> E[Decision Tree]
    D --> F[Random Forest]
    E --> G[Model Evaluation]
    F --> G
    F --> H[High-Risk Predictions]
    H --> I[OpenAI LLM]
    I --> J[Maintenance Alerts]
    G --> K[Performance Comparison]
```

### Complete KNIME Implementation

![Complete KNIME Workflow](knime-workflow.png)

---

## Dataset and Feature Engineering

The dataset contains 10,000 manufacturing observations with operational and environmental variables.

| Feature | Description |
|---|---|
| Air Temperature | Environmental operating temperature |
| Process Temperature | Equipment process temperature |
| Rotational Speed | Machine rotational speed |
| Torque | Mechanical rotational force |
| Tool Wear | Accumulated tool usage |
| Machine Type | Product quality category |

The dataset presents a significant class imbalance, with equipment failures representing only 3.39% of observations.

This makes recall and failure detection particularly important when evaluating model performance.

---

## Workflow Implementation

### Stage 01 — Data Ingestion and Preprocessing

![Data Preprocessing](01-data-preprocessing.png)

- CSV data ingestion
- Feature selection
- Categorical encoding
- Exploratory statistical analysis
- Data normalization
- Training and testing partitioning

### Stage 02 — Machine Learning and Generative AI

![Machine Learning and GenAI](02-machine-learning-genai.png)

- Decision Tree model training
- Random Forest model training
- Classification and prediction
- Confusion matrix evaluation
- ROC curve analysis
- OpenAI authentication and LLM integration
- Automated maintenance alert generation

### Stage 03 — Performance Visualization

![Performance Visualization](03-performance-visualization.png)

- Evaluation metric extraction
- Data transformation
- Results aggregation
- Comparative performance visualization

---

## Model Performance Evaluation

| Evaluation Metric | Decision Tree | Random Forest |
|---|---:|---:|
| Accuracy | **98.27%** | 97.37% |
| Recall | **63.7%** | 23.5% |
| Precision | 81.2% | **96.0%** |
| F1-Score | **71.4%** | 37.8% |
| ROC-AUC | 0.883 | **0.960** |
| Failures Detected | **65** | 24 |
| Missed Failures | **37** | 78 |

### Model Selection

**Decision Tree — Preferred model at the evaluated classification thresholds.**

Although Random Forest achieved higher precision and ROC-AUC, the Decision Tree detected considerably more actual equipment failures.

In predictive maintenance, failing to identify equipment at risk may have greater operational consequences than performing an unnecessary inspection.

The Decision Tree therefore provided a more suitable balance between failure detection and overall classification performance under the tested conditions.

The Random Forest's higher ROC-AUC suggests that threshold optimization could potentially improve its failure detection capabilities.

---

## Generative AI Integration

The project extends traditional machine learning through an OpenAI-powered maintenance alert generation layer.

```mermaid
flowchart LR
    A[Random Forest Predictions] --> B[Filter High-Risk Cases]
    B --> C[Prepare Sensor Information]
    C --> D[OpenAI LLM]
    D --> E[Maintenance Alerts]
```

The workflow generated 25 maintenance alerts, demonstrating how predictive analytics can be combined with Generative AI to support operational decision-making.

### Potential Business Value

- More accessible interpretation of machine learning predictions
- Automated generation of maintenance recommendations
- Improved communication of equipment failure risks
- Support for maintenance prioritization

These benefits represent potential applications rather than measured production outcomes.

---

## Technical Skills Demonstrated

| Category | Skills |
|---|---|
| Machine Learning | Decision Tree, Random Forest, classification |
| Data Engineering | Data ingestion, transformation, normalization |
| Data Analysis | Exploratory analysis, statistical evaluation |
| Model Evaluation | Confusion matrices, ROC-AUC, precision, recall, F1-score |
| Generative AI | OpenAI integration, prompt engineering |
| Automation | KNIME workflow development and orchestration |
| Business Analysis | Model selection and operational decision support |

---

## Limitations and Future Improvements

- Optimize classification thresholds.
- Investigate class imbalance mitigation techniques.
- Perform cross-validation and hyperparameter tuning.
- Validate preprocessing against potential data leakage.
- Evaluate performance using real-world manufacturing data.
- Introduce human validation of AI-generated maintenance alerts.
- Develop automated monitoring and model retraining mechanisms.

---

## Project Documentation

[View Complete Portfolio Presentation (PDF)](manufacturing-failure-portfolio.pdf)

## Project Context

Developed as an educational project during the MIT No-Code Agentic AI course.

This project demonstrates an experimental predictive maintenance workflow combining machine learning, data analytics and Generative AI. It has not been deployed in a production manufacturing environment.

The architecture diagrams are simplified representations of the implemented KNIME workflow, and performance figures reflect the recorded project results.

---

[Return to Main AI & Automation Portfolio](../README.md)

