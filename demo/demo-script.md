# Demo Script — VoxAssist AI

> **Purpose:** A structured walkthrough of a complete VoxAssist AI call demonstrating all core features. Use this script when presenting the system to interviewers, clients, or stakeholders.

---

## Setup Before Demo

- [ ] n8n all 8 workflows are **Active**
- [ ] Airtable CRM is **empty or has fresh test data**
- [ ] Pinecone knowledge base is **ingested with SmartLead AI content**
- [ ] Google Calendar is **connected and authorized**
- [ ] Vapi assistant is **active** with all 5 tools configured
- [ ] Vapi web client or phone number is **ready**

---

## Demo Call Script

---

### 🎬 Scene 1 — Opening & RAG Knowledge Search

> *Caller dials the Vapi number or opens the web client*

**Assistant:**
> "Thank you for calling SmartLead AI. I'm your AI assistant. How can I help you today?"

**Caller:**
> "Hi, what exactly does SmartLead AI do?"

> *(Behind the scenes: Vapi calls `search_knowledge_base` tool → n8n WF-02 → OpenAI embeds query → Pinecone retrieves top chunks → Groq generates grounded answer)*

**Assistant:**
> "SmartLead AI is a B2B sales automation platform that helps businesses identify, qualify, and convert leads faster using AI-powered outreach and workflow automation. It integrates with your CRM, automates follow-ups, and gives your sales team real-time insights into lead activity. Would you like to know more about any specific feature?"

**Caller:**
> "What about pricing?"

> *(Triggers another `search_knowledge_base` call)*

**Assistant:**
> "We offer three plans — Starter, Growth, and Enterprise. The Starter plan begins at $99 per month and includes up to 500 leads and core automation features. Would you like to schedule a call to get a custom quote based on your team size?"

---

### 🎬 Scene 2 — Lead Qualification & Capture

**Caller:**
> "Yes, actually I'm interested. I'm Sarah Johnson, from Apex Digital."

**Assistant:**
> "Great to meet you, Sarah! Before I get you set up, could I grab your email address and a quick sense of what you're looking to solve?"

**Caller:**
> "Sure, it's sarah@apexdigital.com. Our main problem is that our sales team is wasting time on manual outreach and we're missing follow-ups."

> *(Behind the scenes: Vapi calls `lookup_customer` → WF-03 checks Airtable → not found)*
> *(Then calls `capture_lead` → WF-01 creates new Lead record in Airtable)*

**Assistant:**
> "Perfect, Sarah. I've got you noted — Sarah Johnson from Apex Digital, looking to automate outreach and improve follow-up rates. Our AI can definitely help with that."

**[DEMO POINT]** → Show Airtable Leads table — new record appears with all fields populated.

---

### 🎬 Scene 3 — Appointment Booking

**Caller:**
> "Can I book a quick consultation to see a demo of the platform?"

**Assistant:**
> "Absolutely! Do you have a preferred date and time? We have availability this week."

**Caller:**
> "How about this Thursday at 2 PM?"

> *(Behind the scenes: Vapi calls `book_appointment` → WF-04 checks for duplicate → checks Google Calendar → creates event → logs to Airtable Appointments)*

**Assistant:**
> "Done! I've booked a 30-minute Discovery Call for Thursday at 2:00 PM. You'll receive a calendar invite at sarah@apexdigital.com. The meeting link is included in the invite. Is there anything else I can help you with?"

**[DEMO POINT]** → Show Google Calendar — event appears with invite details.  
**[DEMO POINT]** → Show Airtable Appointments table — new record with calendar event ID.

---

### 🎬 Scene 4 — Human Handoff Escalation

**Caller:**
> "Actually, I have an urgent billing question that I'd really like a human to help me with."

**Assistant:**
> "Of course, I understand. Let me create a priority support ticket for you right now so our team can reach out to you directly."

> *(Behind the scenes: Vapi calls `human_handoff` → WF-06 checks for existing open tickets → none found → creates Support Ticket in Airtable)*

**Assistant:**
> "I've created support ticket **TKT-0001** for your billing inquiry, marked as Urgent priority. A member of our team will contact you at sarah@apexdigital.com within 2 business hours. Is there anything else I can help you with today?"

**Caller:**
> "No, that's everything. Thank you!"

**Assistant:**
> "It was my pleasure, Sarah. We look forward to speaking with you Thursday and resolving your billing question soon. Have a wonderful day!"

**[DEMO POINT]** → Show Airtable Support Tickets table — new ticket with `Status: Open`, `Priority: Urgent`.

---

### 🎬 Scene 5 — End-of-Call Report Processing

> *Call ends. Vapi automatically sends the end-of-call report to WF-05.*

> *(Behind the scenes: WF-05 webhook fires → Groq LLM analyzes transcript → extracts summary, sentiment, outcome, priority, next action → updates Airtable Voice Calls)*

**[DEMO POINT]** *(Wait 15–30 seconds, then refresh Airtable)*

→ Show Airtable **Voice Calls** table — new record appears with:
- **Summary:** "Sarah Johnson from Apex Digital called to learn about SmartLead AI. She was qualified as a lead, booked a Discovery Call for Thursday at 2 PM, and created an urgent billing support ticket."
- **Sentiment:** Positive
- **Outcome:** Appointment Booked
- **Priority:** High
- **Next Action:** Schedule Demo

---

## Demo Talking Points

| Feature | What to Say |
|---|---|
| **RAG Search** | "The assistant never makes up answers — it retrieves grounded information from a curated knowledge base using OpenAI embeddings and Pinecone semantic search." |
| **Lead Capture** | "Every caller's data is captured consistently and duplicate-free into Airtable, with full audit history." |
| **Appointment Booking** | "No back-and-forth emails — the assistant books directly into Google Calendar with a real meeting link." |
| **Human Handoff** | "When the AI reaches its limits, it gracefully creates a structured support ticket and sets clear expectations with the caller." |
| **Call Analytics** | "Every call is automatically analyzed by an LLM — sentiment, outcome, and next actions are extracted without manual note-taking." |
| **Knowledge Gaps** | "Low-confidence answers are automatically flagged in Airtable so the knowledge base can be continuously improved." |
| **Error Handling** | "Any system failure is caught, logged, and surfaced in the Airtable dashboard so nothing is silently dropped." |

---

## Duplicate Prevention Demo (Optional Add-on)

If time permits, call again with the same email to show duplicate prevention:

1. **Call again as Sarah Johnson** with `sarah@apexdigital.com`
2. Try to capture lead again → System returns `isNew: false`, updates existing record, no duplicate
3. Try to book same day appointment → System returns `isDuplicate: true`, skips creation
4. Try to create another handoff ticket → System returns `isDuplicate: true`, references existing ticket

**Talking point:** *"This ensures clean CRM data even when callers call back or tools are called multiple times in one session."*

---

## Demo Duration

| Segment | Time |
|---|---|
| Setup intro and context | 2 min |
| Scene 1 — RAG search | 2 min |
| Scene 2 — Lead capture | 2 min |
| Scene 3 — Appointment booking | 2 min |
| Scene 4 — Human handoff | 1 min |
| Scene 5 — End-of-call report | 2 min |
| Q&A | 5 min |
| **Total** | **~16 min** |
