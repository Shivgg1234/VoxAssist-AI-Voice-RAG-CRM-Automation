# Vapi Tools — VoxAssist AI

## Overview

VoxAssist AI uses **5 custom tools** configured in the Vapi assistant. Each tool corresponds to an n8n webhook workflow. When the assistant decides to call a tool, Vapi sends a POST request to the configured webhook URL with the tool arguments extracted from the conversation.

---

## Tool 1: `lookup_customer`

**Purpose:** Checks if the caller is an existing customer or lead before creating a new record.

**When the assistant calls this tool:**
- At the start of the call, when the caller provides their email or phone number
- Before calling `capture_lead`, to avoid duplicates

**Vapi Tool Configuration:**

```json
{
  "name": "lookup_customer",
  "description": "Look up an existing customer or lead by email or phone number. Call this before capturing a new lead to check for duplicates.",
  "parameters": {
    "type": "object",
    "properties": {
      "email": {
        "type": "string",
        "description": "The caller's email address"
      },
      "phone": {
        "type": "string",
        "description": "The caller's phone number"
      }
    },
    "required": []
  },
  "server": {
    "url": "YOUR_N8N_BASE_URL/webhook/lookup-customer"
  }
}
```

**Expected Response:**

```json
{
  "found": true,
  "type": "lead",
  "leadId": "recXXXXXXXXXXXXXX",
  "name": "John Smith",
  "company": "Acme Corp",
  "status": "New"
}
```

or

```json
{
  "found": false,
  "message": "No existing record found. Ready to capture as new lead."
}
```

---

## Tool 2: `search_knowledge_base`

**Purpose:** Searches the Pinecone vector database using semantic similarity to answer caller questions about SmartLead AI's products, features, and pricing.

**When the assistant calls this tool:**
- When the caller asks a factual question about the product, pricing, integrations, features, or company policies
- Anytime the assistant needs grounded information to avoid hallucinating

**Vapi Tool Configuration:**

```json
{
  "name": "search_knowledge_base",
  "description": "Search the SmartLead AI knowledge base for accurate answers about our products, features, pricing, and policies. Use this for any factual question.",
  "parameters": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "The question or topic to search for in the knowledge base"
      }
    },
    "required": ["query"]
  },
  "server": {
    "url": "YOUR_N8N_BASE_URL/webhook/rag-search"
  }
}
```

**Expected Response:**

```json
{
  "answer": "SmartLead AI is a B2B sales automation platform that helps teams identify, qualify, and convert leads using AI-powered outreach...",
  "confidence": 0.87,
  "sources": ["product-overview.pdf", "pricing-faq.md"],
  "knowledgeGap": false
}
```

---

## Tool 3: `capture_lead`

**Purpose:** Creates a new lead record in Airtable after collecting qualification data from the caller. Includes duplicate prevention logic.

**When the assistant calls this tool:**
- After the caller has provided their name, email, company name, and a description of their problem or need
- Only after confirming the caller is not already in the system (via `lookup_customer`)

**Vapi Tool Configuration:**

```json
{
  "name": "capture_lead",
  "description": "Capture a new qualified lead in the CRM. Call this after collecting the caller's name, email, company, and problem statement.",
  "parameters": {
    "type": "object",
    "properties": {
      "name": {
        "type": "string",
        "description": "The caller's full name"
      },
      "email": {
        "type": "string",
        "description": "The caller's email address"
      },
      "phone": {
        "type": "string",
        "description": "The caller's phone number"
      },
      "company": {
        "type": "string",
        "description": "The caller's company or organization name"
      },
      "problem": {
        "type": "string",
        "description": "A description of the caller's problem, challenge, or what they are looking for"
      }
    },
    "required": ["name", "email", "company", "problem"]
  },
  "server": {
    "url": "YOUR_N8N_BASE_URL/webhook/capture-lead"
  }
}
```

**Expected Response:**

```json
{
  "success": true,
  "leadId": "recXXXXXXXXXXXXXX",
  "isNew": true,
  "message": "Lead captured successfully."
}
```

---

## Tool 4: `book_appointment`

**Purpose:** Books a consultation appointment in Google Calendar and logs it to Airtable. Prevents duplicate bookings for the same lead on the same day.

**When the assistant calls this tool:**
- When the caller explicitly requests to book a consultation, demo, or meeting
- After lead data has been captured (requires a valid lead email)

