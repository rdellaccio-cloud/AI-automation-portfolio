# Multi-Agent Delivery Exception Resolution System

## Project Overview

An intelligent multi-agent AI system designed to automate last-mile delivery exception management through policy-based decision-making, specialized AI agents, automated quality control, security guardrails and human escalation.

The system processes shipment events, retrieves relevant operational information, recommends appropriate resolutions and generates personalized customer communications.

## Technology Stack

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71)
![OpenAI](https://img.shields.io/badge/OpenAI-LLM-412991)
![Agentic AI](https://img.shields.io/badge/Agentic_AI-Multi_Agent_Systems-2563EB)
![RAG](https://img.shields.io/badge/RAG-Knowledge_Retrieval-008080)
![JSON](https://img.shields.io/badge/JSON-Structured_Outputs-555555)
![AI Security](https://img.shields.io/badge/AI_Security-Guardrails-228B22)

## Business Objectives

- Automate delivery exception classification.
- Recommend policy-compliant resolutions.
- Reduce manual intervention in routine delivery incidents.
- Generate personalized customer communications.
- Escalate complex cases for human review.
- Evaluate AI decisions through automated quality control.

## System Architecture

```mermaid
flowchart TD
    A[Shipment Event] --> B[Data Preparation and Enrichment]
    B --> C[Input Guardrail]
    C --> D[Resolution Agent]
    P[Delivery Playbook] --> D
    Q[Customer Profile] --> D
    R[Locker Availability] --> D
    D --> E[Resolution Critic]
    E --> F[Communication Agent]
    F --> G[Communication Critic]
    G --> H[Output Guardrail]
    H --> I[Final Output]
    E --> J[Human Escalation]
    G --> J
    I --> K[Evaluation Workflow]
```

## Specialized AI Agents

| Agent | Responsibility |
|---|---|
| Resolution Agent | Classifies delivery exceptions and recommends appropriate actions |
| Resolution Critic | Validates decisions against operational policies and constraints |
| Communication Agent | Generates customer-facing messages |
| Communication Critic | Evaluates message accuracy, consistency and tone |

## Resolution Options

The system evaluates multiple operational resolutions:

- RESCHEDULE
- REROUTE_TO_LOCKER
- REPLACE
- RETURN_TO_SENDER

Complex or uncertain cases can be escalated for human intervention.

## Retrieval and Supporting Tools

The architecture incorporates contextual information from:

- Delivery exception playbooks
- Customer profiles and preferences
- Shipment event history
- Customer exception history
- Locker availability and capacity
- Operational escalation policies

These sources support context-aware and policy-grounded AI decision-making.

## Security and Quality Control

The system incorporates multiple validation mechanisms:

- Input and output security guardrails
- Structured JSON output validation
- Policy compliance verification
- Critic-agent quality assessment
- Escalation mechanisms
- Human oversight
- Automated performance evaluation

## Testing and Evaluation

The system was evaluated using 10 shipment scenarios covering different delivery exceptions, customer profiles and operational constraints.

### Recorded Evaluation Results

| Evaluation Metric | Result |
|---|---:|
| Exception Classification | 100% |
| Escalation Accuracy | 80% |
| Resolution Accuracy | 60% |
| Tool Usage Matching | 40% |
| Communication Tone | 20% |
| Overall Task Completion | 20% |
| Average Reasoning Coherence | 3.7 / 5 |

These figures represent recorded project evaluation results rather than independently verified production performance.

Some execution traces appear inconsistent with the aggregate classification metric, highlighting the need for further evaluation validation.

## Key Findings

The project demonstrated the feasibility of combining specialized AI agents, operational data retrieval, policy-based reasoning and automated quality assessment within a unified workflow.

The recorded evaluation showed stronger performance in classification and escalation, while resolution consistency, tool selection and communication quality required further improvement.

The results highlight the importance of systematic testing, reliable evaluation metrics and human oversight when developing autonomous AI systems.

## Technical Challenges Addressed

- Multi-agent workflow orchestration
- Structured output parsing
- Sub-workflow integration
- Data type conversion and transformation
- Agent decision consistency
- Prompt engineering and refinement
- Automated evaluation pipelines
- Workflow debugging and troubleshooting

## Future Improvements

- Improve prompt consistency across specialized agents.
- Refine structured output validation.
- Strengthen policy retrieval and tool selection.
- Introduce controlled revision loops.
- Expand the evaluation dataset.
- Validate aggregate metrics against execution traces.
- Improve communication tone classification.
- Implement production monitoring and error handling.

## Technical Skills Demonstrated

- Agentic AI
- Multi-agent system architecture
- Workflow automation
- Retrieval-Augmented Generation
- Prompt engineering
- Critic agents
- AI security and guardrails
- Human-in-the-loop architecture
- Structured JSON outputs
- LLM-as-a-Judge evaluation
- Performance analysis
- Technical troubleshooting

## Project Presentation

[View the complete portfolio presentation (PDF)](multi-agent-delivery-portfolio.pdf)

## Project Context

Developed as the final project of the MIT No-Code Agentic AI course.

This project represents an educational proof of concept demonstrating enterprise-oriented AI automation architecture.

The original hosted n8n environment is no longer accessible. This repository documents the implemented architecture, methodology and recorded evaluation results rather than providing a currently executable application.

---

[Return to Main AI & Automation Portfolio](../README.md)
