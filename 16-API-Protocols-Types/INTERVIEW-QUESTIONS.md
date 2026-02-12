# API Protocols & Types — Interview Questions

## REST vs Others

**Q: Compare REST, GraphQL, and gRPC. When would you use each?**
> **REST**: standard for public APIs, simple CRUD, broad client support, HTTP caching. **GraphQL**: when clients need flexible queries (mobile needs fewer fields than web), complex nested data, single endpoint. **gRPC**: service-to-service in microservices, high performance (binary/HTTP2), streaming. They can coexist — REST for public, gRPC for internal, GraphQL for frontend aggregation.

**Q: What are the disadvantages of REST?**
> Over-fetching (returning unused fields), under-fetching (multiple requests for related data), no real-time (requires polling or WebSocket separately), versioning complexity, no standard error format (ProblemDetails helps). GraphQL solves fetching issues; gRPC solves performance issues.

## GraphQL

**Q: What is the N+1 problem in GraphQL and how do you solve it?**
> When resolving a list of items, each item's related data triggers a separate query. Fix: DataLoaders batch all IDs into a single query. Example: instead of 100 separate user queries for 100 orders, DataLoader batches them into one `WHERE Id IN (1,2,3...)` query.

**Q: What is the difference between a Query, Mutation, and Subscription?**
> Query: read-only operations (like GET). Mutation: write operations (like POST/PUT/DELETE). Subscription: real-time updates via WebSocket — server pushes data when events occur. All go through the single `/graphql` endpoint.

## gRPC

**Q: Why is gRPC faster than REST?**
> Protocol Buffers (binary, ~10x smaller than JSON), HTTP/2 (multiplexed, header compression), code generation (no serialization overhead at runtime), persistent connections (no repeated handshakes). Trade-off: not human-readable, limited browser support.

**Q: What are the gRPC streaming types?**
> **Unary**: single request → single response (like REST). **Server streaming**: single request → stream of responses (live feeds). **Client streaming**: stream of requests → single response (file upload). **Bidirectional**: both stream simultaneously (chat).

## WebSocket

**Q: What is the difference between WebSocket and HTTP?**
> HTTP is request-response (client asks, server answers, connection closes). WebSocket starts as HTTP upgrade, then becomes a persistent full-duplex connection — both sides send messages anytime. WebSocket is for real-time; HTTP is for request-response.

**Q: When would you use raw WebSocket vs SignalR?**
> Raw WebSocket: custom protocols, IoT, gaming, minimal overhead. SignalR: web apps needing auto-reconnect, groups, user management, transport fallback (SSE/Long Polling), strongly-typed hubs. SignalR is the right choice for most web real-time needs.

## WebRTC

**Q: What is WebRTC and what role does the backend play?**
> WebRTC enables peer-to-peer audio/video/data in browsers. The backend handles **signaling only** — exchanging SDP offers/answers and ICE candidates via WebSocket/SignalR. The actual media flows directly between peers. For group calls (10+ people), use an SFU (Selective Forwarding Unit).

**Q: What is the difference between STUN and TURN?**
> STUN discovers your public IP behind NAT (~80% of connections work with STUN alone). TURN relays traffic through a server when direct P2P fails (strict firewalls) — always works but adds latency and server cost. ICE tries STUN first, falls back to TURN.

## HTTP Versions

**Q: What is the difference between HTTP/2 and HTTP/3?**
> HTTP/2 uses TCP — multiplexed streams but TCP-level head-of-line blocking (one lost packet stalls ALL streams). HTTP/3 uses QUIC (UDP) — each stream is independent, lost packet only affects that stream. HTTP/3 also has faster connection setup (1 RTT vs 2-3) and survives network changes (WiFi→4G).

**Q: Why does gRPC require HTTP/2?**
> gRPC needs multiplexing (multiple concurrent RPCs on one connection), binary framing (efficient Protobuf transport), and streaming support — all HTTP/2 features. HTTP/1.1 can't multiplex, so gRPC doesn't work over it (except via gRPC-Web compatibility layer).

## AMQP / Message Queues

**Q: What is the difference between direct, fanout, and topic exchanges?**
> **Direct**: routes by exact routing key match (one queue gets the message). **Fanout**: broadcasts to ALL bound queues (every consumer gets a copy). **Topic**: pattern matching with wildcards — `order.*` matches `order.created`, `order.#` matches `order.created.us`.

**Q: What is message acknowledgment and why is it important?**
> After consuming a message, the consumer sends an ACK to the broker. Only then is the message removed from the queue. If the consumer crashes before ACK, the message is redelivered to another consumer. Without ACK (auto-ack), messages can be lost if the consumer crashes during processing.

## SOAP

**Q: When would you still use SOAP in 2024?**
> Legacy system integration (banks, government, healthcare), when WS-Security message-level encryption is required, when WSDL contracts are mandated, when WS-AtomicTransaction (distributed transactions) is needed. New projects almost always use REST or gRPC.

## Webhooks

**Q: How do webhooks differ from polling and WebSocket?**
> Polling: client repeatedly asks "any updates?" (wasteful). WebSocket: persistent connection for real-time (complex). Webhooks: server POSTs to your URL when events occur (simple, event-driven, no persistent connection). Webhooks are best for event notifications between services.
