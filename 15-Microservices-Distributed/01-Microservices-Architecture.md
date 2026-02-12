# Microservices Architecture

## What Are Microservices?

Microservices architecture breaks an application into **small, independent services** that each own a specific business capability. Each service runs in its own process, has its own database, and communicates over the network.

```
Monolith:
  ┌─────────────────────────────────────┐
  │  One big application                 │
  │  Users + Products + Orders + Payments│
  │  One database, one deployment        │
  └─────────────────────────────────────┘

Microservices:
  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
  │  Users    │  │ Products │  │  Orders  │  │ Payments │
  │  Service  │  │ Service  │  │  Service │  │ Service  │
  │  [DB]     │  │  [DB]    │  │  [DB]    │  │  [DB]    │
  └──────────┘  └──────────┘  └──────────┘  └──────────┘
       ↕              ↕              ↕              ↕
  ─────────────── Network Communication ───────────────
```

---

## Monolith vs Microservices

| Aspect             | Monolith                        | Microservices                      |
|-------------------|----------------------------------|------------------------------------|
| Deployment         | One unit                        | Independent per service            |
| Scaling            | Scale everything together       | Scale individual services          |
| Technology         | One tech stack                  | Each service can use different tech|
| Database           | Shared database                 | Database per service               |
| Team structure     | One team                        | Team per service                   |
| Complexity         | Simple initially                | Complex infrastructure             |
| Communication      | In-process method calls         | Network calls (HTTP, gRPC, queues) |
| Failure isolation  | One bug can crash everything    | Failure contained to one service   |
| Development speed  | Slows as codebase grows         | Teams work independently           |

---

## When to Use Microservices

```
Use Microservices when:
  ✓ Large team (10+ developers) that needs to work independently
  ✓ Different parts scale differently (orders spike during sales)
  ✓ Different tech stacks needed (ML in Python, API in .NET)
  ✓ Need independent deployments (ship features per service)
  ✓ High availability requirements (one service down ≠ all down)

Don't use Microservices when:
  ✗ Small team (< 5 developers)
  ✗ Simple application with few domains
  ✗ MVP or prototype stage
  ✗ Team lacks DevOps/infrastructure experience
  ✗ You don't have clear domain boundaries

Start with a well-structured monolith → split into microservices when needed.
```

---

## Key Principles

### 1. Single Responsibility

Each service owns one business domain:

```
✓ UserService     → User registration, profiles, authentication
✓ ProductService  → Product catalog, inventory, pricing
✓ OrderService    → Order creation, status tracking
✓ PaymentService  → Payment processing, refunds
✓ NotificationService → Email, SMS, push notifications

✗ ProductAndOrderService → Too many responsibilities
```

### 2. Database per Service

Each service has its **own database** — no sharing:

```
✓ UserService    → users_db    (PostgreSQL)
✓ ProductService → products_db (SQL Server)
✓ OrderService   → orders_db   (SQL Server)
✓ SearchService  → search_db   (Elasticsearch)

✗ All services → shared_db (breaks independence)
```

### 3. API-First Communication

Services communicate over well-defined APIs:

```
Synchronous:
  OrderService → HTTP/gRPC → ProductService.GetPrice(productId)

Asynchronous:
  OrderService → Message Queue → "OrderCreated" event
  PaymentService → listens → processes payment
  NotificationService → listens → sends confirmation email
```

### 4. Independent Deployment

Each service can be built, tested, and deployed independently:

```
Deploy ProductService v2.1 → doesn't affect OrderService
Deploy OrderService v3.0   → doesn't affect UserService
```

---

## Microservices in .NET

### Project Structure

```
Solution/
├── src/
│   ├── Services/
│   │   ├── UserService/
│   │   │   ├── UserService.API/          (ASP.NET Core API)
│   │   │   ├── UserService.Domain/       (Entities, interfaces)
│   │   │   └── UserService.Infrastructure/ (EF Core, external services)
│   │   ├── ProductService/
│   │   │   ├── ProductService.API/
│   │   │   ├── ProductService.Domain/
│   │   │   └── ProductService.Infrastructure/
│   │   └── OrderService/
│   │       ├── OrderService.API/
│   │       ├── OrderService.Domain/
│   │       └── OrderService.Infrastructure/
│   ├── Gateway/
│   │   └── ApiGateway/                   (YARP or Ocelot)
│   └── Shared/
│       └── Shared.Contracts/             (Shared DTOs, events)
├── docker-compose.yml
└── Solution.sln
```

### Docker Compose for Local Development

```yaml
services:
  user-service:
    build: ./src/Services/UserService/UserService.API
    ports: ["5001:8080"]
    environment:
      - ConnectionStrings__Default=Server=user-db;Database=Users;...
    depends_on: [user-db]

  product-service:
    build: ./src/Services/ProductService/ProductService.API
    ports: ["5002:8080"]
    environment:
      - ConnectionStrings__Default=Server=product-db;Database=Products;...
    depends_on: [product-db]

  order-service:
    build: ./src/Services/OrderService/OrderService.API
    ports: ["5003:8080"]
    environment:
      - ConnectionStrings__Default=Server=order-db;Database=Orders;...
    depends_on: [order-db]

  api-gateway:
    build: ./src/Gateway/ApiGateway
    ports: ["5000:8080"]
    depends_on: [user-service, product-service, order-service]

  user-db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment: { ACCEPT_EULA: "Y", SA_PASSWORD: "Pass123!" }

  product-db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment: { ACCEPT_EULA: "Y", SA_PASSWORD: "Pass123!" }

  order-db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment: { ACCEPT_EULA: "Y", SA_PASSWORD: "Pass123!" }

  rabbitmq:
    image: rabbitmq:3-management
    ports: ["5672:5672", "15672:15672"]
```

---

## Communication Patterns

| Pattern             | When to Use                                     | Technology          |
|--------------------|------------------------------------------------|---------------------|
| Synchronous (HTTP)  | Need immediate response                        | REST, gRPC          |
| Async (Events)      | Fire-and-forget, eventual consistency          | RabbitMQ, Azure SB  |
| Request/Reply       | Async but need a response                      | Message queue + correlation |
| Saga                | Multi-service transactions                     | Orchestration/Choreography |

```
Client → API Gateway → OrderService
                            ├── HTTP → ProductService (get price)
                            ├── HTTP → UserService (validate user)
                            └── Event → "OrderCreated"
                                  ├── PaymentService (process payment)
                                  └── NotificationService (send email)
```

---

## Challenges

| Challenge              | Solution                                      |
|-----------------------|-----------------------------------------------|
| Data consistency       | Saga pattern, eventual consistency            |
| Service discovery      | DNS, Consul, Kubernetes service discovery     |
| Distributed tracing    | OpenTelemetry, Jaeger, Zipkin                 |
| Config management      | Centralized config (Consul, Azure App Config) |
| Health monitoring      | Health checks, Prometheus, Grafana            |
| Network failures       | Circuit breaker, retry, timeout patterns      |
| Testing                | Contract testing, integration tests           |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Microservices              | Small, independent services per business domain  |
| Database per service       | Each service owns its data                       |
| Independent deployment     | Deploy services separately                       |
| API Gateway                | Single entry point for clients                   |
| Synchronous communication  | HTTP/gRPC for immediate responses                |
| Asynchronous communication | Message queues for fire-and-forget               |
| Saga pattern               | Distributed transactions across services         |
| Start with monolith        | Split later when complexity justifies it         |
