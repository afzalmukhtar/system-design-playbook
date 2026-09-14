# 🍔 System Design Playbook

A comprehensive, end-to-end knowledge base of **System Design Fundamentals**, **Distributed Architecture**, **AI & Agentic Systems**, **Production Trade-Offs**, and **20 Senior-Level Interview Blueprints**—paired with **61 curated engineering videos** and **115 Mermaid architecture & sequence diagrams**.

- **Interactive Modules:** 16 sequential modules across 6 phases (Bikini Bottom story editions + `0X.1` concise technical references for Modules `01`–`11`)
- **Interview Mastery:** 20 end-to-end system design deep dives (`Part 1: Classic Top 10` + `Part 2: Niche, AI & Senior Top 10`)
- **Curated Video Library:** 61 videos across 4 tracks
- **Structured Catalog:** [`data/system-design-catalog.json`](data/system-design-catalog.json)

---

## 🗺️ Complete Curriculum: Phases 1–6 (`01`–`16`)

Each module in Phases 1–4 includes both a **Story Edition (`README.md`)** for deep intuition and a concise **Technical Reference (`0X.1-*.md`)** for rapid interview revision. Phases 5–6 combine reliability, observability, math, and full production blueprints directly in each module.

### Phase 1: Foundations & Communication Protocols
| Module | Topic | Story Edition | Technical Reference |
| :---: | :--- | :--- | :--- |
| **01** | **Client–Server, DNS, Ports, Firewalls, NAT, Cloud, TCP/UDP, TLS** | [01-client-server-internet](01-client-server-internet/README.md) | [01.1-client-server-internet.md](01-client-server-internet/01.1-client-server-internet.md) |
| **02** | **HTTP Verbs, Idempotency, Status Codes, REST/GraphQL/gRPC, Polling/SSE/WS, Webhooks** | [02-requests-and-protocols](02-requests-and-protocols/README.md) | [02.1-requests-and-protocols.md](02-requests-and-protocols/02.1-requests-and-protocols.md) |

### Phase 2: Scaling, Routing, & Edge Security
| Module | Topic | Story Edition | Technical Reference |
| :---: | :--- | :--- | :--- |
| **03** | **Vertical vs. Horizontal Scaling, Statelessness, Redis Sessions vs. JWT** | [03-scaling-basics](03-scaling-basics/README.md) | [03.1-scaling-basics.md](03-scaling-basics/03.1-scaling-basics.md) |
| **04** | **Reverse Proxies, L4/L7 Load Balancers, Health Checks, Consistent Hashing** | [04-load-balancers](04-load-balancers/README.md) | [04.1-load-balancers.md](04-load-balancers/04.1-load-balancers.md) |
| **05** | **API Gateway, TLS Termination, AuthN (OAuth2/OIDC/SSO), AuthZ (RBAC/ABAC/ACL), Rate Limiting** | [05-api-gateway-rate-limiting](05-api-gateway-rate-limiting/README.md) | [05.1-api-gateway-rate-limiting.md](05-api-gateway-rate-limiting/05.1-api-gateway-rate-limiting.md) |

### Phase 3: Data, Caching, & Database Scaling
| Module | Topic | Story Edition | Technical Reference |
| :---: | :--- | :--- | :--- |
| **06** | **SQL vs. NoSQL, ACID, B-Tree Indexes, Isolation Levels, Locking, Deadlocks** | [06-databases-and-locking](06-databases-and-locking/README.md) | [06.1-databases-and-locking.md](06-databases-and-locking/06.1-databases-and-locking.md) |
| **07** | **Hot Cache, Warming, Cache-Aside / Read/Write-Through / Write-Back, Eviction, 4 Disasters** | [07-caching-deep-dive](07-caching-deep-dive/README.md) | [07.1-caching-deep-dive.md](07-caching-deep-dive/07.1-caching-deep-dive.md) |
| **08** | **Read Replicas, Replication Lag, Horizontal Sharding, Hot Shards, Distributed Locks (Redlock)** | [08-database-scaling-sharding](08-database-scaling-sharding/README.md) | [08.1-database-scaling-sharding.md](08-database-scaling-sharding/08.1-database-scaling-sharding.md) |

