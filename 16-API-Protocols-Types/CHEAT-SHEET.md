# API Protocols & Types — Quick Revision Cheat Sheet

## Protocol Comparison
```
REST       → HTTP + JSON, request-response, CRUD, most common for web APIs
SOAP       → XML + WSDL, strict contract, WS-Security, enterprise/banking
GraphQL    → Single endpoint, client picks fields, no over/under-fetching
gRPC       → Protobuf + HTTP/2, binary, streaming, fast service-to-service
WebSocket  → Full-duplex, persistent connection, real-time bidirectional
WebRTC     → Peer-to-peer, audio/video/data, browser-native
Webhooks   → HTTP callbacks, event-driven, server pushes to your URL
AMQP       → Message queuing protocol (RabbitMQ), async, decoupled
```

## REST
```
GET /api/products       → List      (200)
POST /api/products      → Create    (201 + Location)
PUT /api/products/5     → Replace   (204)
PATCH /api/products/5   → Update    (200)
DELETE /api/products/5  → Remove    (204)

Rules: plural nouns, no verbs, lowercase, hyphens, query params for filtering
```

## GraphQL
```graphql
# Query (read) — client picks exact fields
{ products { name price category { name } } }

# Mutation (write)
mutation { addProduct(input: { name: "Laptop", price: 999 }) { id name } }

# Subscription (real-time)
subscription { onProductAdded { id name price } }
```
```csharp
// Hot Chocolate (.NET)
builder.Services.AddGraphQLServer().AddQueryType<Query>().AddMutationType<Mutation>();
app.MapGraphQL();  // → /graphql
```

## gRPC
```protobuf
service ProductService {
  rpc GetProduct (GetProductRequest) returns (ProductResponse);
  rpc StreamProducts (Empty) returns (stream ProductResponse);
}
```
```
4 streaming types:
  Unary:              Request → Response (like REST)
  Server streaming:   Request → stream of Responses
  Client streaming:   Stream of Requests → Response
  Bidirectional:      Stream ↔ Stream
```

## WebSocket
```javascript
const ws = new WebSocket('ws://localhost:5000/ws');
ws.onmessage = (e) => console.log(e.data);
ws.send('Hello');
```
```
HTTP upgrade → persistent full-duplex connection
Both sides send/receive anytime
Use for: chat, live dashboards, gaming
```

## WebRTC
```
Peer-to-peer: audio/video/data directly between browsers
Server only needed for signaling (SDP exchange via SignalR/WebSocket)
STUN: discover public IP    TURN: relay when P2P fails
DataChannel: send files/text P2P without server
```

## Webhooks
```
Event happens → Source POSTs to your URL → You process and return 200
Verify: HMAC-SHA256 signature with shared secret
Idempotency: track processed event IDs to handle retries
```

## HTTP Versions
```
HTTP/1.1:  Text, sequential, keep-alive, head-of-line blocking
HTTP/2:    Binary, multiplexed, header compression (HPACK), server push
HTTP/3:    QUIC (UDP), no TCP HOL blocking, 0-RTT, connection migration
```
```csharp
// ASP.NET Core
options.ListenAnyIP(5001, o => { o.Protocols = HttpProtocols.Http1AndHttp2AndHttp3; o.UseHttps(); });
```

## AMQP (RabbitMQ)
```
Producer → Exchange → Binding → Queue → Consumer

Exchange types:
  Direct:  exact routing key match
  Fanout:  broadcast to all queues
  Topic:   pattern matching (order.* , order.#)

Acknowledgment: BasicAck (success) / BasicNack (failure, requeue)
Dead Letter Queue: unprocessable messages go here
```

## SOAP
```xml
<soap:Envelope>
  <soap:Header><!-- auth, metadata --></soap:Header>
  <soap:Body><!-- request/response data --></soap:Body>
</soap:Envelope>
```
```
WSDL: XML contract describing operations + types
WS-Security: message-level encryption
CoreWCF: modern .NET SOAP hosting
```

## When to Use What
```
Public web API         → REST
Complex nested queries → GraphQL
Service-to-service     → gRPC
Real-time bidirectional → WebSocket / SignalR
Video/audio calls      → WebRTC
Event notifications    → Webhooks
Async messaging        → AMQP (RabbitMQ)
Enterprise/compliance  → SOAP
```
