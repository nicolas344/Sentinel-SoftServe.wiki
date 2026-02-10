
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