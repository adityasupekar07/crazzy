# Smart Dairy (LactoFlow) — AI, Agents & n8n Automation Blueprint

## 1. Project Analysis

### Purpose & Business Model
**Smart Dairy** is a multi-tenant Dairy Collection Center & Milk Society OS (scoped per `Admin` via `adminId`). A dairy owner or operator:
1. Registers farmers (`Customer`) with unique numeric `code`s and milk types (`COW` / `BUFFALO`).
2. Configures shift hours (`morningShiftStart/End`, `eveningShiftStart/End`), payment cycles (`DAILY`, `WEEKLY`, `TEN_DAY`, `BIWEEKLY`, `MONTHLY`), and `RateChart`s (`RATE_TABLE` matrices or `BASE_DIFFERENTIAL` formulas).
3. Collects milk twice daily (`MilkEntry`) with live rate calculation and immutable `calculationSnapshot`s.
4. Sells cattle feed (`FoodDealer` → `FoodPurchase` → `FoodSale`) and issues cash advances (`Advance` + `AdvanceTransaction`).
5. Runs periodic settlements (`BillSettlement`) that deduct feed and advances FIFO and carry forward remaining balances.

### Existing Features & Reusable Assets
| Domain | Existing Backend Assets | Existing Frontend Assets |
| :--- | :--- | :--- |
| **Auth & Settings** | `Admin` model, `auth.middleware.ts` (HttpOnly cookies + Redis session cache) | `useAuthStore`, `useProfileStore`, `shiftTime.ts` |
| **Farmers** | `customer.service.ts`, `/api/v1/customer` | `useCustomerStore`, `SearchableSelect.tsx` |
| **Milk Collection** | `milkEntry.service.ts`, `milkEntryAudit.service.ts`, `/api/v1/milk` | `Dashboard.tsx` (fast entry + `localStorage` retry queue), `ReceiptModal.tsx` |
| **Rate Charts** | `rateCalculation.service.ts`, `rateChartCache.service.ts`, `/api/v1/rate-charts` | `RateChartModule.tsx`, `useLiveRateCalculator.ts` |
| **Feed & Advances** | `foodPurchase.service.ts`, `foodSale.service.ts`, `advance.service.ts` | `useFeedStore`, `useAdvanceStore` |
| **Billing** | `billing-preview.service.ts` (SHA-256 fingerprint), `settlement.service.ts`, `reconciliation.service.ts` | `BillingSettlementScreen.tsx`, `DairyBillSheet.tsx` |
| **AI & Voice** | `ai.routes.ts` (read-only analytics + `aiServiceAuthMiddleware` HS256 JWT + RBAC), `assistant-voice.controller.ts` (SSE/voice/TTS proxy to `spring-ai-service`) | `AssistantScreen.tsx`, `useVoiceRecorder.ts`, `VoiceResponsePlayer.tsx`, `MarkdownMessage.tsx` |

### Repetitive Manual Tasks & Bottlenecks Identified
1. **Manual WhatsApp/SMS Receipts**: `frontend/src/utils/whatsappHelper.ts` only builds `api.whatsapp.com/send` links that open a browser tab manually per farmer—operators cannot realistically click this for 50–200 farmers every shift or billing cycle.
2. **Voice Assistant is Read-Only**: `ai.routes.ts` exposes 12 `GET` analytics/lookup endpoints, but **zero write/action endpoints**—operators cannot add a farmer, log milk, or draft a rate chart by voice.
3. **No Proactive Anomaly Detection**: Fat/SNF tampering, sudden water-dilution drops, or typos (e.g., `450 L` instead of `45.0 L`) are only caught manually or via post-hoc `MilkEntryAudit` corrections.
4. **No Automated Shift-End / Cycle-End / Low-Stock Alerts**: Owners must manually check `FoodPurchase.remainingQuantity`, `RateChart.effectiveTo` expiry, and pending settlements.
5. **External AI Service Dependency**: `assistant-voice.controller.ts` returns `503` if `spring-ai-service` (`:8080`) or `AI_SERVICE_API_KEY` is unavailable.

---

## 2. AI Integration Opportunities

> **Principle**: Structured financial queries (totals, balances, ledgers) should stay **SQL/tool-based**, not RAG. Use AI only where natural language, classification, or prediction adds real value.

