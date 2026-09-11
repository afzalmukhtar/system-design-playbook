# 🏛️ Module 15: 4 Classic End-to-End System Designs

### *Phase 6: Putting All 14 Modules Together into Production Indian & Global Architectures — Module 15 of 16*

`🎟️ BookMyShow / IRCTC` • `🚗 Uber / Instamart` • `🤖 1M-Doc AI RAG` • `📱 Instagram / X Feed` ➡️ [`🎯 Module 16: Niche Product Systems`](../16-niche-product-systems)

---

## 1. 🎟️ Ticketing System (BookMyShow / IRCTC Tatkal / Flights)

**Core Challenge:** 10 million fans arrive at 12:00:00 PM for 50,000 Coldplay/Tatkal seats — **zero double-booking allowed!**

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        FANS["🐟 10M Fans"] --> VWR["⏳ Virtual Waiting Room<br/>(Cloudflare/Redis Queue)<br/>Admits 5,000/sec smoothly!"]
        VWR --> API["🎟️ Booking Service"]
        API -->|"1. Lock Seat (10m TTL)"| REDIS[("🔐 Redis Distributed Lock<br/>seat:A12 → user_42 (EX 600)")]
        API -->|"2. Charge"| PAY["🏦 Razorpay / UPI"]
        API -->|"3. Final ACID Commit"| DB[("📒 SQL DB<br/>UNIQUE(show_id, seat_id)")]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

- **Key Patterns:**
  1. **Virtual Waiting Room (Edge Queue):** Absorbs the 10M spike at the edge so your backend only sees a steady 5,000 users/sec!
  2. **Two-Step Reservation (TTL Hold):** Never hold a SQL `FOR UPDATE` lock for 10 minutes while a user types their card! Set a **10-minute Redis TTL hold** (`SET seat:A12 user_42 NX EX 600`) or DB `status='HELD', expires_at=NOW()+10m`. If payment fails or expires, the seat auto-releases!
  3. **Hard Safety Net:** A PostgreSQL `UNIQUE(event_id, seat_id)` constraint guarantees double-booking is mathematically impossible even if Redis blips!

---

## 2. 🚗 Ride-Hailing & Quick Commerce (Uber & Swiggy Instamart)

