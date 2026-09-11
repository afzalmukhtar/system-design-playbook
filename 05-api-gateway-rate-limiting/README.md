# 🦞 Module 05: The VIP Front Desk & Larry's Anti-Plankton Bouncer

### *How Systems Guard One Unified Door, Verify Identities & Permissions, and Crush Bot Attacks*

🏛️ Grand Front Desk ➡️ 🔓 Unlock at the Door ➡️ 🪪 "Who Are You?" ➡️ 🗝️ "What Can You Touch?" ➡️ 🦞 Larry's Bouncer Rules

## Chapter 1: One Grand Front Desk & Unlocking Clam-Shells Early

With Squidward directing crowds across 5 grill cooks, things ran smoothly—until Mr. Krabs expanded the building with specialized departments: a **Grill Station**, a **Kelp Shake Bar**, a **Merch Gift Shop**, and a **Delivery Dispatch Desk**.

Suddenly, a massive mess broke out inside the restaurant!

- Every single station had to hire its own lock-picker to unlock customers' steel clam-shell boxes!
- Every station had to check customer IDs, track receipts, and shoo away spammers independently!
- Customers had to remember four different doors (`patties.krustykrab.bb`, `shakes.krustykrab.bb`, `merch.krustykrab.bb`, `delivery.krustykrab.bb`)!

**Mr. Krabs' Common-Sense Fix:** Build **ONE Grand VIP Front Desk** right at the main entrance!

- Customers only ever talk to **one single entrance**.
- The Front Desk unlocks the locked steel clam-shell boxes **ONCE** at the front door! Inside the private, guarded kitchen walls, orders fly directly to SpongeBob's grill or Sandy's shake bar completely unlocked—saving every cook massive time and energy!
- The Front Desk handles logging, ID verification, permission checks, rate limiting, and smart routing in one single place so the cooks only focus on cooking!

### 🔧 Tech Review: `API Gateway` & `SSL/TLS Termination`

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        C["🐟 Customers<br/>(HTTPS Encrypted 🔒)"] --> GW

        subgraph GW["🏛️ API Gateway (Grand Front Desk)"]
            TLS["🔓 SSL/TLS Termination<br/>(Decrypts HTTPS once!)"]
            AUTH["🪪 Auth & Permissions"]
            RL["🦞 Rate Limiter"]
            ROUTE["🧭 Route & Aggregate"]
            TLS --> AUTH --> RL --> ROUTE
        end

        subgraph PRIV["🔒 Private Internal Network (Fast Plain HTTP / gRPC)"]
            ROUTE -->|"/patties"| S1["🍔 Grill Service"]
            ROUTE -->|"/shakes"| S2["🥤 Shake Service"]
            ROUTE -->|"/merch"| S3["👕 Merch Service"]
        end
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

> **Quick Distinction:** A Load Balancer mainly splits traffic across identical copies of a service; an **API Gateway** sits in front of many different microservices acting as the security, auth, rate-limiting, and routing brain!

| 🍔 Bikini Bottom Story | 💻 Engineering Term | 🧠 What It Means |
| :--- | :--- | :--- |
| One Grand VIP Front Desk handling IDs, bouncers, logs, and routing | **`API Gateway`** | A smart single entry point sitting in front of your microservices (e.g., Kong, AWS API Gateway, Apigee, Envoy) that centralizes Auth, Rate Limiting, Routing, Logging, and Caching. |
| Unlocking locked clam-shell boxes once at the front door | **`SSL/TLS Termination`** | Decrypts incoming HTTPS traffic at the Gateway/LB so backend services don't waste CPU doing heavy cryptographic handshakes on every internal hop! |

---

## Chapter 2: "Who Are You?!" — Five Ways to Prove Your Identity

Now that everyone passes through the Grand Front Desk, the receptionist needs to prove who is standing there before letting them order or open a VIP tab. Over time, Bikini Bottom developed 5 different ways to check identity:

