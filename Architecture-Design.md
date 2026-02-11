
## Table of Contents
- [1. Scope](#1-scope)
- [2. System Dimensions and Non-Functional Requirements](#2-system-dimensions-and-non-functional-requirements)
- [3. Domain Modeling](#3-domain-modeling)
- [4. Component Description](#4-component-description)
- [5. System Component Diagram](#5-system-component-diagram)

---

## 1. Scope

Sentinel's MVP focuses on demonstrating the complete incident resolution flow using agentic AI, from automatic detection to learning documentation, in a controlled development environment.
Functional Scope of the MVP:
Includes:

* Monitoring of Docker containers as the primary source of incidents
* All 5 Labs: Alert Intake, Investigation, Decision & Planning, Action & Verification, and Post-Incident
* Active specialized agents: Cloud Agent, Observability Agent, and Knowledge Agent coordinated by the Orchestrator
* Initial knowledge base: runbooks embedded in ChromaDB
* Processing capacity: 1-5 simultaneous incidents, storage of up to 200 historical incidents
* Functional web dashboard with real-time visualization of agent reasoning
* Guided execution of solutions with human approval for critical actions

## 2. System Dimensions and Non-Functional Requirements
The following Non-Functional Requirements define the operational constraints and quality attributes of Sentinel.
They describe how the system should perform under expected conditions, focusing on performance, availability, usability, scalability, and cost efficiency. These requirements are aligned with the academic scope of the project and the targeted MVP, ensuring that Sentinel remains functional, realistic, and demonstrable within limited resources.
ID | Requirement Description
-- | --
NFR-01 | The system must load the main dashboard in less than 2 seconds in 95% of cases, supporting up to 3 concurrent users.
NFR-02 | Critical operations such as incident detection, initial classification, and alert notification must complete in less than 15 seconds under normal load.
NFR-03 | Sentinel must support 1 to 3 concurrent users without noticeable performance degradation.
NFR-04 | The system must handle up to 10 HTTP requests per second and 5 WebSocket messages per second without data loss.
NFR-05 | The user interface must allow users to review an active incident and understand its status in a maximum of 6 interactions.
NFR-06 | The system must maintain at least 95% availability during academic usage hours and project demonstrations.
NFR-07 | Incident data and agent state must persist across system restarts, allowing recovery from the last saved checkpoint.
NFR-08 | The system must manage up to 200 stored incidents and 5 active incidents simultaneously without impacting performance.
NFR-09 | Sentinel must function correctly on modern browsers (Chrome, Edge, Firefox, Safari) without requiring additional configuration.
NFR-10 | The system must operate in a low-cost environment, supporting full local execution and limiting LLM usage to a maximum of 5 calls per minute.

## 3. Domain Modeling

The SENTINEL domain model defines the core entities and relationships for intelligent DevOps incident management. At its center is the Incident entity, which progresses sequentially through five Labs (phases): Alert Intake, Investigation, Decision & Planning, Action & Verification, and Post-Incident. Each incident is classified by one or more Contexts (Cloud, CI/CD, Observability, Security, Knowledge), which automatically activate specialized Agents to collect Evidence, propose Hypotheses, and create ActionPlans. The model enforces critical business rules, such as requiring every incident to have at least one technical context, ensuring hypotheses are evidence-based, and mandating that high-risk action plans receive user approval before execution. This structure ensures a controlled, traceable, and systematic approach to incident resolution while enabling multi-agent coordination across different DevOps domains.

<img width="1270" height="767" alt="SENTINEL DIAG (1)" src="https://github.com/user-attachments/assets/725e9303-3eca-4cc0-86e5-0e15a067a526" />

## 4. Component Description

**Technical Description of Components**

The architecture follows a decoupled, service-oriented design to ensure scalability and reliability in DevOps environments. Each layer plays a critical role in the automated triage lifecycle:

**A. User Interface Layer (React)**

The frontend is built using React, providing a high-performance, reactive dashboard. It serves as the primary interface for DevOps engineers to submit unstructured log data and visualize the agent’s multi-stage reasoning process, ensuring transparency in automated decision-making.

This layer allows DevOps engineers to:

* Visualize ongoing incidents and their current phase.

* Inspect the agent’s reasoning process, collected evidence, and recommended actions.

* Monitor incident timelines and resolution progress in real time.

The frontend communicates exclusively with the backend through the API Gateway, ensuring a clean separation between presentation logic and system orchestration.

**B. Orchestration & Logic Layer (FastAPI & LangGraph)**

This layer acts as the system's "nervous system", responsible for managing workflows, state, and communication between components.

FastAPI: Managed as the backend gateway, it provides asynchronous endpoints to handle concurrent triage requests with low latency. It manages incident creation, user interactions, and real-time data exchange

LangGraph: Unlike linear pipelines, LangGraph enables a stateful, cyclic workflow. It manages the AgentState, allowing the system to maintain context as it transitions between classification, research, and resolution nodes. This engine coordinates calls to AI models, knowledge sources, and monitoring tools, ensuring that each step of the incident resolution process is executed in the correct order and context.

**C. AI & Knowledge Layer (Gemini 2.5 Flash-Lite & ChromaDB)**

The AI & Knowledge Layer provides the cognitive capabilities required for automated reasoning and informed decision-making:

Gemini 2.5 Flash-Lite: Selected for its optimal balance between inference speed and technical reasoning. It interprets complex stack traces and generates human-readable remediation steps.

ChromaDB: A high-performance vector database that facilitates Retrieval-Augmented Generation (RAG). It stores vectorized runbooks, ensuring that the agent's suggestions are grounded in validated organizational knowledge rather than general model training.

This layer ensures that Sentinel’s recommendations are both intelligent and contextually accurate.

**D. Observability & Monitoring (LangSmith)**

To maintain production-grade standards, LangSmith provides a comprehensive observability and monitoring suite for the system. It captures execution traces across every node in the LangGraph workflow, allowing developers to monitor model latency, token usage, and reasoning traces for debugging and auditing purposes.

**E. Architectural Summary**

In summary, Sentinel’s component-based architecture ensures:

* Clear separation of concerns between interface, orchestration, intelligence, and monitoring.

* Scalable and maintainable system design.

* Transparent and auditable AI-driven decision-making.

This design enables Sentinel to function as an intelligent DevOps incident triage copilot while maintaining a simple and intuitive user experience.

**F. Technologies Used**

The Sentinel system is built using a modern DevOps and AI-oriented technology stack. The frontend is developed with React, providing a real-time and responsive dashboard for incident management. The backend is implemented using FastAPI, which acts as an API Gateway and enables asynchronous communication with low latency. Incident orchestration and agent workflow management are handled by LangGraph, allowing stateful and cyclic execution of the incident triage process. For intelligent reasoning, the system integrates the Gemini 2.5 Flash-Lite language model, while ChromaDB is used as a vector database to support Retrieval-Augmented Generation (RAG) over runbooks and organizational knowledge. System observability and monitoring of agent executions are provided by LangSmith; enabling traceability, performance analysis, and auditing of the AI-driven workflows.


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
        LF[LangSmith]
    end

    UI --> API
    API --> LG
    LG <--> LLM
    LG <--> DB
    LG --> LF
    LG --> API
    API --> UI


```