**Core Challenge:** Millions of drivers/riders send GPS updates every 3 seconds; match the nearest driver/dark-store in `<100 ms`!

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        DRV["🚗 1M Drivers<br/>(GPS every 3s)"] -->|"WebSocket / UDP"| LOC["📍 Location Service"]
        LOC --> GEO[("🗺️ Geospatial Index<br/>(Redis Geo / H3 Hexagons / QuadTree)<br/>In-Memory!")]
        RIDER["📱 Rider Requests Cab"] --> MATCH["⚡ Dispatch / Matching Service"]
        MATCH -->|"Query Neighbor Hexagons"| GEO
        MATCH -->|"Lock 1 Driver (15s TTL)"| OFFER["📲 Push Offer to Nearest Driver"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

- **Key Patterns:**
  1. **Geospatial Indexing (`Geohash` / `QuadTree` / Uber `H3` Hexagons):** Divides the Earth into grid cells/hexagons so finding *"drivers within 3 km"* is an instant **$O(1)$ in-memory hash lookup** of your cell + 6 neighboring hexagons (never run slow `SQRT(lat²+lng²)` SQL scans across 1M rows!).
  2. **Swiggy Instamart Dark Stores:** Maps user GPS $\to$ nearest dark store ID $\to$ checks **pre-warmed Redis inventory** for that specific dark store $\to$ atomic SQL decrement at checkout!
  3. **High-Frequency GPS Writes:** Keep live driver coordinates in **Redis RAM** (not PostgreSQL!), and asynchronously batch-flush trip breadcrumbs to Kafka $\to$ S3/Cassandra for billing & audit.

---

## 3. 🤖 1M-Document Production AI Chatbot (RAG & Agentic Memory)

**Core Challenge:** Answer questions accurately across 1,000,000 private multi-tenant PDFs with zero permission leaks and instant streaming!

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        subgraph ING["📥 Async Ingestion"]
            S3["📦 S3 Docs"] --> K["📼 Kafka"] --> CH["✂️ Contextual Chunking +<br/>ACL Metadata"] --> ES["📖 BM25"] & VDB["🗺️ HNSW Vector DB<br/>(int8 Quantized)"]
        end

        subgraph LIVE["⚡ Live Query + Memory"]
            U["🐟 User"] --> ACL["🔐 Pre-Filter ACL<br/>(tenant_id + role)"]
            ACL --> ES & VDB --> RRF["🔀 Hybrid RRF (Top 50)"] --> RR["⚖️ Reranker (Top 5)"]
            RR --> MEM["🧠 Agent Memory<br/>(Short-term Redis +<br/>Long-term Profile DB)"] --> LLM["🤖 LLM + Guardrails"]
            LLM -->|"SSE Token Stream"| U
        end
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

- **Key Patterns:** **Contextual Chunking** + **Mandatory ACL Metadata Pre-Filtering** + **Hybrid Search (BM25 + HNSW)** + **Cross-Encoder Reranking** + **SSE Streaming** + **Input/Output Guardrails & Automated Faithfulness Evals**.

---

## 4. 📱 Dynamic Social Feed (Instagram / X / Twitter)

**Core Challenge:** 500M users scrolling home feeds in `<100 ms`—including celebrities with 100M followers!

| Strategy | 🧠 How It Works | ✅ Pros / ⚠️ Cons |
| :--- | :--- | :--- |
| **Fan-out-on-Write (Push)** | When Patrick (50 followers) posts, async Kafka workers immediately push `post_id` into all 50 followers' **pre-computed Redis Feed lists**. | **Instant 10ms reads!** *Breaks for Virat Kohli (100M followers = 100M Redis writes per tweet!)* |
| **Fan-out-on-Read (Pull)** | Don't pre-compute; when a user opens the app, query & merge recent posts from everyone they follow on the fly. | **Zero write amplification**, *but* slow reads if you follow 2,000 people! |
| **Hybrid Fan-Out (Industry Winner!)** | **Push** for regular users (`<10k` followers) + **Pull & Merge at Read Time** ONLY for followed mega-celebrities! | Best of both worlds — sub-100ms feeds AND zero celebrity write storms! |

---

## 🧪 Practice Lab: Why Did Coldplay Ticket Sales Crash Without a Waiting Room?

**Scenario:** You have 50 auto-scaled app servers and a sharded PostgreSQL database, yet 5 million fans hitting `GET /seats` at 12:00:00 PM still crash your entire site! Why?

> **Answer:** Auto-scaling takes 2–5 minutes to spin up new servers, while 5M concurrent fans arrive in **1 second**—overwhelming DB connection pools and NAT/LB limits before scaling reacts! A **Virtual Waiting Room** at the CDN Edge (Cloudflare Workers / Redis token queue) smooths 5M spikes into a predictable trickle!

---

## 🎥 Watch Next (Curated Playlist)

| 🎬 Video Title & Creator | 🎯 Blueprint Covered |
| :--- | :--- |
| [**How to Answer System Design Interview Questions (Complete Guide)**](https://www.youtube.com/watch?v=L9TfZdODuFQ) — *Exponent* | Step-by-step interview framework |
| [**Master System Design Interviews: 5 Key Questions & a Winning Template**](https://www.youtube.com/watch?v=OWVaX_cBrh8) — *System Design School* | Reusable whiteboard template |
| [**System Design Interview: Design Ticketmaster**](https://www.youtube.com/watch?v=fhdPyoO6aXI) — *Hello Interview* | Virtual waiting room & seat locks |
| [**Design Ticket Booking System like BookMyShow (HLD/LLD)**](https://www.youtube.com/watch?v=uamf0wRMx5o) — *InterviewWithBunny* | Indian ticketing spikes & locking |
| [**Design Uber: System Design Interview Breakdown**](https://www.youtube.com/watch?v=lsKU38RKQSo) — *Hello Interview* | Geospatial H3/QuadTree & dispatch |
| [**Design Uber Eats \| System Design Interview**](https://www.youtube.com/watch?v=dgawYAH0pO4) — *Exponent* | Quick-commerce & delivery tracking |
| [**You Can Learn AI Agent System Design In 19 Min**](https://www.youtube.com/watch?v=CyLYY_xb5bQ) — *Sean's AI Stories* | Production RAG + Vector DBs |
| [**20 Agentic AI System Design Interview Questions (10M Doc RAG!)**](https://www.youtube.com/watch?v=I4sGn8Z1vpI) — *Keerti Purswani* | Large-scale RAG & agent patterns |
| [**Agentic AI System Design Explained in 27 Minutes**](https://www.youtube.com/watch?v=mwN75EiGfCE) — *Aishwarya Srinivasan* | End-to-end agentic architectures |
| [**AI Agent Memory Layers (Graph RAG, Vector DB, SQLite, Mem0)**](https://www.youtube.com/watch?v=072eNztI06k) — *Sean's AI Stories* | Short-term & long-term AI memory |

---

👉 **Next:** [`Module 16: 3 Niche Real-World Product Systems`](../16-niche-product-systems)
