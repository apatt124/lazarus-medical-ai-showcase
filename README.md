# Project Lazarus — Personal Medical AI Assistant

> A conversational AI that lets you chat with your own medical records — securely, privately, and entirely within your own AWS account.

---

## What It Does

Project Lazarus is a **full-stack AI-powered medical records assistant** built for a single use case: stop hunting through stacks of PDFs and portal printouts to answer questions like *"What did my cardiologist say about my blood pressure six months ago?"*

You upload your documents once. After that, you just ask.

**Example conversations:**
- *"Summarize my medical history for a new doctor"*
- *"What medications am I currently on and what are they for?"*
- *"When was my last A1C result and what was the value?"*
- *"Are there any drug interactions I should know about between my current prescriptions?"*
- *"What did Dr. Smith say at my last cardiology visit?"*

The assistant cites every answer back to the specific source documents, so you always know where the information came from.

---

## Key Features

| Feature | Description |
|---|---|
| 💬 **Conversational AI** | Natural language chat powered by Claude Sonnet 4 via AWS Bedrock |
| 📄 **Universal Document Ingestion** | PDFs, images, screenshots, and scanned documents with automatic OCR via AWS Textract |
| 🔍 **Semantic Search** | Vector similarity search using pgvector — finds relevant context by *meaning*, not keywords |
| 🧠 **Persistent Memory** | Cross-conversation fact storage for conditions, allergies, medications, and user preferences |
| 🕸️ **Knowledge Graph** | Interactive D3.js visualization of relationships between conditions, medications, and providers |
| 🔬 **Automatic Fact Extraction** | AI extracts structured facts (diagnoses, allergies, lab values, procedures) from every uploaded document |
| 🔒 **Fully Private** | All data lives in your own AWS account — nothing is shared with third parties |
| �� **Cost-Effective** | ~$15–20/month total infrastructure cost |

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    React Frontend                        │
│           Vite · TypeScript · Tailwind CSS · D3.js       │
└────────────────────────┬────────────────────────────────┘
                         │  HTTPS
┌────────────────────────▼────────────────────────────────┐
│                   AWS API Gateway (HTTP API)             │
└──┬──────────┬──────────┬──────────┬─────────────────────┘
   │          │          │          │
┌──▼──┐  ┌───▼──┐  ┌────▼──┐  ┌───▼──────┐
│Chat │  │Upload│  │Convs  │  │Knowledge │   AWS Lambda
│ λ  │  │  λ   │  │  λ    │  │Graph λ   │   (Node.js 20)
└──┬──┘  └───┬──┘  └────┬──┘  └──────────┘
   └──────────┴──────────┘
              │
┌─────────────▼───────────────────────────────────────────┐
│              PostgreSQL 15 + pgvector (AWS RDS)          │
│  conversations · messages · user_facts · memory_embed.   │
└─────────────┬───────────────────────────────────────────┘
              │
┌─────────────▼───────────────────────────────────────────┐
│                  AWS AI / ML Services                    │
│  Claude Sonnet 4 (Bedrock) · Titan Embed V2 · Textract  │
└─────────────┬───────────────────────────────────────────┘
              │
