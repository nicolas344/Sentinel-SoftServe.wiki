## Table of Contents
- [1. Project Overview](#1-project-overview)
  - [1.1 Problem Description and Software Solution](#11-problem-description-and-software-solution)
  - [1.2 Project Personas and Roles](#12-project-personas-and-roles)
  - [1.3 Target Audience and Context](#13-target-audience-and-context)
  - [1.4 Integration Process Description](#14-integration-process-description)
  - [1.5 Glossary of Terms](#15-glossary-of-terms)
- [2. Needs Assessment](#2-needs-assessment)
  - [2.1 Functional Requirements](#21-functional-requirements)
  - [2.2 Competitive Analysis](#22-competitive-analysis)
- [3. User Story Mapping and Product Backlog](#3-user-story-mapping-and-product-backlog)
  - [3.1 Story Mapping](#31-story-mapping)
  - [3.2 Product Backlog](#32-product-backlog)
  - [3.3 Sprint 1 Planning](#33-sprint-1-planning)

---

## 1. Project Overview

### 1.1 Problem Description and Software Solution
The company Softserve presented us with the challenge of DevOps Incident Triage Copilot.

DevOps and SRE teams face an operational efficiency crisis in incident management that directly impacts service availability and organizational costs.

The average time to identify the root cause of an incident (MTTR - Mean Time To Resolution) is **28-35 minutes** according to Datadog (2024), while the average total resolution time reaches **3.8 hours** for critical incidents according to Atlassian (2024). Even more concerning, FireHydrant (2023) reports that **43% of this time** is spent on repetitive and mechanical tasks: manually reviewing logs, correlating metrics between different tools, and searching for documentation.

The economic impact is considerable. Gartner (2024) estimates that the average cost of downtime is **$5,600 USD per minute** ($336,000/hour) for business-critical applications. For a team that handles 30-40 incidents per month with an MTTR of 35 minutes, this represents potential losses in the millions.

**Sentinel** is an AI-powered intelligent co-pilot that automates the entire process of triaging and resolving DevOps incidents through direct integration with infrastructure and observability tools.

The system presents all this information in a **real-time React dashboard**, where engineers can view the agent's reasoning, the evidence collected, the incident timeline, and approve or reject proposed actions. It is not a simple chat where errors are copied, but an integrated platform that acts like a senior SRE working 24/7.

### 1.2 Project Personas and Roles
| Name                           | GitHub Profile | Email                     | Role |
|--------------------------------|----------------|---------------------------|------|
| Leon Daniel Jaramillo Ramirez  | [leonjaramillo](https://github.com/leonjaramillo) | ljaram@softserveinc.com | Product Owner |
| Nicolas Rico Montesino         | [nicolas344](https://github.com/nicolas344) | nricom@eafit.edu.co | — |
| Santiago Alvares Diaz          | [sxntiagoad](https://github.com/sxntiagoad) | salvarezd3@eafit.edu.co | — |
| Jacobo Montes Castaño          | [jacoEafit](https://github.com/jacoEafit) | jmontesca@eafit.edu.co | — |
| Nicol Franchesca Garcia Tabares| [nfgarciat](https://github.com/nfgarciat) | nfgarciat@eafit.edu.co | — |
| Thomas Osorio Zambrano         | [thomaszambrano](https://github.com/thomaszambrano) | tosorioz@eafit.edu.co | — |
| Alejandro Rendon Correa        | [arendonc2](https://github.com/arendonc2) | arendonc2@eafit.edu.co | — |



### 1.3 Target Audience and Context
* On-call Engineers: On-call engineers handle production incidents in real time. They use Sentinel to investigate alerts, review evidence and recommendations, and approve or reject proposed actions to resolve incidents efficiently.

* DevOps / Platform Engineers: DevOps engineers focus on long-term system reliability. They use Sentinel to analyze incident history, improve observability and runbooks, and prevent recurring issues.

![Context diagram-Sentinel](https://github.com/user-attachments/assets/4f6f1741-e530-4a97-9069-bb6387f352a8)




### 1.4 Integration Process Description

### 1.5 Glossary of Terms

---

## 2. Needs Assessment

### 2.1 Functional Requirements

### 2.2 Competitive Analysis
### Competitive Analysis: AI-Driven DevOps Incident Triage
As part of the architectural design for our Agentic DevOps Incident Triage Copilot, I have conducted a competitive analysis of three industry-leading solutions. This benchmark allows us to position our project within the AIOps ecosystem, justifying our choice of LangGraph, Gemini, and ChromaDB.


* 1. PagerDuty (AIOps Features)
PagerDuty is the industry standard for incident response. Their platform leverages machine learning to reduce noise and provide "Event Intelligence."

Similar Functionalities: Automated incident classification, noise reduction, and "Past Incidents" context to help responders understand previous similar failures.

Comparison to our Project: While PagerDuty excels at alerting, our project focuses more on the autonomous reasoning layer. We are using LangGraph to build a specific diagnostic flow that mimics a Senior Engineer's decision-making process, rather than just aggregating events.



* 2. Shoreline.io
Shoreline specializes in "Incident Automation." It aims to turn manual runbooks into interactive, automated workflows.

Similar Functionalities: Their "AI Handbook" uses RAG (Retrieval-Augmented Generation) to allow engineers to query their own documentation using natural language.

Comparison to our Project: Shoreline is highly focused on executing remediation scripts. Our approach with ChromaDB mirrors their RAG strategy but adds a layer of flexibility by being model-agnostic (Gemini 2.5 Flash-Lite) and deployable via Docker Compose for local or private environments.


* 3. Kubiya.ai
Kubiya is an agentic platform that provides a "Virtual Assistant for DevOps." It integrates with Slack to help developers perform self-service operations.

Similar Functionalities: It uses an agentic framework to understand intent, call tools, and retrieve information from technical documentation.

Comparison to our Project: Kubiya is a SaaS (Software as a Service) product. Our project provides a customizable framework where we can define the exact graph of nodes and conditional edges. This level of granular control over the "Triage Logic" is the core value proposition of our university project.


## 3. User Story Mapping and Product Backlog

### 3.1 Story Mapping

### 3.2 Product Backlog
[Link to backlog](https://github.com/users/nicolas344/projects/3)

### 3.3 Sprint 1 Planning
