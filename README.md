# 🧠 Lumid Evo — AI Emotional Wellness Companion

> Support for the days between therapy sessions.

<!-- PROJECT SHOWCASE -->
<p align="center">
<img width="1500" height="942" alt="lumid evo" src="https://github.com/user-attachments/assets/3273bf8f-1d9f-4be9-8ce5-06afb9ba3d48" />
</p>

<p align="center">
  <strong>AI Engineering · Backend Architecture · System Design · Privacy-First Development</strong>
</p>

<p align="center">
  🏆 <strong>Healthacon 2026 Winner</strong> · ₹2.5 Lakh Award
</p>

---

## ✨ About the Project

**Lumid Evo** is an AI-powered emotional wellness companion designed to support people between therapy sessions.

It provides a care-first experience through daily emotional check-ins, guided conversations, personalized small steps, and progress tracking.

Rather than replacing professional therapy, Lumid Evo helps individuals build healthy routines, reflect on their emotions, and work through everyday challenges between sessions.

The platform also supports consent-based information sharing with practitioners, giving individuals control over what they choose to share.

## 👨‍💻 My Contributions

I focused on the engineering foundation of the platform, taking ownership of **system architecture, backend development, and AI services.**

- 🏗️ **System Architecture:** Designed a modular backend architecture with independently scalable API and worker processes.
- ⚙️ **Backend Engineering:** Developed core services for authentication, conversations, check-ins, steps, reminders, and practitioner connections.
- 🤖 **AI Engineering:** Built structured AI conversation workflows with safety layers, response validation, and controlled model interactions.
- 🗄️ **Database Architecture:** Designed PostgreSQL data models, indexing strategies, transactional workflows, and data isolation.
- 🔐 **Privacy & Consent:** Implemented consent-controlled memory usage, practitioner sharing permissions, and secure data access.
- 🚀 **Scalability:** Designed concurrency controls, background processing, caching, rate limiting, and idempotent operations.

## 🚀 Key Features

| Feature | Description |
|---|---|
| 💬 AI Companion | Guided conversations with structured, context-aware responses. |
| 🌱 Daily Check-ins | Short emotional check-ins to understand daily experiences. |
| 🎯 Personalized Steps | Small, actionable steps based on individual challenges. |
| 🔒 Consent-Based Sharing | Practitioners only receive information shared with the individual's consent. |
| 🧠 Personal Memories | User-controlled memories with consent-gated AI context. |
| 📊 Personal Insights | Mood patterns and progress based on personal check-in history. |
| 🔔 Smart Reminders | Scheduled reminders for daily check-ins and planned activities. |
| 🎙️ Voice Interaction | Voice input with streaming transcription support. |
| 🧘 Emotional Wellness Tools | Guided breathing, thought records, worry management, and other self-help tools. |
| 👩‍⚕️ Practitioner Connection | Verified practitioner linking with configurable sharing permissions. |
| 📅 Weekly Reviews | Personal progress summaries based on actual activity. |
| 🛡️ Safety Support | Dedicated crisis support flows and layered AI safety mechanisms. |

## 🛠️ Tech Stack

**Frontend**
- Next.js 16
- React
- TypeScript
- Tailwind CSS v4
- Motion

**Backend & Database**
- Node.js
- NestJS
- PostgreSQL
- Supabase
- Redis
- BullMQ

**AI & Speech**
- OpenAI Responses API
- Deepgram
- Web Speech API
- Structured AI outputs
- Layered safety classification

**Integrations & Services**
- Razorpay
- Supabase Auth
- Google OAuth
- Web Push Notifications

**Infrastructure & Engineering**
- Vercel
- Modular Monolith Architecture
- Background Workers
- Zod
- OpenAPI
- Database Transactions

## 🏛️ System Architecture

Lumid Evo follows a **Modular Monolith Architecture** with a separate worker process, allowing core application services and asynchronous workloads to scale independently.

The architecture separates authentication, conversations, steps, reminders, practitioner connections, billing, and speech into dedicated modules sharing a common PostgreSQL database.

### High-Level Architecture

```text
                   CLIENT
                      |
             Next.js Web Application
                      |
                Supabase Auth
                      |
                Bearer JWT
                      |
                API Gateway
                      |
             NestJS API Instances
                      |
          ---------------------------
          |            |            |
       PostgreSQL    Redis       AI Services
          |            |            |
       User Data   Cache/Queue   OpenAI API
          |         Rate Limits  Deepgram
          |
      Background Worker
          |
      BullMQ / Outbox
          |
    -----------------------
    |          |          |
 Reminders  Web Push   Integrations
```

