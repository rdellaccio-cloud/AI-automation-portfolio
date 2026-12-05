# MediSure — Regulatory Intelligence Workflow

## Project Overview

An AI-powered regulatory intelligence system designed to automate medical device regulatory research using Retrieval-Augmented Generation (RAG), vector databases, external web search and automated LLM evaluation.

## Technology Stack

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71)
![OpenAI](https://img.shields.io/badge/OpenAI-LLM-412991)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector_Database-008080)
![RAG](https://img.shields.io/badge/RAG-Information_Retrieval-2563EB)
![JavaScript](https://img.shields.io/badge/JavaScript-Data_Processing-F7DF1E)
![JSON](https://img.shields.io/badge/JSON-Data_Integration-555555)

## Business Objectives

- Automate medical device regulatory research.
- Retrieve relevant information from regulatory documents.
- Supplement document retrieval with external web research.
- Generate structured regulatory intelligence briefings.
- Evaluate AI-generated responses through automated quality assessment.
- Support regulatory compliance research and decision-making.

## System Architecture

```mermaid
flowchart TD
    A[Regulatory PDF Documents] --> B[Document Chunking]
    B --> C[OpenAI Embeddings]
    C --> D[Pinecone Vector Database]
    E[User Query] --> F[Semantic Retrieval]
    D --> F
    F --> G[LLM Synthesis]
    H[DuckDuckGo Web Search] <--> G
    G --> I[LLM-as-a-Judge]
    I --> J[Regulatory Briefing and Evaluation]
```

## Workflow Components

### 1. Vector Indexing

Regulatory documents are processed, divided into smaller chunks, converted into vector embeddings and stored in Pinecone for semantic retrieval.

| Configuration | Value |
|---|---|
| Indexed documents | 4 |
| Embedding model | text-embedding-3-small |
| Vector dimensions | 1536 |
| Chunk size | 500 |
| Chunk overlap | 50 |

### 2. Retrieval and Synthesis

The workflow retrieves relevant document segments based on user queries and uses a large language model to synthesize the retrieved information into regulatory intelligence responses.

### 3. External Web Search

A dedicated DuckDuckGo sub-workflow supplements document retrieval with external information.

The integration demonstrates reusable workflow components, dynamic tool calling, parameter mapping and result aggregation.

### 4. LLM-as-a-Judge

An additional language model evaluates generated responses across four evaluation dimensions, providing an automated quality assessment layer.

## Technical Skills Demonstrated

- Retrieval-Augmented Generation (RAG)
- Vector database integration
- Semantic search
- Document chunking and embeddings
- Prompt engineering
- Workflow orchestration
- Sub-workflow integration
- Dynamic tool calling
- API integration
- JavaScript and JSON
- LLM-based response evaluation
- AI system troubleshooting

## Testing and Validation

Workflow executions and evaluation outputs were documented during project development.

The project demonstrates the integration of document retrieval, external research, information synthesis and automated response evaluation.

Successful workflow execution does not constitute independent validation of regulatory accuracy.

## Future Improvements

- Implement automated regulatory document updates.
- Strengthen source verification and citation accuracy.
- Introduce human-in-the-loop compliance validation.
- Expand the regulatory knowledge base.
- Implement systematic retrieval performance testing.
- Add monitoring, logging and error-handling mechanisms.

## Project Presentation

[View the complete portfolio presentation (PDF)](medisure-portfolio.pdf)

## Project Context

Developed as part of the MIT No-Code Agentic AI course.

This project is an educational proof of concept and is not intended to replace professional regulatory or compliance advice.

The original hosted development environment is no longer accessible. This repository documents the implemented architecture, configurations and recorded results rather than providing a currently executable application.

---

[Return to Main AI & Automation Portfolio](../README.md)
