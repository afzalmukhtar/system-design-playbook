# 📚 Module 08: Multiple Pantries & Split Ledgers

### *How Databases Scale to 100 Million Users Using Read Clones, Split Ledgers, and Multi-Branch Padlocks*

📑 Photocopy Books ➡️ ⏱️ Ink-Dry Delay ➡️ ✂️ Splitting the Ledger ➡️ 👑 King Neptune Hotspot ➡️ 🔐 Cross-Branch Padlock

## Chapter 1: Photocopying the Master Ledger for Readers!

Even with SpongeBob's Hot Warming Counter catching 95% of reads, the Krusty Krab just exploded to **10 million customers** across Rock Bottom, New Kelp City, and Goo Lagoon!

Look at what's happening to Mr. Krabs' single Master Pantry Ledger:

- **90% of database work is still reading** (checking past order histories, running Mr. Krabs' daily profit charts, looking up unique customer receipts that weren't in the Hot Counter).
- **10% of database work is writing** (placing brand-new orders and updating stock).
- Every time Mr. Krabs runs a giant *"Show me all profits from 2026!"* report on the Master Ledger, the whole book locks up and paying customers can't place new orders!

**Mr. Krabs' Common-Sense Fix:**

Keep **ONE Master Ledger** strictly for writes (`INSERT` / `UPDATE` / `DELETE`). Hire a rapid-fire runner who continuously photocopies every newly written page onto **three Read-Only Copy Ledgers** placed around the building!

- Placing a new order? → Write to the **Master Ledger**!
- Viewing past receipts or Mr. Krabs' analytics? → Read from any of the **3 Read-Only Copy Ledgers**!

### Wait — What Sneaky Bug Shows Up Immediately?!

Pearl updates her delivery address to `"Coral Mall"` in the Master Ledger (`12:00:00.000`). Half a second later (`12:00:00.200`), she refreshes her profile page—which reads from Copy Ledger #2 *before* the runner finished photocopying her update! Pearl stares at her old address and panics: *"Did it fail?!"*

**The Simple Fix:** For the first 2–5 seconds right after a user edits their own profile, always route that specific user's reads straight back to the **Master Ledger** (so they always see their own fresh change!). Everyone else keeps reading happily from the fast Copy Ledgers!

### 🔧 Tech Review: `Read Replicas` & `Replication Lag`

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        APP["🧽 App Servers"] -->|"Writes (INSERT/UPDATE)<br/>+ Read-Your-Own-Writes"| PRIMARY[("👑 Primary DB (Master)<br/>Read + Write")]
        PRIMARY -.->|"Async WAL Streaming<br/>(⏱️ 50ms–2s Replication Lag)"| R1[("📑 Read Replica 1")]
        PRIMARY -.->|"Async WAL Streaming"| R2[("📑 Read Replica 2")]
        PRIMARY -.->|"Async WAL Streaming"| R3[("📑 Read Replica 3")]
        APP -->|"90% Heavy Reads &<br/>Analytics"| R1 & R2 & R3
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

| 🍔 Bikini Bottom Story | 💻 Engineering Term | 🧠 What It Means |
| :--- | :--- | :--- |
| Master Ledger + 3 Read-Only Photocopy Ledgers | **`Primary + Read Replicas`** | All writes hit the **Primary**; read traffic scales horizontally across multiple read-only replicas (also doubles as failover backup!). |
| Half-second delay before photocopy updates | **`Replication Lag`** | In async replication, replicas briefly trail the primary — causing momentary stale reads (eventual consistency). |
| Routing Pearl's own refresh back to Master for 5s | **`Read-Your-Own-Writes`** | Routes a user's immediate post-write reads to the Primary (or tracks replication offset) so users never think their save vanished! |

---

## Chapter 2: One Single Book Physically Explodes — Time to Slice It!

Read Replicas solved our read problem—until the Krusty Krab hit **50,000 NEW ORDERS EVERY SECOND** and **50 TERABYTES** of history!

Now even the single Master Ledger is physically too small and too slow for all those **WRITES**! Adding more Read Replicas doesn't help writes at all—because every single replica still has to copy 100% of the exact same giant 50 TB book!

**Sandy's Bold Fix:** Stop putting every fish in the ocean into ONE giant book! Slice the Master Ledger horizontally into **4 completely separate, smaller Pantry Ledgers**—each living in its own building on its own disk! Now 4 Master Ledgers accept writes in parallel (4× write speed, 4× storage capacity)!

**How do you decide WHICH Ledger holds WHICH customer?!** Three classic strategies:

