# 🏆 Interview Mastery Part 1: Top 10 Most Common System Design Questions
### *Complete Senior-Level Blueprints — Requirements, Full Capacity Math, APIs & Schemas, Mermaid Diagrams, Deep Dives & Interviewer Traps*

`1. URL Shortener` • `2. Rate Limiter` • `3. WhatsApp Chat` • `4. Social Feed` • `5. BookMyShow / IRCTC` • `6. Uber / Instamart` • `7. Notification System` • `8. YouTube / Hotstar` • `9. Google Drive` • `10. Search Autocomplete`

---

## 🧭 Universal 45-Minute System Design Interview Framework

Use this exact pacing on **every** question below so you never run out of time before the deep dives:

| ⏱️ Time | 🎯 Stage | ✅ What the Interviewer Evaluates |
| :---: | :--- | :--- |
| **0–5 min** | **Requirements & Scope** | Nail 3–4 **Functional** features + 3–4 **Non-Functional** constraints (Read/Write ratio, Latency SLA, CP vs. AP). |
| **5–10 min** | **Capacity Estimation** | Compute **only numbers that drive architecture choices** (QPS, Peak QPS, 5-Yr Storage, Bandwidth, Cache RAM). |
| **10–15 min** | **APIs & Data Model** | Define crisp endpoints + exact SQL/NoSQL tables, Primary Keys, Indexes, and Shard Keys. |
| **15–25 min** | **High-Level Design** | Draw the clean end-to-end happy path (Client $\to$ Edge/LB $\to$ Services $\to$ Cache/DB $\to$ Async Queues). |
| **25–42 min** | **Deep Dives & Bottlenecks** | Proactively solve the **3 hardest challenges** (concurrency locks, celebrity hot keys, sharding, fault tolerance). |
| **42–45 min** | **Observability & Trade-Offs** | Call out `p99` metrics, failure recovery, and what breaks next at $10\times$ scale. |

---

# 1️⃣ Design a URL Shortener (`TinyURL` / `bit.ly`)

## 1. Requirements
- **Functional:**
  1. Given a long URL, generate a unique short URL (`https://sho.rt/aB9x2K1`).
  2. Visiting the short URL redirects the user to the original long URL.
  3. Support optional custom aliases (`sho.rt/krusty`) and expiration TTLs.
  4. Track click analytics (click counts, timestamp, country, referrer).
- **Non-Functional:**
  - **Extreme Read-Heavy ($100:1$ Read-to-Write ratio).**
  - **Low Latency:** Redirects in **$< 50\text{ ms}$** (`p99`).
  - **High Availability (`99.99%`)** over strict global consistency (**AP** for reads; unique constraint on writes).
  - **Unpredictable URLs:** Competitors must not guess how many URLs were created today by incrementing sequential IDs.

## 2. Full Back-of-the-Envelope Calculations
- **Traffic Assumptions:** $100\text{M}$ new URLs created per month; $100:1$ read/write ratio.
- **Write QPS:**
  $$\text{Write QPS} = \frac{100 \times 10^6}{30 \times 86{,}400} \approx \frac{10^8}{2.5 \times 10^6} \approx \mathbf{40\text{ Writes/sec}} \quad (\text{Peak } 3\times \approx \mathbf{120\text{ W-QPS}})$$
- **Read (Redirect) QPS:**
  $$\text{Read QPS} = 40 \times 100 = \mathbf{4{,}000\text{ Reads/sec}} \quad (\text{Peak } 3\times \approx \mathbf{12{,}000\text{ R-QPS}})$$
- **Key Space (Base62: `[a-z, A-Z, 0-9]` = $62$ characters):**
  - 6 chars: $62^6 \approx 56.8\text{ Billion}$ (lasts $\sim 47$ years).
  - **7 chars:** $62^7 \approx \mathbf{3.52\text{ Trillion}}$ unique URLs (lasts **2,900+ years** — safe winner!).
- **5-Year Storage** (Avg record = $500\text{ bytes}$: `short_code` + `long_url` + `user_id` + `created_at` + `expires_at`):
  $$\text{Total Records} = 100\text{M/mo} \times 12 \times 5 = 6 \times 10^9\text{ URLs}$$
  $$\text{Storage}_{5\text{yr}} = 6 \times 10^9 \times 500\text{ B} = \mathbf{3\text{ TB}} \quad (\text{With } 3\times \text{ replication} = \mathbf{9\text{ TB}})$$
- **Cache RAM (80/20 Rule on Daily Active Redirects):**
  - Daily redirects $= 4{,}000 \times 10^5 = 400\text{M}$; assume $\sim 100\text{M}$ distinct active URLs/day.
  - Cache hottest $20\%$ ($20\text{M}$ URLs $\times 500\text{ B}$) $= \mathbf{10\text{ GB}}$ $\implies$ provision a **32 GB Redis Cluster** for massive headroom!

## 3. Core APIs & Data Model
- `POST /api/v1/urls` — Body: `{ long_url, custom_alias?, expires_at? }` $\to$ `201 Created` `{ short_url: "https://sho.rt/aB9x2K1" }`
- `GET /{short_code}` $\to$ `302 Found` with Header `Location: https://original-long-url.com/...`

| Column | Type | Constraint / Index |
| :--- | :--- | :--- |
| `short_code` | `VARCHAR(10)` | **Primary Key (Partition/Shard Key)** |
| `long_url` | `TEXT` | Indexed only if deduplicating per-user |
| `user_id` | `BIGINT` | Nullable (for anonymous links) |
| `created_at` | `TIMESTAMP` | Creation time |
| `expires_at` | `TIMESTAMP` | Nullable TTL (lazy delete + background sweeper) |

> **Database Choice:** Simple exact-match Key-Value lookup (`short_code -> long_url`) with zero joins $\implies$ **DynamoDB / Cassandra** (effortless sharding by `short_code`) or **PostgreSQL sharded by `short_code`**.

## 4. End-to-End Architecture & Sequence Diagrams

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        U["📱 Client"] --> LB["⚖️ L7 Load Balancer"]
        LB -->|"POST /api/v1/urls"| WS["✍️ Write Service<br/>(Stateless)"]
        LB -->|"GET /{short_code}"| RS["⚡ Redirect Service<br/>(Stateless)"]

        WS -->|"Leases ID Block<br/>(100K IDs at a time)"| ZK["🔐 ZooKeeper / etcd<br/>(Counter Range Allocator)"]
        WS -->|"Persist + Warm Cache"| DB[("🗄️ DynamoDB / Sharded DB<br/>PK: short_code")]
        WS -.->|"Pre-populate"| REDIS

        RS -->|"1. Check Cache (95% Hit, 1ms)"| REDIS[("🔥 Redis Cluster (LRU)")]
        RS -.->|"2. Cache Miss (5%)"| DB
        RS -.->|"3. Async Click Event<br/>(Non-blocking!)"| K["📼 Kafka: url-clicks"]
        K --> FLINK["⚡ Stream Aggregator"] --> OLAP[("📊 ClickHouse Analytics")]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
