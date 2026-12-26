# bizbot-hinglish-voice-ai
Architecture &amp; technical specification for BizBot Hinglish Voice AI — an outbound Voice AI &amp; WhatsApp lead-qualification agent built on Exotel SIP/PCM WebSockets, Sarvam AI Hinglish speech models, TRAI DND pre-dial scrubbing, sub-500 ms turn latency, and 45-second WhatsApp/CRM handoff.
# bizbot-hinglish-voice-ai

> **Flagship Outbound Hinglish Voice AI & WhatsApp Lead-Qualification Agent — Architecture, Telephony & Compliance Specification**
>
> **BizBot** is an autonomous outbound **Hinglish Voice AI dialer and WhatsApp closer** deployed directly on client-owned **Exotel SIP trunks** and cloud infrastructure. Built on **Sarvam AI Hinglish speech models**, **two-way PCM WebSockets**, and **TRAI DND pre-dial scrubbing**, it dials up to **500 concurrent lines**, qualifies prospects in natural Hindi-English code-switched speech at **< 500 ms turn latency**, and dispatches WhatsApp brochures or **Razorpay** booking links within **45 seconds**.
>
> *Repository Policy: Specification and architectural reference only. Production source code, carrier SIP credentials, and client CRM tokens reside in client-owned private repositories.*

![BizBot Hinglish Voice AI & WhatsApp Lead Closer Preview](/bizbot.png)