1. **Alphabet / Range Slicing:**
   - Ledger 1: Customers `A–G` (or IDs `1–25M`)
   - Ledger 2: Customers `H–M` (or IDs `25M–50M`)
   - Ledger 3: Customers `N–S` • Ledger 4: `T–Z`
   - *Catch:* What if 80% of Bikini Bottom names start with **S** (*SpongeBob, Squidward, Sandy, Sheldon*)?! Ledger 3 melts while Ledger 4 sits empty!
2. **Magic Number Mixing (Hash Slicing):** Run every Customer ID through a blender formula (`hash(user_id)`) onto a Consistent Hashing Clock Wheel (from Module 04!) to scatter customers perfectly evenly across all 4 Ledgers!
   - *Catch:* Finding *"All orders placed between Monday and Tuesday"* now requires asking ALL 4 Ledgers and stitching the answers together!
3. **City Map / Lookup Directory:** Keep a smart Directory Map routing every city or workspace to its exact Ledger:
   - Bikini Bottom → Ledger 1 • New Kelp City → Ledger 2 • Goo Lagoon → Ledger 3!
   - *Superpower:* Fast local city lookups + super flexible to move one big customer to their own Ledger!

### 🔧 Tech Review: `Horizontal Sharding` (`Range`, `Hash`, & `Geo/Directory`)

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart TD
    subgraph CANVAS[" "]
        direction TB
        APP["🧽 App Servers / Shard Router"] --> ROUTER{"🧭 Shard Key Lookup<br/>(e.g., user_id or region)"}
        ROUTER -->|"Shard 1"| S1[("🗄️ Pantry Shard 1<br/>25% of Users + Writes")]
        ROUTER -->|"Shard 2"| S2[("🗄️ Pantry Shard 2<br/>25% of Users + Writes")]
        ROUTER -->|"Shard 3"| S3[("🗄️ Pantry Shard 3<br/>25% of Users + Writes")]
        ROUTER -->|"Shard 4"| S4[("🗄️ Pantry Shard 4<br/>25% of Users + Writes")]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