sequenceDiagram
    autonumber
    participant Browser
    participant RS as Redirect Service
    participant Redis as Redis Cache
    participant DB as DynamoDB
    participant Kafka
    rect rgb(255, 255, 255)
        Browser->>RS: GET /aB9x2K1
        RS->>Redis: GET url:aB9x2K1
        alt Cache Hit (95%)
            Redis-->>RS: "https://example.com/sale"
        else Cache Miss (5%)
            RS->>DB: GetItem(short_code="aB9x2K1")
            DB-->>RS: { long_url, expires_at }
            RS->>Redis: SETEX url:aB9x2K1 86400 "https://..."
        end
        RS--)Kafka: Async Emit { short_code, ip, ua, ts }
        RS-->>Browser: HTTP 302 Found (Location: https://example.com/sale)
    end
```

## 5. Deep-Dive Engineering Mechanics
1. **Why Range-Based Counter + Base62 Beats MD5/Random Hashing:**
   - *MD5 + Truncate:* Taking the first 7 chars of `MD5(long_url)` causes hash collisions; resolving collisions requires querying the DB in a retry loop (`SELECT -> Collision -> Append salt -> Retry`), adding unpredictable latency.
   - *ZooKeeper Range Allocator:* ZooKeeper assigns disjoint integer ranges to each Write Server (Server 1 gets `1,000,001–1,100,000`; Server 2 gets `1,100,001–1,200,000`). Servers increment locally in RAM (**zero DB/network coordination per write!**), scramble the bits with a reversible **Feistel Cipher** (so IDs look random and non-guessable!), and encode to **Base62**. If a server crashes mid-range, losing 50K unused numbers out of 3.5 Trillion is completely harmless!
2. **Preventing Cache Penetration Attacks:**
   - Attackers querying random 7-char strings (`GET /zzzzzz1`) bypass Redis and hammer the DB. Put a **Bloom Filter** in front of the DB + cache `NOT_FOUND` results with a short `60s` TTL + rate-limit suspicious IPs.
3. **Handling Expiration (`TTL`):**
   - Don't run a heavy DB delete scan every second. Use **Lazy Deletion** (if `NOW() > expires_at`, return `404` and delete async) combined with an off-peak nightly sweeper job to reclaim disk space.

## 6. Interviewer Follow-Up Traps
- **Trap 1 — `HTTP 301` vs. `HTTP 302` Redirect?**
  > **`301 Moved Permanently`** instructs browsers/ISPs to cache the redirect permanently — lowering your server load, *but* completely breaking click analytics because repeat clicks never reach your servers! **`302 Found`** forces the browser to hit your server every time — enabling accurate analytics and allowing link edits/revocations. Choose **`302`** whenever analytics or mutable targets matter!
- **Trap 2 — What if the exact same long URL is submitted by 1 million different users?**
  > Creating a unique short link per user (rather than sharing 1 global short link) is actually *better* because each user gets isolated analytics, custom TTLs, and independent deletion without breaking another user's link.

---

# 2️⃣ Design a Distributed Rate Limiter

## 1. Requirements
- **Functional:**
  1. Throttle incoming requests based on configurable rules (per `user_id`, `api_key`, `IP`, or endpoint — e.g., `POST /otp`: 5/min; Free Tier API: 100/min; Pro Tier: 5,000/min).
  2. Return `HTTP 429 Too Many Requests` with `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `Retry-After` headers.
  3. Support dynamic rule updates without restarting servers.
- **Non-Functional:**
  - **Ultra-Low Latency Overhead:** Adds **$< 5\text{ ms}$** (`p99`) per request.
  - **Distributed Accuracy:** Enforced globally across 50+ stateless API Gateways.
  - **High Availability & Fault Tolerance:** Rate limiter failure must never silently take down the core business.

## 2. Full Back-of-the-Envelope Calculations
- **Traffic:** $100\text{M}$ total users, $10\text{M}$ active users per minute; **$500{,}000\text{ QPS}$** across API Gateways.
- **Memory Sizing (Token Bucket vs. Sliding Window Log):**
  - *Token Bucket / Sliding Window Counter:* Each key stores `{ tokens: int, last_refill_ts: int }` + Redis key string $\approx \mathbf{64\text{ bytes}}$.
    $$\text{Total RAM} = 10 \times 10^6 \times 64\text{ B} = \mathbf{640\text{ MB}}$$
  - *Sliding Window Log (at $100\text{ req/min}$):* Stores up to $100 \times 8\text{ B}$ timestamps + Sorted Set overhead $\approx 1.5\text{ KB/user} \implies \mathbf{15\text{ GB RAM}}$ ($23\times$ heavier!).
- **Redis Shards Needed:** 1 Redis shard handles $\sim 100{,}000\text{ ops/sec}$ cleanly:
  $$\text{Redis Shards} = \frac{500{,}000\text{ QPS}}{100{,}000} \times 1.5\text{ headroom} \approx \mathbf{8\text{ Redis Primary Shards}} \text{ (+ 8 Replicas)}$$

## 3. Algorithm Comparison & Selection

| Algorithm | Memory | Boundary Spike Bug? | Burst Friendly? | Verdict |
| :--- | :---: | :---: | :---: | :--- |
| **Token Bucket** | $O(1)$ | No | **Yes (Controlled)** | **Winner for General APIs** (AWS, Stripe) |
| **Leaky Bucket** | $O(Q)$ | No | No (Strict Smooth) | **Winner for Protecting Fragile Backends** (Shopify) |
| **Fixed Window** | $O(1)$ | **Yes ($2\times$ at edge)** | Yes | Avoid for strict quotas |
| **Sliding Window Log** | $O(N)$ | No ($100\%$ exact) | No | Too RAM-heavy at high QPS |
| **Sliding Window Counter** | $O(1)$ | Near-Zero ($\sim 99.9\%$) | Slight | **Winner for High-QPS Strict Quotas** |

## 4. Architecture & Atomic Execution Flow

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        C["📱 Clients / Bots"] --> GW["🛡️ API Gateway Fleet<br/>(Stateless Middleware)"]
        RULES["⚙️ Rules Service + DB"] -.->|"Push / Poll Every 30s<br/>(Cached in Local RAM)"| GW
        GW <-->|"1 Atomic Lua Call (<2ms)<br/>Sharded by user_id"| REDIS[("🔥 Sharded Redis Cluster<br/>(8 Primaries + 8 Replicas)")]
        GW -->|"✅ Tokens Available"| APP["🚀 Backend Services"]
        GW -.->|"🚫 Tokens = 0"| R429["❌ HTTP 429 + Retry-After"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
sequenceDiagram
    autonumber
    participant Client
    participant GW as API Gateway
    participant Redis as Redis Shard (Single-Threaded)
    rect rgb(255, 255, 255)
        Client->>GW: POST /api/orders (user_42)
        Note over GW: Reads rule from Local RAM Cache<br/>(Capacity=10, Refill=2/sec)
        GW->>Redis: EVALSHA token_bucket_lua KEY=rl:user_42 NOW=1700001005
        Note over Redis: ATOMIC EXECUTION (Zero Race Condition!):<br/>1. Read {tokens, last_ts}<br/>2. tokens = min(10, tokens + (NOW - last_ts)*2)<br/>3. If tokens >= 1: decrement, save, return ALLOW<br/>4. Else: return DENY + retry_after
        Redis-->>GW: { allowed: true, remaining: 7 }
        GW->>Client: Forward to Backend (Headers: X-RateLimit-Remaining: 7)
    end
```

## 5. Deep-Dive Engineering Mechanics
1. **Eliminating Distributed Race Conditions (Redis Lua Scripts):**
   - If two Gateways concurrently run `GET -> compute in app -> SET`, both read `tokens = 1` and allow 2 requests! Running the entire Token Bucket refill-and-decrement inside a **Redis Lua Script** guarantees single-threaded atomic execution on that shard in 1 network round-trip!
2. **Synchronization Across Multi-Region Clusters:**
   - Cross-continent synchronous Redis calls add $200\text{ ms}$ (unacceptable!). Instead, run **local Redis clusters per region** and asynchronously sync counter deltas via CRDTs/gossip every 1–2s — or split a user's global quota proportionally across regions with sticky Geo-DNS routing!
3. **Keying Without Breaking Shared Corporate Wi-Fi (NAT):**
   - Never apply strict IP-only rate limits to authenticated APIs (500 employees behind one Bengaluru office NAT router share 1 public IP!). Key authenticated traffic by **`user_id` / `api_key`**, and apply IP-based limits strictly on unauthenticated auth routes (`/login`, `/signup`, `/otp`).

## 6. Interviewer Follow-Up Traps
- **Trap 1 — Redis Cluster crashes for 30 seconds. What happens to live traffic?**
  > Explicitly choose **Fail-Open vs. Fail-Closed per endpoint!** For e-commerce browsing/checkout, **Fail-Open** with a lightweight in-memory per-Gateway fallback limiter so you don't lose revenue. For `/otp-verify` or `/login`, **Fail-Closed** to prevent credential stuffing!
- **Trap 2 — How do you avoid an extra network hop for ultra-high-throughput endpoints?**
  > Use **Local Batch Token Reservation**: each Gateway reserves 50 tokens at a time from Redis for a hot key and decrements locally in RAM, trading tiny burst slack for $50\times$ fewer Redis RPCs!

---

# 3️⃣ Design a Real-Time Chat System (`WhatsApp` / `Discord`)

## 1. Requirements
- **Functional:**
  1. 1-on-1 direct messaging and Group chats (up to 500 members).
  2. Real-time delivery with **Sent ($\checkmark$), Delivered ($\checkmark\checkmark$), and Read (Blue $\checkmark\checkmark$)** receipts.
  3. Online / Last Seen presence indicator.
  4. Offline message queuing & multi-device sync.
  5. Image/video/file sharing.
- **Non-Functional:**
  - **Low Latency:** Real-time delivery **$< 200\text{ ms}$**.
  - **Strict Ordering:** Messages inside a conversation must render in exact causal order.
  - **Durability & At-Least-Once Delivery:** Zero lost messages; client deduplicates by `client_msg_id`.

## 2. Full Back-of-the-Envelope Calculations
- **Scale:** $500\text{M}$ DAU; $100\text{M}$ peak concurrent online users; avg $40$ messages/user/day.
- **Message Write QPS:**
  $$\text{Daily Messages} = 500\text{M} \times 40 = 20\text{B msgs/day}$$
  $$\text{Avg QPS} = \frac{20 \times 10^9}{10^5\text{ s}} = \mathbf{200{,}000\text{ QPS}} \quad (\text{Peak } 3\times = \mathbf{600{,}000\text{ Write QPS!}})$$
- **Text Storage (Avg $100\text{ bytes/msg}$):**
  $$\text{Daily} = 20\text{B} \times 100\text{ B} = \mathbf{2\text{ TB/day}} \implies \mathbf{5\text{-Year Storage} = 2\text{ TB} \times 1{,}825 \approx 3.65\text{ PB}}$$
- **Stateful WebSocket Gateway Servers** (1 tuned Linux server holds $\sim 100{,}000$ open TCP WebSocket connections comfortably):
  $$\text{Chat Gateways} = \frac{100 \times 10^6}{100{,}000} = \mathbf{1{,}000\text{ servers}} \quad (+20\%\text{ buffer} = \mathbf{1{,}200\text{ servers}})$$

## 3. Data Model (Why Cassandra / ScyllaDB Wins!)
- `600,000 Write QPS` + `3.65 PB` append-only history + range reads (`Get last 50 messages of chat X`) $\implies$ **Cassandra / ScyllaDB** (LSM-Tree sequential disk writes + linear horizontal sharding)!
- **Schema (`messages` table):**
  - **Partition Key:** `channel_id` (all messages of one chat live on the exact same node for single-hop range reads! *Tip: For mega-channels, bucket by `(channel_id, year_month)` so one partition never grows unbounded!*).
  - **Clustering Key:** `message_id` (64-bit time-sortable **Snowflake ID**, sorted `DESC`) $\implies$ guarantees exact chronological order without expensive sorting!
  - Columns: `sender_id`, `content_encrypted`, `media_url`, `created_at`.

## 4. End-to-End Architecture & Live Delivery Sequence

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        A["📱 User A"] <-->|"WebSocket"| GW1["🔌 Chat Gateway 1<br/>(Stateful TCP)"]
        B["📱 User B"] <-->|"WebSocket"| GW2["🔌 Chat Gateway 2<br/>(Stateful TCP)"]

        GW1 -->|"gRPC"| MSG["💬 Message Service"]
        MSG -->|"1. Persist (LSM Fast)"| CASS[("🗄️ Cassandra / ScyllaDB<br/>PK: (channel_id, bucket)<br/>CK: snowflake_msg_id")]
        MSG -->|"2. Lookup User B Server"| SESS[("🔥 Redis Session Map<br/>user_B → GW2")]
        MSG -->|"3a. Online: Route"| GW2
        MSG -.->|"3b. Offline: Push"| K["📼 Kafka"] --> PUSH["📲 FCM / APNs Push"]

        GW1 & GW2 <-->|"30s Heartbeats"| PRES["🟢 Presence Service<br/>(Redis TTL 45s)"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
sequenceDiagram
    autonumber
    participant A as 📱 User A
    participant GW1 as Chat GW 1
    participant MSG as Message Service
    participant DB as Cassandra
    participant Redis as Session Map
    participant GW2 as Chat GW 2
    participant B as 📱 User B
    rect rgb(255, 255, 255)
        A->>GW1: WS Send { client_msg_id, to: B, text: "Hi!" }
        GW1->>MSG: DeliverMessage()
        MSG->>DB: INSERT (channel_AB, snowflake_id, "Hi!")
        DB-->>MSG: Persisted ✅
        MSG-->>A: ACK Sent (✓) + server snowflake_id
        MSG->>Redis: GET session:user_B
        alt User B Online (GW2)
            Redis-->>MSG: "GW2"
            MSG->>GW2: Forward Message
            GW2->>B: Push "Hi!"
            B-->>GW2: Delivered ACK
            GW2-->>A: Delivered Receipt (✓✓)
        else User B Offline
            Redis-->>MSG: NIL
            MSG--)B: Enqueue FCM/APNs Push Notification
        end
    end
```

## 5. Deep-Dive Engineering Mechanics
1. **Message Ordering Without Relying on Broken Phone Clocks:**
   - Never trust client timestamps (User A's phone clock could be 3 minutes ahead!). Generate a **64-bit Snowflake ID** (`41-bit timestamp + 10-bit machine_id + 12-bit sequence`) on the server (or per-channel monotonic sequence) so every device sorts messages identically.
2. **Presence Service Without DDoSing Yourself:**
   - Every online client sends a tiny heartbeat every `30s`, refreshing `SET online:user_id 1 EX 45` in Redis.
   - **Fan-Out Trap:** Never broadcast *"User A just came online!"* to all 500 friends automatically! Instead, **lazy-subscribe**: only fetch/subscribe to User B's online status when User A actually opens User B's chat screen!
3. **Media Sharing (Photos/Videos):**
   - Never push binary files through stateful WebSocket Gateways! Upload encrypted media directly to **S3 via Pre-Signed URL**, serve via **CDN**, and transmit only a tiny JSON pointer `{ media_url, decryption_key, thumbnail_b64 }` inside the chat message!

## 6. Interviewer Follow-Up Traps
- **Trap 1 — Small Group (500 members) vs. Mega-Channel (100,000 Discord/Telegram members)?**
  > For small groups ($\le 500$), store **1 single copy** in `messages` under `group_id` and fan-out live notifications via Kafka/Message Service to each online member's Gateway. For mega-channels ($> 1{,}000$), never fan-out per-user — subscribe active viewers to a **Channel Pub/Sub topic** and let offline users pull missed messages on open using their `last_read_msg_id` cursor!
- **Trap 2 — How does WhatsApp sync messages when a user comes back online after 3 days offline?**
  > Client stores `last_synced_msg_id` locally and calls `GET /sync?since_msg_id=X` on reconnect, pulling missed messages in paginated batches directly from Cassandra (or WhatsApp's temporary undelivered inbox queue).

---

# 4️⃣ Design a News Feed / Social Timeline (`Instagram` / `X`)

## 1. Requirements
- **Functional:**
  1. Users publish posts (text, images, video links).
  2. Users follow / unfollow other users.
  3. Users scroll a personalized Home Timeline of posts from followed accounts, ranked by recency/relevance.
- **Non-Functional:**
  - **Extreme Read-Heavy ($100:1+$).**
  - **Fast Feed Load:** **$< 200\text{ ms}$** (`p99`).
  - **Eventual Consistency (AP):** Seeing a friend's new post 2–5 seconds after publish is completely acceptable!

## 2. Full Back-of-the-Envelope Calculations
- **Scale:** $500\text{M}$ DAU; avg user follows $200$ accounts; $5\text{M}$ new posts/day; avg user refreshes feed $10\times$/day.
- **Write QPS:** $\frac{5 \times 10^6}{10^5\text{ s}} = \mathbf{50\text{ Posts/sec}}$ (Peak $\sim 150\text{ W-QPS}$).
- **Read QPS:** $\frac{500\text{M} \times 10}{10^5\text{ s}} = \mathbf{50{,}000\text{ Feed Reads/sec}}$ (Peak $3\times = \mathbf{150{,}000\text{ R-QPS}}$).
- **Redis Timeline Cache RAM (Store ONLY Post IDs, NOT Full Posts!):**
  - Store most recent $500$ `post_id`s ($8\text{ bytes}$ each + $8\text{ B}$ timestamp = $16\text{ B}$) per active user ($500\text{M}$ DAU):
    $$\text{Per User} = 500 \times 16\text{ B} = 8\text{ KB}$$
    $$\text{Total Timeline RAM} = 500 \times 10^6 \times 8\text{ KB} = \mathbf{4\text{ TB RAM}}$$
    Distributed across $\sim 64$ Redis nodes ($64\text{ GB}$ RAM each) — totally practical at Instagram scale!
- **Media Storage ($5\text{M}$ posts/day $\times 1\text{ MB avg photo}$):** $5\text{ TB/day} \implies \mathbf{9\text{ PB over 5 years}}$ (S3 + Global CDN!).

## 3. Core APIs & Data Model
- `POST /api/v1/posts` $\to$ `{ post_id }` (media uploaded beforehand via S3 Pre-Signed URL)
- `GET /api/v1/feed?cursor={last_post_id}&limit=20` $\to$ `{ posts: [...], next_cursor }`
- **Tables:**
  1. `follows` (Graph DB or Sharded SQL): `(follower_id, followee_id, created_at)` — indexed BOTH ways (`by follower_id` to find who I follow; `by followee_id` to fan out to followers!).
  2. `posts` (Cassandra / Sharded DB, PK `post_id`, secondary index `(author_id, post_id DESC)`): stores text, S3 media URLs, metadata.
  3. **Redis Feed Cache:** Sorted Set `ZADD feed:{user_id} {timestamp} {post_id}` (capped to 500 items).

## 4. End-to-End Hybrid Fan-Out Architecture

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        subgraph WRITE["✍️ Write & Async Fan-Out Path"]
            U["📱 Author Posts"] --> PS["Post Service"]
            PS --> PDB[("🗄️ Posts DB + S3/CDN")]
            PS --> K["📼 Kafka: post-created"]
            K --> FW["⚡ Fan-Out Workers"]
            FW -->|"Check Follower Count"| GRAPH[("🕸️ Social Graph DB")]
            FW -->|"Regular (<50K followers)<br/>Push post_id"| FEED_R[("🔥 Redis User Timelines<br/>ZSET feed:{user_id}")]
            FW -->|"Celebrity (≥50K followers)<br/>Write ONLY 1 Entry!"| CELEB_R[("👑 Redis Celebrity Cache<br/>ZSET celeb:{author_id}")]
        end

        subgraph READ["⚡ Sub-100ms Feed Read Path"]
            R["📱 Viewer Opens App"] --> FS["Feed Service"]
            FS -->|"1. Get 500 Precomputed IDs"| FEED_R
            FS -->|"2. Pull Followed Celebrities"| CELEB_R
            FS -->|"3. Merge + ML Rank Top 20"| RANK["🧠 Ranking & Hydration"]
            RANK -->|"4. Batch Fetch Full Posts"| PCACHE[("🔥 Post Content Cache / DB")]
        end
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

## 5. Deep-Dive Engineering Mechanics
1. **Why Hybrid Fan-Out Beats Pure Push & Pure Pull:**
   - *Pure Fan-Out-on-Write (Push):* Virat Kohli ($250\text{M}$ followers) posts once $\implies$ $250\text{M}$ Redis writes! Causes massive Kafka lag and hot-key storms.
   - *Pure Fan-Out-on-Read (Pull):* User following $2{,}000$ accounts forces $2{,}000$ DB queries on every app open $\implies$ slow $2\text{ s}$ load times!
   - *Hybrid Winner:* **Push** for normal accounts ($< 50\text{K}$ followers) so $99\%$ of feed is ready in $2\text{ ms}$; **Pull & Merge at read time** ONLY for the handful of celebrities that user follows!
2. **Skip Dormant Users During Fan-Out:**
   - Don't waste Redis RAM pushing posts to users who haven't opened the app in 30 days! Check `last_active_ts` — only push to active users, and lazily rebuild a returning user's feed on login.
3. **Cursor-Based Pagination (Never `OFFSET`!):**
   - `OFFSET 20` breaks on live feeds: if 5 new posts arrive while you scroll Page 1, Page 2 shows 5 duplicate posts! Always pass `cursor = last_seen_post_id` (`WHERE post_id < cursor LIMIT 20`).

## 6. Interviewer Follow-Up Traps
- **Trap 1 — What happens when a user unfollows someone or an author deletes a post?**
  > Don't scan 10 million Redis lists synchronously to delete 1 post! Mark the post `deleted = true` in the Post Cache/DB; during **Step 4 (Hydration)**, the Feed Service simply skips any deleted or unfollowed `post_id`s cleanly in memory!
- **Trap 2 — How do you add ML Ranking (like Instagram/X "For You") instead of pure reverse-chronological?**
  > Pull Top 300 candidate `post_id`s (merged from precomputed Push list + Celebrity Pull list + Interest Discovery pool), hydrate lightweight features (author affinity, recency, engagement velocity), score all 300 via a fast **ML Ranking Service** in $< 40\text{ ms}$, and return Top 20!

---

# 5️⃣ Design a Ticket Booking System (`BookMyShow` / `IRCTC` / `Ticketmaster`)

## 1. Requirements
- **Functional:**
  1. Browse events, theatres/trains, and view live interactive seat map.
  2. Select seats and **temporarily hold them for 10 minutes** while completing payment.
  3. Confirm booking via UPI/Card payment gateway and issue e-ticket.
- **Non-Functional:**
  - **Strict Consistency (`CP` / ACID):** **ZERO double-booking** under any concurrency or network failure!
  - **Extreme Flash-Spike Survival:** Handle **Coldplay Mumbai / IRCTC Tatkal** spikes where $2\text{M}$ users hit the exact same event at `12:00:00 PM`!
  - **Fairness:** Prevent bot hoarding; auto-release abandoned seat holds promptly.

## 2. Full Back-of-the-Envelope Calculations
- **Flash Event Spike (Coldplay / IPL Final):** $100{,}000$ total seats; $2{,}000{,}000$ fans refreshing simultaneously at 12:00 PM!
  - **Seat Map Read QPS:** $\sim \mathbf{500{,}000\text{ R-QPS}}$ (MUST be served from Edge CDN + Redis cache with 2–5s TTL — never raw SQL!).
  - **Seat Selection Write Contention:** Up to $\mathbf{50{,}000\text{ W-QPS}}$ hammering the *exact same 100,000 rows* — impossible for raw PostgreSQL without traffic shaping!
- **Normal Storage:** $100\text{K}$ shows/yr $\times 1{,}000$ seats/show $= 100\text{M}$ seat rows/yr $\times 200\text{ B} = \mathbf{20\text{ GB/year}}$ (easily fits in PostgreSQL sharded by `event_id`!).

## 3. Core APIs & Data Model
- `GET /api/v1/shows/{show_id}/seats` $\to$ Cached seat availability map.
- `POST /api/v1/shows/{show_id}/hold` — Body: `{ seat_ids: ["A12", "A13"], idempotency_key }` $\to$ `{ hold_id, expires_at }`.
- `POST /api/v1/bookings/confirm` (or Razorpay Webhook) $\to$ `{ booking_id, qr_ticket }`.

| Table: `show_seats` | Type | Purpose |
| :--- | :--- | :--- |
| `(show_id, seat_id)` | **Composite PK** | **Unbreakable DB uniqueness guarantee!** |
| `status` | `ENUM` | `AVAILABLE`, `HELD`, `BOOKED` |
| `held_by_user_id` | `BIGINT` | Current lock owner |
| `held_until` | `TIMESTAMP` | Expiry timestamp (`NOW() + 10 min`) |
| `version` | `INT` | Optimistic lock guard |

## 4. End-to-End Flash-Spike Architecture & Booking Sequence

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        FANS["🔥 2M Fans at 12:00:00 PM"] --> VWR["⏳ Edge Virtual Waiting Room<br/>(Cloudflare / Redis FIFO Queue)<br/>Issues Signed Queue Tokens"]
        VWR -->|"Controlled Drip<br/>(5,000 users/sec)"| GW["🛡️ API Gateway<br/>(Bot + Rate Limit)"]
        GW -->|"View Map"| MAP_C[("🔥 Redis Seat Map Cache<br/>(2s TTL)")]
        GW -->|"Hold & Book"| BS["🎟️ Booking Service"]
        BS <-->|"1. Fast Atomic Seat Lock<br/>(SET NX EX 600)"| LOCK[("🔐 Redis Seat Locks")]
        BS -->|"2. Persist Hold / Confirm"| DB[("📒 PostgreSQL (ACID)<br/>Sharded by show_id")]
        BS -->|"3. Charge (Idempotent)"| PAY["🏦 Razorpay / UPI"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
sequenceDiagram
    autonumber
    participant Fan as 📱 Fan
    participant BS as Booking Service
    participant Redis as Redis Lock
    participant DB as PostgreSQL
    participant Pay as Razorpay / UPI
    rect rgb(255, 255, 255)
        Fan->>BS: POST /hold { show: 1, seat: "A12" }
        BS->>Redis: SET lock:1:A12 user_42 NX EX 600
        alt Lock Failed (Already Held)
            Redis-->>BS: NIL
            BS-->>Fan: 409 Conflict ("Seat A12 already selected!")
        else Lock Acquired ✅
            Redis-->>BS: OK
            BS->>DB: UPDATE show_seats SET status='HELD', held_by=42, held_until=NOW()+10m<br/>WHERE show_id=1 AND seat_id='A12' AND (status='AVAILABLE' OR held_until < NOW())
            BS-->>Fan: 200 OK (Seat Held for 10 mins! Proceed to Pay)
        end

        Fan->>Pay: Pays ₹5,000 via UPI
        Pay->>BS: Signed Webhook: Payment Captured (Order #99)
        BS->>DB: BEGIN; UPDATE show_seats SET status='BOOKED'<br/>WHERE show_id=1 AND seat_id='A12' AND held_by=42 AND held_until > NOW(); COMMIT;
        BS-->>Fan: 🎉 Ticket Issued!
    end
```

## 5. Deep-Dive Engineering Mechanics
1. **Virtual Waiting Room (The Only Way to Survive Coldplay/Tatkal):**
   - Auto-scaling takes 3 minutes; 2M fans arrive in **1 second**! Put a **Virtual Waiting Room** at the CDN Edge (assigning FIFO queue positions via Redis + SSE/Polling countdown). Only users holding a cryptographically signed **Admission Token** (valid for 15 mins) are allowed past the API Gateway into the Booking Service!
2. **Never Hold a SQL Transaction Open for 10 Minutes!**
   - Holding `SELECT ... FOR UPDATE` while a user searches for their credit card exhausts DB connections in 2 seconds! Commit a **short 10ms hold** (`status = 'HELD', held_until = NOW() + 10m` + Redis `SET NX EX 600`), releasing the DB connection immediately.
3. **Dual-Layer Expiry Cleanup:**
   - Don't rely purely on a cron job to unlock expired seats (creates lag!). Always check `status = 'AVAILABLE' OR (status = 'HELD' AND held_until < NOW())` dynamically at query time, *plus* run a 30s sweeper to refresh the Redis seat map!

## 6. Interviewer Follow-Up Traps
- **Trap 1 — User pays via UPI at Minute 10:04 — right AFTER their hold expired and User B grabbed Seat A12!**
  > Our final confirmation SQL strictly checks `WHERE status = 'HELD' AND held_by = 42 AND held_until > NOW()`. It affects **0 rows** — guaranteeing zero double-booking! The Booking Service immediately detects the expired-hold payment and pushes an **automated idempotent refund event** to Kafka + notifies User A!
- **Trap 2 — How do you lock 4 seats together (`A12, A13, A14, A15`) without Deadlocks?**
  > Always sort seat IDs alphabetically (`A12 -> A13 -> A14 -> A15`) before acquiring locks — and execute multi-seat Redis locking via a **single atomic Lua script** (all 4 succeed or 0 succeed — all-or-nothing!).

---

# 6️⃣ Design a Ride-Hailing & Quick-Commerce System (`Uber` / `Swiggy Instamart`)

## 1. Requirements
- **Functional:**
  1. Active drivers stream live GPS coordinates every 4 seconds.
  2. Riders open the app, view nearby available cabs + accurate driving ETAs, and request a ride.
  3. Match the single best available driver (atomic offer with 15s acceptance window).
  4. Live trip tracking from pickup to drop-off.
- **Non-Functional:**
  - **Ultra-High GPS Write Throughput:** Millions of writes/sec!
  - **Low-Latency Geospatial Search:** Find nearby drivers in **$< 100\text{ ms}$**.
  - **Zero Double-Dispatch (`CP` for matching):** One driver must NEVER be assigned two simultaneous rides!

## 2. Full Back-of-the-Envelope Calculations
- **Scale:** $5\text{M}$ active drivers globally; each sends a GPS ping every **4 seconds**.
- **GPS Location Write QPS:**
  $$\text{Location W-QPS} = \frac{5 \times 10^6}{4\text{ s}} = \mathbf{1.25\text{ Million Writes/sec!}}$$
  *(Writing 1.25M updates/sec to PostgreSQL disk is impossible — live coordinates MUST reside in sharded in-memory storage!)*
- **Live Location RAM Footprint** (`driver_id` 8B + `lat/lng` 16B + `h3_cell` 8B + `status` 8B + overhead $\approx 100\text{ B}$):
  $$\text{Total Live RAM} = 5 \times 10^6 \times 100\text{ B} = \mathbf{500\text{ MB}}$$
  *(Tiny! Every active driver on Earth fits inside **1 GB of RAM**, sharded cleanly by **City / Region**!)*
- **Trip Creation Write QPS:** $20\text{M}$ rides/day $\div 10^5\text{ s} = \mathbf{200\text{ Trips/sec}}$ (Peak $\sim 600\text{ W-QPS}$ — easily handled by City-sharded PostgreSQL!).

## 3. Geospatial Indexing: Why Uber Invented `H3` Hexagons

| Spatial Index | Shape | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Geohash / Redis GEO** | Rectangles | Simple prefix string lookup, built into Redis (`GEORADIUS`). | Diagonal neighbors are $\sqrt{2}\times$ farther; edge-boundary jumps across prefixes. |
| **QuadTree** | Dynamic Squares | Adapts automatically to dense cities vs. empty highways. | Complex tree rebalancing on 1.25M live GPS updates/sec! |
| **Uber H3** | **Hexagons** | **All 6 neighbors are 100% equidistant!** $O(1)$ hash map update & ring lookup; smooth surge pricing zones! | Slight complexity mapping across hierarchy levels. |

## 4. End-to-End Architecture & Dispatch Sequence

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        DRV["🚗 5M Drivers<br/>(GPS every 4s via WS)"] --> LOC["📍 Location Service<br/>(Stateless)"]
        LOC -->|"In-Memory Upsert"| H3[("🗺️ Sharded In-Memory H3 Index<br/>(Redis GEO / Custom RAM)<br/>Partitioned by City")]
        LOC -.->|"Sampled Breadcrumbs"| K["📼 Kafka → Surge Pricing &<br/>Cassandra Trip History"]

        RIDER["📱 Rider Requests Ride"] --> DISP["⚡ Dispatch / Matching Service"]
        DISP -->|"1. Query H3 Cell +<br/>6 Neighbor Hexes (2ms)"| H3
        DISP -->|"2. Road-Graph ETA Ranking<br/>(Top 15 → Best 3)"| ETA["🧭 Routing / ETA Engine"]
        DISP -->|"3. Atomic 15s Offer Lock"| LOCK[("🔐 Redis Driver Lock<br/>SET driver:77 NX EX 15")]
        DISP -->|"4. Push Ride Offer"| DRV
        DISP -->|"5. Confirm Trip (ACID)"| TRIPDB[("📒 Trip DB (PostgreSQL)<br/>Sharded by City")]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
sequenceDiagram
    autonumber
    participant Rider
    participant Dispatch
    participant Geo as H3 Geo Index
    participant ETA as Routing Engine
    participant Lock as Redis Lock
    participant Driver as 🚗 Best Driver (#77)
    rect rgb(255, 255, 255)
        Rider->>Dispatch: POST /rides { pickup: (12.97, 77.59) }
        Dispatch->>Geo: Find AVAILABLE drivers in H3 Cell + 1-Ring (~3km)
        Geo-->>Dispatch: Returns 18 candidate drivers
        Dispatch->>ETA: Calculate true driving ETA for 18 drivers
        ETA-->>Dispatch: Ranked list: [#77 (3m), #14 (4m), #92 (5m)]
        Dispatch->>Lock: SET lock:driver:77 ride_901 NX EX 15
        Lock-->>Dispatch: ✅ Locked! (No other rider can offer #77 right now!)
        Dispatch->>Driver: Push Offer (15s countdown)
        alt Driver Accepts ✅
            Driver-->>Dispatch: ACCEPT
            Dispatch->>Geo: Mark #77 = ON_TRIP
            Dispatch-->>Rider: 🎉 Driver #77 on the way (ETA 3 mins)!
        else Declines / Timeout 15s ❌
            Dispatch->>Lock: DEL lock:driver:77 & Offer next driver (#14)!
        end
    end
```

## 5. Deep-Dive Engineering Mechanics
1. **Two-Stage Matching (Why Straight-Line Distance Lies!):**
   - A driver $300\text{ m}$ away across a highway divider or river might take $14\text{ minutes}$ to U-turn, while a driver $900\text{ m}$ straight down your road arrives in $2\text{ minutes}$! Always run **Stage 1 (Fast H3 spatial filter $\to$ Top 15–20 drivers in 2 ms)** followed by **Stage 2 (Road-Network Contraction Hierarchies + live traffic ETA ranking in 30 ms)**!
2. **Swiggy Instamart Quick-Commerce Twist:**
   - Replace moving Drivers with fixed **Dark Store Polygons** (mapped via H3). Every dark store has its own **Pre-Warmed Redis Inventory** (`sku:darkstore_42:milk -> 15`) with atomic SQL/Redis decrements at checkout + batch-dispatching nearby delivery partners when the picker clicks *"Bag Packed!"*
3. **Resilience During Driver Disconnections:**
   - Attach a `30-second TTL` to every driver's live entry in the H3 Geo Index — if a driver's phone dies or enters an underground tunnel, they automatically vanish from dispatch results without stale ghost cabs!

## 6. Interviewer Follow-Up Traps
- **Trap 1 — Airport Rush Hour: 5,000 drivers sit inside ONE single H3 hexagon! How do you avoid hot spots?**
  > Use a dedicated **Virtual FIFO Airport Queue** (Redis List keyed by `airport_zone_id`) whenever a driver enters the airport geofence — bypassing normal H3 spatial search completely and dispatching strictly First-In-First-Out!
- **Trap 2 — How do you compute real-time Surge Pricing per neighborhood?**
  > Stream both `driver_locations` and `rider_app_opens / ride_requests` into **Kafka $\to$ Apache Flink** tumbling 1-minute windows grouped by **H3 Hexagon ID**. Compute `demand / supply` ratio per hex cell and publish dynamic surge multipliers to Redis every 60 seconds!

---

# 7️⃣ Design a Multi-Channel Notification System (`Swiggy` / `Flipkart` / `Amazon`)

## 1. Requirements
- **Functional:**
  1. Support **Push (FCM/APNs)**, **SMS**, **WhatsApp**, and **Email** via one unified API.
  2. Support **Priority Tiers**: `CRITICAL` (Login OTP, fraud alert: $< 2\text{ s}$), `TRANSACTIONAL` (Order confirmed: $< 10\text{ s}$), and `MARKETING` (Diwali promo: best-effort).
  3. Respect user preferences, opt-outs, quiet hours (DND), and frequency caps (e.g., max 3 promo pushes/day).
  4. Support localization templates, retry with fallbacks, and delivery tracking.
- **Non-Functional:**
  - **Zero Lost Critical OTPs**, **Zero Duplicate Spam** (Idempotency), survive third-party vendor outages (e.g., Twilio/Gupshup down).

## 2. Full Back-of-the-Envelope Calculations
- **Volume:** $100\text{M}$ notifications/day ($60\text{M}$ Push, $20\text{M}$ Email, $15\text{M}$ WhatsApp, $5\text{M}$ SMS).
- **Average QPS:** $\frac{100 \times 10^6}{10^5\text{ s}} = \mathbf{1{,}000\text{ /sec}}$.
- **Flash-Sale Burst QPS:** Marketing fires a $10\text{M}$-user Diwali push campaign over 5 minutes:
  $$\text{Burst Rate} = \frac{10 \times 10^6}{300\text{ s}} \approx \mathbf{33{,}000\text{ /sec!}}$$
  *(Proves why Marketing MUST be isolated from OTPs via separate Kafka topics & worker pools!)*
- **Notification Log Storage ($500\text{ B/log}$, 90-day hot retention):** $100\text{M} \times 500\text{ B} \times 90 = \mathbf{4.5\text{ TB}}$ (Cassandra / Time-partitioned DB, archived to S3).

## 3. Core API & Data Model
- `POST /api/v1/notifications/send` — Body: `{ idempotency_key, user_id, priority, channels: ["PUSH", "SMS"], template_id, params }` $\to$ `202 Accepted` `{ notification_id }`.
- **Tables:**
  - `user_preferences` (PostgreSQL + Redis Cache): `user_id`, `push_enabled`, `sms_enabled`, `dnd_start`, `dnd_end`, `device_tokens[]`.
  - `templates` (DB + Local Cache): `template_id`, `locale`, `channel`, `body_template`.
  - `notification_logs` (Cassandra): `notification_id`, `user_id`, `channel`, `status` (`QUEUED/SENT/DELIVERED/FAILED`), `vendor_ref`, `ts`.

## 4. End-to-End Priority-Isolated Architecture

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        CALLERS["Auth / Order / Marketing Services"] --> API["📨 Notification API<br/>1. Validate & Dedupe (Redis)<br/>2. Check User Prefs & Freq Cap"]

        API -->|"CRITICAL (OTP)"| K1["📼 Kafka: notif-critical"]
        API -->|"TRANSACTIONAL"| K2["📼 Kafka: notif-transactional"]
        API -->|"MARKETING"| K3["📼 Kafka: notif-marketing"]

        K1 --> W1["⚡ Dedicated OTP Workers"]
        K2 --> W2["📦 Transactional Workers"]
        K3 --> W3["📢 Throttled Promo Workers"]

        W1 & W2 & W3 --> ROUTER["🔀 Channel Router &<br/>Circuit Breaker Fallback"]
        ROUTER --> FCM["📱 FCM / APNs (Push)"]
        ROUTER --> SMS["💬 SMS Vendor A<br/>(Fallback → Vendor B)"]
        ROUTER --> WA["🟢 WhatsApp Business API"]
        ROUTER --> SES["📧 AWS SES / SendGrid"]
        ROUTER -.->|"Max Retries Exceeded"| DLQ["🗑️ DLQ + PagerDuty Alert"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

## 5. Deep-Dive Engineering Mechanics
1. **Priority Bulkheads (Zero Head-of-Line Blocking):**
   - Never put 10M Diwali promos and Login OTPs in the same Kafka topic! Dedicated topics + separate auto-scaled Consumer Groups ensure an OTP always delivers in $< 1\text{ s}$ even during a 30M-user marketing blast!
2. **Idempotency & Frequency Capping:**
   - *Deduplication:* Check `SET dedupe:{idempotency_key} 1 NX EX 86400` in Redis before enqueueing — stops retries from sending 5 identical SMS!
   - *Frequency Cap:* Maintain `INCR cap:{user_id}:promo:{YYYYMMDD}` in Redis; if $> 3$, silently drop non-critical promos so users don't uninstall your app!
3. **Smart Vendor Failover & Channel Cascade:**
   - Wrap every third-party SMS/Email provider in a **Circuit Breaker**. If Vendor A (Gupshup) crosses $20\%$ error rate or $5\text{ s}$ latency, automatically shift traffic to Vendor B (Twilio/MSG91)!
   - **Cost-Saving Cascade:** Try free **Push Notification** first; if no delivery receipt arrives within `30s` for an urgent delivery update, automatically escalate to **WhatsApp / SMS**!

## 6. Interviewer Follow-Up Traps
- **Trap 1 — A user is in Mumbai (IST) and sets Quiet Hours `11 PM – 7 AM`. A promo arrives at 1 AM. Do you drop it or delay it?**
  > For **CRITICAL (OTP/Security)**, bypass DND immediately! For **MARKETING**, either drop or push into a **Delayed Retry Topic / Scheduler** set for `7:00 AM` local user timezone (stored on user profile)!
- **Trap 2 — SMS vendor enforces a hard `500 SMS/sec` cap; your sale pushes `20,000/sec` into Kafka. How do you avoid getting banned?**
  > Enforce a **Downstream Rate Limiter (Redis Token Bucket)** inside your SMS Consumer Workers pulling from Kafka at $\le 500\text{ /sec}$ — letting Kafka disk buffer the burst cleanly while protecting your critical OTP pool with its own reserved quota!

---

# 8️⃣ Design a Video Streaming Platform (`YouTube` / `Hotstar` / `Netflix`)

## 1. Requirements
- **Functional:**
  1. Creators upload large videos (up to $10\text{ GB}$), resuming smoothly if Wi-Fi drops.
  2. Automatic transcoding into multiple resolutions (`360p`, `720p`, `1080p`, `4K`) and adaptive bitrate streaming.
  3. Global low-latency video playback + view counts & search.
- **Non-Functional:**
  - **Extreme Read & Bandwidth Heavy ($1000:1$+).**
  - **Fast Start Time:** First frame in **$< 500\text{ ms}$**, minimal rebuffering across flaky 4G/5G.
  - **High Durability:** Uploaded creator videos must never be lost.

## 2. Full Back-of-the-Envelope Calculations
- **Scale:** $100\text{M}$ DAU; $500{,}000$ new videos uploaded/day (avg $200\text{ MB}$ raw); $1\text{B}$ video views/day (avg $50\text{ MB}$ streamed per view).
- **Daily Raw + Transcoded Storage:**
  - Raw uploads: $5 \times 10^5 \times 200\text{ MB} = \mathbf{100\text{ TB/day}}$.
  - Transcoded variants (`360p` + `720p` + `1080p` + `4K` $\approx 3\times$ raw): $\mathbf{300\text{ TB/day}}$.
  - **5-Year Storage:** $400\text{ TB/day} \times 1{,}825 \approx \mathbf{730\text{ PB}}$ (strictly **Object Storage S3** with cold-tier lifecycle policies!).
- **Global Egress Bandwidth:**
  $$\text{Daily Egress} = 10^9 \times 50\text{ MB} = \mathbf{50\text{ PB/day}}$$
  $$\text{Avg Bandwidth} = \frac{50 \times 10^{15}\text{ B} \times 8\text{ bits}}{10^5\text{ s}} = \mathbf{4\text{ Tbps continuous!}} \quad (\text{Peak } \approx \mathbf{12\text{ Tbps!}})$$
  *(Physically impossible from one cloud origin — demands a **Global Multi-CDN + ISP Edge POPs**!)*

## 3. End-to-End Upload, DAG Transcoding, & Streaming Architecture

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        subgraph UPLOAD["📤 1. Resumable Upload & Parallel DAG Transcoding"]
            CR["🎥 Creator"] -->|"Pre-Signed Multipart<br/>5MB Chunks"| RAW[("📦 S3 Raw Bucket")]
            RAW -->|"S3 Event"| K["📼 Kafka: video-uploaded"]
            K --> SPLIT["✂️ GOP Splitter<br/>(4-Second Chunks)"]
            SPLIT --> T1["⚙️ Transcode 360p"] & T2["⚙️ Transcode 720p"] & T3["⚙️ Transcode 1080p/4K"] & TH["🖼️ Thumbnails / Audio"]
            T1 & T2 & T3 & TH --> MERGE["📋 Manifest Generator<br/>(HLS .m3u8 / DASH .mpd)"]
            MERGE --> OUT[("📦 S3 Processed Segments")]
        end

        subgraph STREAM["▶️ 2. Global Adaptive Playback Path"]
            OUT --> SHIELD["🛡️ Origin Shield"] --> CDN["🌍 Global CDN Edge POPs<br/>(98% Hit Rate)"] --> VIEW["📱 ABR Video Player"]
        end
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

## 4. Deep-Dive Engineering Mechanics
1. **Resumable Chunked Pre-Signed Uploads:**
   - Never POST a 5 GB file through your API server! Client slices the video into **5 MB chunks**, fetches **S3 Multipart Pre-Signed URLs**, and uploads chunks in parallel directly to S3. If Wi-Fi drops at Chunk #820 of 1,000, the client resumes cleanly at Chunk #821!
2. **Parallel DAG Transcoding (Hours $\to$ Minutes!):**
   - Encoding a 2-hour 4K movie linearly on 1 CPU takes hours! Split the video at **GOP (Group of Pictures) keyframe boundaries** into independent **4-second segments** and fan them out across 100 stateless transcoder workers in parallel — encoding all resolutions simultaneously in 2–3 minutes!
3. **Adaptive Bitrate Streaming (`HLS` / `MPEG-DASH`):**
   - The player first downloads a tiny text **Master Manifest (`.m3u8`)** listing URLs for every 4-second chunk at every resolution. Every 4 seconds, the player measures live download speed: fast 5G $\to$ requests `chunk_12_1080p.ts`; enters elevator on weak 4G $\to$ seamlessly requests `chunk_13_360p.ts` with zero freezing!
4. **Cost-Smart CDN Tiering:**
   - Don't push 100M obscure 2-view videos to every global Edge POP! Use a **Pull CDN** for long-tail UGC, and **Push CDN** (like Netflix Open Connect inside Indian ISPs) strictly for Top 1% blockbuster releases!

## 5. Interviewer Follow-Up Traps
- **Trap 1 — How does Hotstar LIVE IPL (4 Crore concurrent viewers) differ from YouTube VOD?**
  > 1. Live cameras push via **RTMP/SRT** into real-time low-latency transcoders emitting tiny **1–2s LL-HLS segments** continuously.
  > 2. Because all 4 crore viewers request the *exact same newest 2-second chunk simultaneously*, multi-tier **Origin Shields with Request Collapsing** ensure only **1 fetch per chunk** reaches the transcoder!
  > 3. **Dynamic Multi-CDN Switching** shifts users across Akamai/CloudFront/Fastly in real time based on live buffering telemetry!
- **Trap 2 — How do you prevent view-count fraud and DB meltdowns on viral videos?**
  > Never run `UPDATE videos SET views = views + 1` in SQL! Emit playback heartbeats (e.g., watched $> 30\text{ s}$) to **Kafka $\to$ Apache Flink** (deduplicating repeated refreshes by `(user_id/IP, video_id)` in a sliding window) and batch-flush aggregated deltas to DB every 30s!

---

# 9️⃣ Design Cloud File Storage & Sync (`Google Drive` / `Dropbox`)

## 1. Requirements
- **Functional:**
  1. Upload, download, edit, and delete files & nested folders across multiple devices (laptop, phone, web).
  2. Automatic fast delta-sync when a user edits a small portion of a large file.
  3. File version history (restore previous versions) & sharing with fine-grained ACLs (`View / Edit`).
  4. Offline editing with safe conflict handling on reconnect.
- **Non-Functional:**
  - **Extreme Durability (`11 nines`):** Zero lost user files ever!
  - **Strong Metadata Consistency (`CP`):** File trees, versions, and permissions must never corrupt.
  - **Bandwidth Efficiency:** Minimize bytes transferred on edits and duplicate uploads.

## 2. Full Back-of-the-Envelope Calculations
- **Scale:** $100\text{M}$ DAU; avg $10\text{ GB}$ stored per user; avg $2$ file edits/syncs per user/day ($500\text{ KB}$ delta avg).
- **Logical Storage:** $100\text{M} \times 10\text{ GB} = \mathbf{1\text{ Exabyte}}$ (reduced $30\text{–}50\%$ physically via **chunk deduplication & compression**!).
- **Metadata Sync QPS:** $\frac{100\text{M} \times 2}{10^5\text{ s}} = \mathbf{2{,}000\text{ Write QPS}}$ (Peak $\sim 6{,}000\text{ W-QPS}$) + $\sim 20{,}000\text{ Read QPS}$.
- **Sync Bandwidth:** $2{,}000 \times 500\text{ KB} = \mathbf{1\text{ GB/s}} = \mathbf{8\text{ Gbps}}$ average ingress/egress.

## 3. Data Model (Separating Metadata from Immutable Chunks!)
- **Metadata DB (Sharded PostgreSQL/MySQL — strict ACID!):**
  - `files`: `file_id (PK)`, `workspace_id (Shard Key)`, `parent_folder_id`, `name`, `latest_version_id`, `is_deleted`.
  - `file_versions`: `version_id (PK)`, `file_id`, `version_num`, `chunk_hashes (JSON/Ordered Array: ["sha256_a", "sha256_b"])`, `modified_by`, `created_at`.
  - `permissions (ACL)`: `(file_id, user_id, role)`.
- **Block Storage (AWS S3):** Key = **`SHA-256(chunk_bytes)`** $\to$ immutable compressed binary chunk!

## 4. End-to-End Delta-Sync Architecture & Flow

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        subgraph CLIENT["💻 Desktop / Mobile Client"]
            WATCH["👁️ File Watcher"] --> CHUNK["✂️ Content-Defined Chunker<br/>(Rabin Hash + SHA-256 + Compress)"]
        end

        CHUNK -->|"1. Send Chunk Hash List"| META["📋 Metadata Service"]
        META <--> DB[("📒 Sharded SQL (ACID)<br/>Files, Versions, Chunk Lists, ACLs")]
        CHUNK -->|"2. Upload ONLY Missing Chunks<br/>(Pre-Signed URLs)"| S3[("📦 S3 Block Store<br/>Key = SHA-256 Hash")]
        META -->|"3. Commit Version + Publish"| NOTIF["🔔 Sync Notification Service<br/>(Long Poll / WebSocket)"]
        NOTIF -->|"4. Notify Other Devices"| DEV2["📱 User's Phone<br/>(Pulls ONLY Delta Chunks!)"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
sequenceDiagram
    autonumber
    participant Laptop as 💻 Laptop (Edited 1 line in 500MB file)
    participant Meta as Metadata Service
    participant S3 as S3 Block Store
    participant Phone as 📱 User's Phone
    rect rgb(255, 255, 255)
        Note over Laptop: Splits file into 125 chunks → Computes SHA-256 hashes<br/>Only Chunk #42 changed!
        Laptop->>Meta: POST /sync/check { file_id, base_v: 4, hashes: [h1..h125] }
        Meta-->>Laptop: Missing: [h42_new] + Pre-Signed PUT URL
        Laptop->>S3: PUT ONLY Chunk #42 (4 MB instead of 500 MB! ⚡)
        S3-->>Laptop: 200 OK
        Laptop->>Meta: POST /sync/commit { file_id, base_v: 4 → v5, hashes: [h1..h42_new..h125] }
        Note over Meta: Optimistic Lock Check: WHERE latest_version = 4 ✅
        Meta-->>Phone: Push Sync Event: file_id updated to v5 (Delta: h42_new)
        Phone->>S3: Downloads ONLY 4 MB Chunk #42 & stitches locally!
    end
```

## 5. Deep-Dive Engineering Mechanics
1. **Content-Defined Chunking (Rabin Fingerprinting) vs. Fixed 4 MB Chunks:**
   - *Fixed 4 MB Chunks Flaw:* Inserting **1 single byte at the start** of a 500 MB file shifts every single subsequent byte by 1 — altering the SHA-256 hash of **all 125 chunks** and forcing a full 500 MB re-upload!
   - *Content-Defined Chunking Winner:* Uses a rolling hash over a sliding window to place chunk boundaries where `rolling_hash % 4MB == 0`. Inserting at the start only shifts **Chunk #1**; Chunks #2–#125 keep exact identical boundaries and hashes!
2. **Free Deduplication & Instant Version History:**
   - Because blocks are **immutable and content-addressed (`SHA-256`)**, storing Version 1 through Version 50 never copies unchanged chunks — each version row is just a tiny list of chunk hashes! Restoring v1 is an instant metadata pointer flip!
3. **Safe Offline Conflict Resolution:**
   - Laptop and Phone both edit `v4` offline. Laptop reconnects first: Optimistic Lock `WHERE version = 4` succeeds $\to$ commits **`v5`**. Phone reconnects second: `WHERE version = 4` fails (`409 Conflict`) $\to$ Phone preserves BOTH edits by saving `report (Phone's conflicted copy).docx` so **zero user data is ever silently lost!**

## 6. Interviewer Follow-Up Traps
- **Trap 1 — Cross-User Deduplication Security Risk (Side-Channel Attack!):**
  > If you deduplicate chunks globally across *different* users, an attacker can upload a secret corporate PDF and watch whether your server says *"Chunk already exists — skip upload!"* — proving someone else on Drive owns that exact file! **Fix:** Scope deduplication strictly **per-user / per-tenant** (or encrypt chunks with a tenant key before hashing)!
- **Trap 2 — Garbage Collecting Deleted Chunks Safely:**
  > Since multiple file versions share immutable chunks, never delete a chunk from S3 immediately when a user deletes 1 file! Maintain a **reference count** (or async mark-and-sweep GC job) and only delete unreferenced chunks after a 30-day Trash grace period!

---

# 🔟 Design Search Autocomplete / Typeahead (`Google` / `Flipkart` / `Swiggy`)

## 1. Requirements
- **Functional:**
  1. As the user types each character (`"b" -> "bi" -> "bir"`), return the **Top 5–10 most popular matching queries**.
  2. Support trending/fresh queries (e.g., IPL match starts or a viral dish spikes).
  3. Filter out offensive, spam, or unsafe suggestions.
- **Non-Functional:**
  - **Ultra-Low Latency:** End-to-end **$< 50\text{–}100\text{ ms}$** (must feel instantaneous faster than human typing speed!).
  - **High Availability (`99.99%`)**, **Eventual Consistency** (new trending words appearing within 15–60 minutes is totally fine).

## 2. Full Back-of-the-Envelope Calculations
- **Scale:** $100\text{M}$ DAU; avg $5$ searches/day; avg $10$ characters typed per search.
- **Raw Keystroke QPS:** $100\text{M} \times 5 \times 10 = 5\text{B req/day} \approx \mathbf{50{,}000\text{ QPS}}$ (Peak $3\times = \mathbf{150{,}000\text{ QPS}}$).
  - *With Client Debouncing ($150\text{ ms}$) + Browser/CDN Caching of top prefixes:* Drops origin Trie traffic by **$5\text{–}10\times$** down to **$\sim 15{,}000\text{–}30{,}000\text{ QPS}$**!
- **In-Memory Trie RAM Sizing:**
  - Assume $100\text{M}$ unique historical queries (filter out noise $< 5$ searches $\to$ **$20\text{M}$ clean queries**, avg $20\text{ bytes}$).
  - Precompute Top-10 strings ($\sim 250\text{ B}$) at active prefix nodes ($\sim 50\text{M}$ nodes):
    $$\text{Total Trie RAM} \approx 50 \times 10^6 \times 250\text{ B} \approx \mathbf{12.5\text{ GB}}$$
    *(Fits cleanly across **2–4 memory shards**, replicated globally for ultra-low latency!)*

## 3. Core API & Data Structure
- `GET /api/v1/suggest?q=bir&city=BLR&limit=5` $\to$ `{ suggestions: ["biriyani", "biriyani near me", "biriyani masala", ...] }`
- **Why a Precomputed Top-K Trie Beats SQL `LIKE 'bir%'`:**
  - Standard Trie traversal walks *every* subtree node under `"bir"` ($O(M)$ nodes) and sorts them on every keystroke — too slow!
  - **Precomputed Top-K Trie:** Every single node directly caches its **Top 10 sorted suggestions** (`node["bir"].topK = [...]`). Lookup complexity drops strictly to **$O(L)$** where $L$ is prefix length (max 20 chars $\implies \mathbf{< 1\text{ ms}}$ in RAM)!

## 4. End-to-End Serving & Offline Build Architecture

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        subgraph SERVE["⚡ Ultra-Fast Read-Only Serving Path (<30ms)"]
            U["📱 User Types 'bir'<br/>(150ms Debounce + Local Cache)"] --> CDN["🌍 Edge CDN<br/>(Caches Short Prefixes: 'b', 'bi')"]
            CDN -.->|"Miss"| LB["⚖️ Prefix Range Router"]
            LB -->|"aa–am"| T1["🌳 Trie Shard 1 (Read-Only RAM)"]
            LB -->|"an–ca"| T2["🌳 Trie Shard 2 (Read-Only RAM)"]
            LB -->|"cb–zz"| T3["🌳 Trie Shard 3 (Read-Only RAM)"]
        end

        subgraph BUILD["🔄 Async Aggregation & Zero-Downtime Rebuild Pipeline"]
            LOG["Completed Search Logs"] --> K["📼 Kafka"] --> AGG["⚡ Spark / Flink Aggregator<br/>(Exponential Decay +<br/>Profanity / Safety Filter)"]
            AGG --> SNAP["🏗️ Trie Builder<br/>(Computes Top-10 per Node)"]
            SNAP -->|"Save Snapshot"| S3[("📦 S3 Snapshots")]
            S3 -.->|"Atomic Pointer Swap<br/>(Every 15–60 mins)"| T1 & T2 & T3
        end
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

## 5. Deep-Dive Engineering Mechanics
1. **Read-Only Serving Tries + Atomic Swap (Zero Lock Contention!):**
   - Never mutate the live in-memory Trie on every incoming search — write locks would stall 50,000 readers/sec! Keep live Tries **100% immutable**. Every 15–60 minutes, offline/near-real-time workers aggregate weighted counts (applying **Exponential Time Decay** so yesterday's trends fade and today's viral events jump to #1), strip offensive/PII terms via a safety filter, serialize a new Trie snapshot to S3, and each Trie server loads it in background RAM and executes an **atomic pointer swap**!
2. **Smart Balanced Sharding (Never Naive `A–Z`!):**
   - Splitting evenly by alphabet (`A–M` vs. `N–Z`) fails because letters like `S`, `C`, `P`, `B` carry $10\times$ more searches than `X`, `Y`, `Z`! Use a **Prefix Range Mapping Table** built from real traffic distribution (e.g., Shard 1: `a–ba`, Shard 2: `bb–ca`, ..., Shard 8: `t–z`) so every shard handles equal QPS and RAM!
3. **Aggressive Edge & Client Traffic Reduction:**
   - **Client Debounce (`150 ms`):** Don't fire an API call on every single millisecond keystroke while someone fast-types `"biriyani"`.
   - **Short Prefix CDN Caching:** Queries of length 1–3 (`"a"`, `"bi"`, `"bir"`) represent $70\%+$ of all traffic — cache them on the Browser & CDN with `Cache-Control: public, max-age=3600`!

## 6. Interviewer Follow-Up Traps
- **Trap 1 — How do you handle Typos (`"briyani"` $\to$ `"biriyani"`)?**
  > Two clean ways: (1) Include **common historical misspellings** mapped to their corrected query directly inside the Trie build pipeline (catches $80\%$ of typos in $O(L)$ time!), and (2) If the Trie returns $< 3$ hits, fall back to an **Elasticsearch Fuzzy Query** (`edit_distance <= 1` / SymSpell) in parallel!
- **Trap 2 — How do you personalize suggestions by City (Bengaluru sees *"Meghana Biriyani"*, Kolkata sees *"Arsalan Biriyani"*)?**
  > Build **Regional/City Tries** keyed by `(city_id, prefix)` for top metros (falling back to the National Trie for smaller towns) and blend in the user's own **last 10 local recent searches** right on the client device!

---

## 🎥 Watch Next — Curated Interview Playlist

| 🎬 Video Title & Creator | 🎯 Best Used For |
| :--- | :--- |
| [**How to Answer System Design Interview Questions (Complete Guide)**](https://www.youtube.com/watch?v=L9TfZdODuFQ) — *Exponent* | Mastering the 45-minute pacing blueprint |
| [**Master System Design Interviews: 5 Key Questions & a Winning Template**](https://www.youtube.com/watch?v=OWVaX_cBrh8) — *System Design School* | Adapting your template to any curveball |
| [**System Design Interview: Design Ticketmaster**](https://www.youtube.com/watch?v=fhdPyoO6aXI) — *Hello Interview* | Deep dive on Question #5 (Virtual Waiting Room & Locks) |
| [**Design Ticket Booking System like BookMyShow (HLD/LLD)**](https://www.youtube.com/watch?v=uamf0wRMx5o) — *InterviewWithBunny* | Indian ticketing spikes & concurrency |
| [**Design Uber: System Design Interview Breakdown**](https://www.youtube.com/watch?v=lsKU38RKQSo) — *Hello Interview* | Deep dive on Question #6 (Spatial Indexing & Dispatch) |
| [**Rate Limiter System Design: Token Bucket, Leaky Bucket, Scaling**](https://www.youtube.com/watch?v=YXkOdWBwqaA) — *ByteByteGo* | Deep dive on Question #2 (Lua + Redis Scaling) |
| [**8 Most Important System Design Concepts You Should Know**](https://www.youtube.com/watch?v=BTjxUS_PylA) — *ByteByteGo* | Final rapid synthesis before interview day |