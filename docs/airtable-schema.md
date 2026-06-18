# Airtable Schema — VoxAssist AI CRM

## Base Name: `SmartLead AI CRM`

---

## Table 1: Businesses

> Master list of companies that have interacted with SmartLead AI.

| Field Name | Field Type | Options / Notes |
|---|---|---|
| **Name** | Single line text | Primary field — company name |
| **Email** | Email | Primary contact email |
| **Phone** | Phone number | Primary contact phone |
| **Industry** | Single select | `SaaS`, `E-commerce`, `Agency`, `Consulting`, `Finance`, `Healthcare`, `Other` |
| **Website** | URL | Company website |
| **Status** | Single select | `Active`, `Prospect`, `Churned`, `Partner` |
| **Account Owner** | Single line text | Assigned sales rep name |
| **Notes** | Long text | General notes |
| **Created At** | Created time | Auto-set on record creation |
| **Last Modified** | Last modified time | Auto-updated |

---

## Table 2: Leads

> Qualified prospects captured through voice calls or other channels.

| Field Name | Field Type | Options / Notes |
|---|---|---|
| **Name** | Single line text | Primary field — full name |
| **Email** | Email | Used for deduplication |
| **Phone** | Phone number | Used for deduplication |
| **Company** | Single line text | Company or organization name |
| **Business** | Link to Businesses | Linked record if company exists |
| **Problem Statement** | Long text | What the caller described as their problem |
| **Status** | Single select | `New`, `Contacted`, `Qualified`, `Proposal Sent`, `Won`, `Lost` |
| **Source** | Single select | `Voice Call`, `Web Form`, `Referral`, `Other` |
| **Lead Score** | Number | 1–10, set manually or via automation |
| **Priority** | Single select | `High`, `Medium`, `Low` |
| **Next Action** | Single select | `Follow Up Email`, `Schedule Demo`, `Send Proposal`, `No Action` |
| **Assigned To** | Single line text | Sales rep assigned |
| **Voice Calls** | Link to Voice Calls | Related call records |
| **Appointments** | Link to Appointments | Booked consultations |
| **Support Tickets** | Link to Support Tickets | Escalation tickets |
| **Notes** | Long text | Additional context |
| **Created At** | Created time | Auto-set |
| **Last Modified** | Last modified time | Auto-updated |

---

## Table 3: Voice Calls

> Log of every inbound AI voice call.

| Field Name | Field Type | Options / Notes |
|---|---|---|
| **Call ID** | Single line text | Primary field — Vapi call ID |
| **Lead** | Link to Leads | Linked lead (if captured) |
| **Caller Name** | Single line text | Extracted from call |
| **Caller Phone** | Phone number | Caller's phone number |
| **Duration (seconds)** | Number | Call duration in seconds |
| **Sentiment** | Single select | `Positive`, `Neutral`, `Negative` |
| **Outcome** | Single select | `Lead Captured`, `Appointment Booked`, `Support Ticket`, `Inquiry Only`, `No Action` |
| **Summary** | Long text | 2–3 sentence call summary from LLM |
| **Priority** | Single select | `High`, `Medium`, `Low` |
| **Next Action** | Single select | `Follow Up Email`, `Schedule Demo`, `No Action Needed`, `Escalate` |
| **Transcript** | Long text | Full call transcript |
| **Recording URL** | URL | Vapi call recording link |
| **Knowledge Gaps** | Link to Knowledge Gaps | Questions the assistant couldn't answer |
| **Call Date** | Date | Date of the call |
| **Created At** | Created time | Auto-set |

---

## Table 4: Appointments

> Consultation slots booked via the AI assistant.