1. **Whispering Your Name & Password Every Single Time:** Patrick leans over the desk and whispers `"patrick : pinkrock123"` every single time he asks for ketchup, fries, or a napkin! Simple, but super risky to repeat your raw password on every single trip.
2. **Showing an Admission Pass:** Instead of repeating your password, you log in once and receive a secret Pass Ticket. Anyone holding that exact ticket gets served immediately—so guard it with your life!
3. **Showing Mr. Krabs' Wax-Sealed Wristband:** A self-contained pass carrying your name, role, and expiry time stamped with Mr. Krabs' unforgeable claw seal—verifiable on the spot!
4. **The Boating School Valet Key (Permission Without Giving Your Password!):** Suppose Mrs. Puff's Boating School wants to automatically order celebratory Krabby Patties for graduating students using Pearl's Bikini Bottom Contacts list. Should Pearl hand Mrs. Puff her actual phone password? **NO WAY!** Instead, Pearl logs into Bikini Bottom Contacts herself and clicks **"Approve"** — which hands the Krusty Krab a limited **Valet Key** that can *only* read her friend list and expires in 1 hour!
5. **The Master Bikini Bottom Citizen Pass:** Pearl hates memorizing separate passwords for the Krusty Krab, Barg'N-Mart, and Glove World! With one trusted **Bikini Bottom Town Hall** login, she logs in once in the morning and walks right into all three businesses seamlessly!

### 🔧 Tech Review: `Authentication` (`Basic`, `Bearer`, `JWT`, `OAuth 2.0`, & `SSO`)

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
sequenceDiagram
    autonumber
    participant Pearl as 🐋 User (Pearl)
    participant KK as 🍔 Krusty Krab App
    participant TownHall as 🏛️ Identity Provider (Google / Town Hall)
    rect rgb(255, 255, 255)
        Note over Pearl,TownHall: 🔑 OAuth 2.0 + OIDC (SSO Valet Key Flow!)
        Pearl->>KK: Clicks "Sign in with Bikini Bottom ID"
        KK-->>Pearl: Redirects to Town Hall Login Page
        Pearl->>TownHall: Enters Password + Clicks "Allow Krusty Krab"
        TownHall-->>Pearl: Redirects back with temporary Authorization Code
        KK->>TownHall: Exchanges Code + App Secret (back-channel!)
        TownHall-->>KK: Returns ID Token (Who Pearl is) + Access Token (Valet Key)
        KK-->>Pearl: Welcome Pearl! Logged in without ever seeing your password! ✅
    end
