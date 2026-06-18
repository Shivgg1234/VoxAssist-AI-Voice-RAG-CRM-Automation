# Setup Guide — VoxAssist AI

## Prerequisites

Before starting, make sure you have active accounts and API access for:

| Service | Purpose | Link |
|---|---|---|
| **n8n Cloud** | Workflow automation | [n8n.io](https://n8n.io) |
| **Airtable** | CRM database | [airtable.com](https://airtable.com) |
| **Vapi** | Voice AI assistant | [vapi.ai](https://vapi.ai) |
| **Pinecone** | Vector database (RAG) | [pinecone.io](https://pinecone.io) |
| **OpenAI** | Embeddings API | [platform.openai.com](https://platform.openai.com) |
| **Groq** | LLM inference | [console.groq.com](https://console.groq.com) |
| **Google Cloud** | Calendar API OAuth | [console.cloud.google.com](https://console.cloud.google.com) |
| **Twilio** *(optional)* | Phone number | [twilio.com](https://twilio.com) |

---

## Step 1: Clone the Repository

```bash
git clone https://github.com/Shivgg1234/VoxAssist-AI-Voice-RAG-CRM-Automation.git
cd VoxAssist-AI-Voice-RAG-CRM-Automation
cp .env.example .env
```

Open `.env` and fill in all placeholder values with your real credentials.

---

## Step 2: Create Airtable Base

1. Log into [Airtable](https://airtable.com) and click **+ Add a base → Start from scratch**
2. Name the base: **SmartLead AI CRM**
3. Create the following 7 tables with fields as defined in [airtable-schema.md](airtable-schema.md):
   - Businesses
   - Leads
   - Voice Calls
   - Appointments
   - Support Tickets
   - Knowledge Gaps
   - Error Logs

4. **Get your Base ID:**
   - Go to [airtable.com/api](https://airtable.com/api)
   - Click your base → the URL contains your Base ID (format: `appXXXXXXXXXXXXXX`)

5. **Get your API Key (Personal Access Token):**
   - Go to [airtable.com/create/tokens](https://airtable.com/create/tokens)
   - Create a token with `data.records:read`, `data.records:write`, `schema.bases:read` scopes
   - Select your SmartLead AI CRM base

---

## Step 3: Create Pinecone Index

1. Log into [Pinecone](https://pinecone.io) and go to **Indexes → Create Index**
2. Configure:
   - **Index Name:** `smartlead-knowledge`
   - **Dimensions:** `1536` (matches OpenAI `text-embedding-3-small`)
   - **Metric:** `cosine`
   - **Cloud / Region:** Choose nearest to your users
3. Copy your **API Key** from the Pinecone console

---

## Step 4: Configure Google Calendar OAuth

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project or select an existing one
3. Enable the **Google Calendar API**
4. Go to **APIs & Services → Credentials → Create Credentials → OAuth 2.0 Client IDs**
5. Set application type to **Web application**
6. Add `https://YOUR_N8N_DOMAIN.com/rest/oauth2-credential/callback` as an authorized redirect URI
7. Download the client credentials JSON — you will use these in n8n

---

## Step 5: Import n8n Workflows

1. Log into your **n8n Cloud** instance
2. For each file in the `workflows/` folder, do the following:
   - Go to **Workflows → New → Import from file**
   - Upload the JSON file
   - Click **Save**

> **Import order matters** — import in this sequence so error handler is ready first:
> 1. `07_error_handler.json`
> 2. `01_voice_lead_capture.json`
> 3. `02_rag_knowledge_search.json`
> 4. `03_customer_lookup.json`
> 5. `04_appointment_booking.json`
> 6. `05_call_completion_processor.json`
> 7. `06_human_handoff.json`
> 8. `08_kb_document_ingestion.json`

---

## Step 6: Configure n8n Credentials

In n8n, go to **Credentials → New** and create the following:

### Airtable
- Type: **Airtable Personal Access Token**
- Token: `your AIRTABLE_API_KEY`

### OpenAI
- Type: **OpenAI API**
- API Key: `your OPENAI_API_KEY`

### Groq
- Type: **HTTP Header Auth**
- Name: `Authorization`
- Value: `Bearer your GROQ_API_KEY`

### Pinecone
- Type: **HTTP Header Auth**
- Name: `Api-Key`
- Value: `your PINECONE_API_KEY`

### Google Calendar
- Type: **Google Calendar OAuth2**
- Paste your OAuth Client ID and Secret from Step 4
- Click **Connect** and authorize access

---

## Step 7: Update Workflow Settings

For each imported workflow:

1. Open the workflow in n8n
2. Click the **Webhook** node and copy the **Production Webhook URL**
3. In each HTTP Request node, update:
   - The Airtable Base ID to `your AIRTABLE_BASE_ID`
   - The Pinecone Index URL to `https://YOUR_INDEX-YOUR_PROJECT.svc.REGION.pinecone.io`
4. Assign the correct credentials to each node
5. Click **Activate** (toggle in top-right corner) — this enables the Production webhook

---

## Step 8: Upload Knowledge Base to Pinecone

1. Prepare your knowledge base content as text files or documents. Include:
   - Product overview
   - Pricing and plans
   - Feature descriptions
   - FAQs
   - Integration guides
   - Competitor comparisons

2. Open the **VoxAssist KB – Document Ingestion** workflow in n8n
3. In the first node, configure the document source (manual input, Google Drive, or file path)
4. Click **Test workflow** to run ingestion
5. Verify vectors in your Pinecone console under the `smartlead-knowledge` index

---

## Step 9: Create Vapi Assistant

1. Log into [Vapi Dashboard](https://dashboard.vapi.ai)
2. Click **Assistants → Create Assistant**
3. Configure:
   - **Name:** `SmartLead AI Receptionist`
   - **Model:** GPT-4o or Claude 3.5 Sonnet (recommended)
   - **Voice:** Choose a professional voice (e.g., ElevenLabs Rachel)

4. **System Prompt** — paste something like:
```
You are an AI receptionist for SmartLead AI, a B2B sales automation platform. 
Your job is to greet callers warmly, answer their questions using the knowledge base, 
qualify them as leads, book consultations, and escalate complex issues to the human team.

Always be professional, concise, and helpful. Use tools to look up information — 
never make up facts about the product or pricing.

When a caller provides their contact information, use the lookup_customer tool first 
to check if they're already in the system before capturing a new lead.
```

---

## Step 10: Add Tools to Vapi Assistant

For each tool, go to your assistant → **Tools → Add Tool → Custom Tool**:

| Tool | Server URL |
|---|---|
| `lookup_customer` | `https://YOUR_N8N_DOMAIN.com/webhook/lookup-customer` |
| `search_knowledge_base` | `https://YOUR_N8N_DOMAIN.com/webhook/rag-search` |
| `capture_lead` | `https://YOUR_N8N_DOMAIN.com/webhook/capture-lead` |
| `book_appointment` | `https://YOUR_N8N_DOMAIN.com/webhook/book-appointment` |
| `human_handoff` | `https://YOUR_N8N_DOMAIN.com/webhook/human-handoff` |

Copy the tool JSON configurations from [vapi-tools.md](vapi-tools.md) for each tool.

---

## Step 11: Configure End-of-Call Report URL

1. In your Vapi assistant settings, find **Server URL** (not tool-level, but assistant-level)
2. Set it to your **Workflow 05** production webhook URL:
   ```
   https://YOUR_N8N_DOMAIN.com/webhook/call-completion
   ```
3. This URL receives the full call transcript, metadata, and recording URL after every call

---

## Step 12: Assign a Phone Number

**Option A — Vapi Phone Number:**
1. Go to Vapi → **Phone Numbers → Buy a number**
2. Assign it to your assistant

**Option B — Twilio number:**
1. Buy a number in Twilio
2. In Vapi, import the Twilio number and assign your assistant

**Option C — Web testing (no phone):**
1. In the Vapi dashboard, click the **phone icon** next to your assistant
2. This opens a browser-based test client — no real phone needed

---

## Step 13: Test the Full Flow

See [testing-guide.md](testing-guide.md) for detailed test cases.

**Quick smoke test:**
1. Call your Vapi number (or use web client)
2. Ask: *"What does SmartLead AI do?"* — should trigger RAG search
3. Give name, email, company, and problem — should capture lead in Airtable
4. Say: *"Can I book a consultation for tomorrow at 2pm?"* — should create calendar event
5. Say: *"I need to speak to a human"* — should create support ticket
6. End the call — check Airtable Voice Calls table for the call record

---

## Troubleshooting

| Issue | Likely Cause | Fix |
|---|---|---|
| Webhook not triggering | Workflow not activated | Toggle "Active" in n8n workflow |
| Airtable 403 error | Wrong API key or scope | Regenerate PAT with correct scopes |
| Pinecone empty results | Namespace mismatch | Verify `PINECONE_NAMESPACE` matches ingestion |
| Vapi tool not calling | Wrong tool JSON format | Re-check parameter schema in tool config |
| Calendar booking fails | OAuth token expired | Re-authorize Google credentials in n8n |
| End-of-call not firing | Wrong server URL in Vapi | Set assistant-level server URL, not tool URL |