### Phase 4: Global Delivery, AI Retrieval, & Async Event Streaming
| Module | Topic | Story Edition | Technical Reference |
| :---: | :--- | :--- | :--- |
| **09** | **CDN Edge POPs, Pull vs. Push CDN, Origin Shield, Geo-DNS, Active-Passive vs. Active-Active** | [09-cdn-and-global-scale](09-cdn-and-global-scale/README.md) | [09.1-cdn-and-global-scale.md](09-cdn-and-global-scale/09.1-cdn-and-global-scale.md) |
| **10** | **Object Storage (S3), Pre-Signed URLs, Inverted Index (BM25), HNSW Vector DB, Hybrid RAG** | [10-storage-search-and-ai-rag](10-storage-search-and-ai-rag/README.md) | [10.1-storage-search-and-ai-rag.md](10-storage-search-and-ai-rag/10.1-storage-search-and-ai-rag.md) |
| **11** | **Sync vs. Async, SQS/RabbitMQ vs. Kafka, Partitions, Consumer Groups, DLQ, Checkout Fan-Out** | [11-kafka-queues-pubsub](11-kafka-queues-pubsub/README.md) | [11.1-kafka-queues-pubsub.md](11-kafka-queues-pubsub/11.1-kafka-queues-pubsub.md) |

### Phase 5 & Phase 6: Reliability, Observability, Capacity Math, & Real-World Blueprints
| Module | Topic | Guide |
| :---: | :--- | :--- |
| **12** | **Distributed Reliability:** Circuit Breakers, CAP Theorem, Idempotency Keys, Backoff + Jitter, Bulkheads, Saga & Outbox | [12-distributed-reliability](12-distributed-reliability/README.md) |
| **13** | **Microservices & Observability:** Modular Monolith vs. Microservices, Logs, `p99` Metrics, Tracing, Service Mesh, AI Evals | [13-microservices-observability](13-microservices-observability/README.md) |
| **14** | **Capacity Estimation Math:** Powers-of-10 Cheat Sheet & Worked QPS, Storage, Cache RAM, and Bandwidth Problems | [14-capacity-estimation-math](14-capacity-estimation-math/README.md) |
| **15** | **4 Classic End-to-End Blueprints:** BookMyShow/IRCTC, Uber/Instamart, 1M-Doc AI RAG, Instagram/X Feed | [15-classic-system-blueprints](15-classic-system-blueprints/README.md) |
| **16** | **3 Niche Product Systems:** Dynamic Coupon Engine, Order & Notification Fallback Engine, Ad Serving & Flink Clicks | [16-niche-product-systems](16-niche-product-systems/README.md) |

---

## 🏆 Interview Mastery: Top 20 System Design Deep Dives

Complete 45-minute interview blueprints featuring **Requirements**, **Full Capacity Math**, **APIs & DB Schemas**, **Mermaid Sequence/Architecture Diagrams**, **Bottleneck Deep Dives**, and **Interviewer Traps**:

| Track | Covered Systems | Deep Dive |
| :--- | :--- | :--- |
| **Part 1: Top 10 Classic Questions** | URL Shortener, Distributed Rate Limiter, Real-Time Chat (`WhatsApp`), Social Feed (`Instagram/X`), Ticket Booking (`BookMyShow/IRCTC`), Ride-Hailing (`Uber/Instamart`), Multi-Channel Notifications, Video Streaming (`YouTube/Hotstar`), Cloud Sync (`Google Drive`), Search Autocomplete | [part-1-top-10-common-questions.md](interview-mastery/part-1-top-10-common-questions.md) |
| **Part 2: Top 10 Niche, AI & Senior Questions** | Payment & Double-Entry Ledger (`UPI/Stripe`), Dynamic Coupon Engine, Multi-Tenant AI RAG & Agentic Chatbot, LLM Inference Gateway & Semantic Caching, Distributed Job Scheduler (`Temporal`), Collaborative Editor (`Google Docs/Figma`), Ad Serving & Click Aggregation, Real-Time Leaderboard (`Dream11`), Distributed Web Crawler, Metrics/Logging/Alerting (`Datadog/Prometheus`) | [part-2-top-10-niche-senior-questions.md](interview-mastery/part-2-top-10-niche-senior-questions.md) |

