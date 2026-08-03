# Project overview

Graph Note is a personal knowledge-graph web service for uploading lecture materials, study
materials, and research papers, extracting concepts and relationships, and organizing the accepted
results as a source-linked graph.

The repository is dedicated to Graph Note rather than the wider Learning Hub. The first product
target is a single-user web MVP. Each analysis result is a proposal that the user must accept,
edit, or reject before it becomes canonical graph data.

The MVP flow is:

1. Upload a Korean or English selectable-text PDF.
2. Select one of the lecture-material, research-paper, or general-study templates.
3. Process the document asynchronously with fully local CPU-based models.
4. Review proposed nodes, relationships, and their source evidence.
5. Accept, edit, or reject proposals.
6. Browse the resulting graph and search graph content and source passages.

# Applied AGENTS.md files

- `AGENTS.md`: applies repository-wide and is the highest-precedence instruction file currently
  present. It defines project intent, component boundaries, language-specific code style, data and
  AI invariants, testing standards, prohibited actions, and task completion criteria.

No nested `AGENTS.md` files currently provide more specific subtree rules.

# Technology stack

The following stack is the user-approved target, but no application manifests or source files have
been scaffolded yet:

- Frontend: Next.js and React, managed with pnpm.
- Core API: Java and Spring Boot, built with Gradle Kotlin DSL.
- AI worker: Python, managed with uv.
- Relational and graph-shaped data: PostgreSQL using node and edge tables.
- Vector search: pgvector.
- Object storage: MinIO for local development, with S3 compatibility as a future deployment path.
- Asynchronous jobs: RabbitMQ.
- PDF extraction: PyMuPDF4LLM for selectable-text PDFs.
- Local text generation: a Qwen 4B-class 4-bit GGUF model served through llama.cpp on CPU.
- Local embeddings: `multilingual-e5-small`.
- Local orchestration: Docker Compose.

Exact runtime, framework, library, model, and container image versions are not yet verified.

# Architecture map

The planned repository is a Graph Note-specific monorepo with these logical components:

- `apps/web`: browser UI for document upload, processing status, proposal review, graph browsing,
  source inspection, and search.
- `apps/core-api`: authoritative API for documents, analysis jobs, proposals, accepted graph data,
  and search orchestration.
- `apps/ai-worker`: RabbitMQ consumer for PDF extraction, chunking, template-guided extraction,
  embedding, and proposal generation.
- `infrastructure`: local Docker Compose definitions and service configuration for PostgreSQL,
  pgvector, MinIO, RabbitMQ, and llama.cpp.

These paths are planned and do not exist yet.

# Entry points

Unknown. No frontend, API, worker, migration, or infrastructure entry point exists yet.

# Development commands

No development command has been declared in a manifest, task file, or `AGENTS.md`. Commands must be
added here only after the corresponding project configuration exists.

## Install

Unknown.

## Run

Unknown.

## Test

Unknown.

## Lint

Unknown.

## Format

Unknown.

## Type check

Unknown.

# Project rules from AGENTS.md

Repository-wide rules from `AGENTS.md` include:

- Maintain explicit boundaries between `apps/web`, `apps/core-api`, `apps/ai-worker`, and
  `infrastructure`; communicate through versioned HTTP or message contracts.
- Keep accepted graph mutations inside the Core API and treat worker output as untrusted proposals.
- Preserve source evidence and analysis-version metadata throughout extraction, review, acceptance,
  reprocessing, and deletion.
- Use strict boundary validation, explicit state types, immutable values where practical, safe
  logging, and domain-specific names.
- Make queue handlers idempotent and safe under at-least-once delivery.
- Separate deterministic fast tests from slow container or local-model evaluation and add unit,
  integration, contract, and end-to-end coverage at the applicable boundaries.
- Keep this document synchronized when stable architecture, tooling, commands, or completion
  criteria change.

# Prohibited actions

Repository-wide prohibitions from `AGENTS.md` include:

- Do not send user-derived document content to external LLM, embedding, OCR, or analysis APIs.
- Do not auto-accept AI proposals or allow the worker to mutate accepted graph data.
- Do not discard or fabricate source evidence, confidence data, or analysis-version metadata.
- Do not include scanned-PDF OCR, multi-user authentication, generative question answering, full
  GraphRAG community reporting, or Group Cluster collaboration in the first MVP unless the scope is
  explicitly revised.
- Do not bypass component boundaries with direct database access or shared internal entities.
- Do not commit secrets, model files, uploaded documents, extracted text, embeddings, service data,
  or generated personal content.
- Do not weaken validation or verification to make a check pass, use destructive Git or data
  operations without exact authorization, or claim an unobserved command passed.

# Completion criteria

The first Graph Note MVP is complete when:

- A single user can upload a supported selectable-text PDF and select one of the three built-in
  analysis templates.
- The request is queued and processed asynchronously using only local CPU-based extraction,
  embedding, and language-model components.
- The system preserves page and chunk evidence for every proposed node and relationship.
- The user can accept, edit, or reject proposals before they enter the canonical graph.
- Accepted nodes and relationships can be browsed as a graph, opened with their source evidence,
  and found through keyword or vector-backed search.
- The complete local stack can be started through the repository's future Docker Compose workflow.
- Component and end-to-end verification commands are documented and pass once those commands have
  been defined by the scaffolded projects.

# Important files

- `AGENTS.md`: repository-wide project intent, code style, component boundaries, testing standards,
  prohibited actions, and completion criteria.
- `.agent/project.md`: stable project purpose, target architecture, verified commands, constraints,
  and completion criteria.

No source, manifest, lock, migration, test, or Docker Compose file exists yet.

# Unknowns

- Exact Node.js, pnpm, Next.js, Java, Spring Boot, Gradle, Python, and uv versions.
- Exact PostgreSQL, pgvector, MinIO, RabbitMQ, llama.cpp, and model versions.
- Concrete package names, ports, environment-variable names, and local service health checks.
- Install, run, test, lint, format, type-check, migration, and end-to-end commands.
- Testing frameworks and minimum coverage or quality gates for each component.
- PDF file-size, page-count, parsing-time, and queue-concurrency limits.
- Extraction-quality benchmarks and the final local generation model selected after evaluation.
- Authentication and account migration path after the single-user MVP.
- Production hosting, backup, recovery, observability, and deployment policies.
- Whether component directories will need nested `AGENTS.md` files after scaffolding.

# Last updated

2026-08-03 10:15:14 KST (+0900). This document reflects repository inspection and user-approved
project decisions. No install, run, test, build, migration, lint, format, or type-check command was
executed while updating it.
