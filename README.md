# RepoLens

**AI-Powered Codebase Analysis & RAG Platform**

---

### Project Metadata

| Field | Detail |
|---|---|
| **Project Name** | RepoLens (repolens) |
| **Current Version** | 0.1.0 |
| **Architectural Model** | Full-Stack Next.js Application (Server Actions + Route Handlers + RAG Engine) |
| **Primary Languages** | TypeScript, JavaScript, SQL |
| **Target Runtime** | Node.js 20+ |
| **Last Updated** | November 2026 |

---

### Business Problem Solved
Engineering teams, technical leads, and code reviewers frequently spend hours navigating unfamiliar codebases, assessing structural patterns, spotting potential security issues, and diagnosing quality concerns. Manual repository reviews are time-consuming and lack interactive, line-grounded question answering.

### Target Users
- **Software Engineers & Technical Leads**: Reviewing repository structure, dependencies, and code health signals.
- **Code Reviewers**: Auditing repositories for common vulnerability patterns and code complexity hotspots.
- **Engineering Managers**: Tracking project health scores and onboarding complexity.
- **Developers**: Interactively exploring code with line-grounded conversational AI.

### Business Value
- **Automated Repository Analysis**: Automates repository ingestion, AST-based chunking (with pure-JavaScript syntax fallback), cloud vector embedding, and health report generation.
- **Grounded AI Retrieval (RAG)**: Reduces unsupported AI responses by grounding answers in retrieved repository code chunks and providing file and line references for verification.
- **Multi-Source Ingestion**: Supports direct GitHub repository imports (via OAuth token authorization) and ZIP archive uploads.
- **Tiered SaaS Architecture**: Includes Stripe Checkout, Customer Portal, and plan quota enforcement.

---
<img width="1897" height="900" alt="Screenshot 2026-11-28 110739" src="https://github.com/user-attachments/assets/ad4615df-d6b3-4cc1-a8ca-5b9fb8e5a4db" />

---

## Table of Contents