┌─────────────▼───────────────────────────────────────────┐
│   S3 (encrypted document storage) · Secrets Manager     │
└─────────────────────────────────────────────────────────┘
```

### Chat Request Flow

1. User sends a message (optionally with a file attachment)
2. **Intent classification** determines whether the query needs medical document context
3. **In parallel**, the system:
   - Runs vector similarity search over stored document embeddings
   - Retrieves known clinical facts (allergies, conditions, medications)
   - Searches cross-conversation memory embeddings
   - Fetches recent conversation history
   - Processes any file attachment (OCR for PDFs, vision API for images)
4. All context is assembled into a structured prompt with cited sources
5. Lambda streams from Bedrock and collects the full response
6. Response is returned to the user; an **async fire-and-forget Lambda** handles saving the conversation and extracting new facts — never blocking the response

---

## Technology Stack

### Frontend
- **Vite + React 18** — fast dev builds and optimized production output
- **TypeScript** — full type safety across the codebase
- **Tailwind CSS** — utility-first styling with 8 switchable color themes
- **D3.js** — force-directed knowledge graph with zoom, pan, and node filtering

### Backend
- **AWS Lambda (Node.js 20.x)** — serverless, scales to zero when idle
- **PostgreSQL 15 + pgvector** on AWS RDS — vector similarity search without a dedicated vector DB
- **AWS S3** — encrypted document storage with KMS keys
- **AWS Secrets Manager** — runtime credential retrieval (no secrets in code or env vars)

### AI / ML
- **Claude Sonnet 4** via AWS Bedrock — conversational responses with source citations
- **Amazon Titan Embed Text V2** — 1024-dimensional embeddings for semantic document search
- **AWS Textract** — OCR for scanned PDFs, TIFF images, and Word documents

### Infrastructure
- **AWS Amplify** — frontend hosting and CI/CD pipeline
- **AWS API Gateway (HTTP API)** — managed HTTPS endpoints with CORS
- **Private VPC** — RDS instance has no public endpoint
- **IAM** — least-privilege role-based access for every Lambda function

---

## Engineering Challenges

### 1. Latency Under API Gateway's 29-Second Limit
LLM responses can be slow. The solution: use Bedrock's streaming API (`InvokeModelWithResponseStreamCommand`) to start receiving tokens immediately, then offload all database writes to an **async Lambda invocation** (`InvocationType: Event`). The user gets their response as soon as Bedrock finishes — DB work happens in the background.

### 2. Vector Search Without a Dedicated Vector Database
Managed vector databases are expensive. Instead, pgvector is installed as a PostgreSQL extension on the existing RDS instance, and a custom `search_memories()` SQL function handles cosine similarity queries in-database. Total infrastructure cost stays under $20/month.

### 3. Universal File Ingestion Pipeline
Medical documents come in every format. The attachment pipeline handles five distinct cases:
- **Native vision images** → sent directly to Claude's vision API
- **PDFs and TIFFs** → AWS Textract for OCR
- **Word documents** → Textract with document-mode detection
- **Plain text / CSV / JSON** → direct base64 decode
- **Unsupported formats** → graceful error with user feedback

### 4. Two-Layer Memory Architecture
Simple conversation history isn't enough — the system needs to recall facts across completely separate sessions (a known allergy shouldn't need to be re-stated in every conversation). Two persistence layers solve this:
- **Structured facts** (`user_facts` table): typed records for allergies, conditions, medications, and lab results, with confidence scores and validity windows
- **Unstructured memories** (`memory_embeddings` table): vector-indexed memories retrieved by semantic similarity, capturing user preferences and corrections

### 5. Citation Accuracy
Every response cites the specific source documents it drew from. Each retrieved document chunk is tagged with a cosine similarity score and surfaced alongside the answer, so users can always trace a response back to the original record.

### 6. Medical Data Privacy by Design
No data ever leaves the user's own AWS account. Credentials are retrieved at runtime from AWS Secrets Manager — nothing is hardcoded, and env files are gitignored. The RDS instance lives in a private VPC subnet with no public endpoint.

---

## Project Structure

```
project-lazarus/
├── src/                          # React frontend
│   ├── components/
│   │   ├── Chat.tsx              # Main chat interface
│   │   ├── Upload.tsx            # Drag-and-drop document upload
│   │   ├── Sidebar.tsx           # Conversation history navigation
│   │   └── graph/                # D3.js knowledge graph components
│   └── lib/                      # API client, hooks, and utilities
│
├── lambda/                       # AWS Lambda functions (Node.js ESM)
│   ├── api-chat/                 # Core: intent classification, context assembly, Bedrock call
│   ├── api-conversations/        # CRUD for conversation sessions
│   ├── api-upload/               # Document ingestion and S3 upload
│   ├── api-analyze/              # Document analysis and metadata detection
│   ├── api-fact-extraction/      # Async: save messages + extract structured facts
│   ├── api-relationships/        # Knowledge graph edge management
│   ├── api-memory/               # Memory management and natural language correction
│   ├── vector-search/            # pgvector similarity search
│   └── document-processor/       # OCR + embedding pipeline
│
├── backend-lib/                  # Shared TypeScript utilities
│   ├── database.ts               # PostgreSQL pool and query helpers
│   ├── embeddings.ts             # Titan embedding generation + cosine similarity
│   ├── memory.ts                 # Memory/fact creation, search, and context formatting
│   ├── prompts.ts                # Dynamic system prompt builder
│   └── source-validator.ts       # Source quality tier evaluation
│
├── agent/
│   ├── system-prompt.md          # AI persona definition and guidelines
│   └── action-groups.md          # Planned action group specifications
│
├── infrastructure/               # AWS setup and configuration guides
├── scripts/                      # Helper scripts (deploy, test, DB queries)
└── docs/                         # Extended documentation
```

---

## Infrastructure Cost

| Service | Monthly Cost |
|---|---|
| RDS PostgreSQL (db.t3.micro) | ~$13 |
| Lambda (pay-per-request) | ~$0.50 |
| S3 Storage | ~$0.50 |
| Bedrock AI (usage-based) | ~$1–5 |
| API Gateway | ~$0.50 |
| **Total** | **~$15–20/month** |

---

## About This Repository

This is a **portfolio showcase** for Project Lazarus. The full source code is maintained in a private repository to protect the medical data infrastructure it manages.

What's shown here:
- Complete architecture documentation and data flow diagrams
- Technology choices and design decision writeups
- Engineering challenges and how they were solved
- Interface screenshots with synthetic data only

**Interested in working together?** I'm available for freelance projects involving AWS serverless architecture, AI/LLM integration, RAG system design, and full-stack TypeScript development. See my profile for contact info.

---

## Disclaimer

This system is for personal health information management only. It is not a replacement for professional medical advice, diagnosis, or treatment. Always consult qualified healthcare providers for medical decisions.

---

## License

MIT — see [LICENSE](LICENSE)
