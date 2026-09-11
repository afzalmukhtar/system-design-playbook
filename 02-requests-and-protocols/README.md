# 📋 Module 02: Squidward's Counter & Ordering Chaos

### *How Apps Speak Cleanly, Pick the Right API Style, and Push Live Updates*

🐙 Hiring Squidward ➡️ 📝 Order Slips (`HTTP`) ➡️ 🙄 Reply Codes (`Status`) ➡️ 🍽️ Ordering Styles (`REST/GraphQL/gRPC`) ➡️ 📢 "Is It Ready?!" (`Polling/SSE/WS`) ➡️ 🔔 Bank Bell (`Webhooks`)

---

## Chapter 1: Hiring Squidward & Taming the Ordering Chaos

With SpongeBob flipping patties nonstop, the Krusty Krab was making serious money! Mr. Krabs quickly realized he couldn't take orders at the boat register, manage bills, AND guard his treasure safe at the same time. So he hired **Squidward Tentacles** to run the front counter while Mr. Krabs moved into his Captain's Office.

On Squidward's very first shift, absolute chaos broke out! Customers had **zero rules** for how to ask for things:

* One fish yelled *"Give me the menu!"*
* Another shouted *"Make me 2 patties!"*
* Patrick hit a weak reef signal and slammed the **"Buy Krabby Patty"** button 5 times in a row — and got charged 5 times by mistake!
* Bubble Bass tried to swap his entire order from scratch, while Pearl just wanted to change *only* extra kelp sauce without rebuilding her whole meal.
* Someone else panicked and yelled *"Cancel my Coral Bits!"*

Exhausted, Squidward hammered **5 strict Order Slip rules** onto the wooden boat counter—along with one golden safety rule: *"Some actions are safe to repeat if your voice cracks; others will accidentally charge your wallet twice!"*

