# AI-Powered Document Discovery Platform

**An AI platform for searching, questioning and researching scientific documents, with a source behind every answer.**

*This product was built for Gruve and its clients. Source code, screenshots, and client-specific details are proprietary — this case study describes the architecture and capabilities at a general level.*

## Contents

1. [Overview](#overview)
2. [Quantitative Metrics](#quantitative-metrics)
3. [Technology Stack](#technology-stack)
4. [Key Capabilities](#key-capabilities)
5. [Architecture](#architecture)

## Overview

### The problem

Research teams collect knowledge in papers, reports, meeting minutes, presentations and spreadsheets. Finding and trusting the right information is difficult:

- **Mixed formats.** Some files are digital, some are scanned, and some are mostly tables.
- **Two kinds of search.** A topic question needs search by meaning. An author name or a technical identifier needs an exact match.
- **Slow literature reviews.** One research question can take many searches across internal files and public databases.
- **Low trust in AI answers.** A fluent answer is not useful to a scientist unless its source can be checked. A wrong number can be worse than no answer.
- **Unreliable metadata.** Wrong titles, authors or dates make documents hard to find later.

### What we built

We built a web platform that covers the full path from a raw document to a cited answer:

1. **Add documents.** AI extracts the text and metadata, and a person reviews the result before it is saved.
2. **Search.** Results combine meaning, exact terms and AI reranking.
3. **Ask.** Users question a document and get answers with citations.
4. **Research.** A team of AI agents investigates a larger question across internal documents and public scientific sources. It then produces a report in which claims are checked against their evidence.

Two ideas guided the design: **people approve the important steps**, and **AI output is checked before it is shown**.

## Quantitative Metrics

### System facts

| Metric | Value |
|---|---|
| Automated backend tests | 1,300+ |
| Automated tests for the research agents alone | 300+ |
| Specialised data stores behind one API | 6 |
| Research helper agents running in parallel | Up to 5 |
| Stages of claim verification in each report | 4 |

### Results

| Area | Metric | Value | How it is measured |
|---|---|---|---|
| Usage | Documents processed | `10,000+` | Total documents indexed |
| Usage | Active users per month | `700+` | Unique signed-in users |
| Usage | Research reports completed | `200+` | Finished research runs |
| Time saved | Time to complete a literature review | `3+ days → 5-12 minutes` | Same questions, with and without the platform |
| Search quality | Relevant results in the top 10 | `90%` | Labelled set of test queries |
| Search speed | Median and 95th percentile response time | `3500 ms` | API logs |
| Reports | Median time per report | `5-12 minutes` | Start and finish times |
| Reports | Average model cost per report | `$ 1.30$` | Tokens used and model price |

## Technology Stack

| Area | Technologies |
|---|---|
| **Languages** | Python, TypeScript, SQL, Cypher |
| **Backend** | FastAPI, Pydantic, asyncio, Server-Sent Events, Mangum |
| **Frontend** | React, Vite, Material UI, Tailwind CSS, Redux Toolkit |
| **AI models** | Claude on Amazon Bedrock |
| **Agents** | Strands Agents, tool calling, structured output, native citations |
| **Search and retrieval** | BGE-M3 embeddings, BM25, reciprocal rank fusion, cross-encoder reranking |
| **Document processing** | Amazon Textract, LibreOffice, PyMuPDF, spreadsheet parsers |
| **Databases** | MySQL, Qdrant (vector), Neo4j (graph), Meilisearch (keyword), DynamoDB |
| **DevOps** | Docker, Terraform, Bitbucket Pipelines |
| **Testing and code quality** | pytest, Vitest, Ruff, Gitleaks |

### Cloud services (AWS)

| Service | Used for |
|---|---|
| **Lambda** | API and background research worker |
| **ECS** | Document-ingestion service |
| **Bedrock** | Language models for extraction, chat and research |
| **Bedrock AgentCore** | Web search for research agents |
| **Textract** | Text recognition for scanned pages |
| **S3** | Documents, extracted content and reports |
| **RDS** | Managed MySQL |
| **DynamoDB** | Chat sessions and research job status |
| **SQS** | Queue between upload and indexing |
| **Cognito** | Sign-in |
| **Secrets Manager** | Application secrets |
| **ECR** | Container images |

## Key Capabilities

### 1. Multi-agent research reports

Turns a research question into a structured report with citations.

- **Plan first.** The system asks for clarification when needed and proposes a plan. The user can edit it, and research starts only after approval.
- **Parallel research.** A lead agent divides the work among helper agents. They search internal documents, public scientific databases and, if the user allows it, the web.
- **Shared evidence.** Every useful passage is stored with an identifier, so each statement can be traced to its source.
- **After the report.** Users can ask follow-up questions, share the report, give feedback or export it to Word.

**Tools:** Strands Agents, Claude on Amazon Bedrock, Bedrock AgentCore, AWS Lambda, DynamoDB, S3, python-docx

### 2. Claim verification

Checks a report before the user sees it.

1. The writer model receives only the collected evidence.
2. A second model call judges whether the cited passages support each claim.
3. Code checks that numbers, units, identifiers and quotations appear in those passages.
4. Each section gets a rating for the strength of its evidence.

Claims found to be unsupported are removed. If a section cannot be fully checked, the report says so.

**Tools:** Claude on Amazon Bedrock, Pydantic, rule-based checks in Python

### 3. Hybrid search

Finds documents by meaning and by exact term in one query.

- Vector search finds related ideas, while keyword search finds names, codes and identifiers.
- Rank fusion combines both lists, and a reranking model improves the order of the best results.
- Filters cover fields such as author, year, document type and keyword.
- A separate keyword engine supports typo-tolerant search and sorting by date.

**Tools:** Qdrant, BGE-M3, BM25, cross-encoder reranker, Meilisearch, MySQL

### 4. Chat with a document

Answers questions about a selected document and shows the supporting passages.

- Short documents are given to the model in full. For long ones, the system retrieves the most relevant sections.
- Citations link each answer to the original text.
- Users can return to earlier chats and share them with colleagues.

**Tools:** Claude on Amazon Bedrock, native citations, prompt caching, Qdrant, DynamoDB

### 5. Document ingestion with human review

Turns uploaded files into searchable knowledge.

- Supports PDF, Word, PowerPoint and spreadsheet files.
- Sends scanned pages to text recognition, and removes some watermarks that disturb parsing.
- Uses AI to extract metadata such as title, authors, date and keywords.
- Shows live progress, then lets the user correct the metadata before saving.

**Tools:** FastAPI, Server-Sent Events, Amazon Textract, Claude on Amazon Bedrock, PyMuPDF, LibreOffice, SQS, ECS

### 6. Duplicate and document management

Keeps the collection clean.

- Detects identical files by comparing their content, not their names.
- Lets administrators compare duplicates and choose which to keep.
- Applies updates and deletions across the connected data stores in a controlled order.

**Tools:** SHA-256 hashing, MySQL, Qdrant, Neo4j, S3, React

### 7. Knowledge graph

Connects documents with their authors, keywords, organisations and subjects, which helps users discover related work.

**Tools:** Neo4j, Cypher, Claude on Amazon Bedrock

### 8. Access and data protection

- Email sign-in with a one-time code, and separate administrator permissions.
- Short-lived access limited to a single file during document processing.
- An automatic check on outgoing agent searches, designed to keep internal text out of external queries.

**Tools:** Amazon Cognito, JSON Web Tokens, custom Python guardrails

## Architecture

The platform has three main parts: a **web app**, a **backend API** and a **document-ingestion service**. Long research jobs run in a separate worker, so they do not block the API.

### System diagram

```mermaid
flowchart TB
  USER([Researchers and administrators])

  subgraph CLIENT["Web application"]
    UI["React and TypeScript"]
  end

  subgraph BACKEND["Backend on AWS Lambda"]
    API["FastAPI service<br/>search, chat, files, users"]
    WORKER["Research worker<br/>lead agent and helpers"]
  end

  subgraph INGEST["Ingestion on Amazon ECS"]
    EXTRACT["Document extraction<br/>and indexing"]
  end

  subgraph AI["AI services"]
    LLM["Claude on Amazon Bedrock"]
    RANK["Embedding and<br/>reranking models"]
    OCR["Amazon Textract"]
  end

  subgraph DATA["Data layer"]
    SQL[("MySQL on RDS<br/>main records")]
    VEC[("Qdrant<br/>vector search")]
    GRAPH[("Neo4j<br/>knowledge graph")]
    KEY[("Meilisearch<br/>keyword search")]
    DDB[("DynamoDB<br/>chats and job status")]
    S3[("Amazon S3<br/>files and reports")]
  end

  AUTH["Amazon Cognito"]
  QUEUE["Amazon SQS"]
  PUBLIC["Public scientific databases<br/>and web search"]

  USER --> UI
  UI --> API
  UI -- "live extraction progress" --> EXTRACT
  API --> AUTH
  API --> QUEUE --> EXTRACT
  API -- "starts approved job" --> WORKER
  API --> LLM
  API --> RANK
  API --> DATA
  EXTRACT --> OCR
  EXTRACT --> LLM
  EXTRACT --> DATA
  WORKER --> LLM
  WORKER --> DATA
  WORKER -- "checked queries only" --> PUBLIC
```

*Simplified. Some connections are left out for clarity.*

### How the parts work together

| Flow | Steps |
|---|---|
| **Add a document** | Upload → extract text and metadata → user review → save → index for search |
| **Search** | Query → vector and keyword search → combine → rerank → add document details |
| **Chat** | Question → select document content → generate answer → check and show citations |
| **Research** | Question → plan → user approval → parallel agents → write → verify → cite → report |

### Deployment

- **Backend:** packaged as a Docker image and run on AWS Lambda. The API and the research worker are separate functions, so each has its own time limit and scaling.
- **Ingestion:** runs as containers on Amazon ECS, because document processing can take several minutes.
- **Backend releases:** Bitbucket Pipelines builds versioned images, stores them in Amazon ECR and updates the Lambda functions. It uses temporary AWS credentials, not stored keys.
- **Infrastructure as code:** Terraform manages the DynamoDB tables.
- **Configuration:** application secrets are loaded from AWS Secrets Manager at run time.

### Main design choices

| Choice | Reason | Trade-off |
|---|---|---|
| Separate research worker | Reports take longer than a normal web request | More job states to manage |
| User approval before research | Avoids spending time and money on the wrong question | One extra step |
| Model check plus code check | Each catches errors the other can miss | Some correct claims may be removed |
| Several specialised data stores | Each suits a different kind of search or data | More work to keep them consistent |
| Human review of metadata | Better data leads to better search | Uploads take longer |
