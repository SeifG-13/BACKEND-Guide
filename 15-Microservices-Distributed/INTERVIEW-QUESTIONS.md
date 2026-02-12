# Microservices & Distributed Systems — Interview Questions

## Architecture

**Q: What are the advantages and disadvantages of microservices?**
> Advantages: independent deployment, technology diversity, team autonomy, fault isolation, independent scaling. Disadvantages: distributed system complexity, network latency, data consistency challenges, operational overhead (monitoring, logging, tracing), debugging difficulty.

**Q: When should you NOT use microservices?**
> Small teams, simple domains, early-stage startups (requirements unclear), when you don't need independent scaling. Start with a well-structured monolith — extract services when complexity demands it. Premature microservices add overhead without benefits.

**Q: What is the Database-per-Service pattern?**
> Each microservice owns its database — no direct access from other services. This ensures loose coupling and independent schema evolution. Trade-off: cross-service queries require API calls or event-driven data replication (no cross-database JOINs).

## Communication

**Q: When would you use gRPC over REST?**
> gRPC for: service-to-service communication (binary, fast, streaming, strict contracts). REST for: public APIs, browser clients, simple CRUD, human-readable debugging. gRPC is ~10x faster due to Protobuf serialization and HTTP/2 multiplexing.

**Q: What is the difference between synchronous and asynchronous communication?**
> Synchronous (REST/gRPC): caller waits for response — simple but creates coupling and cascading failures. Asynchronous (message queues): caller publishes message and continues — decoupled, resilient, but harder to debug. Use async for: events, long operations, cross-service coordination.

## CAP Theorem

**Q: Explain the CAP theorem.**
> In a distributed system, you can only guarantee two of three: Consistency (all nodes see the same data), Availability (every request gets a response), Partition Tolerance (system works despite network failures). Since network partitions are inevitable, you choose between CP (reject requests to stay consistent) or AP (respond with potentially stale data).

**Q: What is eventual consistency?**
> Data across services becomes consistent over time, not immediately. After an order is placed, the inventory service might take a few seconds to update. The system is temporarily inconsistent but eventually converges. Most microservices accept this trade-off for availability and performance.

## Saga Pattern

**Q: What is the Saga pattern and why is it needed?**
> In microservices, you can't use distributed transactions (2PC doesn't scale). Saga breaks a distributed transaction into local transactions with compensating actions. If step 3 fails, steps 1 and 2 are undone via compensation (release inventory, cancel order).

**Q: What is the difference between Choreography and Orchestration sagas?**
> Choreography: each service publishes events, others react — no central coordinator, loosely coupled, hard to track complex flows. Orchestration: a central saga orchestrator directs the flow — easier to understand, single point of failure. Use choreography for simple sagas (2-4 steps), orchestration for complex ones.

## Outbox Pattern

**Q: What problem does the Outbox pattern solve?**
> The dual-write problem: saving to the database AND publishing an event are two separate operations. If one fails, you get inconsistency. The Outbox pattern saves both in a single database transaction. A background worker reads the outbox table and publishes events to the message broker.

**Q: What is the Inbox pattern?**
> The consumer-side counterpart to the Outbox. It tracks processed message IDs to prevent duplicate processing. Before processing a message, check if its ID exists in the inbox table. This ensures idempotency — a message delivered twice is only processed once.

## Infrastructure

**Q: What is an API Gateway and what are its responsibilities?**
> Single entry point for all client requests. Handles: routing to services, authentication, rate limiting, response caching, request aggregation, SSL termination, CORS, logging. Backend services are internal — clients can't reach them directly.

**Q: What is the BFF (Backend for Frontend) pattern?**
> Separate API gateways per client type: Mobile BFF (lighter payloads), Web BFF (full payloads, pagination), Admin BFF (full access). Each gateway is tailored to its client's needs instead of one-size-fits-all.

**Q: How does service discovery work?**
> Services register their address with a registry (Consul, Kubernetes DNS). When Service A needs Service B, it queries the registry for available instances. The registry removes unhealthy instances via health checks. Docker Compose provides basic DNS-based discovery via container names.

## Load Balancing & Scaling

**Q: What is the difference between Layer 4 and Layer 7 load balancing?**
> Layer 4 routes by TCP/IP (fast, simple — just distributes connections). Layer 7 routes by HTTP content (URL path, headers, cookies — can route `/api/users` to different servers than `/api/products`). Layer 7 is more flexible but adds processing overhead.

**Q: What is SSL Termination?**
> Decrypting HTTPS at the reverse proxy instead of at each backend service. Benefits: centralized certificate management, simpler backends (plain HTTP), proxy handles the CPU-intensive TLS handshake. Backend receives `X-Forwarded-Proto: https` header.