### 🔧 Tech Review: `HTTP Verbs` & `Idempotency`

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        FISH["🐟 Customer"] --> SQ["🐙 Squidward's Boat Counter (API)"]
        SQ -->|"GET (Just looking)"| A1["📖 Show Galley Grub Menu<br/>✅ Safe & Idempotent"]
        SQ -->|"POST (Create new!)"| A2["🍔 Cook a Brand-New Patty<br/>⚠️ NOT Idempotent (2 taps = 2 patties!)"]
        SQ -->|"PUT (Replace all)"| A3["🔄 Replace Entire Meal Box<br/>✅ Idempotent"]
        SQ -->|"PATCH (Tiny tweak)"| A4["🥒 Change ONLY Pickles<br/>✅ Usually Idempotent"]
        SQ -->|"DELETE (Remove)"| A5["🗑️ Cancel Order #42<br/>✅ Idempotent"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

| 💻 HTTP Verb | 🐙 Krusty Krab Action | 🔁 Idempotent? | 🧠 Plain-English Rule |
| --- | --- | --- | --- |
| `GET` | Look at the Galley Grub menu | **Yes ✅** | Read-only. Calling it 1 time or 100 times changes nothing in the kitchen. |
| `POST` | Place a brand-new patty order | **No ❌** | Creates something new. Clicking "Pay" twice without protection creates 2 orders & 2 charges! |
| `PUT` | Replace the whole meal combo | **Yes ✅** | Full overwrite. Repeating the exact same replacement leaves the exact same final meal. |
| `PATCH` | Change just one topping | **Usually ✅** | Partial update. Saves bandwidth by sending only the single field that changed. |
| `DELETE` | Cancel Order `#42` | **Yes ✅** | Canceling Order `#42` once or ten times ends in the exact same state: Order `#42` is gone! |

---

## Chapter 2: Squidward's Short-Hand Grunts & Reply Codes

Squidward hates giving long speeches. Instead of explaining every single problem in five paragraphs, he taped a **3-Digit Reply Chart** right behind his head so customers instantly know whether *everything worked*, *the customer messed up*, or *the kitchen caught fire*!

### 🔧 Tech Review: `HTTP Status Codes`

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart TD
    subgraph CANVAS[" "]
        direction TB
        REQ["🐟 Customer Request Arrives at Counter"] --> SQ["🐙 Squidward Inspects Request"]
        SQ --> C2["🟢 2xx Success<br/>200 OK • 201 Created"]
        SQ --> C3["🔵 3xx Redirect / Cache<br/>301 Moved • 304 Not Modified"]
        SQ --> C4["🟡 4xx Client Error (Your Fault!)<br/>400 Bad Input • 401 Unauth<br/>403 Forbidden • 404 Not Found • 429 Too Many"]
        SQ --> C5["🔴 5xx Server Error (Our Fault!)<br/>500 Crash • 502 Bad Gateway<br/>503 Unavailable • 504 Timeout"]
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

| 📟 Code | 🏷️ Official Name | 🐙 What Squidward Actually Says | 🌍 Real-World Example |
| --- | --- | --- | --- |
| **200** | `OK` | *"Here's your menu. Now move along."* | Swiggy menu loaded successfully. |
| **201** | `Created` | *"New Order #108 officially created!"* | New Zomato order or account created. |
| **400** | `Bad Request` | *"Patrick, 'square circle soup' isn't valid!"* | Missing required phone number in checkout form. |
| **401** | `Unauthorized` | *"Who even are you? Show me your ID first!"* | Expired login token — app asks you to log in again. |
| **403** | `Forbidden` | *"I know you're Plankton! Stay out of Mr. Krabs' office!"* | Logged in, but not allowed to view Admin settings. |
| **404** | `Not Found` | *"We don't sell Pizza here!"* | Broken product link or deleted restaurant page. |
| **429** | `Too Many Requests` | *"Stop slamming the bell 50 times a second!"* | Rate-limited during IRCTC Tatkal or Coldplay booking. |
| **500** | `Internal Server Error` | *"SpongeBob dropped the spatula in the fryer!"* | Unhandled backend bug/crash on the server. |
| **503** | `Service Unavailable` | *"Kitchen's completely swamped — come back in a minute!"* | Site overloaded or temporarily under maintenance. |

> **Memory Shortcut:** `2xx` = *Success!* • `3xx` = *Go look over there (Redirect)* • `4xx` = *Customer's fault!* • `5xx` = *Kitchen's fault!*

---

## Chapter 3: Three Completely Different Ways to Place an Order

As the Krusty Krab grew smarter, Squidward and SpongeBob realized **one ordering language doesn't fit every situation**:

1. **Standard Galley Grub Menu (Walk-In Fish):** Most customers just point at fixed menu items (`GET /menu/krabby-patty`, `POST /orders`). Simple, universal, works for every fish in the ocean!
   * *Catch:* If Pearl only wants to check the **calorie count** of a patty, the standard menu forces Squidward to hand her the *entire* giant nutrition poster with ingredients, prices, and allergy notes (**over-fetching**). And if she wants her order + drink + receipt, she has to make 3 separate trips to the counter (**under-fetching**).
2. **Pearl's Picky Custom Checklist:** Pearl and her cheerleader squad hate carrying extra junk! They hand Squidward **one exact checklist** at a single window: *"Give me ONLY the bun type, pickle count, and friend's seat number—nothing else!"* One trip, zero wasted paper.
3. **Behind the Swinging Kitchen Doors (Internal Staff Tablets):** Now look *inside* the kitchen! Squidward at the register, SpongeBob at the grill, and the automated fry-o-lator don't waste time writing polite English paragraphs to each other! They talk over **wired kitchen tablets using ultra-compact binary shorthand** (`[01][#42][2xPATTY]`) where pop-ups flash on SpongeBob's tablet in under a millisecond!

### 🔧 Tech Review: `REST` vs. `GraphQL` vs. `gRPC`

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        subgraph PUBLIC["🌊 Outside Counter (Customers → Krusty Krab)"]
            R["🐟 Everyday Fish"] -->|"Fixed Menu URLs<br/>(JSON)"| REST["📋 REST API<br/>/patties • /orders • /drinks"]
            G["🐋 Pearl's Squad"] -->|"1 Custom Checklist<br/>(Exact fields only!)"| GQL["🎯 GraphQL<br/>Single /graphql endpoint"]
        end

        subgraph INTERNAL["🔥 Inside the Kitchen (Staff ↔ Staff Tablets)"]
            T1["🐙 Register Tablet"] <-->|"Ultra-fast Binary<br/>Protobuf over HTTP/2"| T2["🧽 Grill Tablet (gRPC)"]
        end
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

| Feature | 📋 REST (Standard Menu) | 🎯 GraphQL (Pearl's Checklist) | ⚡ gRPC (Kitchen Tablets) |
| --- | --- | --- | --- |
| **Data Format** | Human-readable JSON | Human-readable JSON | Compact binary (Protobuf) |
| **Endpoints** | Many URLs (`/orders/1`, `/menu`) | One endpoint (`/graphql`) | Direct function calls (`CookPatty()`) |
| **Superpower** | Simple, universal, easy browser/CDN caching | Zero over-fetching or under-fetching on complex UIs | Blazingly fast (5–10× smaller payloads), strict contracts, streaming |
| **Weakness** | Can require multiple round-trips for nested screens | Harder to cache; complex queries can overload DB | Not human-readable; limited direct browser support |
| **Real-World Use** | Public APIs (Razorpay, Swiggy, Flipkart) | Rich mobile feeds (Instagram, GitHub, Shopify) | Internal microservice-to-microservice calls (Uber, Netflix, Google) |

---

## Chapter 4: "IS MY PATTY READY YET?!" (Live Status Updates)

Now imagine impatient **Patrick** and **Bubble Bass** standing in front of Squidward's boat counter waiting for their Krabby Patty. How do they know the exact second SpongeBob finishes grilling?

Watch the **4 evolutions** of solving *"Is it ready yet?!"*:

1. **The Annoying Toddler (Asking Every 5 Seconds):** Patrick taps Squidward on the shoulder every 5 seconds: *"Ready yet?"* → *"No."* 5 seconds later: *"Ready yet?"* → *"NO!"* Squidward wastes 90% of his day answering *"No!"*
2. **Waiting Quietly at the Window:** Squidward snaps: *"Stand right here silently! I will NOT speak until your patty pops out, then you take it and ask again!"* Better—no wasted *"No!"* chatter—but Squidward still has to reopen a fresh ticket every single time.
3. **The Glowing Kitchen Order Board (One-Way Live Feed):** Mr. Krabs hangs a **glowing digital screen** above the counter! Customers just look up once and stay tuned in—the instant SpongeBob flips a patty (`Cooking → Packing → Ready!`), the board pushes live updates automatically! Customers only *watch* (one-way).
4. **Two-Way Walkie-Talkie with the Delivery Boatmobile:** When SpongeBob drives the Patty Wagon delivering across town, the customer wants to see his live GPS every second *AND* message him *"Ring the coral bell, don't knock!"* They keep a **two-way live radio channel open** so both sides can speak instantaneously anytime!

### 🔧 Tech Review: `Short Polling`, `Long Polling`, `SSE`, and `WebSockets`

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
sequenceDiagram
    participant C as 🐟 Client
    participant S as 🐙 Server
    rect rgb(255, 255, 255)
        rect rgb(255, 240, 240)
            Note over C,S: 1️⃣ Short Polling ("Ready yet?" every 5s — Chatty & Wasteful!)
            C->>S: Ready yet?
            S-->>C: No.
            C->>S: Ready yet?
            S-->>C: No.
            C->>S: Ready yet?
            S-->>C: YES! 🍔
        end

        rect rgb(255, 250, 235)
            Note over C,S: 2️⃣ Long Polling (Hold open until ready!)
            C->>S: Tell me when ready...
            Note over S: Holds connection quietly until patty finishes
            S-->>C: YES! 🍔 (Connection closes; client opens a new one)
        end

        rect rgb(235, 250, 240)
            Note over C,S: 3️⃣ SSE — Server-Sent Events (One-Way Live Board!)
            C->>S: Subscribe to live order board
            S-->>C: Event 1: 🔥 Grilling...
            S-->>C: Event 2: 📦 Packing...
            S-->>C: Event 3: ✅ Ready for pickup!
        end

        rect rgb(235, 245, 255)
            Note over C,S: 4️⃣ WebSockets (Two-Way Walkie-Talkie!)
            C->>S: Upgrade to permanent two-way channel
            S-->>C: Connected! 🎙️
            S-->>C: 🚗 Rider at Coral Street
            C->>S: 💬 "Leave at the pineapple gate!"
            S-->>C: 💬 "Got it, arriving in 1 min!"
        end
    end
```

---

## Chapter 5: The Bikini Bottom Bank's Brass Bell

One last problem! Mr. Krabs starts accepting **Kelp-Card & UPI payments** via the **Bikini Bottom Bank**. Whenever a fish pays online, the bank takes 2–5 seconds to verify their balance.

Should Mr. Krabs keep calling the Bank every 2 seconds asking *"Did Patrick's ₹200 clear yet? Did it clear yet?!"* **No way!**

**The fix:** Mr. Krabs hands the Bank his **private Captain's Office door-bell address** (`https://krustykrab.bb/bank-bell`). He tells the Bank: *"Don't make me call you! The exact instant the money hits my vault, YOU ring my bell with the receipt!"*

### 🔧 Tech Review: `Webhooks`

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
sequenceDiagram
    autonumber
    participant Fish as 🐟 Customer
    participant KK as 🦀 Krusty Krab Server
    participant Bank as 🏦 Razorpay / Bank Server
    rect rgb(255, 255, 255)
        Fish->>Bank: Pays ₹250 via UPI
        Note over KK: Krusty Krab does NOT keep polling the Bank!
        Bank->>KK: 🔔 POST /webhooks/payment-success<br/>(Signed Receipt: Order #108 PAID!)
        KK-->>Bank: 200 OK ("Got it, thanks!")
        Note over KK: Immediately sends Order #108 to SpongeBob's grill! 🍔
    end
```

> **Anti-Plankton Webhook Rule:** Always verify the cryptographic **HMAC Webhook Signature** header — otherwise Plankton can send a fake `POST /webhooks/payment-success` to your server and eat free Krabby Patties forever!

---

## 🗺️ Summary: The Complete Request & Communication Playbook

```mermaid
%%{init: {"theme": "default", "themeVariables": {"background": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8", "edgeLabelBackground": "#ffffff"}}}%%
flowchart LR
    subgraph CANVAS[" "]
        direction LR
        subgraph EXT["🌊 Client ↔ Krusty Krab"]
            A["📋 REST / 🎯 GraphQL<br/>(HTTP Verbs + Status Codes)"]
            B["📺 SSE (1-Way Live Feed)<br/>🎙️ WebSockets (2-Way Live)"]
        end

        subgraph INT["🔥 Inside Kitchen"]
            C["⚡ gRPC<br/>(Ultra-Fast Staff Tablets)"]
        end

        subgraph THIRD["🏦 External Partners"]
            D["🔔 Webhooks<br/>(Bank/Payment Push Events)"]
        end
    end
    style CANVAS fill:#ffffff,stroke:#cbd5e1,stroke-width:1px
```

### 🌍 Real-World Systems Using These Exact Protocols

| 🚀 Company | 🧩 Protocol Used | 💡 Why It Fits Perfectly |
| --- | --- | --- |
| **ChatGPT / Gemini** | `SSE (Server-Sent Events)` | Tokens stream one-way from the AI server straight onto your screen word-by-word — no full WebSocket overhead needed! |
| **WhatsApp / Discord / Figma** | `WebSockets` | Continuous two-way real-time chat messages, typing indicators, and multiplayer cursor movements. |
| **Razorpay / PhonePe / Stripe** | `Webhooks + REST` | Even if a user closes their browser right after paying UPI, Razorpay fires a signed Webhook so Swiggy/Flipkart still confirms the order! |
| **Cricbuzz / Zerodha Kite** | `SSE / WebSockets` | Live ball-by-ball cricket scores and real-time stock market price ticks without refreshing the page. |
| **Uber / Netflix (Internal)** | `gRPC` | Hundreds of internal backend services talk to each other in binary Protobuf at sub-millisecond latency. |

---

## 🧭 What to Do & When to Do It (Decision Playbook)

| 🎯 Feature You're Building | ✅ Best Choice | 💡 Why |
| --- | --- | --- |
| **Standard CRUD web/mobile APIs** | `REST` | Simple, universal, works smoothly with browser & CDN caching. |
| **Complex dashboards or mobile feeds with nested data** | `GraphQL` | Lets mobile apps fetch exact fields in 1 request, saving cellular data. |
| **High-speed service-to-service backend calls** | `gRPC` | Tiny binary payloads + HTTP/2 multiplexing = minimal latency & CPU. |
| **AI token streaming, live order status, stock tickers** | `SSE` | One-way server push over standard HTTP with automatic reconnects! |
| **Live chat, multiplayer editing, live driver chat** | `WebSockets` | True simultaneous two-way communication at low latency. |
| **Reacting to 3rd-party events (payments, SMS, GitHub)** | `Webhooks` | Zero wasteful polling — always verify the webhook signature & return `200 OK` fast! |

---

## 🧪 Practice Problems: Squidward's Counter Lab

### 🧪 Problem 1: The Double-Charged Krabby Patty!
- **Scenario:** Patrick is on shaky Bikini Bottom Wi-Fi and taps *"Place Order"* (`POST /orders`). The screen freezes for 2 seconds, so he taps it again. Suddenly two identical orders get cooked and he's charged ₹500 twice! Why did this happen?
- **Answer:** `POST` is **NOT** idempotent — every call creates a brand-new order. **Fix:** Attach a unique **Idempotency Key** (generated by the app per checkout attempt) so if the server sees the same key twice, it returns the first receipt instead of charging Patrick again!

### 🧪 Problem 2: Plankton Spoofs the Bank Bell!
- **Scenario:** Mr. Krabs builds a Webhook endpoint `POST /webhooks/payment-success`. Plankton discovers the URL and sends a fake request claiming *"Order #999 PAID!"* to steal 100 free patties! How do you stop him?
- **Answer:** Never trust an unverified Webhook payload! **Fix:** Always verify the cryptographic **HMAC Webhook Signature** header sent by the Bank/Razorpay using a shared secret key — reject any forged request with `401 Unauthorized`!

### 🧪 Problem 3: Streaming AI Responses
- **Scenario:** You're building an AI Krabby Patty chatbot that streams words to the user one-by-one like ChatGPT. A teammate insists on building a full WebSocket cluster. Is there a simpler protocol built specifically for this?
- **Answer:** Yes — **SSE (Server-Sent Events)**! The user only sends one prompt, and then the server streams text one-way. SSE works over plain HTTP, plays nicely with firewalls/proxies, and auto-reconnects out of the box — much simpler than managing stateful WebSockets!

### 🧪 Problem 4: Mobile App Eating User Data
- **Scenario:** Your Swiggy-like food app screen only needs **Restaurant Name + Rating**, yet the REST endpoint returns 50 KB of full menu photos, reviews, and tax history on every scroll. How can you fix this?
- **Answer:** Either create a lightweight REST endpoint (e.g., `/restaurants/summary`) or adopt **GraphQL** so the mobile client explicitly asks for only `{ name, rating }` — eliminating over-fetching!

---

## 🎥 Watch Next (Curated YouTube Playlist)

| 🎬 Video Title & Creator | ⏱️ Focus Timestamp | 👀 What to Watch For |
| --- | --- | --- |
| [20 System Design Concepts Explained in 10 Minutes](https://www.youtube.com/watch?v=i53Gi_K3o7I) — NeetCode | `04:41 – 07:58` | Rapid visual comparison of HTTP, REST, GraphQL, gRPC, and WebSockets. |
| [Long Polling vs SSE vs WebSockets vs QUIC \| Simply Explained](https://www.youtube.com/watch?v=3Ud6Ds2abO8) — TechPrep | `Full Video` | Super clean animations showing exactly when to choose Polling vs. SSE vs. WebSockets. |
| [Top 3 Things You Should Know About Webhooks!](https://www.youtube.com/watch?v=x_jjhcDrISk) — ByteByteGo | `Full Video` | Must-watch practical rules on Webhook security, retries, and idempotency. |
| [System Design Fundamentals 5: TCP, UDP, TLS, HTTP, WebSocket, gRPC](https://www.youtube.com/watch?v=VtbyAw4SslI) | `Full Video` | Connects transport protocols, TLS, HTTP, WebSockets, and gRPC end-to-end. |

> **Technical Reference:** [02.1-requests-and-protocols.md](02.1-requests-and-protocols.md)

---

## ⚖️ What NOT to Do, Trade-Offs & Back-of-the-Envelope Math

### 🚫 What NOT to Do

1. **Don't use GraphQL for tiny, simple CRUD apps:** If 5 clean REST endpoints solve your app, adding GraphQL schemas, resolvers, and query-depth protection is unnecessary overhead.
2. **Don't use Short Polling at scale for live feeds:** Having 100,000 users shout *"Ready yet?"* every 2 seconds creates a massive self-inflicted traffic storm!
3. **Don't do heavy work synchronously inside a Webhook handler:** Return `200 OK` immediately and process heavy tasks in the background, or the Bank/Razorpay will time out and keep retrying the same webhook over and over!
4. **Don't confuse `401` and `403`:** `401` = *"I don't know who you are (log in)"*; `403` = *"I know who you are, and you're NOT allowed."*

### ⚖️ Core Trade-Offs at a Glance

| Decision | Option A | Option B |
| --- | --- | --- |
| **Public APIs** | **REST:** Dead simple & HTTP-cacheable, but can over-fetch/under-fetch. | **GraphQL:** Exact data in 1 call, but harder caching & complex backend queries. |
| **Live Updates** | **SSE:** Lightweight HTTP, auto-reconnect, but server-to-client (1-way) only. | **WebSockets:** Full two-way real-time speed, but harder to scale persistent connections. |

### 🧮 Back-of-the-Envelope Math: Why Short Polling Crushes Squidward!

Suppose **$10{,}000$ hungry fish** are waiting for their lunch orders on the Krusty Krab app, and each patty takes **10 minutes ($600\text{ seconds}$)** to prepare.

* **With Short Polling (asking every $2\text{ seconds}$):**

$$\text{Requests per second} = \frac{10{,}000 \text{ users}}{2 \text{ seconds}} = \mathbf{5{,}000 \text{ QPS}}$$

Over 10 minutes, Squidward answers $5{,}000 \times 600 = \mathbf{3{,}000{,}000 \text{ requests}}$ — and **99.7% of them are just saying *"No, not ready yet!"*** 😱

* **With SSE (Glowing Order Board — 3 status pushes per order):**

$$\text{Total Events over 10 minutes} = 10{,}000 \times 3 = \mathbf{30{,}000 \text{ events}} \approx \mathbf{50 \text{ events/sec}}$$

That's a **100× reduction in wasted server work** just by picking the right protocol!

---

### 🚨 CLIFFHANGER — PHASE 2 INCOMING!

Word of the Krabby Patty just hit the evening news across all of Bikini Bottom! Suddenly, **FIVE BUSLOADS OF HUNGRY ANCHOVIES** (*"MEEP! MEEP! MEEP!"*) burst through the front doors!

Squidward's counter is spotless and the protocols are clean—**yet SpongeBob on his single grill is completely buried under 10,000 orders!** What does Mr. Krabs do now—buy one gigantic mega-grill, or hire more fry cooks and open **The Krusty Krab 2**?!

> **Head to Phase 2:**
> * **Module 03:** [`03-scaling-basics`](../03-scaling-basics) *(Mega-Grill vs. More Fry Cooks, Statelessness & Shared Order Board!)*
> * **Module 04:** [`04-load-balancers`](../04-load-balancers) *(Front-Door Host, Traffic Algorithms & Consistent Hashing!)*
> * **Module 05:** [`05-api-gateway-rate-limiting`](../05-api-gateway-rate-limiting) *(Mr. Krabs' VIP Gate & Anti-Plankton Rate Limiter!)*
