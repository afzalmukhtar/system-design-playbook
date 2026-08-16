# System Design Playbook

A curated, structured knowledge base of **System Design**, **Real-World Architecture Case Studies**, **Distributed Systems & Scalability**, **API/Auth Networking**, and **AI & Agentic System Design** study materials.

- **Total Curated Videos:** 61
- **Categories:** 4
- **Structured Catalog:** [`data/system-design-catalog.json`](data/system-design-catalog.json)

## Study Guides by Topic

| Track | Videos | Focus | Guide |
| --- | ---: | --- | --- |
| **Real-World Architecture & Case Studies** | 10 | Engineering case studies on scaling databases, storage, caching, and high-throughput production systems at Uber, Figma, Instagram, DoorDash, Discord, Canva, Notion, and Shopify. | [01-real-world-architecture-and-case-studies.md](guides/01-real-world-architecture-and-case-studies.md) |
| **Core System Design & Scalability** | 13 | Foundational system design concepts, trade-offs, capacity planning, back-of-the-envelope estimation, microservices patterns, distributed transactions, database selection, and webhooks. | [02-core-system-design-and-scalability.md](guides/02-core-system-design-and-scalability.md) |
| **API Gateways, Networking, Auth & Security** | 8 | API gateways, load balancers, reverse proxies, authentication flows (Session, JWT, OAuth2, SSO), and authorization models (RBAC, ABAC, ACL). | [03-api-gateways-networking-auth-and-security.md](guides/03-api-gateways-networking-auth-and-security.md) |
| **AI & Agentic System Design** | 30 | Agentic AI system architecture, RAG pipelines, agent memory layers and harnesses, context management, multi-agent orchestration, observability, inference optimization, and AI system design interviews. | [04-ai-and-agentic-system-design.md](guides/04-ai-and-agentic-system-design.md) |

## Suggested Study Order

1. **Core System Design & Scalability** — master estimation, trade-offs, microservices patterns, and distributed transactions.
2. **API Gateways, Networking, Auth & Security** — solidify gateways, reverse proxies, load balancing, OAuth2/JWT, and authorization models.
3. **Real-World Architecture & Case Studies** — see how Uber, Figma, Instagram, DoorDash, Discord, Canva, Notion, and Shopify solve scale bottlenecks.
4. **AI & Agentic System Design** — dive into production AI agents, RAG pipelines, agent memory architectures, context engineering, and inference optimization.

## Repository Structure

```text
system-design-playbook/
├── README.md
├── data/
│   └── system-design-catalog.json
└── guides/
    ├── 01-real-world-architecture-and-case-studies.md
    ├── 02-core-system-design-and-scalability.md
    ├── 03-api-gateways-networking-auth-and-security.md
    └── 04-ai-and-agentic-system-design.md
```
