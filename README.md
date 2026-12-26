# Module 09 – Retrieval-Augmented Generation

This module teaches Retrieval-Augmented Generation for enterprise knowledge. You will ingest documents, extract text, chunk content, store embeddings, retrieve relevant passages, and generate answers with citations. Later labs add document authorization, a knowledge assistant, and incremental indexing.

## Learning objectives

- Explain RAG architecture and why retrieval happens before generation.
- Ingest PDF, Word, and text documents.
- Chunk documents and store embeddings.
- Retrieve passages and build an augmented prompt.
- Generate answers that cite sources.
- Enforce document-level authorization.
- Build an enterprise knowledge assistant.
- Index new or changed documents without rebuilding the entire corpus.

## Prerequisites

- ASP.NET Core and data-access experience.
- Embeddings and vector search from Module 08, or equivalent experience generating and querying embeddings.

## Required software and technology

- .NET 10 SDK
- Git
- A chat model from Groq, OpenAI, or Ollama, and an embedding model from OpenAI or Ollama
- PostgreSQL with vector support, or another vector store named in the lab
- Sample PDF, Word, and text files created during the lab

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

Follow the labs in the order listed above. Ingestion, extraction, chunking, and retrieval come before the first full RAG application.
