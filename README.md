# Financial Document Intelligence

**An Evidence-Grounded Financial Research Assistant using Retrieval-Augmented Generation (RAG)**

A document intelligence project designed to extract, retrieve, and analyze information from company annual reports using NLP, embeddings, vector search, hybrid retrieval, and Large Language Models.

The goal is to make lengthy financial documents easier to explore while keeping generated answers connected to verifiable source evidence.

## Project Overview

Company annual reports contain important information about revenue, profitability, operating performance, business risks, and management commentary. However, manually searching hundreds of pages to answer specific questions can be time-consuming.

This project explores a RAG-based approach to financial document analysis.

Users can ask questions about financial reports and retrieve relevant passages that support the generated answers, including source-page references.

### Key Capabilities

- PDF ingestion and document processing.
- Structure-aware document chunking.
- Text embeddings and FAISS vector indexing.
- Semantic search and BM25 keyword retrieval.
- Hybrid retrieval using Reciprocal Rank Fusion (RRF).
- Evidence-grounded answer generation using a local LLM.
- Source citation validation.
- Retrieval evaluation using labelled questions.
- Interactive Streamlit interface.

## System Architecture

```text
Financial Annual Report (PDF)
           |
           v
    Document Ingestion
        (Docling)
           |
           v
   Structure-Aware Chunking
   + Page and Section Metadata
           |
           v
      Text Embeddings
           |
           v
       FAISS Index
           |
      +----+----+
      |         |
      v         v
 Vector Search  BM25 Search
      |         |
      +----+----+
           |
           v
 Reciprocal Rank Fusion
           |
           v
    Ranked Evidence
           |
           v
     Local LLM (Ollama)
           |
           v
   Grounded Answer
   + Source Citations
           |
           v
    Streamlit Interface
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Docling | PDF and document processing |
| Sentence Transformers | Text embeddings |
| FAISS | Vector similarity search |
| BM25 | Keyword-based retrieval |
| Reciprocal Rank Fusion | Combining retrieval results |
| Ollama | Local LLM inference |
| Streamlit | Interactive application |
| uv | Python dependency management |
| Pytest | Automated testing |

## Project Structure

```text
Financial-Document-Intelligence/
│
├── evaluation/
│   └── retrieval_questions.json
│
├── src/
│   └── financial_report_assistant/
│       ├── app.py
│       ├── ingest.py
│       ├── chunk_document.py
│       ├── build_index.py
│       ├── search.py
│       ├── hybrid_search.py
│       ├── generate_answer.py
│       ├── evaluate_retrieval.py
│       └── __init__.py
│
├── tests/
│   ├── test_chunk_document.py
│   ├── test_evaluate_retrieval.py
│   ├── test_generate_answer.py
│   └── test_hybrid_search.py
│
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
└── README.md
```

## Setup and Installation

### Prerequisites

- Python 3.13 or compatible version specified by the project.
- Git.
- uv package manager.
- Ollama for local LLM inference.

### 1. Clone the repository

```bash
git clone https://github.com/SATYA003L/Financial-Document-Intelligence.git
cd Financial-Document-Intelligence
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Install and configure Ollama

Install Ollama from:

https://ollama.com/

Download a supported local model. For example:

```bash
ollama pull qwen2:7b
```

Check the installed model:

```bash
ollama list
```

## Document Processing Pipeline

The application follows these stages:

1. **Ingestion:** Convert financial PDF documents into structured representations.
2. **Chunking:** Divide documents into meaningful sections while preserving page and heading information.
3. **Embedding:** Generate vector representations of document chunks.
4. **Indexing:** Store embeddings in a FAISS index.
5. **Retrieval:** Retrieve relevant passages through semantic and keyword search.
6. **Ranking:** Combine retrieval rankings using Reciprocal Rank Fusion.
7. **Generation:** Use retrieved evidence to generate answers with a local LLM.
8. **Citation:** Connect generated answers to their supporting document passages.

## Evaluation

Retrieval performance can be assessed using manually verified questions and relevant document-chunk labels.

The existing evaluation framework includes:

| Metric | Purpose |
|---|---|
| Hit Rate@K | Measures whether at least one relevant passage is retrieved |
| Recall@K | Measures the proportion of relevant passages retrieved |
| MRR | Measures how highly the first relevant result is ranked |

Evaluation results will be documented after running experiments on real company annual reports.

## Real-World Financial Document Experiments

The next development phase will use publicly available annual reports from companies such as:

- Infosys
- Tata Consultancy Services (TCS)

The experiments will investigate questions involving:

- Revenue and revenue growth.
- Operating profit and margins.
- Net profit.
- Business segment performance.
- Management discussion and analysis.
- Business risks and financial disclosures.

Official document sources:

- [Infosys Annual Reports](https://www.infosys.com/investors/reports-filings/annual-report/annual-reports.html)
- [TCS Investor Relations](https://www.tcs.com/investor-relations)

Actual experimental results, document statistics, retrieval metrics, answer quality, and citation accuracy will be added after testing.

## Future Improvements

- Multi-company and multi-year financial document analysis.
- Financial table extraction and numerical comparison.
- Improved chunking strategies.
- Hybrid retrieval optimization.
- Retrieval reranking.
- More comprehensive RAG evaluation.
- Citation verification and hallucination reduction.
- Financial research dashboard.

## Disclaimer

This project is developed for educational and research purposes. It does not provide financial, investment, tax, or legal advice. Generated answers should always be verified against the original source documents.

## Acknowledgements

This project is based on and adapted from the original [Financial Report Assistant](https://github.com/gautamikh/financial-report-assistant) repository.

Further experiments, documentation, and improvements will be maintained in this repository.