**Vapi Tool Configuration:**

```json
{
  "name": "book_appointment",
  "description": "Book a consultation appointment for the caller. Use this when the caller wants to schedule a meeting, demo, or discovery call.",
  "parameters": {
    "type": "object",
    "properties": {
      "name": {
        "type": "string",
        "description": "The caller's full name"
      },
      "email": {
        "type": "string",
        "description": "The caller's email address for the calendar invite"
      },
      "preferredDate": {
        "type": "string",
        "description": "The caller's preferred appointment date in ISO 8601 format (YYYY-MM-DD)"
      },
      "preferredTime": {
        "type": "string",
        "description": "The caller's preferred appointment time (e.g., '10:00 AM', '2:30 PM')"
      },
      "appointmentType": {
        "type": "string",
        "description": "Type of appointment: 'Discovery Call', 'Product Demo', 'Technical Review', or 'Follow Up'"
      },
      "notes": {
        "type": "string",
        "description": "Any additional context or notes for the meeting"
      }
    },
    "required": ["name", "email", "preferredDate", "preferredTime"]
  },
  "server": {
    "url": "YOUR_N8N_BASE_URL/webhook/book-appointment"
  }
}
```

**Expected Response:**

```json
{
  "success": true,
  "appointmentId": "recXXXXXXXXXXXXXX",
  "eventId": "google_calendar_event_id",
  "confirmedDate": "2025-02-10",
  "confirmedTime": "10:00 AM",
  "meetingLink": "https://meet.google.com/xxx-xxxx-xxx",
  "message": "Appointment booked successfully for February 10th at 10:00 AM."
}
```

---

## Tool 5: `human_handoff`

**Purpose:** Creates a support ticket in Airtable when the caller requests to speak to a human or has a complex issue that the AI cannot resolve. Includes duplicate ticket prevention.

**When the assistant calls this tool:**
- When the caller explicitly asks to speak to a human agent or supervisor
- When the issue is too complex, sensitive, or urgent for AI handling
- When the RAG confidence is consistently low and the caller is frustrated

**Vapi Tool Configuration:**

```json
{
  "name": "human_handoff",
  "description": "Create a support ticket and escalate to a human agent. Use this when the caller requests a human, or when the issue is too complex for the AI to handle.",
  "parameters": {
    "type": "object",
    "properties": {
      "callerName": {
        "type": "string",
        "description": "The caller's full name"
      },
      "callerEmail": {
        "type": "string",
        "description": "The caller's email address"
      },
      "issue": {
        "type": "string",
        "description": "A description of the caller's issue or reason for requesting human support"
      },
      "priority": {
        "type": "string",
        "description": "Urgency level: 'Urgent', 'High', 'Medium', or 'Low'"
      }
    },
    "required": ["callerName", "issue", "priority"]
  },
  "server": {
    "url": "YOUR_N8N_BASE_URL/webhook/human-handoff"
  }
}
```

**Expected Response:**

```json
{
  "success": true,
  "ticketId": "TKT-0042",
  "airtableRecordId": "recXXXXXXXXXXXXXX",
  "message": "Support ticket TKT-0042 created. A team member will contact you within 2 business hours.",
  "isDuplicate": false
}
```

---

## Tool 6: `transfer_to_human` *(Optional — Vapi Built-in)*

**Purpose:** Live call transfer to a human agent's phone number. This is a Vapi platform built-in feature, not a custom webhook tool.

**When to use:**
- Only if you have a real human agent available to take live calls
- Use `human_handoff` (ticket creation) instead if no live agents are on duty

**Vapi Configuration:**
- Go to Vapi Assistant → **Tools** → Add **Transfer Call** tool
- Set the destination phone number to `YOUR_PHONE_NUMBER_HERE`
- The assistant will announce the transfer and connect the call

---

## Tool Response Handling

All tools should return responses in a format the assistant can speak naturally. Vapi passes the tool response back to the LLM, which then formulates the verbal response to the caller.

**Best practices for tool responses:**
- Always include a human-readable `message` field
- Keep error messages caller-friendly (not technical)
- Return `success: false` with a `message` on errors — never crash silently

**Example error response:**

```json
{
  "success": false,
  "message": "I wasn't able to book that appointment right now. Let me create a support ticket so our team can follow up with you shortly.",
  "error": "calendar_unavailable"
}
```
