
## Table of Contents
- [1. Scope](#1-scope)
- [2. System Dimensions and Non-Functional Requirements](#2-system-dimensions-and-non-functional-requirements)
- [3. Domain Modeling](#3-domain-modeling)
- [4. Component Description](#4-component-description)
- [5. System Component Diagram](#5-system-component-diagram)

---

## 1. Scope

## 2. System Dimensions and Non-Functional Requirements

## 3. Domain Modeling

The SENTINEL domain model defines the core entities and relationships for intelligent DevOps incident management. At its center is the Incident entity, which progresses sequentially through five Labs (phases): Alert Intake, Investigation, Decision & Planning, Action & Verification, and Post-Incident. Each incident is classified by one or more Contexts (Cloud, CI/CD, Observability, Security, Knowledge), which automatically activate specialized Agents to collect Evidence, propose Hypotheses, and create ActionPlans. The model enforces critical business rules, such as requiring every incident to have at least one technical context, ensuring hypotheses are evidence-based, and mandating that high-risk action plans receive user approval before execution. This structure ensures a controlled, traceable, and systematic approach to incident resolution while enabling multi-agent coordination across different DevOps domains.

<img width="1270" height="767" alt="SENTINEL DIAG (1)" src="https://github.com/user-attachments/assets/725e9303-3eca-4cc0-86e5-0e15a067a526" />

## 4. Component Description

## 5. System Component Diagram
```mermaid
graph TD
    subgraph Frontend_Layer
        UI[React Dashboard]
    end

    subgraph Backend_Orchestration
        API[API Gateway]
        LG[LangGraph Engine]
    end

    subgraph AI_Knowledge
        LLM[Gemini 2.5 Flash-Lite]
        DB[ChromaDB]
    end

    subgraph Monitoring
        LF[Langfuse]
    end

    UI --> API
    API --> LG
    LG <--> LLM
    LG <--> DB
    LG --> LF
    LG --> API
    API --> UI


```


###Technical Description of Components

The architecture follows a decoupled, service-oriented design to ensure scalability and reliability in DevOps environments. Each layer plays a critical role in the automated triage lifecycle:

A. User Interface Layer (React)
The frontend is built using React, providing a high-performance, reactive dashboard. It serves as the primary interface for system engineers to submit unstructured log data and visualize the agent’s multi-stage reasoning process, ensuring transparency in automated decision-making.

B. Orchestration & Logic Layer (FastAPI & LangGraph)
This layer acts as the system's "nervous system":

FastAPI: Managed as the backend gateway, it provides asynchronous endpoints to handle concurrent triage requests with low latency.

LangGraph: Unlike linear pipelines, LangGraph enables a stateful, cyclic workflow. It manages the AgentState, allowing the system to maintain context as it transitions between classification, research, and resolution nodes.

C. AI & Knowledge Layer (Gemini 2.5 Flash-Lite & ChromaDB)
This core component handles the cognitive load of the system:

Gemini 2.5 Flash-Lite: Selected for its optimal balance between inference speed and technical reasoning. It interprets complex stack traces and generates human-readable remediation steps.

ChromaDB: A high-performance vector database that facilitates Retrieval-Augmented Generation (RAG). It stores vectorized runbooks, ensuring that the agent's suggestions are grounded in validated organizational knowledge rather than general model training.

D. Observability & Monitoring (Langfuse)
To maintain "Production-Grade" standards, Langfuse provides a full observability suite. It captures execution traces for every node in the graph, allowing developers to monitor model latency, token usage, and the accuracy of the "Chain of Thought" (CoT) for auditing purposes.