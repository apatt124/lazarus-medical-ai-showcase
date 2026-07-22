# Technical Decisions & Tradeoffs

## Why AWS Bedrock Instead of OpenAI?

**Chosen:** AWS Bedrock (Claude Sonnet 4 + Titan Embeddings)  
**Alternatives considered:** OpenAI GPT-4, direct Anthropic API

**Reasoning:**
1. **Data residency** — Bedrock processes data within the user's own AWS account. Medical data never leaves the account boundary. With OpenAI, data would be sent to a third-party API.
2. **Unified billing** — One AWS bill for everything (compute, storage, AI) simplifies cost management
3. **IAM integration** — Bedrock is called via AWS SDK with IAM roles, no separate API key management
4. **Titan Embeddings** — Titan Embed V2 is available in the same account, keeping the embedding pipeline entirely within AWS

Tradeoff: Claude access via Bedrock requires manual model access requests in the AWS console, which has a brief approval wait.

## Why pgvector Instead of a Dedicated Vector Database?

**Chosen:** PostgreSQL 15 + pgvector on RDS  
**Alternatives considered:** Pinecone, Weaviate, OpenSearch with k-NN, Aurora with pgvector

**Reasoning:**
1. **Cost** — A dedicated vector DB (Pinecone starter) runs ~$70/month minimum. pgvector on an existing `db.t3.micro` ($13/month) adds zero marginal cost.
2. **Simplicity** — One database connection, one schema, one set of credentials to manage
3. **SQL joins** — Vector similarity search can be combined with regular SQL filters (e.g., "find similar memories but only the `instruction` type") in a single query
4. **Transactional consistency** — Facts, memories, and conversation history all live in the same DB, enabling atomic operations

Tradeoff: pgvector query performance degrades at very large scale (millions of vectors). For a single-user personal system, this is not a concern.

## Why Lambda Instead of a Container or EC2?

**Chosen:** AWS Lambda (Node.js 20.x)  
**Alternatives considered:** ECS Fargate, EC2, App Runner

**Reasoning:**
1. **Scale to zero** — A personal system is used intermittently. Lambda costs nothing when idle. A running container or EC2 instance costs ~$10–30/month even when unused.
2. **No server management** — No OS patching, no container orchestration, no health checks
3. **Per-function isolation** — Each API endpoint is a separate Lambda. A bug in the upload function can't crash the chat function.

Tradeoff: Cold starts add 500–2000ms of latency on the first request after a period of inactivity. Acceptable for a personal system.

## Why PostgreSQL for Conversation History Instead of DynamoDB?

**Chosen:** PostgreSQL (same RDS instance)  
**Alternatives considered:** DynamoDB, ElastiCache

**Reasoning:**
1. **Existing connection** — The DB connection is already being used for facts and memories
2. **Rich queries** — SQL makes it easy to query conversation history with filters, ordering, and aggregation
3. **Relational integrity** — Foreign keys between `conversations`, `messages`, and `memory_embeddings` are enforced at the DB level

Tradeoff: All data in one RDS instance is a single point of failure. Acceptable for a personal system where occasional downtime is tolerable.

## Why Streaming + Async Background Work?

API Gateway has a hard 29-second timeout. Claude Sonnet 4 responses can take 10–25 seconds for complex medical queries. Two optimizations address this:

**Bedrock Streaming (`InvokeModelWithResponseStreamCommand`)**: The Lambda starts receiving tokens from Bedrock almost immediately, reducing perceived wait time and also reducing the total wall-clock time the Lambda spends blocked.

**Async fact extraction (`InvocationType: Event`)**: Saving the conversation to the database and extracting new facts from the response takes 1–3 seconds. By invoking the fact-extraction Lambda asynchronously (fire-and-forget), this work runs in parallel with the API response being delivered to the user.

## Why Two Memory Systems?

**Structured facts** are reliable, typed, and quickly queryable by fact type. They're ideal for clinical data (allergies, conditions, medications) where type matters and where false positives are costly.

**Vector memories** are flexible and capture nuance that structured facts miss — user preferences ("always use bullet points"), behavioral patterns ("I respond better to simpler explanations"), and corrections ("I was never prescribed Metformin, that was a transcription error"). Semantic similarity search retrieves these automatically without requiring the user to explicitly reference them.

The two systems complement each other: structured facts ensure critical clinical information is always surfaced, while vector memories make the assistant feel contextually aware and personalized.