**Official Product Page & Pilot Reference:** [DeveloperBee — BizBot Voice & WhatsApp](https://developerbee.online/projects/bizbot) | **Studio:** [DeveloperBee](https://developerbee.online) | **Maintainer:** [Sharvil More (@IamTc4)](https://github.com/IamTc4)

---

## Table of Contents
1. [Executive Summary & System Objective](#executive-summary--system-objective)
2. [Core 3-Module Cloud Architecture](#core-3-module-cloud-architecture)
3. [Call-to-WhatsApp Execution Pipeline (45-Second Lifecycle)](#call-to-whatsapp-execution-pipeline-45-second-lifecycle)
4. [Telephony, Hinglish NLU & Webhook Contracts](#telephony-hinglish-nlu--webhook-contracts)
5. [TRAI DND, Opt-Out & DPDP Act 2023 Guardrails](#trai-dnd-opt-out--dpdp-act-2023-guardrails)
6. [Production Pilot & Sector Presets](#production-pilot--sector-presets)
7. [Verified Benchmarks, Channel Baselines & ROI Model](#verified-benchmarks-channel-baselines--roi-model)
8. [4-Stage Deployment Blueprint & Verification Gates](#4-stage-deployment-blueprint--verification-gates)
9. [Failure Modes, Observability & SLA Targets](#failure-modes-observability--sla-targets)
10. [Credits, Attribution & Contact](#credits-attribution--contact)

---

## Executive Summary & System Objective

Manual outbound SDR calling across Indian SMB, D2C, real estate, and retail campaigns suffers from high agent idle time, inconsistent script adherence, slow post-call follow-ups, and steep per-seat calling costs. Meanwhile, cold email engagement lags sharply behind instant mobile channels.

**BizBot (`RetailOS / BizBot`)** replaces manual first-touch dialing with a deterministic, low-latency **Voice AI + WhatsApp handoff pipeline** running directly on the client's own Exotel, Sarvam/OpenAI, and cloud accounts:
- **Zero Robotic Pauses:** Two-way PCM WebSocket audio paired with **Sarvam AI Hinglish speech models** handles natural Hindi-English code-switching, caller interruptions (barge-in), and ambient noise under **500 ms per turn**.
- **Pre-Dial Regulatory Hygiene:** Every CSV or CRM lead is automatically checked against internal suppression lists and **TRAI DND** rules before dialing via verified local Exotel caller IDs.
- **45-Second Call-to-WhatsApp Closing:** Before the prospect even hangs up, warm leads receive pricing details, brochures, or **Razorpay** payment/booking links on WhatsApp while CRM status tags sync automatically.
- **~1/7x Cost vs. Human SDRs:** Direct API inference runs at **₹3 – ₹5 / min** on client-owned keys with zero per-seat agency markups, cutting cost per qualified lead by **~85%**.

---

## Core 3-Module Cloud Architecture

All three runtime modules deploy inside the client's own cloud boundary with **100% source IP ownership**:

### 1. Exotel Telephony Stream (Real-Time Audio Transport)
- **Transport:** Bidirectional **PCM audio streaming over WebSockets** bound directly to verified local **ExoPhone** caller IDs.
- **Turn-Taking & Barge-In:** Low-latency voice activity detection (VAD), fast endpointing, and natural interruption handling so callers can cut in mid-sentence without audio collisions.
- **Concurrency Envelope:** Scales from pilot concurrency (`50 lines`) up to **500 concurrent outbound lines** and **100,000+ leads/month**.

### 2. Hinglish Intent Router (Speech & Dialogue Orchestration)
- **Speech Stack:** **Sarvam AI Hinglish** STT/TTS models paired with client-scoped LLM inference (`OpenAI` or open-weight/small-model routing) for sub-500 ms conversational turns.
- **Code-Switched Intent Classification:** Differentiates warm buying intent, pricing/timing inquiries, callback scheduling, voicemail/dead lines, and explicit **DNC opt-outs** in mixed Hindi-English speech.
- **Script Guardrails:** Enforces configured openers, approved offer/pricing answers, and polite exit transitions without hallucinating unauthorized discounts.

### 3. WhatsApp & CRM Sync Engine (Instant Conversion Handoff)
- **Sub-45s Dispatch:** Fires structured WhatsApp Business API messages containing offer breakdowns, PDF brochures, coupon codes, or **Razorpay** checkout/booking links within **45 seconds** of qualification.
- **Deterministic CRM Tagging:** Writes structured call outcomes (`Warm Handoff`, `Callback Scheduled`, `Price Inquiry`, `Opt-Out / DNC`, `No Answer`) and full Hinglish transcripts back to the client CRM via signed webhooks.

---

## Call-to-WhatsApp Execution Pipeline (45-Second Lifecycle)

| Window | Stage | Operational Execution |
| :--- | :--- | :--- |
| **00:00 – 00:12** | **Auto-Dial & DND Scrub** | Scrubs CSV/CRM lead sheets against TRAI DND and internal suppression tables; dials via verified local Exotel caller ID. |
| **00:12 – 00:30** | **Natural Hinglish Qualification** | Delivers concise hook, handles Hindi-English code-switching, background noise, price/timing questions, and barge-in interruptions. |
| **00:30 – 00:45** | **Instant WhatsApp & CRM Sync** | Triggers WhatsApp brochure/booking/Razorpay link before call teardown and persists disposition + transcript to CRM. |

---

## Telephony, Hinglish NLU & Webhook Contracts

### Reference Telephony & DND Guard Configuration (`exotel-guard.json`)
```json
{
  "exotel_sid": "your_account_sid",
  "dnd_scrub": true,
  "max_concurrent_lines": 50,
  "caller_id": "+91224890XXXX"
}
```

### Scoped Operational Interface Surface
- `telephony://exotel/scrub-and-dial` (`write:dial`) — Evaluates TRAI DND and suppression state before opening a bidirectional PCM WebSocket leg.
- `voice://hinglish/turn` (`read:script`, `write:transcript`) — Streams PCM frames through Sarvam AI STT/TTS and the Hinglish intent router with `< 500 ms` turn budget.
- `compliance://dnc/suppress` (`write:suppression`) — Immediately halts call flow and appends caller hash/number to the permanent opt-out ledger upon rejection or DNC cue.
- `handoff://whatsapp/dispatch` (`write:whatsapp`) — Dispatches templated offer details, brochures, or Razorpay links within the 45-second SLA window.
- `crm://outcomes/sync` (`write:crm`) — Pushes structured disposition tags, audio/transcript references, and callback timestamps via idempotent webhooks.

---

## TRAI DND, Opt-Out & DPDP Act 2023 Guardrails

- **TRAI DND Pre-Dial Enforcement:** Hard pre-call gate prevents outbound SIP initiation on DND-registered or previously suppressed numbers.
- **Zero-Friction Opt-Out Suppression:** Any verbal opt-out or rejection phrase triggers a polite exit and synchronous suppression-list update before the next campaign wave.
- **Prompt-Injection & Script Containment:** Isolates untrusted caller transcripts from offer/pricing parameters so callers cannot coerce unauthorized coupon terms or data leaks.
- **Client-Owned Infrastructure & DPDP Readiness:** Runs entirely on the client's own Exotel, Sarvam/OpenAI, and cloud accounts with PII masking on external telemetry and append-only audit trails.

---

## Production Pilot & Sector Presets

### Reference Production Pilot — Imagica Theme Park Coupon Campaign
- **Campaign Scope:** Outbound Hinglish lead qualification for *Imagica Buy 1 Get 1* pass offers over Exotel SIP.
- **Sample Turn Flow:**
  - *BizBot:* *"Good morning sir! Imagica Buy 1 Get 1 pass ka offer hai — kya 30 sec hain?"*
  - *Prospect:* *"Haan bolo, price kya padega?"*
  - *BizBot:* *"Sir details aur booking link aapke WhatsApp par abhi bhej raha hoon."*
- **Observed Pilot Metrics:** **45s** qualified call duration with **38s** WhatsApp offer & booking-link dispatch.

### Supported Vertical Presets
- **Retail & D2C Offers:** Coupon campaigns, festive drop alerts, COD-to-prepaid nudges, and Razorpay checkout links.
- **Real Estate Qualification:** Project/budget screening, brochure dispatch, and site-visit slot handoffs.
- **Clinic Recall & Reactivation:** Follow-up reminders, hygiene/checkup recall calls, and WhatsApp booking links.

---

## Verified Benchmarks, Channel Baselines & ROI Model

### 1. System & India Contact-Center Benchmarks (2025–2026)

| Benchmark Category | Measured Metric | Source / Production Baseline |
| :--- | :--- | :--- |
| **Hinglish Voice Turn Latency** | `< 500 ms` | BizBot PCM WebSocket + Sarvam AI stack |
| **Call-to-WhatsApp Handoff** | `45 sec` (`38 sec` pilot) | Imagica Exotel pilot & BizBot SLA |
| **Cost vs. Human SDR Team** | `~1 / 7x` (`~85%` lower CPL) | DeveloperBee BizBot benchmark |
| **India AI Voice Inference Rate** | `₹3 – ₹5 / min` | Direct client API keys (zero seat markup) |
| **Outbound Connect Rate** | `40 – 60%` | Verified local Exotel caller IDs + DND scrub |
| **Max Concurrency / Throughput** | `500 lines` / `100k leads/mo` | Exotel SIP elastic trunk configuration |
| **WhatsApp Open / Reply Rate** | `98%` open / `45%` reply | India WhatsApp Business SMB reports (2025–2026) |
| **Voice AI Containment Rate** | `62 – 88%` | Gartner / SquadStack Voice AI benchmarks |
| **Cold Email Open Baseline** | `22%` | India SMB channel comparison baseline |

### 2. Reference Monthly ROI Model
Modeled on **5,000 monthly leads dialed** at **1.5 min average call duration**:
- **Estimated Monthly Savings vs. Human SDRs:** `₹82,500 / month`
- **Agent Hours Freed Monthly:** `125+ hrs / month`
- **Commercial Delivery Tier (DeveloperBee Reference):** `₹35,000 – ₹1,00,000` fixed build sprint under **40 / 30 / 30 milestones** with **100% source code ownership**.

---

## 4-Stage Deployment Blueprint & Verification Gates

1. **Step 01 — Connect Exotel SIP & Pre-Dial DND Guard**
   - Bind ExoPhone caller ID, configure bidirectional PCM WebSockets, and enable TRAI DND + suppression-list enforcement.
   - *Gate Artifact:* Verified `exotel-guard.json` routing and DND scrub test log.
2. **Step 02 — Load Hinglish Call Script & Dialogue Rules**
   - Define campaign opener, approved pricing/timing FAQ branches, callback capture, and polite DNC exit rules.
   - *Gate Artifact:* Approved Hinglish script graph and guardrailed response bounds.
3. **Step 03 — Connect WhatsApp & CRM Webhook**
   - Wire WhatsApp Business API templates (brochures, coupons, Razorpay links) and signed CRM disposition webhooks.
   - *Gate Artifact:* Sub-45s end-to-end WhatsApp delivery + CRM tag verification.
4. **Step 04 — Live Phone Staging Verification & Scale-Out**
   - Trigger live staging calls directly to the buyer's own phone to validate Hinglish pronunciation, barge-in, and WhatsApp speed prior to Milestone 2 sign-off—then scale up to **100k leads/month**.

---

## Failure Modes, Observability & SLA Targets

- **High Ambient Noise / Poor Cellular Audio:** Adaptive VAD thresholds and short reprompt fallbacks prevent false interruptions; persistent unintelligible audio exits politely and logs `Audio Degraded`.
- **WhatsApp Delivery Failure / Rate Limit:** Idempotent retry queue with exponential backoff ensures warm-lead links are not silently dropped; fallback alert routes to CRM follow-up queue.
- **SIP Trunk Saturation / Carrier Throttling:** Enforces `max_concurrent_lines` pacing and staggered dial windows to protect caller-ID reputation and maintain `40–60%` connect rates.
- **Core Telemetry Signals:** p95 voice turn latency (`< 500 ms`), connect rate, Voice AI containment %, DND scrub block count, call-to-WhatsApp dispatch delta (`<= 45s`), and per-minute inference cost (`₹3–₹5/min`).

---

## Credits, Attribution & Contact

- **Flagship Product Page & Reference Pilot:** [DeveloperBee — BizBot Hinglish Voice AI & WhatsApp Closer](https://developerbee.online/projects/bizbot)
- **Engineering Studio:** [DeveloperBee](https://developerbee.online) — AI Agents, MCP & Web Engineering Studio, Dynasty Business Park, Andheri East, Mumbai 400059
- **Lead Architect & Maintainer:** [Sharvil More (@IamTc4)](https://github.com/IamTc4) · [DeveloperBee Builder Profile](https://developerbee.online/sharvil)
- **Related Ecosystem Modules:** `IntelliOps (Construction OS)`, `HireIQ (TalentOS)`, `LexAI (LegalOS)`, `FraudShield (SecureOS)`, `TallyBridge MCP Server`, and `WhatsApp CRM Agent`
- **Direct Studio Contact:** `hello@developerbee.online` | `+91 7021975373`
- 
