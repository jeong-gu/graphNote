# Graph Note Repository Instructions

## Scope and precedence

- This file applies to the entire repository.
- A nested `AGENTS.md` may add or override rules only for its directory subtree.
- When instructions conflict, follow the most specific applicable file and report unresolved
  conflicts instead of inventing a compromise.
- Keep `.agent/project.md` synchronized when stable architecture, tools, commands, or completion
  criteria change. Active task status does not belong in that file.

## Project intent

- Build a personal knowledge-graph web service for lecture materials, study materials, and research
  papers.
- The first MVP supports one user and Korean or English selectable-text PDFs.
- The user selects one of three extraction templates: lecture material, research paper, or general
  study material.
- AI-generated nodes and relationships are proposals. Only user-approved results become canonical
  graph data.
- Preserve source traceability from every proposal and accepted graph item to its document, page,
  section, and chunk.
- Run language-model and embedding inference locally on CPU. Do not send document-derived content
  to an external AI service.

## Planned component boundaries

- `apps/web` owns browser presentation, interaction state, accessibility, and calls to the Core API.
  It must not connect directly to PostgreSQL, RabbitMQ, object storage, or llama.cpp.
- `apps/core-api` owns documents, job requests, proposal review, accepted graph state, and public API
  contracts. It is the only component allowed to make accepted graph mutations.
- `apps/ai-worker` owns deterministic PDF extraction, chunking, embedding, template-guided local LLM
  extraction, and proposal production. It must never accept proposals on the user's behalf.
- `infrastructure` owns local service configuration and operational wiring. Keep business decisions
  out of infrastructure configuration.
- Cross-component communication must use explicit, versioned HTTP or message contracts. Do not
  share internal ORM entities, framework models, or mutable implementation types across components.

## General code style

- Use UTF-8, LF line endings, and the formatter configured for the affected component.
- Prefer clear domain terms such as `Document`, `AnalysisRun`, `Proposal`, `ConceptNode`, `Edge`, and
  `Evidence`; avoid generic names such as `Manager`, `Helper`, `Data`, or `Common` without a precise
  role.
- Keep functions and classes cohesive. Extract a new abstraction only when it owns a stable concept
  or removes meaningful duplication.
- Make states and transitions explicit with enums or sealed types. Do not scatter status strings or
  relation-type strings through the codebase.
- Validate data at system boundaries and keep internal types stricter than external input types.
- Prefer immutable values and explicit return types. Avoid hidden global state and temporal coupling.
- Handle expected failures explicitly and expose actionable error information without leaking
  document content, prompts, credentials, filesystem paths, or stack traces.
- Log identifiers, durations, state transitions, and error categories. Do not log full document
  text, extracted chunks, model prompts, embeddings, secrets, or personal content.
- Comment decisions and invariants, not syntax. Delete stale comments when behavior changes.
- Keep changes scoped to the active task and preserve unrelated user changes.

## Frontend style

- Use TypeScript in strict mode. Do not introduce `any` when a concrete, generic, or `unknown` type
  can express the boundary.
- Use function components and keep server, client, and browser-only boundaries explicit.
- Keep remote data in the selected query/cache layer and local interaction state close to the
  component that owns it. Do not duplicate authoritative server state in global client stores.
- Treat loading, empty, failure, retry, and long-running processing states as first-class UI states.
- Use semantic HTML, keyboard-operable controls, visible focus states, and accessible names for
  graph and review interactions.
- Keep generated API types or schemas traceable to the authoritative API contract; do not maintain
  silent handwritten duplicates.

## Java and Spring style

- Package by business capability before technical layer. Keep module APIs small and hide internal
  implementation packages.
- Use constructor injection. Do not use field injection or service-locator access.
- Keep transaction boundaries in application services and make state-changing use cases explicit.
- Do not access another module's repository, table, or JPA entity directly. Use its published
  application API or an internal event.
- Do not expose JPA entities from controllers or public module APIs. Use purpose-specific request,
  response, command, and result types.
- Keep domain decisions out of controllers, persistence adapters, and message listeners.
- Use database migrations for every schema change. Never depend on automatic destructive schema
  updates.

## Python worker style

- Use type annotations for public functions and data flowing between pipeline stages.
- Use explicit schema models for message payloads, extraction templates, LLM output, and proposals.
- Keep PDF extraction, chunking, embedding, LLM extraction, validation, and proposal assembly as
  independently testable stages.
