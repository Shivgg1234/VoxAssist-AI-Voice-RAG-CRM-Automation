# Architecture — VoxAssist AI

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                             INBOUND CALLER                              │
│                        (Phone / Web Client)                             │
└─────────────────────────────┬───────────────────────────────────────────┘
                              │
                              │  PSTN / WebRTC
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         VAPI PLATFORM                                   │
│                                                                         │
│   ┌────────────────┐    ┌──────────────────┐    ┌───────────────────┐  │
│   │ Speech-to-Text │───▶│  LLM Reasoning   │───▶│ Text-to-Speech    │  │
│   │  (Deepgram)    │    │ (GPT-4 / Claude) │    │  (ElevenLabs)     │  │
│   └────────────────┘    └────────┬─────────┘    └───────────────────┘  │
│                                  │                                      │
│                          Tool Calls                                     │
│                    (JSON function invocations)                          │
└──────────────────────────────────┼──────────────────────────────────────┘
                                   │
                 ┌─────────────────┼─────────────────┐
                 │                 │                  │
        POST /webhook      POST /webhook      POST /webhook
        (tool calls)       (tool calls)   (end-of-call report)
                 │                 │                  │
                 ▼                 ▼                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         n8n CLOUD                                       │
│                   (Workflow Automation Engine)                          │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  WF-01: Voice Lead Capture                                       │  │
│  │  Webhook → Lookup (Airtable) → [Duplicate?] → Create Lead       │  │
│  │  → Respond to Vapi                                               │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  WF-02: RAG Knowledge Search                                     │  │
│  │  Webhook → Embed Query (OpenAI) → Query Pinecone → Top Chunks   │  │
│  │  → Groq LLM (grounded answer) → Respond to Vapi                 │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  WF-03: Customer Lookup                                          │  │
│  │  Webhook → Search Airtable (email/phone) → Return record or     │  │
│  │  not_found → Respond to Vapi                                     │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  WF-04: Appointment Booking                                      │  │
│  │  Webhook → Check existing appointments (Airtable) → Check       │  │
│  │  Google Calendar → Create Event → Log to Airtable               │  │
│  │  → Respond to Vapi                                               │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  WF-05: Call Completion Processor                                │  │
│  │  Webhook (end-of-call) → Groq LLM (extract fields) → Update     │  │
│  │  Voice Calls table → Log Knowledge Gaps → Notify if needed      │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  WF-06: Human Handoff                                            │  │
│  │  Webhook → Check existing tickets (Airtable) → Create Support   │  │
│  │  Ticket → Respond to Vapi with ticket ID                        │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  WF-07: Error Handler                                            │  │
│  │  Called by all other workflows on error → Log to Airtable       │  │
│  │  Error Logs table → (Optional) Send alert                       │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  WF-08: KB Document Ingestion                                    │  │
│  │  Manual/Scheduled → Load docs → Chunk → OpenAI Embed            │  │
│  │  → Upsert to Pinecone → Log completion                          │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────┬───────────────────────┘
                       │                          │
          ┌────────────┼────────────┐             │
          ▼            ▼            ▼             ▼
    ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
    │ Airtable │ │ Pinecone │ │  Google  │ │   Groq   │
    │   CRM    │ │ Vector   │ │ Calendar │ │   LLM    │
    │          │ │   DB     │ │          │ │          │
    └─────┬────┘ └──────────┘ └──────────┘ └──────────┘
          │
          ▼
    ┌──────────────────────────────────────────────────┐
    │          AIRTABLE DASHBOARD (Interface)          │
    │                                                  │
    │  📊 Sales View    → Leads by status & score      │
    │  🎧 Calls View    → All voice call logs          │
    │  📅 Appointments  → Upcoming bookings            │
    │  🎫 Support       → Open tickets & priority      │
    │  🧠 Knowledge     → Knowledge gap tracking       │
    │  ❗ System Health → Error logs & uptime          │
    └──────────────────────────────────────────────────┘
```

---

## Data Flow: RAG Knowledge Search

```
Caller asks a question
        │
        ▼
Vapi calls search_knowledge_base tool
        │
        ▼
n8n Webhook (WF-02) receives { query: "..." }
        │
        ▼
OpenAI text-embedding-3-small generates 1536-dim vector
        │
        ▼
Pinecone query → Top 3 matching chunks returned
        │
        ▼
Groq LLM receives: [System prompt] + [Context chunks] + [User query]
        │
        ▼
Structured JSON response: { answer, confidence, sources }
        │
        ▼
If confidence < 0.6 → Log to Knowledge Gaps table
        │
        ▼
Return answer to Vapi → Assistant speaks response to caller
```

---

## Data Flow: Lead Capture

```
Caller provides: name, email, phone, company, problem
        │
        ▼
Vapi calls capture_lead tool
        │
        ▼
n8n Webhook (WF-01) receives lead data
        │
        ▼
Search Airtable Leads by email AND phone
        │
   ┌────┴────┐
   │         │
exists    not found
   │         │
   ▼         ▼
Update    Create new
existing   Lead record
record
   │         │
   └────┬────┘
        ▼
Return { success, leadId, isNew } to Vapi
```

---

## Data Flow: End-of-Call Processing

```
Call ends
    │
    ▼
Vapi sends end-of-call report (POST to WF-05 webhook)
Payload: { callId, transcript, duration, recordingUrl, metadata }
    │
    ▼
Groq LLM analyzes full transcript
Extracts:
  - summary (2-3 sentences)
  - sentiment (positive/neutral/negative)
  - outcome (lead_captured/appointment_booked/support_ticket/inquiry_only)
  - priority (high/medium/low)
  - nextAction (follow_up_email/schedule_demo/no_action_needed)
  - knowledgeGaps (array of unanswered questions)
    │
    ▼
Update Airtable Voice Calls table with extracted fields
    │
    ▼
For each knowledge gap → Create Airtable Knowledge Gaps record
    │
    ▼
If priority = high → (Optional) Trigger Slack/email alert
```

---

## Component Responsibilities

| Component | Role | Owned By |
|---|---|---|
| **Vapi** | Voice interface, STT, TTS, tool orchestration | Vapi Platform |
| **n8n** | Business logic, API calls, data routing | Self-hosted / n8n Cloud |
| **Airtable** | Persistent CRM data store | Airtable Cloud |
| **Pinecone** | Vector similarity search (RAG) | Pinecone Cloud |
| **OpenAI** | Text embeddings for RAG | OpenAI API |
| **Groq** | Fast LLM inference for analysis | Groq API |
| **Google Calendar** | Appointment scheduling | Google Workspace |

---

## Error Handling Architecture

All n8n workflows include an **Error Trigger** node that calls **WF-07 (Error Handler)**:

```
Any Workflow Node → Error
        │
        ▼
Error Trigger fires
        │
        ▼
HTTP Request → WF-07 webhook
Payload: { workflowName, nodeName, errorMessage, timestamp, inputData }
        │
        ▼
WF-07 creates Airtable Error Log record
        │
        ▼
Return safe fallback response to Vapi (if applicable)
```

---

*See [setup-guide.md](setup-guide.md) for deployment steps and [airtable-schema.md](airtable-schema.md) for the full data model.*
