# AskMyDocs: a RAG system that shows its work

## Problem

Many document Q&A demos produce an answer without showing which evidence supports it. That makes a correct answer hard to verify and a wrong answer hard to diagnose. AskMyDocs was built to make retrieval quality visible instead of treating the language model as a black box.

## Architecture

AskMyDocs is a Next.js and TypeScript application backed by Supabase Postgres. Uploaded text and PDF content is split into sentence-aware chunks. Each chunk is embedded with Cohere and stored in pgvector alongside a generated Postgres full-text index.

At query time, the system runs vector search and full-text search in parallel. Reciprocal Rank Fusion combines the candidate lists. The top chunks are sent to Groq for a streamed answer. The UI renders citations, the source excerpts, and each chunk's real cosine similarity.

The application supports guest workspaces and optional email-link accounts. Server-side scope checks isolate documents. Zod validation, rate limiting, dependency auditing, unit tests, and GitHub Actions protect the main paths.

## Evaluation

The repository contains a built-in evaluation page rather than relying only on manual testing. It runs deterministic retrieval checks and an LLM judge against the same prompt module used by chat. The project reports 73 unit tests and documents the retrieval and prompt changes that improved measured behavior.

The evaluation also caught several subtle implementation errors: query embeddings were using the wrong Cohere input type, stored chunks could be truncated before embedding, full-text search was too restrictive for natural-language questions, and a UI percentage was presenting RRF rank as if it were cosine similarity.

## Failure cases and limits

The system can still fail when a document has poor extractable text, when the provider reaches a free-tier limit, or when the available context does not contain the answer. It does not claim that citation display proves answer correctness. The README documents the hosted service's rate limits and the supported file types.

## Ayush's contribution

Ayush designed and implemented the end-to-end product: ingestion, chunking, hybrid retrieval, answer streaming, source presentation, evaluation, workspace isolation, validation, rate limiting, deployment, tests, and documentation. The contribution is strongest in the connection between retrieval implementation and measurable behavior: each important engineering decision is tied to a failure mode or a regression check.

## Links

- [Repository](https://github.com/ayush-s-tomar/intellect-docs-ai)
- [Live demo](https://intellect-docs-ai.vercel.app/)
- [Evaluation dashboard](https://intellect-docs-ai.vercel.app/eval)