---

## 🎥 Curated Video Study Guides (`guides/`)

| Track | Videos | Focus | Guide |
| --- | ---: | --- | --- |
| **Real-World Architecture & Case Studies** | 10 | Engineering case studies on scaling databases, storage, caching, and high-throughput production systems at Uber, Figma, Instagram, DoorDash, Discord, Canva, Notion, and Shopify. | [01-real-world-architecture-and-case-studies.md](guides/01-real-world-architecture-and-case-studies.md) |
| **Core System Design & Scalability** | 13 | Foundational system design concepts, trade-offs, capacity planning, back-of-the-envelope estimation, microservices patterns, distributed transactions, database selection, and webhooks. | [02-core-system-design-and-scalability.md](guides/02-core-system-design-and-scalability.md) |
| **API Gateways, Networking, Auth & Security** | 8 | API gateways, load balancers, reverse proxies, authentication flows (Session, JWT, OAuth2, SSO), and authorization models (RBAC, ABAC, ACL). | [03-api-gateways-networking-auth-and-security.md](guides/03-api-gateways-networking-auth-and-security.md) |
| **AI & Agentic System Design** | 30 | Agentic AI system architecture, RAG pipelines, agent memory layers and harnesses, context management, multi-agent orchestration, observability, inference optimization, and AI system design interviews. | [04-ai-and-agentic-system-design.md](guides/04-ai-and-agentic-system-design.md) |

### Suggested Study Order

1. **Modules `01`–`14` (Phases 1–5)** — build intuition with the story `README.md` editions, revise rapidly with `0X.1-*.md` technical sheets, and practice the labs.
2. **Modules `15`–`16` & `interview-mastery/`** — combine all building blocks into 20 interview-grade end-to-end blueprints.
3. **Video Guides (`guides/01`–`04`)** — reinforce concepts with curated production case studies from Uber, Figma, Instagram, DoorDash, Discord, Canva, Notion, and Shopify, plus 30 AI & Agentic architecture talks.

---

## 📁 Repository Structure

```text
system-design-playbook/
├── README.md
├── 01-client-server-internet/          # README.md + 01.1-client-server-internet.md
├── 02-requests-and-protocols/          # README.md + 02.1-requests-and-protocols.md
├── 03-scaling-basics/                  # README.md + 03.1-scaling-basics.md
├── 04-load-balancers/                  # README.md + 04.1-load-balancers.md
├── 05-api-gateway-rate-limiting/       # README.md + 05.1-api-gateway-rate-limiting.md
├── 06-databases-and-locking/           # README.md + 06.1-databases-and-locking.md
├── 07-caching-deep-dive/               # README.md + 07.1-caching-deep-dive.md
├── 08-database-scaling-sharding/       # README.md + 08.1-database-scaling-sharding.md
├── 09-cdn-and-global-scale/            # README.md + 09.1-cdn-and-global-scale.md
├── 10-storage-search-and-ai-rag/       # README.md + 10.1-storage-search-and-ai-rag.md
├── 11-kafka-queues-pubsub/             # README.md + 11.1-kafka-queues-pubsub.md
├── 12-distributed-reliability/         # README.md
├── 13-microservices-observability/     # README.md
├── 14-capacity-estimation-math/        # README.md
├── 15-classic-system-blueprints/       # README.md
├── 16-niche-product-systems/           # README.md
├── interview-mastery/
│   ├── part-1-top-10-common-questions.md
│   └── part-2-top-10-niche-senior-questions.md
├── guides/
│   ├── 01-real-world-architecture-and-case-studies.md
│   ├── 02-core-system-design-and-scalability.md
│   ├── 03-api-gateways-networking-auth-and-security.md
│   └── 04-ai-and-agentic-system-design.md
└── data/
    └── system-design-catalog.json
```