| 💻 Strategy | ✅ Superpower | ⚠️ Pain Point | 🎯 Best Fit |
| :--- | :--- | :--- | :--- |
| **`Range-Based`** | Super fast range queries (`date BETWEEN X AND Y`). | **Severe Hotspots!** (e.g., sharding by date puts 100% of today's traffic on 1 shard!). | Time-series archives with cold older partitions. |
| **`Hash-Based`** (Consistent Hash) | **Evenest possible distribution** across all shards! | Range queries must scatter-gather across every shard. | User accounts, orders, feeds (Discord, Instagram, Notion). |
| **`Geo / Directory`** | Keeps Indian users on India shards (low latency + data residency laws!); easy custom moves. | Directory lookup table itself must be fast, cached, and highly available. | Global apps (Uber cities, Swiggy zones, B2B multi-tenant SaaS). |

---

## Chapter 3: The Hidden Tax of Splitting Ledgers & The King Neptune Problem!

Once Mr. Krabs slices his Master Ledger into 4 Shards, three famous headaches pop up immediately:

1. **Cross-Ledger Reports Hurt!** Asking *"Join Customer Patrick (Shard 1) with Restaurant Orders (Shard 3) and Coupons (Shard 4)"* can no longer use a single fast SQL `JOIN`—the app has to query multiple shards and stitch results in memory!
2. **The Moving-Day Nightmare (Resharding):** When 4 Ledgers fill up and you expand to 8 Ledgers, physically copying terabytes of live customer pages from old books into new books without dropping a single live order is one of the hardest surgeries in engineering! *(That's why companies like Notion & Figma use **Logical Shards**—start with 4,096 virtual slices spread on 4 physical servers, so moving a slice to a new server is clean and surgical!)*
3. **The King Neptune Celebrity Meltdown (`Hot Shard`!):** Even with perfect Hash Sharding, **King Neptune** tweets *"I'm buying Krabby Patties for ALL 5,000,000 royal fans right now!"*
   - King Neptune lives on **Shard #2**.
   - Instantly, **90% of the entire ocean's traffic slams into Shard #2** while Shards #1, #3, and #4 sit calmly at 5% CPU!
   - **The Two Celebrity Fixes:**
     - **Salting (Key Splitting):** Split King Neptune's mega-key into 10 sub-keys (`neptune_0` through `neptune_9`) spread across ALL shards—writes spread 10× wider, and reads merge those 10 buckets!
     - **VIP Isolation (Dedicated Shard):** Move mega-celebrities (or giant enterprise customers like Walmart on Notion) onto their own dedicated high-power shard + aggressive Hot Cache!

### 🔧 Tech Review: `Resharding Pain` & `Hot Shard / Celebrity Problem`

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        subgraph HOT["💥 Hot Shard (Celebrity Problem)"]
            FANS["🐟 5M Fans hitting King Neptune"] -->|"All hash to Shard 2!"| SH2["🔥 Shard 2 (100% MELTDOWN!)"]
        end

        subgraph FIX["✅ Fix: Key Salting + Dedicated VIP Cache"]
            FANS2["🐟 5M Fans"] --> SALT["🧂 Salt Key: neptune_0..9"]
            SALT --> D1["🗄️ Shard 1 (10%)"] & D2["🗄️ Shard 2 (10%)"] & D3["🗄️ Shard 3 (10%)"]
        end
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

---

## Chapter 4: One Secret Ticket Across Four Separate Buildings!

Remember Pessimistic Locking (`SELECT ... FOR UPDATE`) from Module 06? That worked effortlessly when every cook shared ONE single database!

Now imagine Mr. Krabs launches a multi-branch giveaway spanning **4 different Pantry Shards AND 3 separate services** (Orders, Payments, Coupons)! There is no single SQL database row that all 4 buildings share anymore—so how do you stop SpongeBob (Branch 1) and Jim (Branch 2) from simultaneously running the exact same *"Process Monthly Payout #99"* job or claiming the same cross-branch prize?!

**Sandy's Solution — The Central Town-Square Lock Box!**

Place a super-fast **Shared Padlock Station** right in the center of Bikini Bottom!

- Before touching the prize, SpongeBob tries to drop his name tag (`lock:prize_99 = spongebob`) into the Lock Box with two strict rules:
  1. *"Only succeed if the box is currently EMPTY!"* (`NX`)
  2. *"Auto-unlock in 10 seconds if I pass out!"* (`PX 10000` — prevents permanent deadlocks if SpongeBob crashes!)
- Jim tries 1 millisecond later → Sees SpongeBob's tag inside → **Rejected!** Waits or exits cleanly!
- When SpongeBob finishes, he removes **ONLY his own tag** (using a quick check so he never accidentally deletes Jim's newer tag if SpongeBob's 10s timer already expired!).

**Wait—what if ONE central Lock Box crashes?!**

Run **5 independent Lock Boxes** across town! To win the lock, SpongeBob must grab a majority (at least 3 out of 5 boxes) quickly—and for ultra-critical money writes, stamp every lock with an **ever-increasing Ticket Number** (`Token #42`, `Token #43`) so even if a sleepy SpongeBob wakes up late, the Pantry rejects his outdated `#42` write!

### 🔧 Tech Review: `Distributed Locks` (`Redis SET NX PX`, `Redlock`, & `Fencing Tokens`)

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
sequenceDiagram
    autonumber
    participant W1 as 🧽 Worker 1 (Branch A)
    participant Redis as 🔐 Redis Distributed Lock
    participant W2 as 👨‍🍳 Worker 2 (Branch B)
    participant DB as 🗄️ Storage / Pantry
    rect rgb(255, 255, 255)
        W1->>Redis: SET lock:payout_99 "uuid_1" NX PX 10000
        Redis-->>W1: ✅ OK (Lock Acquired! Fencing Token #42)
        W2->>Redis: SET lock:payout_99 "uuid_2" NX PX 10000
        Redis-->>W2: ❌ NIL (Already locked by Worker 1!)
        W1->>DB: Write with Token #42 ✅
        W1->>Redis: Atomic Lua Script: IF val == "uuid_1" THEN DEL lock:payout_99 🔓
    end
```

| 💻 Mechanism | 🧠 How It Works | ⚠️ Crucial Safety Detail |
| :--- | :--- | :--- |
| **`Redis SET NX PX`** | Atomic single-command acquire: set key **only if Not eXists** (`NX`) with mandatory **TTL expiry** (`PX`). | Always store a unique `owner_uuid` and release via an **atomic Lua script** (check owner before `DEL`)! |
| **`Redlock`** | Acquires the lock across a **quorum (majority, e.g., 3 of 5)** independent Redis masters so 1 Redis crash doesn't break locking. | Still vulnerable to extreme GC pauses/clock jumps for strict financial correctness — pair with **Fencing Tokens** or ZooKeeper/etcd when 100% safety is mandatory! |
| **`Fencing Tokens`** | Lock service issues a strictly increasing integer (`#42`, `#43`); DB rejects writes with older tokens. | Protects against a paused worker waking up after its lock TTL expired and corrupting newer data! |

---

## 🗺️ Summary: The Full Database Scaling Ladder

Always climb this ladder **IN ORDER** — never jump to Step 4 on Day 1!

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        L1["1️⃣ Optimize Queries &<br/>Add B-Tree Indexes"] --> L2["2️⃣ Vertical Scale +<br/>Redis Hot Cache"]
        L2 --> L3["3️⃣ Add Read Replicas<br/>(Scales 90% Reads!)"]
        L3 --> L4["4️⃣ Horizontal Sharding<br/>(Last Resort for<br/>Massive Writes / TBs!)"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

### 🌍 Real-World Examples

- **Notion (100M+ Users):** Stayed on 1 giant PostgreSQL DB for years, then sharded cleanly by `workspace_id` across 480 logical shards on physical PostgreSQL hosts so a single user's pages always live together with zero cross-shard joins!
- **Figma (10M+ Users):** First split tables by function (vertical partitioning—Files DB vs. Users DB), then horizontally sharded their hottest tables cleanly with minimal downtime!
- **Uber & Swiggy:** Shard operational ride/order data geographically (by City / Region) because a Bengaluru rider never needs a SQL join with a Delhi restaurant!
- **Instagram / X (Twitter):** Combine Hash Sharding by `user_id` + Hot-Key Caching / Dedicated handling to prevent celebrities like Virat Kohli or Taylor Swift from melting a single shard!

---

## 🧭 What to Do & When to Do It

| 🎯 Bottleneck You Hit | ✅ Best Fix | 💡 Why |
| :--- | :--- | :--- |
| Heavy read traffic & slow analytics queries | **`Read Replicas`** + **`Redis Cache`** | Zero app redesign; offloads 90% of reads cleanly. |
| User edits profile & sees stale old data 1s later | **`Read-Your-Own-Writes`** | Route user's reads to Primary briefly after a write. |
| Primary DB maxed out on **WRITES** or exceeds 5–10 TB | **`Horizontal Sharding`** | Splits both write QPS and storage across independent primaries. |
| Picking a Shard Key | Choose high-cardinality key matching **90% of queries** (e.g., `user_id` or `tenant_id`) | Eliminates slow cross-shard joins and minimizes hotspots! |
| Preventing duplicate cron jobs / multi-service races | **`Redis Distributed Lock`** (`SET NX PX` + Lua + Fencing Token) | Coordinates mutual exclusion cleanly across independent microservices. |

---

## 🧪 Practice Problems: Multi-Pantry Scaling Lab

#### 🧪 Problem 1: The Terrible Shard Key!
**Scenario:** An engineer shards the Krusty Krab's `orders` table by **`order_date`** (Shard 1 = Jan–Mar, Shard 2 = Apr–Jun, Shard 3 = Jul–Sep, Shard 4 = Oct–Dec). It is currently December 16th — and Shard 4 is crashing at 100% CPU while Shards 1, 2, and 3 sit at 1% CPU! Why?
> **Cause:** Classic **Range-Sharding Hotspot!** 99% of active orders happen *today*, so sharding by date dumps virtually 100% of live writes onto ONE single current shard!  
> **Fix:** Shard by a high-cardinality, evenly distributed key like **`hash(user_id)`** or **`hash(order_id)`** (or `city_id` if regional) so today's writes spread across ALL 4 shards!

#### 🧪 Problem 2: The Stale Order Confirmation!
**Scenario:** A customer places a Swiggy order (written to the Primary DB) and is immediately redirected to `/orders/latest` (which queries a Read Replica). Due to 400ms of Replication Lag, the customer sees *"You have no active orders!"* and panics! How do you fix this?
> **Cause:** Async **Replication Lag** broke Read-Your-Own-Writes consistency.  
> **Fix:** For critical post-write flows (like immediately viewing an order you just placed, or for 5 seconds after a user's write), route reads to the **Primary DB** (or return the newly created order object directly in the `201 Created` response)!

#### 🧪 Problem 3: The Expired Redis Lock Disaster!
**Scenario:** Worker 1 grabs a Redis lock with a `5-second TTL` to deduct ₹10,000. Worker 1 hits a sudden 7-second Java GC freeze! At Second 5, Redis auto-expires the lock, so Worker 2 grabs the lock and deducts ₹10,000. At Second 7, Worker 1 wakes up unaware its lock expired and ALSO deducts ₹10,000! How do you prevent this?
> **Cause:** TTL-based distributed locks cannot guarantee safety by themselves against process pauses.  
> **Fix:** Use **Fencing Tokens** (an auto-incrementing number issued with each lock grant — Worker 1 gets `#10`, Worker 2 gets `#11`; the DB checks `token > last_seen_token` and rejects Worker 1's stale `#10` write!) AND make payment writes **Idempotent**!

---

## 🎥 Watch Next (Curated Playlist)

| 🎬 Video & Creator | ⏱️ Focus | 👀 What to Watch For |
| :--- | :---: | :--- |
| [**How Notion Scaled to 100 Million Users Without Their Database Exploding**](https://www.youtube.com/watch?v=HruBoinmPBA) — *Kiki's Bytes* | `Full Video` | Real production case study on **Logical vs. Physical Sharding & picking the right Shard Key!** |
| [**How Figma Scaled To 10 Million Users**](https://www.youtube.com/watch?v=Ujoo2_ZodSw) — *Kiki's Bytes* | `Full Video` | Walks through the exact scaling ladder: **Vertical $\to$ Partitioning $\to$ Horizontal Sharding!** |
| [**How Uber Saved Millions in Database Costs**](https://www.youtube.com/watch?v=0cmpTMv_D1o) — *Kiki's Bytes* | `Full Video` | Real-world insights on **Read Replicas, caching, and database storage scaling**. |
| [**This single query costs $1,000,000 a month!**](https://www.youtube.com/watch?v=Ckdw7L3JWrg) — *Kiki's Bytes* | `Full Video` | Why optimizing queries, indexes, and avoiding scatter-gather scans saves millions before sharding! |

> **Technical Reference:** [08.1-database-scaling-sharding.md](08.1-database-scaling-sharding.md)

---

## ⚖️ What NOT to Do, Trade-Offs & Back-of-the-Envelope Math

### 🚫 What NOT to Do

1. **NEVER shard prematurely!** Sharding breaks cross-shard SQL `JOIN`s, foreign keys, auto-increment IDs, and simple ACID transactions. Exhaust Indexes → Vertical Scaling → Caching → Read Replicas FIRST!
2. **Never delete a Redis lock blindly with plain `DEL key`:** Always verify the value equals your unique `owner_id` inside an atomic Lua script so you never accidentally unlock someone else's active lock!
3. **Never put synchronous replication across continents for everyday web traffic:** Waiting for a Tokyo replica to ACK every Mumbai write adds ~150 ms to every single `INSERT`!

### 🧮 Back-of-the-Envelope Math: How Many Replicas & Shards Do You Actually Need?

Suppose 1 single PostgreSQL server comfortably handles:
$5,000 \text{ Read QPS}$ **OR** $2,000 \text{ Write QPS}$, and $4 \text{ TB}$ of fast indexed data.

Now the Krusty Krab reaches state-wide scale: **$40,000 \text{ Read QPS}$**, **$10,000 \text{ Write QPS}$**, and **$20 \text{ TB}$** of active orders!

- **Can Read Replicas alone save us?**
  - **Reads ($40,000$ QPS):** Easy! $10$ Read Replicas could handle reads (and a 90% Redis cache drops reads to $4,000$ QPS!).
  - **Writes & Storage:** **NO!** $10,000 \text{ Write QPS} > 2,000$ limit **AND** $20 \text{ TB} > 4 \text{ TB}$ limit! Now Sharding is truly justified!
- **Minimum Shards Needed:**

$$\text{By Writes: } \frac{10,000}{2,000} = 5 \text{ shards}, \qquad \text{By Storage: } \frac{20 \text{ TB}}{4 \text{ TB}} = 5 \text{ shards}$$

Pick the next clean power-of-2 with growth headroom $\implies$ **8 Physical Shards** (each paired with 1–2 Read Replicas for HA & reads) using **1,024 Logical Shards** so future expansion to 16 hosts is painless!

---

### 🚨 Cliffhanger: Phase 3 Complete — Now the Krusty Krab Goes GLOBAL!

We conquered Databases, ACID, Locking, Hot Caches, Read Replicas, and Sharding!

**NOW MR. KRABS OPENS BRANCHES IN MUMBAI, LONDON, TOKYO, AND NEW YORK!**

Suddenly, users in London wait 3 seconds loading giant Krabby Patty menus/videos from Bikini Bottom, our database can't store 10 million HD food photos or search 1 million recipes by meaning, **AND** checkout is taking 8 seconds because we wait synchronously for Emails, SMS, Invoices, and Loyalty points!

Welcome to **Phase 4** (`09-cdn-and-global-scale`, `10-storage-search-and-ai-rag`, `11-kafka-queues-pubsub`)!