| Field Name | Field Type | Options / Notes |
|---|---|---|
| **Title** | Single line text | Primary field — e.g., "Consultation with John Smith" |
| **Lead** | Link to Leads | Linked lead |
| **Date & Time** | Date | Appointment date and time (with time enabled) |
| **Duration (minutes)** | Number | Default: 30 |
| **Type** | Single select | `Discovery Call`, `Product Demo`, `Technical Review`, `Follow Up` |
| **Calendar Event ID** | Single line text | Google Calendar event ID (for deduplication) |
| **Status** | Single select | `Scheduled`, `Completed`, `Cancelled`, `No Show` |
| **Meeting Link** | URL | Google Meet / Zoom link |
| **Notes** | Long text | Pre-call context |
| **Created At** | Created time | Auto-set |

---

## Table 5: Support Tickets

> Human handoff escalation requests.

| Field Name | Field Type | Options / Notes |
|---|---|---|
| **Ticket ID** | Formula | Primary field — e.g., `TKT-0001` (autonumber formatted) |
| **Ticket Number** | Autonumber | Auto-incrementing number |
| **Lead** | Link to Leads | Linked lead |
| **Issue Description** | Long text | Caller's described problem |
| **Priority** | Single select | `Urgent`, `High`, `Medium`, `Low` |
| **Status** | Single select | `Open`, `In Progress`, `Resolved`, `Closed` |
| **Assigned To** | Single line text | Support agent name |
| **Resolution Notes** | Long text | How the issue was resolved |
| **Call** | Link to Voice Calls | Related call |
| **Created At** | Created time | Auto-set |
| **Resolved At** | Date | When the ticket was closed |

---

## Table 6: Knowledge Gaps

> Tracks questions the assistant couldn't confidently answer — used to improve the knowledge base.

| Field Name | Field Type | Options / Notes |
|---|---|---|
| **Query** | Single line text | Primary field — the question asked |
| **Answer Given** | Long text | What the assistant said (if anything) |
| **Confidence Score** | Number | 0.0–1.0 (from RAG response metadata) |
| **Call** | Link to Voice Calls | Which call it came from |
| **Status** | Single select | `Open`, `Content Added`, `Resolved`, `Wont Fix` |
| **KB Article Needed** | Single line text | Suggested KB article topic |
| **Assigned To** | Single line text | Who will write the KB content |
| **Created At** | Created time | Auto-set |

---

## Table 7: Error Logs

> Centralized error tracking for all n8n workflows.

| Field Name | Field Type | Options / Notes |
|---|---|---|
| **Error ID** | Autonumber | Primary field |
| **Workflow Name** | Single line text | Which workflow errored |
| **Node Name** | Single line text | Which n8n node failed |
| **Error Message** | Long text | Full error message or stack trace |
| **Input Payload** | Long text | JSON of the data that caused the error |
| **Status** | Single select | `New`, `Investigating`, `Resolved`, `Ignored` |
| **Resolution** | Long text | How the error was fixed |
| **Timestamp** | Date | When the error occurred |
| **Created At** | Created time | Auto-set |

---

## Airtable Dashboard Views (Interface)

Configure the following views in the Airtable Interface Builder:

| View Name | Table(s) | Purpose |
|---|---|---|
| **Sales Pipeline** | Leads | Kanban by Status — track leads through the funnel |
| **Hot Leads** | Leads | Filtered: Priority = High, Status ≠ Won/Lost |
| **All Calls** | Voice Calls | Gallery/Grid — full call log with sentiment |
| **Today's Appointments** | Appointments | Filtered: Date = Today |
| **Open Tickets** | Support Tickets | Filtered: Status = Open or In Progress |
| **Knowledge Gaps Inbox** | Knowledge Gaps | Filtered: Status = Open |
| **System Health** | Error Logs | Filtered: Status = New — monitor live errors |

---

## Linking Rules

```
Businesses ←──(1:many)──→ Leads
Leads      ←──(1:many)──→ Voice Calls
Leads      ←──(1:many)──→ Appointments
Leads      ←──(1:many)──→ Support Tickets
Voice Calls ←──(1:many)──→ Knowledge Gaps
```
