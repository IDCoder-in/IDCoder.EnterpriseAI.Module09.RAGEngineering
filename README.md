# Module 09 – Retrieval-Augmented Generation

A chat model does not know your documents. **RAG** (Retrieval-Augmented Generation) finds the right page first and gives it to the model, like an open book in an exam.

This module goes through the whole way, one topic in each lab: from the file on the disk to a safe answer with a source.

```text
files ─▶ text ─▶ chunks ─▶ embeddings ─▶ store          (before)
question ─▶ search ─▶ prompt ─▶ answer with source      (for each question)
```

## How each lab works

Each lab is an **independent lesson about one topic**. It is not a part of a larger project, and you do not need code from any other lab. You can start with the lab that interests you.

Every lab follows the same path:

1. **Context** explains the idea in simple words, with an everyday comparison.
2. Each step starts with a **Concept** box. You read *what* and *why* before you write code.
3. You add **one small file per idea** and run only this part, for example `dotnet run -- 2`.
4. You compare: **without and with** the concept, or several inputs with the same code.
5. **Read the output** explains what you see, including mistakes that models make.
6. **Verification** has checks, small experiments (**Try it**) and the key takeaways.

> **Your output will look different.** Models do not always write the same words. The printed outputs come from real runs with the local model named below. Compare the *pattern*, not each word. Labs or parts that do not call a model are marked, and there your output should match.

## Learning objectives

- Explain RAG, and know when it is the wrong tool.
- Read, clean and cut documents.
- Store embeddings and keep them up to date.
- Find the right chunks and build a good prompt.
- Answer with sources that your program has checked.
- Protect documents from users who may not see them.

## Prerequisites

- You can call a model with `IChatClient` (Module 06).
- You know what an embedding is (Module 08, Labs 01 to 04).

## Setup

You need the **.NET 10 SDK** and an embedding model, and for most labs a chat model. The labs choose a provider in this order:

| Provider | Setting | Embedding model | Chat model |
|---|---|---|---|
| Groq (hosted) | `GROQ_API_KEY` | none, uses OpenAI or Ollama | `openai/gpt-oss-20b` |
| OpenAI (hosted) | `OPENAI_API_KEY` | `text-embedding-3-small` | `gpt-4.1-mini` |
| Ollama (local, free) | nothing | `nomic-embed-text` | `qwen2.5:3b` |

For the local way, install Docker Desktop and run this once:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull nomic-embed-text   # embeddings
docker exec learnpath-ollama ollama pull qwen2.5:3b        # chat
```

Later, `docker start learnpath-ollama` is enough.

> **Scores are not universal.** Each embedding model has its own scale. A limit such as 0.5 fits `nomic-embed-text`, and you must find it again for another model. Never mix vectors of two models.

Never write a real API key in a source file. Use environment variables or user secrets.

All example data is in memory or in small files that the labs create. You do not need a database. Module 08, Lab 05 shows how to use PostgreSQL instead. Labs 02 and 03 work without any model.

## Labs

| Lab | The question it answers | What you compare |
|---|---|---|
| 1. [Understanding RAG Architecture](Labs/01-Understanding-RAG-Architecture.md) | What is RAG, and when do I need it? | Model alone and with the right page |
| 2. [Building a Document Ingestion Application](Labs/02-Building-Document-Ingestion-Application.md) | How do documents enter the system? | Without and with a record; duplicates |
| 3. [Extracting Text from PDF, Word and Text Documents](Labs/03-Extracting-Text-From-PDF-Word-And-Text.md) | How do I get text out of PDF and Word? | Reading as text and real extraction |
| 4. [Implementing Document Chunking](Labs/04-Implementing-Document-Chunking.md) | How do I cut documents? | Fixed length, overlap, sections; different sizes |
| 5. [Generating and Storing Document Embeddings](Labs/05-Generating-And-Storing-Document-Embeddings.md) | How do I store embeddings? | Embedding each time and storing once |
| 6. [Implementing Vector-Based Document Retrieval](Labs/06-Implementing-Vector-Based-Document-Retrieval.md) | How do I find the right chunks? | Different top k; with and without a minimum score |
| 7. [Building Your First RAG Application](Labs/07-Building-First-RAG-Application.md) | How do I connect search and model? | Without and with rules; right and wrong page |
| 8. [Implementing Context Construction and Prompt Augmentation](Labs/08-Implementing-Context-Construction-And-Prompt-Augmentation.md) | How do I present the sources to the model? | Loose and structured; old and new rules |
| 9. [Generating Answers with Source Citations](Labs/09-Generating-Answers-With-Source-Citations.md) | How can users check an answer? | Without and with a source; good and false citations |
| 10. [Implementing Document-Level Authorization](Labs/10-Implementing-Document-Level-Authorization.md) | Who may see which document? | Rule in the prompt and filter in the search |
| 11. [Building an Enterprise Knowledge Assistant](Labs/11-Building-Enterprise-Knowledge-Assistant.md) | What does an assistant need besides RAG? | Documents, data or a person |
| 12. [Implementing Incremental Document Indexing](Labs/12-Implementing-Incremental-Document-Indexing.md) | How does the index stay up to date? | Full rebuild and only the difference |

## Recommended learning sequence

Lab 01 explains the idea. Labs 02 to 06 prepare the documents and the search, and Lab 07 connects everything. Labs 08 to 12 are independent topics that you need before real users work with it. Read Lab 10 before you add confidential documents.