### A. Voice & Text Action Agent (Human-in-the-Loop)
- **What it solves**: Hands-free counter operations (*"Add farmer Suresh 9876543210 cow milk"*, *"Add 12.5 L cow milk for code 4 fat 4.2 snf 8.5"*, *"Create cow rate chart from tomorrow base fat 3.5 base snf 8.5 base rate 36"*).
- **Design**:
  - Slot extraction + missing-field clarification (`clarificationRequired: true`) in English, Hindi, and Marathi.
  - **Mandatory Confirmation Gate**: Always returns `confirmationRequired: true` with an editable preview card in `AssistantScreen.tsx` before calling `POST /api/v1/assistant/actions/execute` (which delegates to `customer.service.ts`, `milkEntry.service.ts`, `chart.service.ts`).

### B. Milk Quality & Volume Anomaly Detection (Statistical + AI Explanation)
- **What it solves**: Catches accidental typos (`45.0` vs `450`) or potential milk adulteration/herd health issues at collection time.
- **Design**:
  - **Rule/Stats Layer (Backend)**: Compare incoming `MilkEntry` (`quantity`, `fat`, `snf`) against that farmer's 30-day rolling mean/std-dev (`MilkEntry` history). Flag `z-score > 2.5` or `fat`/`snf` outside `[min, max]` bounds.
  - **AI Layer**: Summarize flagged anomalies in the shift-end owner digest with plain-language explanations in EN/HI/MR.

### C. Predictive Milk Volume & Cash-Flow Forecasting
- **What it solves**: Helps dairy owners plan cooling tank capacity, feed procurement, and cash needed for the next `WEEKLY` / `TEN_DAY` / `BIWEEKLY` settlement cycle.
- **Design**: Use historical `MilkEntry` + `FoodSale` + `Advance` time series via `ai-cross-analytics.service.ts` to project next-cycle payout liability (`expectedGrossMilk - expectedFeedRecovery - expectedAdvanceRecovery`).

### D. Intelligent Rate Chart & Audit Explainer (Lightweight RAG / Context Grounding)
- **Where RAG IS vs. IS NOT needed**:
  - **Not needed** for farmer balances, collections, or feed stock (existing SQL + `ai-cross-analytics.service.ts` is faster and 100% exact).
  - **Useful** only for unstructured documents: e.g., indexing dairy SOPs, government milk quality standards, or generating natural-language explanations of complex `calculationSnapshot` + `MilkEntryAudit` / `SettlementAuditLog` disputes.

### E. Smart Excel / Photo Rate-Chart Extraction (Classification & Extraction)
- **What it solves**: Dairies often receive rate charts as messy Excel sheets or printed PDFs/images rather than the exact template expected by `excelParser.ts`.
- **Design**: An AI extraction step normalizes messy headers/columns into the exact staged format expected by `POST /api/v1/rate-charts/:id/import/validate`.

---

## 3. n8n Automation Workflows

> **Rule of thumb**: Use **n8n** for external integrations (WhatsApp Cloud API, Email, Telegram, Google Sheets, PDFs), scheduled digests, and multi-step orchestration—never for core financial math.

### Workflow 1: Automated Milk Slip Dispatch (WhatsApp / SMS)
- **Objective**: Automatically send a formatted Marathi/Hindi/English milk receipt to the farmer immediately after a `MilkEntry` is saved.
- **Problem Solved**: Replaces manual `window.open('https://api.whatsapp.com/...')` clicks in `whatsappHelper.ts`.
- **Trigger**: Webhook (`POST /webhook/milk-entry-created`) fired asynchronously by backend after `MilkEntry` commit.
- **n8n Nodes**: `Webhook` → `IF (farmer.mobile exists)` → `Switch (language)` → `HTTP Request` (WhatsApp Cloud API / Twilio / MSG91) → `HTTP Request` (optional delivery log callback).
- **Backend / DB Changes**: Add `idempotencyKey` / `notificationSentAt` (or Redis `SETNX` key `notif:milk:{milkEntryId}`) + non-blocking webhook emitter in `milkEntry.service.ts` (if `N8N_WEBHOOK_URL` is configured).
- **Input / Output**: Input `{ eventId, adminId, milkEntryId, farmerName, mobile, dairyName, date, shift, milkType, quantity, fat, snf, rate, totalAmount }`; Output `{ messageId, status }`.
- **Error Handling**: n8n node retry (`3x`, exponential backoff `5s/15s/45s`); dead-letter log on failure—never blocks milk entry saving.
- **Expected Business Impact**: Eliminates 100% of manual slip sharing; builds farmer trust with instant transparency.

