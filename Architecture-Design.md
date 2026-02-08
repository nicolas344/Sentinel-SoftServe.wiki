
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

## 4. Component Description

## 5. System Component Diagram
`componentDiagram
    %% User Interface Layer
    node "Frontend" {
        [React Dashboard] <<UI>>
    }

    %% Logic and Orchestration Layer
    node "Backend (FastAPI)" {
        [API Gateway] <<REST>>
        [LangGraph Engine] <<Orchestrator>>
    }

    %% AI and Knowledge Layer
    node "AI & Data Layer" {
        [Gemini 2.5 Flash-Lite] <<LLM>>
        [ChromaDB] <<Vector Database>>
    }

    %% External & Monitoring
    node "Observability" {
        [Langfuse] <<Traces & Logs>>
    }

    %% Connections
    [React Dashboard] --> [API Gateway] : Submit Error Logs
    [API Gateway] --> [LangGraph Engine] : Trigger Triage Workflow
    [LangGraph Engine] --> [Gemini 2.5 Flash-Lite] : Reasoning Requests
    [LangGraph Engine] --> [ChromaDB] : RAG Query (Runbooks)
    [LangGraph Engine] --> [Langfuse] : Observability Traces
    [API Gateway] <-- [LangGraph Engine] : Final Diagnosis
    [React Dashboard] <-- [API Gateway] : Display Fix Suggestions`