```

| 💻 Auth Type | 🍔 Bikini Bottom Analogy | 🧠 How It Works & Real-World Usage |
| :--- | :--- | :--- |
| **`Basic Auth`** | Whispering username & password every visit | Sends Base64-encoded `user:pass` in every header. Only safe over HTTPS; mostly used for quick internal scripts/tools. |
| **`Bearer Token`** | Holding an admission pass ticket | Header `Authorization: Bearer <token>` — literally means *"grant access to the bearer (holder) of this token."* |
| **`JWT`** | Mr. Krabs' Wax-Sealed Wristband | A specific **self-contained, cryptographically signed** Bearer token (`header.payload.signature`) verifiable without a DB call. |
| **`OAuth 2.0`** | Limited Valet Key (never shares password) | **Delegated Authorization** framework — lets App A access limited data on App B with user consent (e.g., *"Allow Calendly to view your Google Calendar"*). |
| **`SSO (OIDC / SAML)`** | One Master Town Hall Pass for all shops | **Single Sign-On** — log in once at a central Identity Provider (Google, Okta, Azure AD) and access dozens of apps seamlessly! |

---

## Chapter 3: "Okay, I Know Who You Are — What Are You Allowed to Touch?!"

Proving who you are (**Authentication — AuthN**) is only half the battle! SpongeBob, Squidward, Pearl, and even a paying customer named Plankton can all prove who they are—yet you obviously can't let Plankton open Mr. Krabs' Secret Formula Vault!

Deciding what an authenticated person is allowed to do is the second checkpoint, and Mr. Krabs uses three different rule styles:

1. **Job-Title Badges:** Every worker gets a job hat:
   - `Fry Cook` → Allowed to use the Grill.
   - `Cashier` → Allowed to use the Register.
   - `Owner` → Allowed to open the Vault. (Easy to manage for 1,000 employees—just assign them a role!)
2. **Smart Context Rules:** What if Mr. Krabs wants a stricter rule? *"A Cashier can open the Register **ONLY IF** Role = Cashier **AND** Time is between 9 AM–9 PM **AND** They are physically standing inside the Main Branch!"*
3. **Door-by-Door Clipboard Lists:** On the door of a specific private file (like Pearl's Birthday Party Plan or Formula Vault), Mr. Krabs hangs a direct guest list:
   - Mr. Krabs → Read + Write
   - Pearl → Read Only
   - Plankton → Strictly Denied!

### 🔧 Tech Review: `Authorization` (`RBAC`, `ABAC`, & `ACL`)

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        USER["🪪 Authenticated User<br/>(AuthN Passed ✅)"] --> AUTHZ{"🗝️ Authorization Check (AuthZ)<br/>What are they allowed to touch?"}
        AUTHZ -->|"Job Title?"| RBAC["🏷️ RBAC<br/>Role → Permissions<br/>(Admin / Staff / Customer)"]
        AUTHZ -->|"Context + Rules?"| ABAC["⚙️ ABAC<br/>User + Time + Region +<br/>Resource Attributes"]
        AUTHZ -->|"Specific File List?"| ACL["📋 ACL<br/>Per-Object Guest List<br/>(Google Docs Share List)"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

| 💻 Model | 🍔 Analogy | 🧠 How It Decides | 🌍 Real-World Example |
| :--- | :--- | :--- | :--- |
| **`RBAC`** (Role-Based) | Job-Title Badges | Permissions attach to **Roles** (Admin, Editor, Viewer); users get assigned roles. | Flipkart Seller Panel, Slack Workspace Admins, GitHub org roles. |
| **`ABAC`** (Attribute-Based) | Smart Context Rules | Evaluates dynamic policies combining **attributes** (department, country, time, subscription tier). | Netflix/Hotstar geo-blocking IPL outside India; AWS IAM policies. |
| **`ACL`** (Access Control List) | Door-by-Door Clipboard | Each specific object/file carries its own list of exact user permissions (`Read / Write / Owner`). | Google Drive / Notion sharing a single doc with 3 specific emails. |

---

## Chapter 4: Plankton's 50,000 Chum-Bots & Larry the Lobster's 5 Bouncer Rules!

The Front Desk is locked down—so Plankton tries pure brute force! He unleashes **50,000 Chum-Bots** outside the entrance, all slamming the order bell 1,000 times per second! Even though none of them can crack the vault, the sheer flood of fake noise freezes the entire restaurant so real paying fish can't get a single patty!

Mr. Krabs hires **Larry the Lobster** as the front-door bouncer! Whenever anyone crosses their limit, Larry gently lifts them out the door with a strict sign: **"429 — Too Many Requests! Come back in 10 seconds!"**

Larry experiments with **5 famous counting methods**—watch how each one fixes a flaw in the previous one:

1. **The Token Jar (Great for Quick Bursts!):** Every customer gets a jar holding at most 5 tokens, and Larry drops 1 new token per second into the jar. Every order costs 1 token!
   - If Patrick hasn't ordered for 5 seconds, his jar is full (5 tokens), so he can happily order 5 patties in a quick burst—then has to wait 1 second per extra patty!
2. **The Funnel with a Tiny Spout (Ultra-Smooth Flow!):** Instead of bursts, orders pour into a waiting funnel and drip out onto SpongeBob's grill at a rock-steady 1 order/second. If the funnel fills up to the brim, extra incoming orders spill out and get rejected (`429`)!
   - Guarantees SpongeBob NEVER gets hit by sudden bursts—even if 10 fish order at once!
3. **The Top-of-the-Minute Tally Sheet (Super Simple, One Sneaky Loophole!):** Larry puts a simple rule: *"Max 5 orders per clock minute (12:00–12:01, 12:01–12:02)."*
   - **Plankton's Clock Cheat!** Plankton waits quietly until `12:00:59` and fires 5 orders, then 2 seconds later at `12:01:01` (a fresh minute!) fires 5 MORE orders! That's 10 orders in 2 seconds—double the allowed limit right at the minute edge!
4. **The Exact-Timestamp Logbook (Zero Cheating, Heavy Paper!):** Larry rips up the tally sheet and writes down the exact second of every single order (`12:00:59`, `12:00:59`...). When a new order arrives at `12:01:01`, Larry looks strictly at the rolling last 60 seconds (`12:00:01–12:01:01`), sees 5 orders already there, and instantly slams Plankton with `429`!
   - **Catch:** Storing every single timestamp for 10 million fish eats a mountain of memory!
5. **The Smart Weighted Counter (Best of Both Worlds!):** Instead of saving every timestamp, Larry only stores **2 tiny numbers**: *Last Minute's Count* + *This Minute's Count*, and blends them based on how far we are into the current minute!
   - *Example:* Limit = `10/min`. Last minute had 8 orders; we are 25% into this minute (75% overlaps with the last minute) and already got 4 orders now $\implies (8 \times 0.75) + 4 = 10$ → Next request blocked! Tiny memory + blocks Plankton's edge cheat!

### 🔧 Tech Review: `Rate Limiting Algorithms` & `Distributed Redis Counters`

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        REQ["📨 Incoming Requests"] --> GW["🦞 API Gateway Rate Limiter"]
        GW <-->|"Atomic Counters<br/>(Shared across all Gateways!)"| REDIS[("🧲 Redis Cluster<br/>(Lua Script / INCR + EXPIRE)")]
        GW -->|"✅ Within Quota"| APP["🍔 Backend Services"]
        GW -.->|"🚫 Quota Exceeded"| REJ["❌ HTTP 429 Too Many Requests<br/>Header: Retry-After: 10"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

| 💻 Algorithm | 🦞 Larry's Method | ✅ Superpower | ⚠️ Trade-Off / Flaw |
| :--- | :--- | :--- | :--- |
| **`Token Bucket`** | Jar refilling at fixed rate; max capacity = burst limit | **Allows natural short bursts** while holding steady average; $O(1)$ memory (Amazon & Stripe). | Slightly trickier to tune both bucket size & refill rate cleanly. |
| **`Leaky Bucket`** | FIFO Funnel dripping out at strict constant speed | **Smooths bursty traffic** into a steady trickle protecting fragile downstream APIs (Shopify). | Queues add latency; sudden bursts get dropped if funnel fills up. |
| **`Fixed Window`** | Counter reset every exact minute (`12:00`, `12:01`) | Simplest & smallest memory (1 integer per user). | **2x Boundary Burst bug!** Plankton cheats right across `:59` and `:01`. |
| **`Sliding Window Log`** | Stores exact timestamp of every request (Redis Sorted Set) | **100% mathematically exact** — zero boundary loopholes. | **High RAM usage** storing every timestamp under heavy traffic. |
| **`Sliding Window Counter`** | Weighted blend of previous + current window counts | **Sweet spot!** Almost exact (~99.9%) with tiny $O(1)$ memory (2 numbers). | Tiny approximation (assumes previous window traffic was evenly spread). |

---

## 🗺️ Summary: The Complete Gatekeeper Shield

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        U["🐟 Users / 🦠 Plankton Bots"] -->|"HTTPS (Port 443)"| GW

        subgraph GW["🏛️ API Gateway Cluster (Redundant)"]
            S1["1. 🔓 TLS Termination"] --> S2["2. 🦞 Rate Limiter<br/>(Checks Shared Redis)"]
            S2 --> S3["3. 🪪 AuthN<br/>(JWT / OAuth2 / SSO)"]
            S3 --> S4["4. 🗝️ AuthZ<br/>(RBAC / ABAC / ACL)"]
        end

        S4 -->|"✅ Clean, Trusted, Throttled"| LB["🐙 Internal Load Balancer / Services"]
        S2 -.->|"🚫 Spammer"| R429["429 Too Many Requests"]
        S3 -.->|"🚫 No ID"| R401["401 Unauthorized"]
        S4 -.->|"🚫 No Permission"| R403["403 Forbidden"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

### 🌍 Real-World Examples

- **Stripe & AWS APIs:** Use **Token Bucket** rate limiting so developers can safely fire quick bursts (e.g., loading a dashboard with 15 API calls at once) while still enforcing sustained per-second quotas.
- **Shopify:** Uses **Leaky Bucket** to keep third-party partner apps dripping traffic smoothly without overwhelming store databases.
- **BookMyShow / IRCTC / ChatGPT:** Enforce multi-layered Rate Limits (by IP Address, by User ID, AND by Subscription Tier—Free vs. Pro!) backed by ultra-fast Redis clusters.
- **Swiggy / Zomato / Flipkart:** Use *"Sign in with Google / Phone OTP"* (OAuth 2.0 / OIDC) at their API Gateway so individual backend services (Cart, Kitchen, Delivery) never have to handle passwords directly!

---

## 🧭 What to Do & When to Do It

| 🎯 Situation | ✅ What to Do | 💡 Why |
| :--- | :--- | :--- |
| Running 5+ microservices that all need Auth, Logging, & Rate Limiting | Place an **`API Gateway`** in front | Eliminates copy-pasting auth & throttling logic across every single service! |
| Letting users log in via Google/Apple or connect 3rd-party apps | Use **`OAuth 2.0 + OIDC (SSO)`** | Never handle or store third-party passwords — use scoped short-lived tokens. |
| Standard app roles (Admin / Seller / Buyer) | Use **`RBAC`** | Cleanest, easiest to audit and maintain. Upgrade to **ABAC** only when context rules (geo/time) matter. |
| General public API that should allow small natural user bursts | Use **`Token Bucket`** or **`Sliding Window Counter`** | User-friendly burst tolerance + $O(1)$ tiny memory in Redis. |
| Protecting a fragile legacy database / payment bank from ANY spikes | Use **`Leaky Bucket`** | Enforces a strict, flat output rate. |
| Multiple API Gateway instances enforcing limits together | Store counters centrally in **`Redis`** (with atomic Lua scripts) | Local in-memory counters fail when a bot hits Gateway 1, 2, and 3 in parallel! |

---

## 🧪 Practice Problems: Larry's Security & Bouncer Lab

#### 🧪 Problem 1: The Distributed Counter Sneak!
**Scenario:** Mr. Krabs deploys **4 API Gateways** behind a Load Balancer, each keeping its own local Token Bucket in memory (limit: 10 requests/min). Suddenly, Plankton manages to sneak **40 requests/min** right past Larry! How did he pull it off?
> **Cause:** Each Gateway only counted requests hitting *itself* — so Plankton sent 10 requests to Gateway 1, 10 to Gateway 2, 10 to Gateway 3, and 10 to Gateway 4!  
> **Fix:** Store all rate-limit counters in a **centralized Redis cluster** using atomic operations (or a Redis Lua script) so all 4 Gateways share one unified count!

#### 🧪 Problem 2: The Shared Office Wi-Fi Disaster!
**Scenario:** To stop Plankton's bots, Larry enforces a strict rate limit of *"100 requests/min per IP Address."* At 1:00 PM, 500 hungry employees working inside the giant Bikini Bottom Tech Park all try ordering lunch on the Krusty Krab app — and 450 of them get blocked with `429 Too Many Requests`! Why?!
> **Cause:** Remember **NAT** from Module 01! All 500 office employees share **ONE single public office IP address!** IP-only rate limiting punished every innocent coworker inside the building.  
> **Fix:** Rate limit logged-in users by **User ID / API Key** (with generous limits), and only use strict IP-based rate limiting for unauthenticated routes like `/login` or `/signup`!

#### 🧪 Problem 3: AuthN vs. AuthZ Mix-Up!
**Scenario:** SpongeBob is logged into the Krusty Krab app with a completely valid, non-expired JWT wristband, and accidentally clicks the hidden *"Delete All Financial Records"* Owner button. Which exact HTTP status code should the API Gateway return: `401` or `403`?
> **Answer:** **`403 Forbidden`!** SpongeBob passed **Authentication (AuthN)** — we know 100% who he is — so it is NOT `401 Unauthorized`. He failed **Authorization (AuthZ / RBAC)** because his `Fry Cook` role lacks Owner permissions!

#### 🧪 Problem 4: The Race Condition Inside Redis!
**Scenario:** Two of Plankton's bots hit Redis at the exact same microsecond when his counter is at `4/5`. Both Gateways run `GET count` $\to$ both read `4` $\to$ both allow the request $\to$ both write `5`! Now Plankton sneaks past the limit. How do you fix this?
> **Cause:** Non-atomic Read-Then-Write race condition across concurrent Gateways.  
> **Fix:** Execute the check-and-increment as a single **atomic Redis Lua Script** (or atomic `INCR` + `EXPIRE`) — Redis executes Lua scripts atomically on a single thread with zero race conditions!

---

## 🎥 Watch Next (Curated Playlist)

| 🎬 Video & Creator | ⏱️ Focus | 👀 What to Watch For |
| :--- | :---: | :--- |
| [**API Gateways in System Design Interviews**](https://www.youtube.com/watch?v=7-6F3b14baA) — *Hello Interview* | `Full Video` | Clear blueprint of when to add an **API Gateway**, TLS termination, routing, and cross-cutting concerns. |
| [**Authentication Explained: Basic, Bearer, OAuth2, JWT & SSO**](https://www.youtube.com/watch?v=9JPnN1Z_iSY) — *Hayk Simonyan* | `Full Video` | Connects all 5 authentication patterns from Chapter 2 in clean visual order. |
| [**Authorization Explained: When to Use RBAC, ABAC, ACL & More**](https://www.youtube.com/watch?v=DT6Zy1X3ytM) — *Hayk Simonyan* | `Full Video` | Super crisp comparison showing exact scenarios for **RBAC vs. ABAC vs. ACL**. |
| [**Rate Limiter System Design: Token Bucket, Leaky Bucket, Scaling**](https://www.youtube.com/watch?v=YXkOdWBwqaA) — *ByteByteGo* | `Full Video` | Animated visual breakdown of all **5 rate limiting algorithms + distributed Redis architecture**! |
| [**Stop Confusing API Gateway, Load Balancer And Reverse Proxy**](https://www.youtube.com/watch?v=DVR0zvDYJgY) — *LearnThatStack* | `Full Video` | Clear side-by-side clearing up Reverse Proxy, Load Balancer, and API Gateway. |

> **Technical Reference:** [05.1-api-gateway-rate-limiting.md](05.1-api-gateway-rate-limiting.md)

---

## ⚖️ What NOT to Do, Trade-Offs & Back-of-the-Envelope Math

### 🚫 What NOT to Do

1. **Don't put heavy business logic inside your API Gateway:** The Gateway is a fast bouncer and receptionist—never make it run complex order calculations or database joins, or it becomes an unmaintainable bottleneck (*"the smart pipe anti-pattern"*)!
2. **Don't hard-crash your entire app if the Rate Limiter Redis blips:** Decide upfront whether to **Fail Open** (let orders through briefly during a Redis hiccup so paying customers aren't blocked—great for e-commerce!) or **Fail Closed** (block all traffic—strictly for high-security login/bank transfers).
3. **Never rely on client-side rate limiting alone:** Disabling a button in the mobile UI helps UX, but Plankton's bots skip the UI and hit your API directly—always enforce rate limits server-side!
4. **Don't use Sliding Window Log for ultra-high-QPS APIs:** Storing 1,000 timestamps per second per user will blow up your Redis RAM bill fast!

### 🧮 Back-of-the-Envelope Math: Sliding Window Log vs. Token Bucket RAM!

Suppose the Krusty Krab has $1,000,000$ active users, and each user is allowed $100 \text{ requests/minute}$. How much Redis RAM does Larry need?

- **Option A — Sliding Window Log (stores every 8-byte timestamp):** Each active user stores up to $100 \text{ timestamps} \times 8 \text{ bytes} = 800 \text{ bytes}$ (+ Redis Sorted Set overhead $\approx 1.5 \text{ KB/user}$):

$$\text{Total RAM} = 1,000,000 \times 1.5 \text{ KB} \approx \mathbf{1.5 \text{ GB of RAM}}$$

*(And if your limit is $1,000 \text{ req/min}$, that explodes to 15 GB!)*

- **Option B — Token Bucket / Sliding Window Counter (stores just 2 integers: count + timestamp $\approx 64 \text{ bytes}$ incl. key overhead):**

$$\text{Total RAM} = 1,000,000 \times 64 \text{ bytes} \approx \mathbf{64 \text{ MB of RAM} \quad (\sim 25\times \text{ less memory!})}$$

One million users' rate limit buckets fit comfortably inside a tiny 64 MB corner of Redis!

---

### 🚨 Cliffhanger: Phase 2 Complete — Now the Pantry Ledger Explodes!

Look how far we've come! We now have Stateless Fry Cooks, Squidward's Load Balancer, Mr. Krabs' API Gateway, and Larry's Rate Limiter effortlessly handling 10,000 customers!

**WAIT A SECOND — WHAT JUST HAPPENED IN THE BACK PANTRY?!**

There is **ONLY ONE Golden Krabby Patty left** in the pantry! At the exact same millisecond, Pearl and Bubble Bass both click *"Buy Last Patty!"*—and because two stateless fry cooks checked the pantry ledger at the same time, **BOTH cooks promised the exact same last patty AND charged both customers!**

Welcome to **Phase 3** (`06-databases-and-locking`, `07-caching-deep-dive`, `08-database-scaling-sharding`) — where we conquer **Databases, ACID, Locking, Hot Caches, and Sharding**!