### Workflow 2: Shift-End Owner Summary & Anomaly Digest
- **Objective**: Send the dairy owner a shift closing report 15 minutes after `morningShiftEnd` / `eveningShiftEnd`.
- **Problem Solved**: Eliminates manual end-of-shift tallying and missed anomalies.
- **Trigger**: Scheduled (`Cron` every 15 mins or fixed post-shift schedule) calling `GET /api/v1/ai/collection/summary` + anomaly endpoint.
- **n8n Nodes**: `Schedule Trigger` → `HTTP Request` (Backend shift summary + flagged anomalies) → `IF (entries > 0)` → `AI Agent / LLM` (optional 3-bullet summary in owner's language) → `WhatsApp / Email / Telegram`.
- **Backend / DB Changes**: Reuse `GET /api/v1/ai/collection/summary`; add `GET /api/v1/ai/collection/anomalies` and a list of active `Admin`s with shift end times.
- **Error Handling**: Redis lock key `digest:{adminId}:{date}:{shift}` prevents duplicate sends; fallback to plain template if LLM times out.
- **Expected Business Impact**: Owner gets instant visibility into litres, avg FAT/SNF, payout, and suspicious entries.

### Workflow 3: Bill Settlement Receipt & Ledger Sync
- **Objective**: Automatically deliver itemized settlement receipts to farmers and archive a row in Google Sheets / accounting email when `BillSettlement` is finalized.
- **Problem Solved**: Replaces manual receipt printing/sharing after `finalizeSettlement`.
- **Trigger**: Webhook (`POST /webhook/settlement-finalized`) emitted after `settlement.service.ts` transaction commits.
- **n8n Nodes**: `Webhook` → `HTTP Request` (fetch `GET /api/v1/billing/settlements/:id` or use payload) → `WhatsApp Cloud API` (send bill summary to farmer) + `Google Sheets` / `Gmail` (append/archive settlement record for owner).
- **Backend / DB Changes**: Emit webhook with `settlementId` + `idempotencyKey` after `BillSettlement` commit.
- **Error Handling**: Deduplicate by `settlementId`; retry 3x on WhatsApp/Sheets API failure.
- **Expected Business Impact**: Instant farmer payout confirmation + zero-effort accounting backup.

### Workflow 4: Low Cattle Feed Stock & Rate Chart Expiry Alerts
- **Objective**: Alert the owner when `FoodPurchase.remainingQuantity` drops below threshold or an `ACTIVE` `RateChart.effectiveTo` is within 3 days of expiring.
- **Problem Solved**: Prevents sudden "No Active Rate Chart" errors during morning collection or feed stockouts.
- **Trigger**: Daily `Schedule Trigger` (`08:00 IST`).
- **n8n Nodes**: `Schedule Trigger` → `HTTP Request` (`GET /api/v1/ai/feed/stock` + `GET /api/v1/ai/rate-charts/expiring`) → `IF (alerts.length > 0)` → `WhatsApp / Email`.
- **Backend / DB Changes**: Reuse `/api/v1/ai/feed/stock`; add lightweight `/api/v1/ai/rate-charts/expiring` endpoint.
- **Error Handling**: Daily deduplication key; skips if no alerts.
- **Expected Business Impact**: Prevents counter downtime from expired rate charts and avoids lost feed sales.

### Workflow 5: Billing Cycle Readiness Reminder
- **Objective**: Notify the owner on the last day of their configured `paymentPeriod` (`WEEKLY`, `TEN_DAY`, `BIWEEKLY`, `MONTHLY`) with total unsettled milk & pending deductions.
- **Problem Solved**: Ensures timely farmer payouts and advance recovery.
- **Trigger**: Daily `Schedule Trigger` (`18:00 IST`).
- **n8n Nodes**: `Schedule Trigger` → `HTTP Request` (`GET /api/v1/ai/payments/pending`) → `IF (cycleEndsToday)` → `WhatsApp / Email`.
- **Backend / DB Changes**: Reuse `BillingCycleService` + `GET /api/v1/ai/payments/pending`.
- **Error Handling**: Idempotent per `(adminId, cycleEndDate)`.

---

## 4. System Architecture

```mermaid
flowchart LR
    FE["React + Vite Frontend\n(Dashboard, Assistant, Voice)"] -->|HttpOnly Cookie| BE["Node.js + Express Backend\n(Domain Logic, Prisma, Redis)"]
    BE -->|PostgreSQL| DB[("PostgreSQL 17\nMulti-tenant DB")]
    BE -->|Session & Rate Cache| RD[("Redis 7\nCache & Idempotency")]
    BE <-->|HS256 Internal JWT + RBAC| AI["Spring AI Service / LLM\n(Chat, Voice STT/TTS, NLU)"]
    BE -->|Signed Webhook + eventId| N8N["n8n Automation Engine\n(Self-Hosted Docker)"]
    N8N -->|Authenticated Read API| BE
    N8N --> WA["WhatsApp Cloud API / SMS"]
    N8N --> GS["Email / Google Sheets"]
```

### Separation of Responsibilities
| Responsibility | Owner | Why |
| :--- | :--- | :--- |
| **Financial math, rate calculation, settlements, FIFO deductions, DB writes** | **Node.js Backend (`decimal.js` + Prisma transactions)** | Must be atomic, auditable, and strictly deterministic. |
| **External messaging, scheduled digests, retries, Sheets/Email** | **n8n** | Excels at third-party connectors, backoff retries, and visual workflow ops. |
| **Intent parsing, slot extraction, summarization, anomaly explanation** | **AI Agents / LLM** | Handles unstructured human speech (EN/HI/MR) and narrative insights. |
| **Shift-time locks, duplicate checks, stock thresholds, date expiry checks** | **Traditional Rule-Based Logic** | Zero latency, zero cost, 100% predictable. |

### Security, Idempotency & Data Consistency
1. **Service-to-Service Auth**:
   - Reuse existing `aiServiceAuthMiddleware` (HS256 JWT with `AI_INTERNAL_TOKEN_SECRET`) for AI reads/writes.
   - Sign n8n webhooks with HMAC-SHA256 (`X-Webhook-Signature`) + `X-Event-Id` (`crypto.randomUUID()`).
2. **PII Protection**: Never send passwords, bank account numbers (`Customer.accountNo`, `ifscCode`), or raw DB credentials to external LLMs. Mask or omit PII from AI prompts.
3. **Preventing Duplicate Executions**:
   - Every webhook carries a unique `eventId` (e.g., `milk_entry:{id}` or `settlement:{id}`).
   - n8n checks/sets a Redis key (`SET n8n:done:{eventId} 1 EX 86400 NX`) before dispatching WhatsApp/SMS.
4. **Failure & Consistency**:
   - Webhooks are emitted **after** Prisma `$transaction` commits (never inside a DB transaction).
   - Webhook delivery failures are logged and retried asynchronously—never rolling back or slowing down milk collection.

---

## 5. Technology Recommendations (Cost-Optimized)

| Component | Recommendation | Cost / Notes |
| :--- | :--- | :--- |
| **LLM / NLU** | **Gemini 2.5 Flash** (or **Groq Llama 3.3 70B** / local **Ollama** for zero-cost offline) | Gemini Flash free tier / very low cost (~₹50–₹200/month for a dairy); fast JSON structured output. |
| **Voice STT / TTS** | Keep `spring-ai-service` Whisper/TTS when running + **Browser Web Speech API (`SpeechRecognition` / `speechSynthesis`)** as zero-cost fallback | ₹0 fallback when external AI container is off. |
| **Agent Framework** | **None needed (no LangChain/LangGraph)** | Direct structured tool-calling / Zod schemas in TypeScript or Spring AI is simpler, faster, and easier to debug. |
| **Vector DB (RAG)** | **Not needed initially** (use `pgvector` in existing Postgres 17 *only* if you later add unstructured PDF/SOP search) | Zero extra infrastructure. |
| **n8n Hosting** | **Self-hosted `n8nio/n8n` container** added to `docker-compose.yml` on the `smart_dairy_internal` network | ₹0 software cost (Community Edition). |
| **Messaging** | **Meta WhatsApp Cloud API** (1,000 free service conversations/month; low per-template cost) or **Telegram Bot** (free) for owner digests | Owner alerts via Telegram/Email = ₹0; farmer slips via WhatsApp Cloud API. |

---

## 6. Feature Prioritization

| Category | Feature | Business Value | Complexity | Est. Time | Dependencies | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Essential Automation** | **n8n Milk Slip WhatsApp/SMS** | High | Low | 2–3 days | n8n container, WhatsApp Cloud API, backend webhook emitter | **P0** |
| **Essential Automation** | **n8n Low Feed Stock & Rate Chart Expiry Alerts** | High | Low | 1–2 days | n8n, `/api/v1/ai/feed/stock` + expiry endpoint | **P0** |
| **Essential Automation** | **n8n Settlement Receipt & Sheets Backup** | High | Low | 2 days | n8n, `settlement.service.ts` webhook | **P1** |
| **High-Impact AI** | **Voice Command Actions (Add Farmer, Milk, Rate Chart) with Confirmation Card** | Very High | Medium | 4–5 days | `ai-action.service.ts`, `ai-command.service.ts`, `AssistantScreen.tsx` | **P0** |
| **High-Impact AI** | **Milk Quality & Volume Anomaly Detection + Shift Digest** | High | Medium | 3 days | `MilkEntry` 30-day stats + n8n shift digest | **P1** |
| **Advanced AI Agent** | **Predictive Volume & Settlement Cash-Flow Forecaster** | Medium-High | Medium | 3–4 days | `ai-cross-analytics.service.ts` | **P2** |
| **Optional Future** | **Photo/PDF Rate Chart AI Extractor** | Medium | High | 4–5 days | Vision LLM + `excelParser.ts` staging | **P3** |

---

## 7. Phased Implementation Roadmap

### Phase 1: Foundation — Event Webhooks, n8n Service & Essential Alerts
- **Scope**: Add `n8n` to `docker-compose.yml`, create HMAC-signed non-blocking webhook dispatcher (`backend/src/services/webhook.service.ts`), add `/api/v1/ai/rate-charts/expiring`, and build n8n Workflows 1 (Milk Slip), 3 (Settlement Receipt), and 4 (Low Stock / Expiry Alerts).
- **Security & Monitoring**: HMAC signature verification, Redis `eventId` deduplication, structured Winston logs for webhook failures.
- **Acceptance Criteria**: Milk entry & settlement commits remain < 150ms; duplicate webhooks are ignored; WhatsApp/Telegram alerts fire reliably with 3x retry.

### Phase 2: Voice & Text Command Actions (Farmer, Milk, Rate Chart)
- **Scope**: Implement `ai-action.service.ts` (reusing `customer.service.ts`, `milkEntry.service.ts`, `chart.service.ts`), `ai-command.service.ts` (EN/HI/MR slot extraction), `POST /api/v1/ai/actions/*`, `POST /api/v1/assistant/actions/execute`, Web Speech API fallback, and editable Confirmation Card in `AssistantScreen.tsx`.
- **Testing**: Unit tests for slot extraction & missing-field clarification; integration tests against Postgres for tenant isolation & authoritative rate calculation; `tsc --noEmit` + `vite build`.
- **Acceptance Criteria**: Zero database writes occur without explicit confirmation; confirmed voice commands update Zustand/React Query stores immediately.

### Phase 3: Anomaly Detection & Shift-End AI Digest
- **Scope**: Add 30-day rolling z-score anomaly check on `MilkEntry` + `GET /api/v1/ai/collection/anomalies`, and deploy n8n Workflow 2 (Shift-End Owner Summary) + Workflow 5 (Billing Cycle Reminder).
- **Acceptance Criteria**: Outliers are flagged without blocking valid entries; owner receives 1 digest per shift per dairy.

### Phase 4: Predictive Cash-Flow & Smart Rate-Chart Import
- **Scope**: Extend `ai-cross-analytics.service.ts` with next-cycle payout forecasting and optional Vision/LLM rate-chart normalization into `validateAndStageMatrix`.
- **Acceptance Criteria**: Forecasts reconcile within historical variance bounds; extracted matrices pass existing `excelParser.ts` validation.
