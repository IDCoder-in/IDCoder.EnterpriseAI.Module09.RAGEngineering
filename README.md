# Module 09 – Retrieval-Augmented Generation

This module builds a local Northwind Knowledge Operations Platform. Warehouse, finance, and support staff ask questions about live orders and newly arrived documents. The platform stores operational data in SQL Server, document vectors in PostgreSQL with pgvector, caches recent retrievals in Redis, embeds text with Ollama, and generates answers with Groq when `GROQ_API_KEY` is set, otherwise with Ollama.

Each lab is a self-contained slice of that platform. Later labs add ingestion, extraction, chunking, retrieval, citations, authorization, a knowledge API, and near-real-time incremental indexing.

## Learning objectives

- Explain RAG architecture and why retrieval happens before generation.
- Run the local services the platform needs: Docker, SQL Server, PostgreSQL, Redis, and Ollama.
- Ingest packing notes, SOPs, and invoices as they arrive.
- Extract text from PDF, Word, and text documents.
- Chunk documents and store embeddings in PostgreSQL.
- Retrieve passages and combine them with live SQL Server order facts.
- Generate answers that cite sources.
- Enforce document-level authorization.
- Host an enterprise knowledge assistant API.
- Index new or changed documents without rebuilding the entire corpus.

## Prerequisites

- ASP.NET Core and data-access experience.
- Embeddings and vector search from Module 08, or equivalent experience generating and querying embeddings.
- Docker Desktop running.

## Required software and technology

- .NET 10 SDK
- Git
- Docker Desktop
- SQL Server container `learnpath-sql` on `localhost,1433`
- PostgreSQL with pgvector container `learnpath-pgvector` on `localhost:5433`
- Redis container `learnpath-redis` on `localhost:6379`
- Ollama container `learnpath-ollama` with `nomic-embed-text` and `llama3.2:1b`
- A Groq API key for hosted chat, or Ollama for local chat
- Sample PDF, Word, and text files created during the lab

Start the local services before a lab that names them:

```powershell
docker start learnpath-sql
docker start learnpath-pgvector
docker start learnpath-redis
docker start learnpath-ollama
```

If a container does not exist yet, create it with the commands in the LearnPath setup document.

## Labs

1. [Understanding RAG Architecture](Labs/01-Understanding-RAG-Architecture.md)
2. [Building a Document Ingestion Application](Labs/02-Building-Document-Ingestion-Application.md)
3. [Extracting Text from PDF, Word and Text Documents](Labs/03-Extracting-Text-From-PDF-Word-And-Text.md)
4. [Implementing Document Chunking](Labs/04-Implementing-Document-Chunking.md)
5. [Generating and Storing Document Embeddings](Labs/05-Generating-And-Storing-Document-Embeddings.md)
6. [Implementing Vector-Based Document Retrieval](Labs/06-Implementing-Vector-Based-Document-Retrieval.md)
7. [Building Your First RAG Application](Labs/07-Building-First-RAG-Application.md)
8. [Implementing Context Construction and Prompt Augmentation](Labs/08-Implementing-Context-Construction-And-Prompt-Augmentation.md)
9. [Generating Answers with Source Citations](Labs/09-Generating-Answers-With-Source-Citations.md)
10. [Implementing Document-Level Authorization](Labs/10-Implementing-Document-Level-Authorization.md)
11. [Building an Enterprise Knowledge Assistant](Labs/11-Building-Enterprise-Knowledge-Assistant.md)
12. [Implementing Incremental Document Indexing](Labs/12-Implementing-Incremental-Document-Indexing.md)

## Recommended learning sequence

Follow the labs in the order listed above. Start the local Docker services before Lab 01. Ingestion, extraction, chunking, and retrieval come before the first full RAG application. Labs 11 and 12 run the near-real-time knowledge platform.
