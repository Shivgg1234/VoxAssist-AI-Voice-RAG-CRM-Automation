<div align="center">

# 🎙️ VoxAssist AI
### Voice RAG Lead Qualification & CRM Automation

[![n8n](https://img.shields.io/badge/Automation-n8n_Cloud-orange?style=for-the-badge&logo=n8n)](https://n8n.io)
[![Vapi](https://img.shields.io/badge/Voice_AI-Vapi-blueviolet?style=for-the-badge)](https://vapi.ai)
[![Airtable](https://img.shields.io/badge/CRM-Airtable-18BFFF?style=for-the-badge&logo=airtable)](https://airtable.com)
[![Pinecone](https://img.shields.io/badge/Vector_DB-Pinecone-00C77E?style=for-the-badge)](https://pinecone.io)
[![OpenAI](https://img.shields.io/badge/Embeddings-OpenAI-412991?style=for-the-badge&logo=openai)](https://openai.com)
[![Groq](https://img.shields.io/badge/LLM-Groq-F55036?style=for-the-badge)](https://groq.com)

> **An intelligent AI voice receptionist that qualifies leads, answers questions via RAG, books appointments, and logs everything into Airtable CRM — fully automated end-to-end.**

</div>

---

## 📌 Problem Statement

Small and medium businesses lose qualified leads every day because:
- Phone calls go unanswered outside business hours
- Sales reps spend time repeating basic product information
- Lead data is inconsistently captured or duplicated in CRMs
- Scheduling back-and-forth wastes valuable time
- No structured follow-up system exists for support escalations

**VoxAssist AI solves all of this with a single, always-on AI voice receptionist.**

---

## 💡 Solution Overview

VoxAssist AI is a fully automated voice-to-CRM pipeline that:

1. **Answers inbound calls** via a Vapi AI voice assistant
2. **Qualifies callers** by collecting name, email, company, and problem statement
3. **Searches a knowledge base** using RAG (Retrieval-Augmented Generation) to answer product questions accurately
4. **Looks up existing customers** to avoid duplicate records
5. **Books consultation appointments** directly into Google Calendar
6. **Creates support tickets** for callers requesting human assistance
7. **Processes end-of-call reports** to extract sentiment, outcomes, and next actions
8. **Logs everything** into an Airtable CRM with a custom dashboard

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CALLER (Phone)                              │
└───────────────────────────┬─────────────────────────────────────────┘
                            │ Inbound Call
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    VAPI AI ASSISTANT                                 │
│   • Speech-to-Text  • LLM Reasoning  • Text-to-Speech              │
│   • Tool Calling (lookup, search, capture, book, handoff)           │
└────────────────┬────────────────────────────────────────────────────┘
                 │ Webhook Calls (Tool Triggers)
                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    n8n CLOUD WORKFLOWS                               │
│                                                                      │
│  ┌─────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │ 01 Lead Capture │  │ 02 RAG Knowledge │  │ 03 Customer      │   │
│  │                 │  │    Search        │  │    Lookup        │   │
│  └────────┬────────┘  └────────┬─────────┘  └────────┬─────────┘   │
│           │                    │                      │              │
│  ┌────────▼────────┐  ┌────────▼─────────┐  ┌────────▼─────────┐   │
│  │ 04 Appointment  │  │ 05 Call Complete │  │ 06 Human Handoff │   │
│  │    Booking      │  │    Processor     │  │                  │   │
│  └────────┬────────┘  └────────┬─────────┘  └────────┬─────────┘   │
│           │                    │                      │              │
│  ┌────────▼──────────────────────────────────────────▼─────────┐   │
│  │              07 Centralized Error Handler                    │   │
│  └──────────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │           08 KB Document Ingestion (Pinecone)                │   │
│  └──────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────-┘
          │              │               │              │
          ▼              ▼               ▼              ▼
    ┌──────────┐  ┌───────────┐  ┌──────────────┐  ┌─────────┐
    │ Airtable │  │ Pinecone  │  │Google Calendar│  │  Groq   │
    │   CRM    │  │Vector DB  │  │  Scheduling  │  │  LLM    │
    └──────────┘  └───────────┘  └──────────────┘  └─────────┘
          │
          ▼
    ┌──────────────────────────────────────────────────────────┐
    │              AIRTABLE DASHBOARD (Interface)              │
    │  Sales | Support | Calls | Appointments | KB | Health   │
    └──────────────────────────────────────────────────────────┘
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎙️ **AI Voice Receptionist** | 24/7 inbound call handling via Vapi voice assistant |
| 🔍 **Customer Lookup** | Deduplication by email or phone before record creation |
| 📚 **RAG Knowledge Search** | Pinecone + OpenAI embeddings for accurate, grounded answers |
| 📋 **Lead Capture** | Duplicate-safe lead qualification saved to Airtable |
| 📅 **Appointment Booking** | Google Calendar integration with conflict detection |
| 🚨 **Human Handoff** | Escalation tickets with duplicate prevention |
| 📊 **End-of-Call Processing** | Sentiment, outcome, priority, and next-action extraction |
| 🧠 **Knowledge Gap Tracking** | Logs unanswered or low-confidence questions for KB improvement |
| 🛡️ **Error Handling** | Centralized n8n error workflow with Airtable error logging |
| 📈 **Airtable Dashboard** | Multi-view interface for sales, support, calls, and system health |

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Voice AI | **Vapi** | Inbound call handling, STT, TTS, tool calling |
| Automation | **n8n Cloud** | Workflow orchestration and webhook processing |
| CRM | **Airtable** | Lead, call, appointment, and ticket storage |
| Vector DB | **Pinecone** | Semantic search index for knowledge base |
| Embeddings | **OpenAI** (`text-embedding-3-small`) | Document and query vectorization |
| LLM | **Groq** (`llama-3.3-70b-versatile`) | Structured reasoning and call analysis |
| Calendar | **Google Calendar** | Appointment scheduling and availability checks |
| Phone | **Twilio / Vapi Numbers** | Inbound phone number routing |
| Code Logic | **JavaScript** (n8n Code nodes) | Data transformation and deduplication logic |

---

## 📂 Workflow List

| # | Workflow Name | Trigger | Description |
|---|---|---|---|
| 01 | **VoxAssist – Voice Lead Capture** | Webhook (Vapi tool: `capture_lead`) | Checks for duplicate leads by email/phone, creates new Airtable Lead record |
| 02 | **VoxAssist – RAG Knowledge Search** | Webhook (Vapi tool: `search_knowledge_base`) | Embeds query, searches Pinecone, returns grounded answer via Groq |
| 03 | **VoxAssist – Customer Lookup** | Webhook (Vapi tool: `lookup_customer`) | Searches Airtable Businesses/Leads by email or phone |
| 04 | **VoxAssist – Appointment Booking** | Webhook (Vapi tool: `book_appointment`) | Checks for duplicate appointments, books slot in Google Calendar, logs to Airtable |
| 05 | **VoxAssist – Call Completion Processor** | Webhook (Vapi end-of-call report) | Extracts sentiment, outcome, summary, priority, next action; updates Voice Calls table |
| 06 | **VoxAssist – Human Handoff** | Webhook (Vapi tool: `human_handoff`) | Creates support ticket in Airtable with duplicate prevention |
| 07 | **VoxAssist – Error Handler** | Called by all other workflows on failure | Logs error details to Airtable Error Logs table |
| 08 | **VoxAssist KB – Document Ingestion** | Manual / Scheduled trigger | Chunks documents, generates embeddings, upserts vectors into Pinecone |

---

## 🗃️ Airtable Tables

| Table | Key Fields | Purpose |
|---|---|---|
| **Businesses** | Name, Email, Phone, Industry, Status | Master list of companies |
| **Leads** | Name, Email, Phone, Company, Problem, Status, Source, Score | Qualified prospects |
| **Voice Calls** | Call ID, Caller Name, Duration, Sentiment, Outcome, Summary, Priority, Next Action | Call history and analytics |
| **Appointments** | Lead, Date/Time, Type, Calendar Event ID, Status | Scheduled consultations |
| **Support Tickets** | Lead, Issue, Priority, Status, Assigned To, Created At | Human handoff escalations |
| **Knowledge Gaps** | Query, Confidence Score, Answer Given, Created At | Unanswered / low-confidence RAG queries |
| **Error Logs** | Workflow Name, Error Message, Timestamp, Input Payload, Status | System health and debugging |

---

## 🔧 Vapi Tools

| Tool Name | HTTP Method | Webhook | Description |
|---|---|---|---|
| `lookup_customer` | POST | `/webhook/lookup-customer` | Returns existing customer record or `not_found` |
| `search_knowledge_base` | POST | `/webhook/rag-search` | Returns RAG-grounded answer from Pinecone |
| `capture_lead` | POST | `/webhook/capture-lead` | Creates or updates lead record in Airtable |
| `book_appointment` | POST | `/webhook/book-appointment` | Books consultation, returns confirmation details |
| `human_handoff` | POST | `/webhook/human-handoff` | Creates support ticket, returns ticket ID |
| `transfer_to_human` *(optional)* | — | Vapi built-in | Live call transfer to a human agent phone number |

---

## 🎬 Demo Flow

```
1. 📞 Caller dials the Vapi phone number
2. 🤖 Assistant greets: "Hi, you've reached SmartLead AI. How can I help you today?"
3. ❓ Caller: "What does SmartLead AI do?"
   → Assistant triggers search_knowledge_base → Pinecone RAG → Grounded answer
4. 📋 Caller provides name, email, company, problem
   → Assistant triggers capture_lead → Airtable Lead created
5. 📅 Caller: "Can I book a consultation?"
   → Assistant triggers book_appointment → Google Calendar → Confirmation
6. 🆘 Caller: "I need to speak to someone"
   → Assistant triggers human_handoff → Support Ticket created in Airtable
7. 📊 Call ends → Vapi sends end-of-call report
   → Call Completion Processor extracts sentiment/outcome → Airtable Voice Calls updated
```

---

## 🚀 Setup Instructions

> **Prerequisites:** n8n Cloud account, Airtable account, Vapi account, Pinecone account, OpenAI API key, Groq API key, Google Calendar access.

### 1. Clone the Repository

```bash
git clone https://github.com/Shivgg1234/VoxAssist-AI-Voice-RAG-CRM-Automation.git
cd VoxAssist-AI-Voice-RAG-CRM-Automation
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
# Open .env and fill in all placeholder values
```

### 3. Import n8n Workflows

1. Open your n8n Cloud instance
2. Go to **Workflows → Import from file**
3. Import each JSON file from the `workflows/` folder in order (01 → 08)
4. For each workflow, activate it and copy the **Production Webhook URL**

### 4. Create Airtable Base

1. Create a new Airtable base named **SmartLead AI CRM**
2. Create all 7 tables as described in [Airtable Schema](docs/airtable-schema.md)
3. Copy your **Base ID** from the Airtable API docs page

### 5. Configure n8n Credentials

In n8n, create credentials for:
- **Airtable Personal Access Token**
- **OpenAI API**
- **Groq API** (HTTP Header Auth)
- **Google Calendar OAuth2**
- **Pinecone** (HTTP Header Auth)

### 6. Upload Knowledge Base to Pinecone

1. Prepare your knowledge base documents (product info, FAQs, pricing, etc.)
2. Trigger the **VoxAssist KB – Document Ingestion** workflow
3. Verify vectors appear in your Pinecone index

### 7. Create Vapi Assistant

1. Log into [Vapi Dashboard](https://dashboard.vapi.ai)
2. Create a new **Phone Assistant**
3. Set the system prompt to describe SmartLead AI's persona
4. Add all tools (`lookup_customer`, `search_knowledge_base`, `capture_lead`, `book_appointment`, `human_handoff`)
5. Set each tool's **Server URL** to the corresponding n8n webhook URL

### 8. Configure End-of-Call Report

1. In Vapi Assistant Settings → **Server URL**, set the URL to your **Workflow 05** webhook
2. This receives the full call transcript and metadata after every call ends

### 9. Assign Phone Number

1. In Vapi, go to **Phone Numbers** → assign a number to your assistant
2. Or use the **Vapi web client** for testing without a real phone number

### 10. Test

1. Call the Vapi number (or use the web client)
2. Run through the [demo flow](#-demo-flow)
3. Check Airtable records for correct data population
4. See [Testing Guide](docs/testing-guide.md) for detailed test cases

---

## 🔐 Environment Variables

| Variable | Description |
|---|---|
| `AIRTABLE_API_KEY` | Airtable Personal Access Token |
| `AIRTABLE_BASE_ID` | Your Airtable base identifier (starts with `app`) |
| `OPENAI_API_KEY` | OpenAI API key for embeddings |
| `GROQ_API_KEY` | Groq API key for LLM reasoning |
| `PINECONE_API_KEY` | Pinecone API key |
| `PINECONE_INDEX` | Pinecone index name (e.g., `smartlead-knowledge`) |
| `PINECONE_NAMESPACE` | Pinecone namespace (e.g., `smartlead`) |
| `VAPI_API_KEY` | Vapi API key |
| `VAPI_ASSISTANT_ID` | Your Vapi assistant ID |
| `GOOGLE_CALENDAR_ID` | Google Calendar ID (usually `primary`) |
| `N8N_BASE_URL` | Your n8n Cloud instance base URL |

---

## 🔒 Security Notes

- ⛔ **Never commit your `.env` file** — it is listed in `.gitignore`
- ⛔ **Never commit n8n credential exports** that contain live API keys
- ✅ Use `.env.example` with placeholder values for public sharing
- ✅ Rotate any API keys that were accidentally exposed in commits or screenshots
- ✅ Blur or crop sensitive data from screenshots before uploading to `screenshots/`
- ✅ See the full [Security Checklist](docs/security-checklist.md) before pushing to GitHub

---

## 🔮 Future Improvements

- [ ] **Multi-language support** — Detect caller language and respond in kind via Vapi
- [ ] **SMS follow-up** — Trigger Twilio SMS after call with booking confirmation
- [ ] **Lead scoring model** — Use call sentiment + engagement signals for automatic scoring
- [ ] **Slack/Teams notifications** — Alert sales team in real-time on new hot leads
- [ ] **Analytics dashboard** — Weekly call volume, conversion rate, and top knowledge gaps
- [ ] **CRM sync** — Bi-directional sync between Airtable and HubSpot or Salesforce
- [ ] **Voice cloning** — Custom branded assistant voice using Vapi's voice options
- [ ] **A/B testing** — Test different assistant personas and measure lead conversion

---

## 📁 Project Structure

```
VoxAssist-AI-Voice-RAG-CRM-Automation/
├── README.md                          ← This file
├── .gitignore                         ← Files excluded from git
├── .env.example                       ← Environment variable template
├── workflows/
│   ├── 01_voice_lead_capture.json     ← n8n: Lead capture workflow
│   ├── 02_rag_knowledge_search.json   ← n8n: RAG search workflow
│   ├── 03_customer_lookup.json        ← n8n: Customer lookup workflow
│   ├── 04_appointment_booking.json    ← n8n: Appointment booking workflow
│   ├── 05_call_completion_processor.json ← n8n: End-of-call processor
│   ├── 06_human_handoff.json          ← n8n: Human handoff workflow
│   ├── 07_error_handler.json          ← n8n: Centralized error handler
│   └── 08_kb_document_ingestion.json  ← n8n: KB ingestion workflow
├── docs/
│   ├── project-summary.md             ← High-level project summary
│   ├── architecture.md                ← Architecture details
│   ├── setup-guide.md                 ← Step-by-step setup
│   ├── airtable-schema.md             ← All table field definitions
│   ├── vapi-tools.md                  ← Vapi tool configurations
│   ├── testing-guide.md               ← Test cases and expected results
│   └── security-checklist.md          ← Pre-publish security steps
├── screenshots/
│   └── .gitkeep                       ← Add blurred screenshots here
└── demo/
    ├── demo-script.md                 ← Sample call script for demos
    └── .gitkeep
```

---

## 👤 Author

**Tanishq Gupta**
- 🐙 GitHub: [@Shivgg1234](https://github.com/Shivgg1234)
- 🚀 Project: AI Automation Internship — VoxAssist AI

---

<div align="center">

*Built with ❤️ using Vapi · n8n · Airtable · Pinecone · OpenAI · Groq*

</div>