- [1 Executive Summary](#1-executive-summary)
- [2 Project Overview](#2-project-overview)
- [3 Technology Stack](#3-technology-stack)
- [4 System Architecture](#4-system-architecture)
- [5 Repository Structure](#5-repository-structure)
- [6 Features](#6-features)
- [7 UI Screenshots](#7-ui-screenshots)
- [8 Database Design](#8-database-design)
- [9 Entity Relationship Diagram](#9-entity-relationship-diagram)
- [10 Security](#10-security)
- [11 Authentication](#11-authentication)
- [12 API Documentation](#12-api-documentation)
- [13 Third-party Services](#13-third-party-services)
- [14 Environment Variables](#14-environment-variables)
- [15 Major Dependencies](#15-major-dependencies)
- [16 Installation Guide](#16-installation-guide)
- [17 Deployment](#17-deployment)
- [18 Request Lifecycle](#18-request-lifecycle)
- [19 Performance](#19-performance)
- [20 Security Review](#20-security-review)
- [21 Challenges & Engineering Decisions](#21-challenges--engineering-decisions)
- [22 Future Improvements](#22-future-improvements)
- [23 Developer Notes](#23-developer-notes)

---

## 1 Executive Summary

RepoLens is a developer tool built with Next.js 16, React 19, TypeScript, PostgreSQL (`pgvector`), and Prisma. It automates the extraction, AST parsing (Tree-sitter), cloud vector embedding (OpenRouter `text-embedding-3-small`, 384 dimensions; local `@xenova/transformers` all-MiniLM-L6-v2 as fallback), and LLM-assisted review (OpenRouter) of JavaScript and TypeScript repositories.

The system computes category health scores across architecture, security, performance, code quality, and testing by combining static heuristics with structured LLM review. It surfaces prioritized issue lists and exposes a RAG-backed conversational interface alongside an interactive code explorer. User identity is managed via Auth.js (supporting Google OAuth, GitHub OAuth, and email/password credentials), and subscription billing is handled through Stripe.

---

## 2 Project Overview

### Objective
Provide automated static analysis, structural code chunking, and contextual conversational querying for JavaScript and TypeScript repositories using fast cloud embeddings with a local fallback.

### Scope
- Parsing and chunking `.js`, `.jsx`, `.ts`, and `.tsx` source files with architectural relevance prioritization.
- Filtering build artifacts, dependencies, and binary assets (`node_modules`, `.git`, `.next`, `dist`, `build`, `coverage`, lockfiles).
- Cloud-first 384-dimensional vector embedding via OpenRouter (`openai/text-embedding-3-small`), with local `@xenova/transformers` (all-MiniLM-L6-v2) as a fallback for environments without API access.
- Cosine similarity vector search inside PostgreSQL using the `pgvector` extension.
- Structured LLM evaluation for category summaries and prioritized issues via OpenRouter (`meta-llama/llama-3.3-70b-instruct`).
- Streaming conversational assistant with metadata-linked source citations.

### Primary Modules
1. **Ingestion & Extraction Engine**: GitHub API zipball streaming and concurrent in-memory JSZip decompression with size constraints.
2. **Parser & Chunking Pipeline**: Tree-sitter structural AST parsing with safe dynamic loading and a pure-JavaScript syntax-aware fallback (`chunkSourceFileViaSyntax`), priority file scoring (`scoreChunkPriority`), and a 32-chunk high-signal budget prioritized for fast serverless execution.
3. **Vector & RAG Subsystem**: Cloud embedding pipeline (OpenRouter `text-embedding-3-small`, 384-dim; local MiniLM fallback) with PostgreSQL vector distance querying (`<=>`). Client-side analysis fires exactly once on mount via a stable `stateRef` mirror, preventing stale-closure bugs across poll ticks.
4. **Health Review Engine**: Deterministic static metric extraction combined with structured LLM review via OpenRouter (`meta-llama/llama-3.3-70b-instruct`) with high-signal chunk budget optimization.
5. **Staged Analysis & Timeout Watchdog**: Resumable 2-stage pipeline (`stage=knowledge` -> `stage=report`) with automated client orchestration, active batch heartbeats, in-memory repository caching, and one-click resumption.
6. **Unified Workspace Navigation**: Standardized 5-tab subnavigation bar (`ProjectNav`) with active route highlighting across Overview, Health Report, Issues, Code Explorer, and AI Chat.
7. **Subscription & Quota Manager**: Stripe billing integration with daily analysis quotas and rate limiting.
8. **Project Management & Deletion**: Dedicated REST endpoints and interactive confirmation dialogs (`ConfirmDialog`) with relational transaction cascades for project and chunk deletion.

### Target Audience & Use Cases
- **Repository Audits**: Evaluating third-party or legacy codebases prior to refactoring or integration.
- **Developer Onboarding**: Assisting engineers in exploring unfamiliar architectures through grounded chat.
- **Pre-Release Code Reviews**: Identifying file complexity outliers and potential hardcoded secret patterns.

---

## 3 Technology Stack

### Core Platform
| Layer | Technology | Version | Purpose |
|---|---|---|---|
| **Framework** | Next.js (App Router, Turbopack) | 16.3.1 | Full-stack routing, Server Actions, API routes |
| **Language** | TypeScript | 5.x | Static typing across server and client |
| **Runtime** | Node.js | 20+ | Backend execution runtime |
| **Frontend UI** | React | 19.2.8 | UI component tree |
| **Styling** | Tailwind CSS / CSS Variables | 4.x | Design tokens, full-width responsive layout |
| **UI Components** | shadcn/ui (Base UI / Radix primitives) | 4.18.0 | Modal dialogs, tabs, progress indicators |
| **Icons** | Lucide React | 1.31.0 | UI icon set |
| **Syntax Highlighting** | react-syntax-highlighter | 16.1.1 | Code explorer syntax display |

### Data & Storage
| Layer | Technology | Purpose |
|---|---|---|
| **Database** | PostgreSQL | Relational data store |
| **Vector Extension** | pgvector | 384-dimensional vector storage and cosine distance (`<=>`) queries |
| **ORM** | Prisma Client & Prisma Pg Adapter | Database schema modeling, migrations, and query execution |
| **Driver** | `pg` (node-postgres) | Connection pool management |

### AI & Analysis
| Layer | Technology | Purpose |
|---|---|---|
| **LLM Inference** | OpenRouter (via `@openrouter/ai-sdk-provider`) | High-capacity LLM inference (`meta-llama/llama-3.3-70b-instruct`) |
| **AI Framework** | Vercel AI SDK (`ai`, `@ai-sdk/react`) | Structured object generation and streaming UI responses |
| **Embeddings** | OpenRouter (`text-embedding-3-small`) / `@xenova/transformers` (`all-MiniLM-L6-v2`) | Cloud-first 384-dimensional vector embeddings with local MiniLM fallback |
| **Parsing** | Tree-sitter (`tree-sitter-javascript`, `tree-sitter-typescript`) & Pure-JS Syntax Chunker | Concrete syntax tree parsing and code block boundary extraction with fallback |
| **Archive Ingestion** | JSZip | Concurrent in-memory ZIP archive decompression |

### Authentication & Billing
| Layer | Technology | Purpose |
|---|---|---|
| **Auth** | Auth.js (NextAuth v5 beta) | Session management, JWTs, OAuth, Credentials |
| **Password Hashing** | bcryptjs | Password hashing for email credentials |
| **Token Encryption** | Node.js `crypto` (`aes-256-gcm`) | Symmetric encryption of stored GitHub OAuth access tokens |
| **Billing** | Stripe Node SDK | Checkout sessions, billing portal, webhook handling |

### Testing & Quality Assurance
| Layer | Technology | Purpose |
|---|---|---|
| **Unit & Integration** | Vitest 4.x | Unit tests for metrics, filters, chunking, and billing |
| **End-to-End Testing** | Playwright 1.62.x | Browser smoke tests for landing and authentication pages |
| **Linting** | ESLint 9.x | Static code quality enforcement |

---

## 4 System Architecture

The application is structured as a full-stack Next.js system. Analysis is executed asynchronously within request handlers, writing incremental progress steps to PostgreSQL while the client polls for status updates.

### System Architecture Diagram

```text
+--------------------------------------------------------------------------------------------------+
|                                        Client Browser                                            |
|  +---------------------------+  +---------------------------+  +------------------------------+  |
|  |   Landing & Auth Views    |  |   Dashboard & Projects    |  |   Code Explorer & AI Chat    |  |
|  +-------------+-------------+  +-------------+-------------+  +--------------+---------------+  |
+----------------|------------------------------|-------------------------------|------------------+
                 | HTTPS                        | Server Actions / HTTP         | SSE / AI Stream
                 v                              v                               v
+--------------------------------------------------------------------------------------------------+
|                                    Next.js Application Server                                    |
|                                                                                                  |
|  +------------------------+  +--------------------------+  +----------------------------------+  |
|  |   Auth.js (v5 Beta)    |  |   Server Action Layer    |  |     API Route Handlers           |  |
|  |  - Google / GitHub Auth|  |  - Project CRUD / Retry  |  |  - /api/chat (RAG Stream)        |  |
|  |  - Credentials / JWT   |  |  - Stripe Portal Actions |  |  - /api/projects/:id/analyze     |  |
|  |  - AES-256-GCM Tokens  |  |  - ZIP Upload Actions    |  |  - /api/billing/webhook          |  |
|  +-----------+------------+  +------------+-------------+  +----------------+-----------------+  |
|              |                            |                                 |                    |
|              +----------------------------+---------------------------------+                    |
|                                           |                                                      |
|                                           v                                                      |
|                       +---------------------------------------+                                  |
|                       |       Analysis & Pipeline Core        |                                  |
|                       |  - Tree-sitter + Pure-JS Syntax Chunker|                                 |
|                       |  - Concurrent JSZip Extraction        |                                  |
|                       |  - OpenRouter / MiniLM Embedder       |                                  |
|                       |  - OpenRouter LLM Review Driver       |                                  |
|                       +-------------------+-------------------+                                  |
+-------------------------------------------|------------------------------------------------------+
                                            |
                         +------------------+------------------+
                         |                                     |
                         v                                     v
+-----------------------------------+     +-----------------------------------+
|     External Cloud Services       |     |   PostgreSQL Database (Neon/pg)   |
|                                   |     |                                   |
|  +-----------------------------+  |     |  +-----------------------------+  |
|  | OpenRouter API (LLM+Embed)  |  |     |  | Users, Accounts, Sessions   |  |
|  +-----------------------------+  |     |  +-----------------------------+  |
|  | GitHub API (Zipball Stream) |  |     |  | Projects & Reports (JSON)   |  |
|  +-----------------------------+  |     |  +-----------------------------+  |
|  | Stripe API (Checkout/Portal)|  |     |  | CodeChunk (vector(384))     |  |
|  +-----------------------------+  |     |  +-----------------------------+  |
+-----------------------------------+     +-----------------------------------+
```

---

## 5 Repository Structure

```text
RepoLens/
├── e2e/                         # Playwright end-to-end smoke tests
├── prisma/
│   └── schema.prisma            # Prisma schema with pgvector and relation definitions
├── public/                      # Static assets, banner images, icons
├── src/
│   ├── app/
│   │   ├── (app)/               # Authenticated application shell
│   │   │   ├── dashboard/       # Project list, stats, recent analyses
│   │   │   ├── projects/
│   │   │   │   ├── [id]/        # Project workspace views
│   │   │   │   │   ├── chat/    # RAG conversational interface
│   │   │   │   │   ├── explorer/# File tree and file-level AI assistant
│   │   │   │   │   ├── issues/  # Prioritized issues and recommendations
│   │   │   │   │   ├── progress/# Analysis progress tracker
│   │   │   │   │   └── report/  # Health report & category scores
│   │   │   │   └── new/         # Ingestion page (GitHub selector & ZIP upload)
│   │   │   └── settings/        # Account management, GitHub linking, Stripe billing
│   │   ├── (auth)/              # Authentication views (Login / Register)
│   │   ├── api/                 # REST & Streaming route handlers
│   │   │   ├── auth/            # Auth.js NextAuth handler endpoints
│   │   │   ├── billing/         # Stripe webhook endpoint
│   │   │   ├── chat/            # Streaming RAG chat endpoint
│   │   │   ├── explorer/        # Code viewer and file explainer endpoints
│   │   │   ├── github/          # GitHub OAuth connect and callback handlers
│   │   │   └── projects/        # Project deletion, analysis, and status polling endpoints
│   │   ├── globals.css          # Design tokens, CSS variables, typography
│   │   └── layout.tsx           # Root HTML layout with theme providers & variable fonts
│   ├── components/              # UI components (app, auth, billing, projects, ui)
│   ├── generated/               # Generated Prisma client output
│   ├── lib/
│   │   ├── actions/             # Next.js Server Actions (auth, analysis, billing, github)
│   │   ├── ai/                  # OpenRouter client instantiation and model configurations
│   │   ├── analysis/            # Analysis pipeline, chunking, embeddings, metrics, RAG
│   │   ├── billing/             # Stripe utilities, entitlements, plan limit constants
│   │   ├── files/               # Extraction, framework detection, path filtering, storage
│   │   ├── auth.config.ts       # Edge-compatible Auth.js configuration
│   │   ├── auth.ts              # Full Auth.js implementation with PrismaAdapter
│   │   ├── db.ts                # PrismaClient singleton with connection pooling
│   │   ├── encryption.ts        # AES-256-GCM cryptographic token encryption
│   │   ├── github.ts            # GitHub REST API client (repos, zipball streaming)
│   │   ├── limits.ts            # System constraints (file size, analysis limits)
│   │   ├── rate-limit.ts        # Chat rate limiting logic
│   │   └── utils.ts             # Styling and class merging utilities
│   ├── proxy.ts                 # NextAuth route protection proxy
│   └── types/                   # Shared TypeScript interfaces
├── .env.example                 # Documented environment variable template
├── package.json                 # Package definitions and script commands
├── playwright.config.ts         # Playwright test configuration
├── prisma.config.ts             # Prisma configuration
├── tsconfig.json                # TypeScript compiler configuration
└── vitest.config.ts             # Vitest test runner configuration
```

---

## 6 Features

### 1. Multi-Source Code Ingestion
- **GitHub Ingestion**: Connects to GitHub OAuth to list repositories and stream branch zipballs into memory.
- **ZIP File Upload**: Accepts ZIP archive uploads with file size constraints (max 100 MB archive size, max 500 KB per file, max 1,000 files).
- **Path Filtering**: Filters non-source files and excluded directories (`node_modules`, `.git`, `dist`, `build`, `.next`, lockfiles). Only `.js`, `.jsx`, `.ts`, and `.tsx` files are indexed.
- **Framework Detection**: Inspects file paths and `package.json` to detect frameworks (Next.js, React, Express, Vue, Svelte, Nuxt, Astro, NestJS).

### 2. AST-Aware Code Chunking & Cloud Embeddings
- **Syntax Parsing**: Uses Tree-sitter (`tree-sitter-javascript`, `tree-sitter-typescript`) with safe dynamic loading and a pure-JavaScript syntax-aware fallback (`chunkSourceFileViaSyntax`) to split source code along logical declarations (functions, classes, methods, type aliases, exports) without risk of serverless container crashes.
- **Architectural Prioritization**: Scores files via `scoreChunkPriority` to prioritize core application logic (`src/app/`, `components/`, `lib/`, `api/`) over config and utility files within a 32-chunk high-signal budget per project.
- **Chunk Sizing**: Targets 200–400 tokens per chunk with fallback linear splitting for oversized files and merging for small adjacent nodes.
- **Cloud-First Embedding**: Generates 384-dimensional vector embeddings via OpenRouter (`openai/text-embedding-3-small`) in ~300 ms, with `@xenova/transformers` (all-MiniLM-L6-v2) as a local in-process fallback for environments without an API key.
- **PostgreSQL Vector Persistence**: Inserts embeddings into `CodeChunk.embedding` as `vector(384)` for similarity searches.

### 3. Codebase Health Review & Issue Generation
- **Deterministic Signals**:
  - Detects large files (`>=400` lines) and complex functions (`>=80` lines).
  - Scans for regex-based secret patterns (API keys, JWT secret literals, AWS access keys).
  - Computes approximate test coverage by matching test file names to source paths.
- **Structured LLM Review**:
  - Samples up to 16 prioritized code chunks (capped at 1,800 characters per snippet) and sends them to OpenRouter (`meta-llama/llama-3.3-70b-instruct`) via `generateObject` with a strict Zod schema for architecture, security, and performance findings.
- **Score Calculation**:
  - Computes category scores (0–100) by subtracting severity penalties (`critical: 20`, `high: 12`, `medium: 6`, `low: 2`) from category baselines.
  - Computes overall health score as the arithmetic mean of the five category scores.

### 4. Grounded Conversational AI (RAG)
- **Vector Search**: Embeds user questions via OpenRouter (`text-embedding-3-small`) and executes a cosine distance search (`1 - (embedding <=> $1::vector)`) filtered by `projectId` (top 8 chunks).
- **Context Injection**: Injects retrieved code chunks with file paths and line ranges into the system prompt.
- **Streaming UI**: Uses Vercel AI SDK `streamText` to deliver tokens over SSE, attaching cited file paths and line numbers as stream metadata.

### 5. Interactive Code Explorer
- **File Navigation**: Displays project file tree hierarchy.
- **Code Viewer**: Renders source files with syntax highlighting.
- **Inline Explanations**: Interactive AI code explainer powered by OpenRouter for answering contextual questions about individual source files.

### 6. Subscription & Quota Enforcement
- **Plan Limits**:
  - Free: 5 analyses/day, 5 projects, 20 chat messages/hour.
  - Premium: 50 analyses/day, unlimited projects, 200 chat messages/hour.
- **Stripe Integration**: Supports Stripe Checkout redirection, Customer Portal access, and webhook synchronization.

### 7. Unified Workspace Navigation & Serverless Resilience
- **Consistent Project Navigation**: Seamless 5-tab navigation bar (`ProjectNav`) with active route indication and Lucide icons across Overview, Health Report, Issues, Code Explorer, and AI Chat.
- **Automated Staged Pipeline Execution**: Analysis is split into sequential stages (`stage=knowledge` -> `stage=report`) automatically orchestrated by the client, ensuring neither stage hits serverless platform execution limits (e.g. Vercel 15s/60s limits).
- **Serverless Timeout Watchdog & Heartbeats**: Background worker heartbeats update execution progress during embedding batches and AI reviews. The stall watchdog detects halted execution (>90s) and offers seamless auto-resume or one-click manual resumption without losing processed chunks.
- **In-Memory File & Token Caching**: In-memory repository caching avoids redundant downloads and zip extractions across lifecycle stages.
- **Action Contextualization**: Avoids redundant primary CTAs on already-generated health reports, providing dedicated "Regenerate Report" and "Re-index Repository" secondary options.
- **Safe Repository Deletion**: Reusable `ConfirmDialog` modal preventing accidental repository deletion.

---

## 7 UI Screenshots

<img width="1897" height="900" alt="Screenshot 2026-11-28 110739" src="https://github.com/user-attachments/assets/0ea30d49-6022-4c1a-8a43-2c9b25fab251" />

<img width="1917" height="907" alt="image" src="https://github.com/user-attachments/assets/6c87c628-406d-4380-87c5-e058b8b8112a" />

<img width="1850" height="957" alt="image" src="https://github.com/user-attachments/assets/503b6cca-a016-4e77-952a-0c5fe8f63dcc" />

<img width="1822" height="955" alt="image" src="https://github.com/user-attachments/assets/48c2077a-d255-474a-9c76-1badcb346355" />

<img width="1843" height="881" alt="image" src="https://github.com/user-attachments/assets/f392ee7e-0d67-4b4a-a46e-81cf5e7a47a1" />

<img width="1847" height="892" alt="image" src="https://github.com/user-attachments/assets/0a218f69-fe31-43db-964e-91ae26ee15c3" />

<img width="1828" height="955" alt="image" src="https://github.com/user-attachments/assets/4edb90be-e13c-40a9-ac44-28b9258a7ecf" />

<img width="1838" height="961" alt="image" src="https://github.com/user-attachments/assets/badaf3e8-6d72-44e3-927c-8e78367809c6" />

<img width="1846" height="887" alt="image" src="https://github.com/user-attachments/assets/ef3a6ca3-d725-442f-a56d-6aff5c30e918" />

<img width="1827" height="962" alt="image" src="https://github.com/user-attachments/assets/e896a2f8-85b3-4310-a46f-700166fbace4" />


---

## 8 Database Design

The schema is defined in Prisma (`prisma/schema.prisma`) targeting PostgreSQL with `postgresqlExtensions = ["postgresqlExtensions"]` and the `vector` extension.

### 1. `User`
Stores user profile, authentication identity, encrypted access tokens, and Stripe subscription state.
- `id` (String, UUID, PK)
- `name` (String, Nullable)
- `email` (String, Unique, Nullable)
- `emailVerified` (DateTime, Nullable)
- `image` (String, Nullable)
- `passwordHash` (String, Nullable)
- `authProvider` (String, Nullable)
- `githubAccessToken` (String, Nullable - AES-256-GCM Encrypted)
- `githubUsername` (String, Nullable)
- `stripeCustomerId` (String, Unique, Nullable)
- `stripeSubscriptionId` (String, Unique, Nullable)
- `stripePriceId` (String, Nullable)
- `plan` (Enum `Plan`: `free`, `premium`, Default: `free`)
- `planStatus` (Enum `PlanStatus`: `none`, `active`, `past_due`, `canceled`, Default: `none`)
- `createdAt` (DateTime, Default: `now()`)
- `updatedAt` (DateTime, UpdatedAt)

### 2. `Account`
Auth.js account provider links.
- `id` (String, UUID, PK)
- `userId` (String, FK -> `User.id` ON DELETE CASCADE)
- `type` (String)
- `provider` (String)
- `providerAccountId` (String)
- `refresh_token` (Text, Nullable)
- `access_token` (Text, Nullable)
- `expires_at` (Int, Nullable)
- `token_type` (String, Nullable)
- `scope` (String, Nullable)
- `id_token` (Text, Nullable)
- `session_state` (String, Nullable)
- *Constraints*: Unique compound index `[provider, providerAccountId]`.

### 3. `Session`
Auth.js database sessions.
- `id` (String, UUID, PK)
- `sessionToken` (String, Unique)
- `userId` (String, FK -> `User.id` ON DELETE CASCADE)
- `expires` (DateTime)

### 4. `VerificationToken`
Verification tokens for Auth.js.
- `identifier` (String)
- `token` (String, Unique)
- `expires` (DateTime)
- *Constraints*: Unique compound index `[identifier, token]`.

### 5. `Project`
Represents an ingested repository.
- `id` (String, UUID, PK)
- `userId` (String, FK -> `User.id` ON DELETE CASCADE)
- `name` (String)
- `source` (Enum `ProjectSource`: `github`, `upload`)
- `repositoryUrl` (String, Nullable)
- `framework` (String, Nullable)
- `status` (Enum `ProjectStatus`: `queued`, `processing`, `completed`, `failed`, Default: `queued`)
- `errorMessage` (String, Nullable)
- `fileCount` (Int, Default: 0)
- `progressStep` (String, Nullable)
- `progressPercent` (Int)
- `createdAt` (DateTime, Default: `now()`)
- `updatedAt` (DateTime, UpdatedAt)
- *Indexes*: Index on `[userId]`.

### 6. `CodeChunk`
Stores tokenized code chunks and vector embeddings.
- `id` (String, UUID, PK)
- `projectId` (String, FK -> `Project.id` ON DELETE CASCADE)
- `filePath` (String)
- `content` (Text)
- `startLine` (Int, Nullable)
- `endLine` (Int, Nullable)
- `embedding` (Type `Unsupported("vector(384)")`)
- *Indexes*: Index on `[projectId]`.

### 7. `Report`
Stores aggregated health review scores and LLM findings.
- `id` (String, UUID, PK)
- `projectId` (String, Unique, FK -> `Project.id` ON DELETE CASCADE)
- `healthScore` (Int)
- `categoryScores` (Json)
- `issues` (Json)
- `createdAt` (DateTime, Default: `now()`)

### 8. `UsageEvent`
Tracks analysis events for daily quota enforcement.
- `id` (String, UUID, PK)
- `userId` (String, FK -> `User.id` ON DELETE CASCADE)
- `type` (String - `analysis`)
- `createdAt` (DateTime, Default: `now()`)
- *Indexes*: Index on `[userId, type, createdAt]`.

---

## 9 Entity Relationship Diagram

```text
+------------------------------------+
|               User                 |
+------------------------------------+
| id (PK)                            |
| email (UQ)                         |<--------+
| passwordHash                       |         |
| githubAccessToken (Encrypted)      |         |
| stripeCustomerId (UQ)              |         |
| plan, planStatus                   |         |
+-----------------+------------------+         |
                  | 1                          |
                  |                            |
       +----------+----------+                 |
       | 1                   | 1               |
       v N                   v N               |
+---------------+     +---------------+        |
|    Account    |     |    Session    |        |
+---------------+     +---------------+        |
| id (PK)       |     | id (PK)       |        |
| userId (FK)   |     | userId (FK)   |        |
+---------------+     +---------------+        |
       |                                       |
       v 1                                     |
+------------------------------------+         |
|              Project               |         |
+------------------------------------+         |
| id (PK)                            |         |
| userId (FK) -----------------------+         |
| name, source, status               |         |
| progressStep, progressPercent      |         |
+-----------------+------------------+         |
                  | 1                          |
                  |                            |
       +----------+----------+                 |
       | 1                   | 1               |
       v N                   v 1               |
+---------------+     +---------------+        |
|   CodeChunk   |     |    Report     |        |
+---------------+     +---------------+        |
| id (PK)       |     | id (PK)       |        |
| projectId(FK) |     | projectId(FK) |        |
| embedding     |     | healthScore   |        |
|   vector(384) |     | categoryScores|        |
+---------------+     +---------------+        |
                                               |
+------------------------------------+         |
|             UsageEvent             |         |
+------------------------------------+         |
| id (PK)                            |         |
| userId (FK) -----------------------+---------+
| type, createdAt                    |
+------------------------------------+
```

---

## 10 Security

### Implemented Security Controls
1. **Encrypted Token Storage (`AES-256-GCM`)**:
   - GitHub OAuth tokens are encrypted before database insertion using `createCipheriv("aes-256-gcm")` with a key derived from `AUTH_SECRET` using `scryptSync`. Tokens are formatted as `iv:tag:ciphertext`.
2. **Password Security**:
   - User credentials use `bcryptjs` hashing with automatic salting before persistence.
3. **Session & Route Authorization**:
   - Protected routes (`/dashboard`, `/projects`, `/settings`) enforce session verification in NextAuth authorized middleware callbacks.
   - Server Actions and route handlers verify session identity (`auth()`) and enforce project ownership (`where: { id, userId: session.user.id }`).
4. **Archive Ingestion Safeguards**:
   - ZIP extraction enforces size limits (`MAX_REPO_SIZE_BYTES = 100 MB`, `MAX_FILE_SIZE_BYTES = 500 KB`, `MAX_FILE_COUNT = 1000`) and skips binary formats.
5. **Rate Limiting & Quotas**:
   - Daily analysis creation is verified against database usage records (`assertCanRunAnalysis`).
   - Chat requests are rate-limited via an in-memory sliding window bucket (`assertChatRateLimit`).
6. **Webhook Verification**:
   - Stripe webhooks verify request signatures using `stripe.webhooks.constructEvent` with `STRIPE_WEBHOOK_SECRET`.

---

## 11 Authentication

### Authentication Implementation
Authentication is powered by Auth.js (NextAuth v5 beta) configured with JWT session strategy and Prisma adapter synchronization.

```text
+-----------------------------------------------------------------------------------------+
|                                    Authentication Flow                                  |
|                                                                                         |
|  [ User ] ---> ( Sign In Request: Google / GitHub / Credentials )                       |
|                     |                                                                   |
|                     v                                                                   |
|         [ NextAuth / Auth.js Handler ]                                                  |
|                     |                                                                   |
|         +-----------+-----------+-----------------------+                               |
|         |                       |                       |                               |
|         v (Credentials)         v (OAuth: Google)       v (OAuth: GitHub)               |
|  [ Verify bcrypt hash ]   [ Verify Google ID ]    [ Exchange Code for Token ]           |
|         |                       |                       |                               |
|         |                       |                 [ Encrypt Token: AES-256-GCM ]        |
|         |                       |                       |                               |
|         +-----------------------+-----------------------+                               |
|                                 |                                                       |
|                                 v                                                       |
|                     [ Prisma User Record Upsert ]                                       |
|                                 |                                                       |
|                                 v                                                       |
|                 [ Issue Signed JWT Session Cookie ]                                     |
|                                 |                                                       |
|                                 v                                                       |
|                 [ Authorized Access to /dashboard ]                                     |
+-----------------------------------------------------------------------------------------+
```

---

## 12 API Documentation

### Summary Table

| Method | Endpoint | Auth Required | Description |
|---|---|---|---|
| `GET/POST` | `/api/auth/[...nextauth]` | No | Auth.js NextAuth handler endpoint |
| `POST` | `/api/chat` | Yes | RAG-based conversational AI stream for a project |
| `POST` | `/api/explorer/explain` | Yes | Generates structured AI explanation for a single file |
| `GET` | `/api/explorer/file` | Yes | Retrieves file content from project storage |
| `GET` | `/api/github/connect` | Yes | Initiates GitHub OAuth authorization flow |
| `GET` | `/api/github/callback` | Yes | Handles GitHub OAuth callback and stores encrypted token |
| `POST` | `/api/projects/[id]/analyze` | Yes | Runs complete staged analysis pipeline (`?stage=knowledge` / `?stage=report`) |
| `GET` | `/api/projects/[id]/status` | Yes | Lightweight polling endpoint for live analysis progress and stall watchdog |
| `DELETE` | `/api/projects/[id]` | Yes | Cascades project, code chunks, report, and stored file deletion |
| `POST` | `/api/billing/webhook` | No (Stripe Signature) | Stripe webhook event handler |

---

### Endpoint Specifications

#### 1. RAG Chat Stream
- **Endpoint**: `POST /api/chat`
- **Authentication**: Required (`auth()`)
- **Request Body**:
  ```json
  {
    "projectId": "string",
    "messages": [
      { "role": "user", "content": "How does authentication work in this repo?" }
    ]
  }
  ```
- **Response**: Streamed text with message metadata containing cited `ChatSource` references (`filePath`, `startLine`, `endLine`).
- **Error Responses**: `401 Unauthorized`, `400 Bad Request`, `404 Project not found`, `429 Rate limit exceeded`.

#### 2. File Explanation
- **Endpoint**: `POST /api/explorer/explain`
- **Authentication**: Required (`auth()`)
- **Request Body**:
  ```json
  {
    "projectId": "string",
    "filePath": "src/lib/auth.ts",
    "question": "Explain what this file does"
  }
  ```
- **Response**:
  ```json
  {
    "answer": "String explaining the source code",
    "filePath": "src/lib/auth.ts"
  }
  ```
- **Error Responses**: `401 Unauthorized`, `400 Bad Request`, `404 Project or file not found`, `429 Rate limit exceeded`.

#### 3. Staged Analysis Pipeline
- **Endpoint**: `POST /api/projects/[id]/analyze`
- **Authentication**: Required (`auth()`)
- **Query Parameters**:
  - `stage`: `"knowledge"` (chunking & embeddings) | `"report"` (metrics & LLM review) | `"auto"`
  - `force`: `true` | `false` (bypasses recent activity check)
- **Response**:
  ```json
  {
    "ok": true,
    "stage": "knowledge",
    "status": "processing",
    "progressStep": "Code knowledge ready",
    "progressPercent": 75
  }
  ```
- **Error Responses**: `401 Unauthorized`, `404 Project not found`, `500 Server error with detailed message`.

#### 4. Project Analysis Status
- **Endpoint**: `GET /api/projects/[id]/status`
- **Authentication**: Required (`auth()`)
- **Response**:
  ```json
  {
    "id": "c59e5992-aa36-4140-9797-5f6d81230514",
    "name": "owner/repo",
    "status": "processing",
    "progressStep": "Generating embeddings",
    "progressPercent": 65,
    "errorMessage": null,
    "framework": "React",
    "fileCount": 146,
    "report": null,
    "isStalled": false,
    "chunksReady": false
  }
  ```
- **Error Responses**: `401 Unauthorized`, `404 Project not found`.

#### 5. Project Deletion
- **Endpoint**: `DELETE /api/projects/[id]`
- **Authentication**: Required (`auth()`)
- **Behavior**: Relational transaction cascade deleting all `CodeChunk` records, `Report` record, `Project` record, and temporary extracted storage files.
- **Response**: `200 { "ok": true }`
- **Error Responses**: `401 Unauthorized`, `400 Missing project id`, `404 Project not found`, `500 Failed to delete project`.

#### 6. File Content Retrieval
- **Endpoint**: `GET /api/explorer/file?projectId=:id&file=:relativePath`
- **Authentication**: Required (`auth()`)
- **Response**:
  ```json
  {
    "relativePath": "src/lib/auth.ts",
    "content": "...",
    "sizeBytes": 2048
  }
  ```
- **Error Responses**: `401 Unauthorized`, `400 Missing query parameters`, `404 File not found`.

#### 7. Stripe Webhook Handler
- **Endpoint**: `POST /api/billing/webhook`
- **Authentication**: Verified via `stripe-signature` header and `STRIPE_WEBHOOK_SECRET`
- **Handled Events**:
  - `checkout.session.completed`
  - `customer.subscription.created`
  - `customer.subscription.updated`
  - `customer.subscription.deleted`
- **Response**: `200 { "received": true }`

---

## 13 Third-party Services

| Service | Purpose | Implementation Detail |
|---|---|---|
| **PostgreSQL (Neon)** | Database & Vector Store | Connected via `@prisma/adapter-pg` using pg connection pool with `vector` extension (`vector(384)`). |
| **OpenRouter Cloud** | LLM Inference & Cloud Embeddings | `@openrouter/ai-sdk-provider` using `meta-llama/llama-3.3-70b-instruct` for health review and chat; OpenRouter REST API (`text-embedding-3-small`, 384-dim) for fast cloud vector embeddings. |
| **Google Cloud OAuth** | User Authentication | Configured in Auth.js Google Provider. |
| **GitHub REST API** | Authentication & Repo Ingestion | OAuth flow and authenticated zipball archive streaming (`https://api.github.com/repos/{owner}/{repo}/zipball`). |
| **Stripe** | Subscription Billing | Node SDK for checkout sessions, customer billing portal, and signature-verified webhook processing. |

---

## 14 Environment Variables

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string (prefer pooled connection string with `?sslmode=require`) |
| `AUTH_SECRET` | Yes | 32-byte secret for JWT session signing and AES-256-GCM token encryption |
| `AUTH_URL` | Yes | Canonical application base URL (`http://localhost:3000` locally, production domain on Vercel) |
| `NEXT_PUBLIC_APP_URL` | Optional | Fallback base URL for Stripe redirect callbacks if `AUTH_URL` is unset |
| `GOOGLE_CLIENT_ID` | Optional | Google OAuth 2.0 Client ID |
| `GOOGLE_CLIENT_SECRET` | Optional | Google OAuth 2.0 Client Secret |
| `GITHUB_CLIENT_ID` | Optional | GitHub OAuth App Client ID |
| `GITHUB_CLIENT_SECRET` | Optional | GitHub OAuth App Client Secret |
| `OPENROUTER_API_KEY` | Yes | API key for OpenRouter LLM inference and cloud vector embeddings |
| `OPENROUTER_MODEL` | No | OpenRouter model override (Default: `meta-llama/llama-3.3-70b-instruct`) |
| `OPENROUTER_STRUCTURED_MODEL` | No | OpenRouter structured JSON model override (Default: `meta-llama/llama-3.3-70b-instruct`) |
| `STRIPE_SECRET_KEY` | Optional | Stripe Secret API Key |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Optional | Stripe Publishable Key for checkout flow |
| `STRIPE_PRICE_PREMIUM` | Optional | Stripe Recurring Price ID for Premium plan (supports legacy alias `STRIPE_PRICE_PRO_MONTHLY`) |
| `STRIPE_WEBHOOK_SECRET` | Optional | Stripe Webhook signature verification secret |
| `PLAN_FREE_ANALYSES_PER_DAY` | Optional | Override daily analysis quota for Free tier (Default: `5`) |
| `PLAN_FREE_MAX_PROJECTS` | Optional | Override maximum saved projects for Free tier (Default: `5`) |
| `PLAN_FREE_CHAT_PER_HOUR` | Optional | Override hourly chat rate limit for Free tier (Default: `20`) |
| `PLAN_PREMIUM_ANALYSES_PER_DAY` | Optional | Override daily analysis quota for Premium tier (Default: `50`) |
| `PLAN_PREMIUM_CHAT_PER_HOUR` | Optional | Override hourly chat rate limit for Premium tier (Default: `200`) |

---

## 15 Major Dependencies

| Package | Purpose |
|---|---|
| `next` | Core App Router framework, SSR, Server Actions, Turbopack, and API routes |
| `react` / `react-dom` | React 19 UI component tree |
| `@openrouter/ai-sdk-provider` | OpenRouter provider integration for Vercel AI SDK |
| `ai` | Vercel AI SDK for model abstraction and streaming UI responses |
| `@prisma/client` & `prisma` | Database schema modeling, migrations, and ORM queries |
| `@prisma/adapter-pg` & `pg` | PostgreSQL driver adapter with connection pooling |
| `next-auth` (`@auth/prisma-adapter`) | Authentication and session persistence (Auth.js v5 beta) |
| `@xenova/transformers` | Dynamic fallback local pipeline for MiniLM-L6-v2 embeddings when cloud embeddings are offline |
| `tree-sitter`, `tree-sitter-javascript`, `tree-sitter-typescript` | AST syntax parsing with safe lazy loading and pure-JS regex/line fallback |
| `jszip` | Concurrent in-memory ZIP archive decompression (`Promise.all`) |
| `stripe` | Payment processing, checkout sessions, customer portal, and webhook verification |
| `bcryptjs` | Password hashing for local credentials |
| `zod` | Runtime schema validation for forms, API bodies, and LLM structured outputs |

---

## 16 Installation Guide

### Prerequisites
- Node.js 20.x or higher
- npm, yarn, or pnpm
- PostgreSQL database instance with `vector` extension enabled (e.g., Neon or Supabase)

### Step 1: Clone Repository & Install Dependencies
```bash
git clone <repository-url>
cd RepoLens
npm install
```

### Step 2: Configure Environment Variables
Copy `.env.example` to `.env` and populate keys:
```bash
cp .env.example .env
```

### Step 3: Enable Vector Extension & Sync Database Schema
In your PostgreSQL query editor:
```sql
CREATE EXTENSION IF NOT EXISTS vector;
```
Push the Prisma schema:
```bash
npm run db:push
```

### Step 4: Run Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 17 Deployment

### Deployment Architecture

```text
+--------------------------------------------------------------------------+
|                            Vercel Cloud Platform                         |
|                                                                          |
|   +------------------------------------------------------------------+   |
|   |                  Next.js App Router Runtime                      |   |
|   |                                                                  |   |
|   |  - Static Assets & SSR Pages (Next.js 16 / React 19)             |   |
|   |  - Serverless Route Handlers & Server Actions                    |   |
|   |  - Dynamic Tree-sitter Parser + Pure-JS Syntax Fallback          |   |
|   |  - Cloud OpenRouter Embeddings with Local MiniLM Fallback        |   |
|   +---------------------------------+--------------------------------+   |
+-------------------------------------|------------------------------------+
                                      |
                 +--------------------+--------------------+
                 |                                         |
                 v                                         v
+----------------------------------+     +----------------------------------+
|      Neon Serverless Postgres    |     |      OpenRouter AI Platform      |
|  - Relational Models             |     |  - High-Capacity LLM Inference   |
|  - pgvector Cosine Query (<=>)   |     |    (Llama 3.3 70B Instruct)      |
|  - vector(384) Embeddings        |     |  - Fast Cloud Embeddings         |
+----------------------------------+     |    (text-embedding-3-small)      |
                                         +----------------------------------+
```

---

## 18 Request Lifecycle

### Staged Repository Analysis Request Flow

```text
User / Webhook Trigger (/projects/:id/progress)
       |
       +===> Stage 1: POST /api/projects/:id/analyze?stage=knowledge
       |        |
       |        +---> Memory File Cache / Concurrent Zipball Decompression (JSZip)
       |        +---> Syntax Chunking (Tree-sitter AST with Pure-JS Fallback)
       |        +---> OpenRouter Cloud Embeddings (text-embedding-3-small, 384-dim)
       |        |     (with Batch Heartbeats & Local MiniLM-L6-v2 Fallback)
       |        +---> Batch Insert into PostgreSQL (pgvector vector(384))
       |        v
       |     Response: { ok: true, stage: "knowledge", chunksReady: true } (~15s)
       |
       +===> Stage 2: POST /api/projects/:id/analyze?stage=report
                |
                +---> Cached Source File Metrics (Deterministic AST Rules)
                +---> Query Top Prioritized Code Chunks (16-chunk budget)
                +---> OpenRouter Structured Review (Llama 3.3 70B JSON schema)
                +---> Save Health Scores & Issues into Prisma Database
                v
             Response: { ok: true, stage: "completed", status: "completed" } (~12s)
                |
                v
         Auto-Redirect to /projects/:id/report
```

### RAG Chat Request Flow

```text
User Question (/projects/:id/chat)
       |
       v
Next.js Route Handler (/api/chat)
       |
       +---> Check Auth Session (Auth.js)
       |
       +---> Check Chat Rate Limit (assertChatRateLimit)
       |
       +---> Generate Query Embedding (OpenRouter text-embedding-3-small / MiniLM fallback)
       |
       +---> PostgreSQL Vector Query (pgvector cosine distance <=>)
       |
       +---> Retrieve Top-K Code Chunks (Default: 8 chunks)
       |
       +---> Construct Grounded System Prompt
       |
       +---> Stream OpenRouter LLM Inference (streamText)
       |
       v
SSE Stream to Client with Cited Sources
```

---

## 19 Performance

### Implemented Architectural Considerations
- **Automated Staged Execution**: Decouples knowledge generation from AI health review, allowing each stage to comfortably complete within 15–20s on standard serverless tiers without risking 504 timeouts.
- **Cloud Embeddings & Heartbeats**: Calls OpenRouter (`text-embedding-3-small`) for sub-500 ms 384-dim embeddings while dispatching batch heartbeats to keep container timestamps fresh. Local MiniLM (`@xenova/transformers`) is lazily loaded as a fallback.
- **Resilient Native Addon Handling**: Tree-sitter C++ native bindings are loaded safely via dynamic import; if native compilation fails in serverless environments, the engine seamlessly falls back to pure-JavaScript syntax-aware chunking (`chunkSourceFileViaSyntax`).
- **Concurrent In-Memory Decompression**: Uses `Promise.all` across non-binary entries in `jszip` to decompress codebases in parallel, slashing file extraction time from seconds to milliseconds.
- **Mount-Once Pipeline Orchestration**: The client-side `AnalysisProgress` component fires `startAnalysisPipeline` exactly once on mount using a `stateRef` mirror and an empty `[]` trigger `useEffect`, eliminating stale-closure and React Strict Mode double-fire bugs that previously left projects stuck in `"queued"` state.
- **In-Memory File Caching**: Avoids redundant archive streaming and file decompression between pipeline stages.
- **Optimized LLM Prompt Sampling**: Limits prompt payload to 16 high-signal chunks with capped snippet lengths (1,800 chars), reducing token volume by 50%+ and halving AI response latency.
- **Connection Pooling**: Employs `pg.Pool` with `@prisma/adapter-pg` to reuse connections across server actions and route handlers.
- **Batch Processing**: Chunks are processed in batches (16 for embeddings, 100 for database insertions) during repository indexing.
- **Streaming Responses**: Uses Server-Sent Events (SSE) via the Vercel AI SDK for interactive token streaming.

### Potential Bottlenecks
- Ingesting massive repositories with hundreds of source files requires multiple embedding and database batches, which takes several seconds within serverless timeout margins.

---

## 20 Security Review

### Implemented Controls
- **Token Encryption**: Third-party access tokens are encrypted with `AES-256-GCM` using derived keys.
- **Authorization Scoping**: All project-specific database operations enforce user ID scoping to prevent horizontal access violations.
- **Secret Separation**: API keys (`OPENROUTER_API_KEY`, `STRIPE_SECRET_KEY`, `AUTH_SECRET`) are server-only and not exposed to client bundles.

### Operational Recommendations
- Migrate in-memory chat rate limiting to Redis (e.g., Upstash) when scaling across multi-region serverless instances.
- Ensure Stripe webhook secret rotation is scheduled periodically.

---

## 21 Challenges & Engineering Decisions

1. **AST Parsing in Serverless Environments**: Native C++ Node.js addons like `tree-sitter` can fail to load or segfault on minimal serverless Linux containers. We implemented dynamic lazy loading with a robust, pure-JavaScript declaration-based chunker fallback (`chunkSourceFileViaSyntax`) that preserves function, class, and export boundaries even without native binaries.
2. **Cloud vs Local Embeddings**: OpenRouter `text-embedding-3-small` generates 384-dimensional vectors in ~300 ms on serverless containers, avoiding the `EROFS` read-only filesystem constraint that blocks `@xenova/transformers` ONNX model downloads in production. Local MiniLM remains dynamically importable as a fallback for self-hosted or offline environments.
3. **Client-Side Stale-Closure Pipeline Bug (Fixed)**: The client-side `AnalysisProgress` trigger `useEffect` previously listed `startAnalysisPipeline` as a dependency; because that callback was recreated on every 1.5 s poll tick (its deps included `state.chunksReady` / `state.progressPercent`), and `startedRef.current` was already `true`, analysis never re-fired — leaving projects stuck in `"queued"` state. Fixed by moving to a mount-only `[]` dependency array and a `stateRef` mirror so the callback always reads live state without being re-created.
4. **Unified Relational & Vector Storage**: Leveraging `pgvector` inside PostgreSQL keeps chunk embeddings alongside relational project and user records without requiring a dedicated external vector database service.
5. **Serverless Limits & Resilient Pipeline Orchestration**: Serverless functions enforce strict 15s–60s timeouts. We addressed this by orchestrating a 2-stage automated pipeline (`stage=knowledge` -> `stage=report`) with active batch heartbeats, in-memory caching, concurrent archive decompression, and seamless auto-resumption.

---

## 22 Future Improvements

- Expanded parser support for Python, Go, and Rust.
- Dedicated background worker queues (e.g., BullMQ / Inngest) for handling repository indexing decoupled from HTTP requests.
- Multi-region distributed rate limiting via Redis.
- Automated Pull Request review comments via GitHub App integration.

---

## 23 Developer Notes

- **Prisma Output**: Prisma client artifacts are output to `src/generated/prisma` for path alias resolution.
- **Test Suite**: Run unit tests via `npm test` (`vitest run`). E2E smoke tests are configured via `playwright test`.
- **Database Schema Sync**: Use `npm run db:push` for development schema synchronization.

---
Written by Yash Lagare.


