# 🎯 Module 16: 3 Niche Real-World Product Systems

### *Phase 6: Putting All 14 Modules Together into Production Indian & Global Architectures — Module 16 of 16*

[`🏛️ Module 15: Classic Blueprints`](../15-classic-system-blueprints) ➡️ `🏷️ Coupon Engine` • `📦 E-Commerce & Notifications` • `📢 Ad Serving & Clicks`

---

## 1. 🏷️ Dynamic Coupon & Promo Engine (Swiggy / Zomato / Flipkart)

**Requirements:** Evaluate complex rules (*New user*, *Cart $\ge$ ₹500*, *Max 1 use per user*, *First 10,000 global redemptions*) with **zero race-condition abuse**!

### ⚖️ Critical Architecture Trade-Off: WHEN Should Coupons Be Evaluated/Issued?

| Approach | 🧠 How It Works | ✅ Pros | ⚠️ Trade-Off / Risk |
| :--- | :--- | :--- | :--- |
| **1. Evaluate at Checkout (Real-Time)** | Run rule engine live when user clicks *"Apply Coupon"* (`cart >= ₹500`, `first_order`). | 100% accurate live cart state; supports dynamic bank/UPI offers. | Adds latency & DB load right on the critical checkout path! |
| **2. Pre-Computed Eligible Wallets** | Async background jobs pre-tag eligible coupons into each user's **Redis Wallet** before they even open the app! | **Sub-5ms UI display** (*"3 Coupons Available!"*); minimal checkout DB queries. | Brief staleness if user just spent their eligibility 2 seconds ago (still validate atomically at final pay!). |
| **3. Issue Post-Payment (Next Order)** | Grant cashback/scratch-card coupon *asynchronously via Kafka* **after** Order #1 succeeds! | **Zero checkout latency**; drives repeat retention! | Doesn't give instant upfront discount on the current cart. |

- **Preventing 1-Time Coupon Race Conditions:** Enforce a **Database `UNIQUE(user_id, coupon_id)`** constraint (so 5 parallel clicks from Plankton's phone only succeed ONCE!) + **Atomic Global Cap** (`UPDATE coupons SET used_count = used_count + 1 WHERE id = ? AND used_count < max_limit`).

---

## 2. 📦 End-to-End E-Commerce Order & Notification System

**Core Architecture:**
- **Sync Checkout Path (`<600 ms`):** API Gateway (Idempotency Key) $\to$ Order Service $\to$ Lock Inventory (SQL) $\to$ Payment Gateway $\to$ Commit Order + **Transactional Outbox** $\to$ Return `201 Created`.
- **Async Kafka Fan-Out:** `order-confirmed` topic triggers independent Consumer Groups: **Notification Service**, **Invoice PDF Service**, **Loyalty Service**, and **Analytics**.
- **Smart Notification Engine:**
  - **Idempotent Deduplication:** Checks `event_id` in Redis so retries never spam 5 identical SMS!
  - **Template Rendering + User Preferences:** Respects DND/opt-outs and renders dynamic variables.
  - **Channel Fallback Chain:** Try cheap **Push Notification** first $\to$ if undelivered/offline, fallback to **WhatsApp / SMS** $\to$ always send **Email** receipt!

---

## 3. 📢 Ad Serving & Click Aggregation (Google Ads / Meta / Flipkart Ads)

**Core Challenge:** Pick the highest-paying relevant ad in **`<50 ms`**, count **millions of clicks/sec** without losing advertiser money, and block click-fraud bots!

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        U["🐟 User Loads Page"] -->|"1. <50ms Auction"| ADS["📢 Ad Serving Engine<br/>(Targeting Index + Budget Cache)"]
        U -->|"2. Clicks Ad"| EDGE["🛡️ Click Tracker<br/>(Logs signed click_id)"]
        EDGE --> K["📼 Kafka: ad-clicks"]
        K --> FLINK["⚡ Stream Processor (Apache Flink)<br/>1. Deduplicate click_id (Fraud Filter)<br/>2. Tumbling 1-Min Window Aggregation"]
        FLINK --> OLAP[("📊 ClickHouse / Druid<br/>(Real-Time Advertiser Dashboards)")]
        FLINK --> BILL[("📒 Billing DB<br/>(Deduct Advertiser Budget)")]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

- **Key Patterns:** **Signed Click Tokens** (stops Plankton from faking clicks!) + **Kafka $\to$ Apache Flink Stream Aggregation** (rolls up 100,000 raw clicks/sec into clean 1-minute totals before writing to ClickHouse/Billing DB!).

---

## 🧪 Practice Lab: The Coupon Bot Farm!

**Scenario:** Mr. Krabs launches coupon `FREEKRAB` (*max 1 use per user, first 1,000 users*). Plankton writes a script firing **20 simultaneous `POST /apply-coupon` requests** from the same account in 1 millisecond! Without a DB constraint, 12 requests pass the `SELECT count(*) == 0` check before any commits! What is the 100% bulletproof fix?

> **Answer:** Add a **Database `UNIQUE(user_id, coupon_id)` constraint** on the `coupon_redemptions` table AND run an atomic **`UPDATE coupons SET redeemed = redeemed + 1 WHERE code = 'FREEKRAB' AND redeemed < 1000`** inside the same ACID transaction!

---

## 🎥 Watch Next (Curated Playlist)

| 🎬 Video Title & Creator | 🎯 Blueprint Covered |
| :--- | :--- |
| [**How to Answer System Design Interview Questions (Complete Guide)**](https://www.youtube.com/watch?v=L9TfZdODuFQ) — *Exponent* | Step-by-step interview framework |
| [**Master System Design Interviews: 5 Key Questions & a Winning Template**](https://www.youtube.com/watch?v=OWVaX_cBrh8) — *System Design School* | Reusable whiteboard template |
| [**8 Most Important System Design Concepts You Should Know**](https://www.youtube.com/watch?v=BTjxUS_PylA) — *ByteByteGo* | Final grand synthesis review |
