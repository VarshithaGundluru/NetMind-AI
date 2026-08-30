
# 🌐 NetMind AI — Multi-Agent Network Troubleshooting Assistant

> An AI-powered enterprise networking assistant built using **Retrieval-Augmented Generation (RAG)**, **Large Language Models (LLMs)**, **Vector Databases**, and **Multi-Agent AI orchestration**.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![RAG](https://img.shields.io/badge/RAG-LangChain-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-Active-success)

---

## Overview

NetMind AI is an intelligent network troubleshooting assistant that helps network engineers diagnose and resolve enterprise networking issues using AI.

Instead of relying on manual documentation searches, NetMind AI retrieves relevant networking knowledge from a vector database and uses specialized AI agents to generate contextual troubleshooting steps.

The project demonstrates how modern AI systems can combine semantic search, LLM reasoning, and agent orchestration to solve real-world infrastructure problems.

---

## Why I Built This Project

Enterprise networking teams often spend significant time searching vendor documentation and troubleshooting recurring issues.

NetMind AI was built to:

* Reduce troubleshooting time using AI.
* Retrieve networking documentation using semantic similarity instead of keyword search.
* Use multiple specialized AI agents instead of a single prompt.
* Generate explainable troubleshooting recommendations.

This project showcases production-oriented AI engineering concepts including **RAG pipelines, embeddings, vector search, FastAPI APIs, and modular agent design.**

---

# Key Features

### Multi-Agent AI Workflow

The system routes every user query through multiple specialized agents.

* Intent Classification Agent
* Retrieval Agent
* Diagnostic Agent
* Resolution Agent

Each agent has a dedicated responsibility, making the system modular and extensible.

### Retrieval-Augmented Generation (RAG)

* Converts networking documents into embeddings.
* Stores embeddings in a vector database.
* Retrieves the most relevant context before calling the LLM.
* Produces grounded responses based on retrieved knowledge.

### Semantic Search

Supports natural language troubleshooting queries like:

* "Why is my OSPF neighbor stuck in INIT state?"
* "Interface GigabitEthernet0/1 keeps going down."
* "BGP session remains in Idle."

### FastAPI Backend

Provides REST APIs for:

* Query processing.
* Health checks.
* Future integration with monitoring systems.

### Enterprise-Oriented Design

* Modular architecture.
* Docker support.
* Environment configuration.
* Test suite.
* API documentation.

---

# System Architecture

```text
                User Query
                    │
                    ▼
          Intent Classification Agent
                    │
                    ▼
            Retriever Agent (RAG)
                    │
     Semantic Search in Vector Database
                    │
                    ▼
            Diagnostic Reasoning Agent
                    │
                    ▼
            Resolution Generation Agent
                    │
                    ▼
              Final AI Response
```

---

# Technology Stack

| Category             | Technologies                              |
| -------------------- | ----------------------------------------- |
| Programming Language | Python 3.11                               |
| Backend API          | FastAPI                                   |
| AI Framework         | LangChain, LangGraph                      |
| Embedding Model      | Sentence Transformers / OpenAI Embeddings |
| Vector Database      | FAISS / ChromaDB                          |
| LLM                  | GPT-4o / Llama                            |
| Data Processing      | NumPy, Pandas                             |
| Environment          | Python Dotenv                             |
| Testing              | Pytest                                    |
| Deployment           | Docker                                    |

---

# Project Structure

```text
NetMind-AI/

README.md
requirements.txt
Dockerfile
docker-compose.yml

app/
    agents/
    rag/
    embeddings/
    vectorstore/
    api/
    utils/

data/
docs/
tests/
assets/
```

Each module is separated to keep the codebase maintainable.

---

# AI Agents

## 1. Intent Agent

Responsibilities:

* Understands networking intent.
* Categorizes the problem.
* Detects routing, switching, interface, security, DNS, DHCP, etc.

Example output:

```json
{
  "category": "Routing",
  "intent": "OSPF Troubleshooting"
}
```

---

## 2. Retriever Agent

Responsibilities:

* Converts query into embedding.
* Performs semantic similarity search.
* Retrieves relevant networking documents.

Example:

Input Query:

> OSPF adjacency not forming.

Retrieved Context:

* Cisco OSPF Neighbor States.
* Area mismatch documentation.
* Hello timer configuration.

---

## 3. Diagnostic Agent

Responsibilities:

* Reads retrieved documentation.
* Identifies possible root causes.
* Explains reasoning.

Example:

Possible root causes:

* Area ID mismatch.
* Authentication mismatch.
* MTU mismatch.

---

## 4. Resolution Agent

Responsibilities:

Generates actionable troubleshooting steps.

Example:

1. Verify interface status.
2. Check Area ID.
3. Verify Hello/Dead timers.
4. Restart adjacency if required.

---

# Retrieval-Augmented Generation Pipeline

1. Load networking documents.
2. Split documents into chunks.
3. Generate embeddings.
4. Store embeddings.
5. Retrieve top-k relevant chunks.
6. Pass retrieved context into LLM.
7. Generate grounded response.

---

# Example Workflow

## User Query

```text
Why is BGP neighbor stuck in Idle state?
```

## Retrieved Knowledge

* ASN mismatch.
* Neighbor IP mismatch.
* ACL blocking TCP 179.

## AI Response

```text
Root Cause:
The BGP neighbor remains in Idle because TCP session establishment failed.

Recommended Actions:

1. Verify remote ASN.
2. Ping neighbor IP.
3. Ensure TCP port 179 is open.
4. Check update-source configuration.
```

---

# API Documentation

## POST `/query`

### Request

```json
{
  "query":"OSPF neighbor stuck in INIT state"
}
```

### Response

```json
{
  "category":"Routing",
  "root_cause":"Area mismatch",
  "resolution":[
    "Verify Area ID",
    "Check Hello timers",
    "Verify authentication"
  ]
}
```

---

## GET `/health`

```json
{
  "status":"healthy"
}
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/NetMind-AI.git

cd NetMind-AI
```

## Create Virtual Environment

```bash
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Environment Variables

Create a `.env` file.

```env
OPENAI_API_KEY=your_api_key

MODEL_NAME=gpt-4o-mini

VECTOR_DB_PATH=data/vectorstore

EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
```

---

# Running the Application

```bash
uvicorn app.main:app --reload
```

Application URL:

```text
http://localhost:8000
```

Swagger Documentation:

```text
http://localhost:8000/docs
```

---

# Example Networking Categories Supported

| Category  | Sample Query                  |
| --------- | ----------------------------- |
| Routing   | OSPF neighbor stuck           |
| Routing   | BGP Idle state                |
| Interface | Ethernet interface down       |
| VLAN      | VLAN communication issue      |
| ACL       | Traffic blocked between VLANs |
| DHCP      | DHCP address not assigned     |
| DNS       | DNS resolution failure        |
| Security  | Firewall denying traffic      |

---

# Testing

Run all tests.

```bash
pytest
```

Example:

```text
tests/test_api.py

tests/test_agents.py

tests/test_rag.py
```

---

# Docker Deployment

## Build Image

```bash
docker build -t netmind-ai .
```

## Run Container

```bash
docker run -p 8000:8000 netmind-ai
```

---

## Docker Compose

```bash
docker compose up --build
```

---

# Future Roadmap

* Conversation memory using LangGraph.
* Cisco IOS device integration.
* SNMP telemetry ingestion.
* Network topology visualization.
* Kubernetes deployment.
* Authentication and user roles.
* Monitoring dashboard.

---

# Project Highlights for Recruiters

This project demonstrates experience with:

* Retrieval-Augmented Generation (RAG).
* Large Language Models.
* Prompt Engineering.
* Vector Databases.
* Semantic Search.
* AI Agent Orchestration.
* REST API Development.
* FastAPI Backend.
* Docker Deployment.
* Python Testing.
* Modular Software Design.

---

# Author

**Varshitha Gundluru**

B.Tech Computer Science Engineering — VIT-AP University

Software Engineer | AI • Python • FastAPI • RAG • LLMs

---

# License

This project is licensed under the MIT License.

