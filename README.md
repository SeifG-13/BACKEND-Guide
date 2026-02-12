# .NET Backend Developer — Complete Reference Guide

A comprehensive, structured learning path covering everything a .NET backend developer needs to know — from C# fundamentals to microservices architecture.

---

## Structure

Each folder contains detailed markdown files with explanations, code examples, ASCII diagrams, comparison tables, and summaries. Every folder also includes:

- **CHEAT-SHEET.md** — Quick revision reference with key code snippets
- **INTERVIEW-QUESTIONS.md** — Common interview Q&A for the topic

---

## Folders

| # | Folder | Topics | Files |
|---|--------|--------|-------|
| 01 | **C# Fundamentals** | Records, Nullable, Async/Await, Generics, LINQ, Pattern Matching, Extension Methods | 11 |
| 02 | **ASP.NET Core Basics** | Project Structure, MVC, Routing, Middleware, Configuration, Environments | 8 |
| 03 | **API Development** | REST Principles, Minimal APIs, Carter, Swagger, Versioning, Validation, Filters | 10 |
| 04 | **Entity Framework & Database** | DbContext, Code-First, Migrations, Relationships, Soft Delete, Tracking, Raw SQL | 12 |
| 05 | **Design Patterns & Architecture** | Repository, Unit of Work, CQRS, MediatR, Clean/Onion/Vertical Slice, DDD | 9 |
| 06 | **Dependency Injection** | DI Container, Lifetimes, ISP, Factory Pattern, Keyed Services | 6 |
| 07 | **Data Transfer & Mapping** | DTOs, Mapster, AutoMapper, Manual Mapping, Projection | 6 |
| 08 | **Authentication & Authorization** | JWT, Refresh Tokens, Identity, Roles, Claims, Policies, OAuth 2.0, External Auth | 11 |
| 09 | **Security Best Practices** | CORS, Rate Limiting, Encryption, SQL Injection, XSS, CSRF, HTTPS, Secrets | 13 |
| 10 | **Real-Time Communication** | SignalR, WebSockets, SSE, Long Polling | 5 |
| 11 | **Background Services & Events** | IHostedService, Workers, Channels, Domain Events, Hangfire, Webhooks, Email | 10 |
| 12 | **Caching & Performance** | In-Memory, Redis, Response/Output Caching, Compression, Lazy/Eager Loading | 6 |
| 13 | **Database Advanced** | SQL, Indexing, Transactions, Sharding, Connection Pooling, Query Optimization | 8 |
| 14 | **Cloud & Deployment** | Azure (App Service, SQL, Blob, Key Vault), Docker, CI/CD, Health Checks | 8 |
| 15 | **Microservices & Distributed** | Architecture, gRPC, Message Queues, CAP, Load Balancing, API Gateway, Saga, Outbox | 11 |
| 16 | **API Protocols & Types** | REST, SOAP, GraphQL, gRPC, WebSocket, WebRTC, Webhooks, HTTP/HTTPS, AMQP, HTTP/2&3 | 10 |

**Total: 144 topic files + 32 cheat sheets + 2 root summaries + README = 179 files**

---

## Root-Level Files

| File | Purpose |
|------|---------|
| [CHEAT-SHEET.md](CHEAT-SHEET.md) | Complete quick revision — all 16 topics in one file |
| [INTERVIEW-QUESTIONS.md](INTERVIEW-QUESTIONS.md) | Top interview questions across all topics |
| [README.md](README.md) | This file — project overview and navigation |

---

## How to Use

### Quick Revision (before an exam or interview)
1. Start with the root [CHEAT-SHEET.md](CHEAT-SHEET.md) for a full overview
2. Dive into specific folder `CHEAT-SHEET.md` files for deeper per-topic review

### Interview Preparation
1. Read the root [INTERVIEW-QUESTIONS.md](INTERVIEW-QUESTIONS.md) for the most common questions
2. Go through each folder's `INTERVIEW-QUESTIONS.md` for topic-specific depth

### Deep Learning
1. Follow the folders in order (01 → 16) for a structured learning path
2. Read individual topic files for detailed explanations with code examples

---

## Tech Stack Covered

| Category | Technologies |
|----------|-------------|
| Language | C# 12, .NET 8 |
| Framework | ASP.NET Core, Minimal APIs |
| ORM | Entity Framework Core |
| Auth | JWT, OAuth 2.0, OpenID Connect, ASP.NET Identity |
| Real-Time | SignalR, WebSockets, SSE |
| Caching | IMemoryCache, Redis, Output Caching |
| Messaging | RabbitMQ, MassTransit, Azure Service Bus |
| API Styles | REST, GraphQL, gRPC, SOAP |
| Cloud | Azure (App Service, SQL, Blob, Key Vault) |
| DevOps | Docker, GitHub Actions, Azure DevOps |
| Patterns | Clean Architecture, CQRS, DDD, Repository, Saga, Outbox |

---

## Prerequisites

- Basic programming knowledge
- .NET SDK 8.0+ installed
- A code editor (Visual Studio / VS Code / Rider)

---

## Contributing

This is a personal reference guide. Feel free to fork and adapt to your learning needs.
