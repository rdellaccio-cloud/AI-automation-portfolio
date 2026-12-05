# AI & Automation Portfolio

## About Me

Bilingual professional transitioning into AI development and intelligent automation, with hands-on experience in machine learning, Agentic AI, multi-agent systems and workflow orchestration.

My portfolio showcases practical projects developed during my MIT No-Code Agentic AI studies and ongoing technical education.

## Technical Skills

![KNIME](https://img.shields.io/badge/KNIME-Analytics-FFD800)
![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71)
![OpenAI](https://img.shields.io/badge/OpenAI-Generative_AI-412991)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector_Database-008080)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-Classification-2563EB)

---

# Project 1 — Manufacturing Equipment Failure Prediction

## Project Overview

An intelligent predictive maintenance system developed using KNIME, combining machine learning and Generative AI to identify manufacturing equipment failure risks and generate maintenance alerts.

## Business Objective

- Identify equipment at risk of failure.
- Support preventive maintenance decisions.
- Reduce the risk of unplanned production downtime.
- Compare machine learning models based on operational priorities.
- Translate model predictions into actionable maintenance alerts.

## Technologies Used

- KNIME Analytics Platform
- Decision Tree
- Random Forest
- OpenAI / GPT
- Data preprocessing and normalization
- Classification and performance evaluation

## Dataset

The project analyzed 10,000 manufacturing records, including:

- Air temperature
- Process temperature
- Rotational speed
- Torque
- Tool wear
- Machine quality type

The dataset contained 339 failure cases, representing a failure rate of 3.39%.

## Workflow Architecture

![Complete KNIME Workflow](knime-workflow.png)

### Stage 1 — Data Preprocessing

Data ingestion, feature selection, categorical encoding, exploratory data analysis, normalization and training/test partitioning.

![Data Preprocessing](01-data-preprocessing.png)

### Stage 2 — Machine Learning and Generative AI

Training and evaluation of Decision Tree and Random Forest classifiers, combined with an OpenAI-powered maintenance alert generation layer.

![Machine Learning and GenAI](02-machine-learning-genai.png)

### Stage 3 — Performance Visualization

Aggregation, transformation and visualization of model evaluation metrics to support comparative analysis.

![Performance Visualization](03-performance-visualization.png)

## Model Performance

| Evaluation Metric | Decision Tree | Random Forest |
|---|---:|---:|
| Accuracy | 98.27% | 97.37% |
| Recall | 63.7% | 23.5% |
| Precision | 81.2% | 96.0% |
| F1-Score | 71.4% | 37.8% |
| ROC-AUC | 0.883 | 0.960 |
| Failures Detected | 65 | 24 |
| Missed Failures | 37 | 78 |

## Key Findings

Although the Random Forest achieved a higher ROC-AUC and precision, the Decision Tree demonstrated significantly better failure detection at the evaluated classification thresholds.

For predictive maintenance, recall is particularly important because missing an equipment failure can have greater operational consequences than conducting an unnecessary inspection.

The Random Forest's stronger ranking performance suggests that classification threshold optimization could improve its practical usefulness.

## Generative AI Integration

An OpenAI-powered LLM was integrated into the workflow to convert high-risk predictions and sensor readings into plain-language maintenance alerts.

The workflow generated 25 maintenance alerts from Random Forest predictions, demonstrating how traditional machine learning can be combined with Generative AI to support operational decision-making.

## Future Improvements

- Optimize classification thresholds.
- Explore class imbalance mitigation techniques.
- Perform cross-validation and hyperparameter tuning.
- Validate preprocessing against potential data leakage.
- Improve the reliability of AI-generated maintenance recommendations.
- Evaluate the system using real-world operational data.

## Project Presentation

[View the complete project presentation (PDF)](manufacturing-failure-portfolio.pdf)

## Project Context

Developed as an educational project during the MIT No-Code Agentic AI course.

This project demonstrates an experimental predictive maintenance workflow and has not been deployed in a production manufacturing environment.

---

---

---

# Project 2 — MediSure Regulatory Intelligence

An AI-powered regulatory research and compliance intelligence system combining Retrieval-Augmented Generation (RAG), vector databases, external web research and automated LLM evaluation.

### Key Features

- Regulatory document indexing and semantic retrieval
- Pinecone vector database integration
- OpenAI embeddings and LLM synthesis
- DuckDuckGo web search integration
- Dynamic tool calling
- Automated LLM-as-a-Judge evaluation
- Interconnected n8n workflows

### Technologies

n8n | OpenAI | Pinecone | RAG | DuckDuckGo | JavaScript | JSON

### Project Documentation

- [Explore the complete project](medisure-regulatory-intelligence/README.md)
- [View the portfolio presentation (PDF)](medisure-regulatory-intelligence/medisure-portfolio.pdf)

---

# Project 3 — Multi-Agent Delivery Exception Resolution System

**Flagship Agentic AI Project**

An intelligent multi-agent system designed to automate last-mile delivery exception management through policy-based reasoning, specialized AI agents, automated quality control and human escalation.

### Key Features

- Four specialized AI agents
- Multi-agent workflow orchestration
- Context-aware operational decision-making
- Policy-based resolution recommendations
- Automated customer communication
- Input and output security guardrails
- Human-in-the-loop escalation
- Automated evaluation across 10 shipment scenarios

### Technologies

n8n | OpenAI | Agentic AI | RAG | JSON | Prompt Engineering | AI Guardrails | LLM Evaluation

### Project Documentation

- [Explore the complete project](multi-agent-delivery-exception-system/README.md)
- [View the portfolio presentation (PDF)](multi-agent-delivery-exception-system/multi-agent-delivery-portfolio.pdf)

---
