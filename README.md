# Multimodal Knowledge Graph RAG Agent

A **Multimodal Retrieval-Augmented Generation (RAG)** system that combines **Vision-Language Models (VLMs)**, **Knowledge Graphs**, and **Vector Databases** to enable intelligent querying of long-form video content. The platform transforms video and subtitle information into a structured knowledge graph while leveraging semantic search to provide accurate, context-aware responses.

---

# Overview

Traditional video retrieval systems rely only on semantic embeddings, which often miss relationships between entities, events, and characters.

This project introduces a **Hybrid Graph RAG architecture** that combines:

* Vision-Language Models (VLMs)
* Neo4j Knowledge Graph
* Qdrant Vector Database
* LangChain Agents
* Large Language Models (LLMs)

The result is a retrieval system capable of understanding both **semantic similarity** and **structured relationships**, producing more accurate and explainable responses.

---

# Key Features

* Multimodal Retrieval-Augmented Generation (RAG)
* Video Understanding using Vision-Language Models
* Knowledge Graph Construction using Neo4j
* Semantic Vector Search using Qdrant
* Hybrid Graph + Vector Retrieval
* Automatic Video Chunking
* Subtitle Alignment
* Person-Grounded Video Captioning
* Context-Aware Question Answering
* Knowledge Graph Reconstruction (Self-Learning)
* Docker-Based Deployment

---

# Technology Stack

## Programming

* Python

## AI & LLM

* LangChain
* Vision-Language Models (Qwen VL)
* Gemini
* Groq APIs

## Knowledge Graph

* Neo4j

## Vector Database

* Qdrant
* FAISS

## Cloud & Deployment

* Docker
* Docker Compose

## Multimedia

* FFmpeg

---

# Problem Statement

Searching information inside long videos is difficult because traditional retrieval systems only rely on semantic similarity and fail to understand relationships between people, events, and objects.

This project solves the problem by converting unstructured video content into a structured knowledge graph while maintaining semantic embeddings for hybrid retrieval.

---

# System Architecture

```text
                     Video Input
                          │
                          ▼
                Video Preprocessing
        (FFmpeg + Subtitle Alignment)
                          │
                          ▼
              Vision-Language Model
          (Scene & Character Captioning)
                          │
          ┌───────────────┴───────────────┐
          ▼                               ▼
 Knowledge Graph                    Vector Embeddings
     (Neo4j)                           (Qdrant)
          │                               │
          └───────────────┬───────────────┘
                          ▼
              Hybrid Retrieval Engine
          (Graph + Semantic Search)
                          │
                          ▼
                 Large Language Model
                          │
                          ▼
                 Context-Aware Answer
```

---

# Workflow

## 1. Video Preprocessing

The system first processes raw videos.

Tasks include:

* Splitting long videos into 1-minute clips
* Subtitle alignment
* Metadata extraction
* Timestamp synchronization

FFmpeg is used to efficiently split videos without re-encoding.

---

## 2. Vision-Language Captioning

Each video chunk is analyzed using a Vision-Language Model.

The generated captions include:

* Scene description
* Characters present
* Objects
* Actions
* Contextual dialogue

The system supports **person-grounded captioning**, where reference images are used to identify known characters consistently across video segments.

---

## 3. Knowledge Graph Construction

The generated captions are converted into structured graph data.

LangChain's **LLMGraphTransformer** extracts:

* Entities
* Relationships
* Events

These are stored in **Neo4j**, enabling efficient relationship-based retrieval.

Example:

```text
John
 │
 │ speaks_to
 ▼
Alice

Alice
 │
 │ enters
 ▼
Room 2
```

---

## 4. Vector Indexing

Each caption is converted into embeddings and stored in **Qdrant**.

Vector search enables semantic retrieval for queries that cannot be answered directly from the graph.

---

## 5. Hybrid Retrieval

The retrieval pipeline combines graph reasoning with semantic search.

Workflow:

1. User submits a natural language query.
2. GraphCypherQAChain converts it into a Cypher query.
3. Neo4j retrieves structured knowledge.
4. If graph results are insufficient, the system performs semantic retrieval using Qdrant.
5. Retrieved context is passed to the LLM to generate the final answer.

---

## 6. Knowledge Graph Reconstruction

A unique feature of the system is its ability to continuously improve the knowledge graph.

If information is retrieved through vector search but is missing from Neo4j:

* New entities are extracted
* Relationships are generated
* Missing graph nodes are inserted

This enables the graph to become more complete over time.

---

# Installation

## Prerequisites

* Python 3.12
* Docker
* Docker Compose
* FFmpeg

---

## Install Dependencies

Using **uv**

```bash
uv sync
```

Or using pip

```bash
pip install -r requirements.txt
```

---

## Start Databases

```bash
docker-compose up -d
```

Services:

* Neo4j → http://localhost:7474
* Bolt → 7687
* Qdrant → http://localhost:6333

---

# API Workflow

## Build Knowledge Graph

```bash
python index_data.py
```

---

## Query Knowledge Graph

```bash
python query_knowledge_graph.py
```

# Future Enhancements

* Automatic Face Recognition & Clustering
* Speaker Identification
* Whisper-based Automatic Speech Recognition
* Multi-Agent Retrieval Pipeline
* Graph Visualization Dashboard
* Distributed Processing for Large Video Collections
* Real-Time Video Streaming Support
M.Tech Integrated Software Engineering
Vellore Institute of Technology (VIT)

Interested in Artificial Intelligence, Generative AI, Knowledge Graphs, Computer Vision, and Production-Scale AI Systems.