- Require schema-constrained LLM output and validate it before producing a proposal.
- Treat model output as untrusted input. Normalize and validate identifiers, relation types,
  evidence references, lengths, and required fields.
- Make job handlers idempotent and safe under at-least-once delivery. Retrying a job must not create
  duplicate analysis runs or duplicate proposals.
- Record model, prompt, template, parser, and embedding versions with each analysis run.
- Separate fast deterministic tests from slow local-model evaluations. The default test suite must
  not require downloading or running an LLM.

## Data and AI invariants

- Original PDFs belong in object storage; authoritative metadata and processing state belong in the
  Core API's database.
- Every chunk must retain its document revision, page range, section path, and stable source
  locator.
- Every proposed node and edge must include supporting evidence. A relation without evidence is not
  eligible for acceptance.
- Accepted graph data and pending proposals are distinct lifecycle states and storage concepts.
- Proposal acceptance must be atomic and auditable, including reviewer action, timestamp, and the
  resulting canonical identifiers.
- Reprocessing a document creates a new versioned analysis run. It must not silently overwrite a
  previously reviewed graph.
- Deletion workflows must account for the PDF, chunks, embeddings, analysis runs, proposals, and
  accepted graph references; do not leave inaccessible orphan data.

## Testing standards

- Add or update tests for every behavior change. A source change without relevant verification is
  incomplete unless the limitation is explicitly documented.
- Prefer the smallest useful test first, then add integration coverage at real component boundaries.
- Frontend unit/component tests must cover important interaction states and accessibility behavior.
- Core API unit tests must cover domain transitions and authorization or validation rules; database,
  migration, messaging, and object-storage adapters require integration tests.
- Worker unit tests must use fixed PDF/text fixtures and deterministic model-response fixtures.
- Add contract tests for HTTP payloads and RabbitMQ messages so producer and consumer schemas cannot
  drift silently.
- Maintain at least one end-to-end happy path for upload through proposal review and graph browsing,
  plus failure paths for invalid PDF, extraction failure, invalid model output, retry, and rejection.
- Slow tests that require containers or a local model must be clearly tagged and documented. Do not
  hide them inside the default fast unit-test command.
- Do not introduce an arbitrary coverage percentage until the repository config defines one. Review
  uncovered branches in new domain and failure-handling code instead.
- Run the nearest affected tests, formatter check, lint, and type check documented by the component.
  Run broader verification when contracts, migrations, shared configuration, or end-to-end flows
  change.

## Prohibited actions

- Do not call external LLM, embedding, OCR, or document-analysis APIs with user-derived content.
- Do not auto-accept AI proposals, infer user approval, or let the AI worker mutate accepted graph
  tables.
- Do not drop or fabricate evidence, page references, confidence data, or analysis-version metadata.
- Do not add scanned-PDF OCR, multi-user authentication, generative Q&A, full GraphRAG community
  reporting, or Group Cluster collaboration without an explicit scope change.
- Do not bypass component boundaries with direct database access or cross-module entity imports.
- Do not commit secrets, local model files, uploaded documents, extracted document text, embeddings,
  database volumes, queue data, or generated personal content.
- Do not disable or weaken tests, lint, type checking, migrations, or safety validation merely to
  make a check pass.
- Do not perform destructive Git operations, rewrite user changes, or delete persistent data unless
  the user explicitly authorizes the exact action and target.
- Do not add a new database, broker, framework, runtime service, or external dependency when the
  existing stack can meet the requirement with comparable clarity.
- Do not claim a command passed unless it was executed and its result was observed.

## Completion criteria

A task is complete only when all applicable items below are satisfied:

- The requested behavior and its failure states match the approved requirements.
- Component boundaries and the data and AI invariants in this file remain intact.
- New public HTTP, message, schema, configuration, and migration contracts are documented and
  backward compatibility is addressed where relevant.
- Relevant unit, integration, contract, and end-to-end tests are added or updated and the required
  documented checks pass.
- Formatting, lint, type checking, migration validation, and build checks pass for affected
  components when those commands exist.
- Long-running jobs expose observable state, actionable errors, safe retry behavior, and
  idempotency where applicable.
- User-facing flows include loading, empty, success, failure, and recovery behavior and meet the
  accessibility rules above.
- No secret, private document content, model artifact, generated data, or unrelated file change is
  included.
- Stable changes to architecture, tools, commands, or project-wide completion criteria are reflected
  in `.agent/project.md`.
- The final handoff lists the changed behavior, verification performed, and any remaining limitation
  without overstating completion.
