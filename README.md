# global-commerce-os (Public Showcase & Architecture Overview)
**Autonomous Store-in-a-Box, Cross-Border Fulfillment & FinOps Engine**

> **Note:** This repository is a **public showcase** containing architecture documentation, API contracts, and verification results. The proprietary Python/FastAPI core engine is hosted in a strictly **private repository** to protect IP and security.

---
## Live Demo (Cloud API & Dashboard)
- **Interactive Control Panel Dashboard:** [https://global-commerce-os.onrender.com/](https://global-commerce-os.onrender.com/)
- **Interactive Swagger UI (API Docs):** [https://global-commerce-os.onrender.com/docs](https://global-commerce-os.onrender.com/docs)
- **Health Check:** [https://global-commerce-os.onrender.com/health](https://global-commerce-os.onrender.com/health)

*(Includes persistent SQLite ledger audit history with SHA-256 hash chaining. Hosted on Render free tier; the first request after inactivity may take ~30–50 seconds to wake up.)*


## What It Does
A dealer connects an empty e-commerce storefront, selects a target market and category, and **`global-commerce-os`** automates the core lifecycle:
1. **Instant Store Hydration** — Converts raw supplier feeds into SEO-formatted, currency-converted, margin-protected product listings.
2. **Smart Order Routing** — Compares multiple suppliers on landed cost, ETA, and reliability; auto-falls back to backup vendors on stockout.
3. **Deterministic Policy Firewall** — Blocks risky autonomous AI actions (sanctioned jurisdictions, below-floor margins, high supplier risk, and high-value PO limits requiring human approval).
4. **Immutable Clearing Ledger** — Splits order revenue across supplier, freight, tax/duty, platform fee, and dealer net profit using a tamper-evident **SHA-256 hash chain**.
5. **24×7 AI Customer Support** — Handles order-tracking (WISMO) and return queries automatically while escalating high-value refunds to a human specialist.

---

## System Architecture
```text
Empty Store / Client
        │
        ▼
  FastAPI REST Layer  (/api/v1/*)
        │
        ├── Store Autopilot      (Catalog Hydration & Margin Lock)
        ├── Supplier Router      (Best-Source Scoring & Auto-Fallback)
        ├── Policy Firewall      (Deterministic AI Safety Guardrails)
        ├── Clearing Ledger      (Multi-Party Split & SHA-256 Chain)
        └── Support Agent        (24×7 Tracking & Refund Escalation)
        