### ⚡ Backend Engineering

**1. Modular Backend Architecture**
- Dedicated modules for authentication, users, conversations, steps, reminders, practitioners, billing, and speech.
- Shared PostgreSQL schema with clear service boundaries.
- Separate worker entrypoint for asynchronous processing.
- Shared API contracts using Zod for request validation and response consistency.
- OpenAPI specification generated from shared contracts.

**2. Reliable AI Conversation Pipeline**
- Idempotent conversation requests using unique request IDs.
- Conversation-level leases to prevent concurrent turn conflicts.
- Structured AI responses validated against application schemas.
- Controlled AI concurrency to prevent unbounded workloads.
- Provider timeout handling, retry policies, and circuit breakers.
- Daily usage limits enforced through atomic PostgreSQL operations.
- Sensitive conversation data excluded from provider-side storage using `store: false`.

**3. Asynchronous Processing**
- Transactional outbox pattern for reliable side effects.
- Background workers for reminder scheduling and account operations.
- BullMQ-based job processing.
- Retry handling with exponential backoff and jitter.
- Duplicate prevention through deterministic job identifiers.
- PostgreSQL `FOR UPDATE SKIP LOCKED` for concurrent event claiming.

## 🤖 AI & Safety Engineering

AI-driven emotional wellness applications require more than generating conversational responses. Safety, predictable behaviour, and privacy must be part of the underlying architecture.

Lumid Evo uses multiple layers of safety validation:

- **Deterministic Safety Rules:** Rule-based checks that operate independently of the AI model.
- **AI Risk Classification:** Additional classification for potentially high-risk conversations.
- **Response Validation:** Structured response validation and output filtering.
- **Clinical Boundary Enforcement:** Filters designed to prevent clinical impersonation and unsupported monitoring claims.
- **Graceful Degradation:** Deterministic safety mechanisms remain available during classifier outages.
- **Crisis Routing:** Dedicated crisis support flows that take priority over normal planning conversations.

The platform is designed as an emotional wellness companion, not a replacement for psychologists, therapists, or emergency services.

## 🔐 Privacy & Security

Privacy is a core architectural consideration, especially when dealing with personal emotional information.

- Consent-controlled practitioner information sharing.
- Granular sharing permissions and scopes.
- User-controlled memory creation, editing, and deletion.
- Authentication through Supabase Auth.
- JWT verification on backend requests.
- Ownership checks on database operations.
- Redis-based rate limiting.
- Secure payment webhook verification.
- Account export and deletion workflows.
- Audit logging for sensitive operations.
- Restricted access to personal conversation data.

## 📈 Performance & Scalability

The backend architecture was designed with horizontal scaling and controlled resource consumption in mind.

Key engineering considerations include:

- Stateless API instances for horizontal scaling.
- Independent background worker processes.
- Redis-based caching and rate limiting.
- Bounded AI request concurrency.
- PostgreSQL connection pool management.
- Cursor-based pagination for conversations and messages.
- Database indexes aligned with application access patterns.
- Admission control to shed excess load instead of accumulating unbounded requests.

### Load Testing

Measured on a 4-vCPU shared VM, with the load generator, PostgreSQL, and Redis running on the same machine:

| Configuration | Throughput | p95 Latency |
|---|---:|---:|
| 1 API instance | ~700 req/s | 42 ms |
| 3 API instances | ~1,950 req/s | 197 ms |

<sub>These are infrastructure-specific load-test results, not production traffic figures or guaranteed deployment capacity.</sub>

## 🏆 Recognition

### Healthacon 2026 Winner

Lumid Evo was selected as a winning project at **Healthacon 2026**, receiving **₹2.5 lakh in seed funding**.

The recognition highlighted the potential of the product in making emotional wellness support more accessible through technology.

---

## 🎯 Engineering Focus

Lumid Evo brings together several important areas of software engineering:

- **AI Systems:** Structured AI interactions, context management, and layered safety.
- **Distributed Systems:** Stateless APIs, asynchronous workers, concurrency management, and reliable event processing.
- **Database Engineering:** Transactional operations, indexing, data isolation, and efficient pagination.
- **Security Engineering:** Consent-driven access, authentication, privacy, and secure data handling.
- **Scalable Architecture:** Modular services designed for independent scaling and future extensibility.

---

<p align="center">
  <strong>Built with ❤️ to make emotional wellness support more accessible.</strong>
</p>
