# 🧮 Module 14: Capacity Estimation & Back-of-the-Envelope Math

### *Phase 5: Surviving Rainstorms, Kitchen Fires & Capacity Math — Module 14 of 14*

[`⚡ Module 12: Reliability & Sagas`](../12-distributed-reliability) ➡️ [`🔬 Module 13: Microservices & Observability`](../13-microservices-observability) ➡️ `🧮 Module 14: Capacity Math`

---

## Chapter 3: The Powers-of-10 Cheat Sheet (Effortless Interview Math!)

Never pull out a calculator in a system design interview! Memorize **this tiny table** and round cleanly:

| Power of 10 | Number | Storage Unit | Time / Traffic Shortcut |
| :---: | :---: | :---: | :--- |
| $10^3$ | $1{,}000$ (Thousand) | **1 KB** | — |
| $10^6$ | $1{,}000{,}000$ (Million) | **1 MB** | $1\text{M req/day} \approx \mathbf{12\text{ QPS}}$ |
| $10^9$ | $1{,}000{,}000{,}000$ (Billion) | **1 GB** | $1\text{B req/day} \approx \mathbf{12{,}000\text{ QPS}}$ |
| $10^{12}$ | Trillion | **1 TB** | $1\text{ Day} = 86{,}400\text{ s} \approx \mathbf{10^5\text{ s}}$ |
| $10^{15}$ | Quadrillion | **1 PB** | **Peak QPS** $\approx \mathbf{2\times\text{ to }3\times\text{ Avg QPS}}$ |

---

### 🧮 3 Crisp Worked Examples

1. **Example 1 — QPS & Peak QPS (Swiggy-Scale Krusty Krab App):**
   - **Given:** $10\text{M}$ Daily Active Users (DAU), each makes $20$ API requests/day.
   - **Daily Requests:** $10^7 \times 20 = 2 \times 10^8\text{ req/day}$.
   - **Avg QPS:** $\frac{2 \times 10^8}{10^5\text{ s}} = \mathbf{2{,}000\text{ QPS}}$.
   - **Peak QPS ($3\times$ dinner rush):** $\mathbf{6{,}000\text{ QPS}}$.
   - **App Servers Needed** (if 1 server handles $500\text{ QPS}$): $\frac{6{,}000}{500} = 12 \xrightarrow{+25\%\text{ buffer}} \mathbf{15\text{ servers}}$.

2. **Example 2 — 5-Year Storage Sizing (Order Records + Food Photos):**
   - **Given:** $2\text{M}$ new orders/day; each DB row = $1\text{ KB}$; $20\%$ include a $500\text{ KB}$ review photo.
   - **DB Text Storage/Day:** $2 \times 10^6 \times 1\text{ KB} = 2\text{ GB/day} \implies 5\text{ years} \approx 2\text{ GB} \times 365 \times 5 \approx \mathbf{3.65\text{ TB}}$ (fits on 1–2 PostgreSQL nodes!).
   - **S3 Photo Storage/Day:** $400{,}000 \times 500\text{ KB} = 200\text{ GB/day} \implies 5\text{ years} \approx 200\text{ GB} \times 1{,}825 \approx \mathbf{365\text{ TB}}$ (goes to S3 + CDN!).

3. **Example 3 — 80/20 Cache RAM & Bandwidth:**
   - **Cache RAM** (Hot $20\%$ of $1\text{ day's}$ read dataset = $20\text{ GB}$): $0.20 \times 20\text{ GB} \times 1.25 = \mathbf{5\text{ GB RAM}}$ (provision $8\text{ GB}$ Redis).
   - **Media Bandwidth** ($2{,}000\text{ QPS} \times 500\text{ KB}$): $1{,}000\text{ MB/s} = \mathbf{8\text{ Gbps}}$ (CDN with $95\%$ hit rate cuts Origin egress down to just **$400\text{ Mbps}$!**).

---

## 🎥 Watch Next (Curated Playlist)

| 🎬 Video Title & Creator | 🎯 Topics Covered |
| :--- | :--- |
| [**Back-Of-The-Envelope Estimation / Capacity Planning**](https://www.youtube.com/watch?v=UC5xf8FbdJc) — *ByteByteGo* | QPS, storage, RAM & bandwidth math |
| [**Capacity Planning and Estimation for Beginners**](https://www.youtube.com/watch?v=-frNQkRz_IU) — *Shiran Afergan* | Step-by-step estimation framework |

---

## ⚖️ What NOT to Do

1. **Never waste 15 minutes doing hyper-exact arithmetic in an interview:** Round `86,400` to `100,000` ($10^5$), get the **order of magnitude** right (GB vs. TB vs. PB), and immediately use that number to justify your architecture (e.g., *"365 TB of photos $\implies$ S3 + CDN!"*).

---

👉 **Next — Phase 6:** [`Module 15: 4 Classic End-to-End System Designs`](../15-classic-system-blueprints)
