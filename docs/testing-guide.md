# Testing Guide — VoxAssist AI

## Overview

This guide documents all test cases for the VoxAssist AI system. Run these tests after completing the setup in [setup-guide.md](setup-guide.md) to verify correct behavior end-to-end.

**Test Environment:** Use the Vapi web client (no phone required) or call your assigned Vapi number.

---

## Test Case 1: Customer Lookup — Existing Record Found

**Workflow:** WF-03 – Customer Lookup  
**Tool:** `lookup_customer`

| Field | Value |
|---|---|
| **Precondition** | A lead record exists in Airtable with email `test@example.com` |
| **Input** | `{ "email": "test@example.com" }` |
| **Expected HTTP Status** | `200 OK` |
| **Expected Response** | `{ "found": true, "type": "lead", "name": "...", "company": "..." }` |
| **Airtable Change** | None — read-only lookup |
| **Assistant Behavior** | Should greet caller by name and mention their company |

**Pass Criteria:** `found: true` returned with correct name and company.

---

## Test Case 2: Customer Lookup — No Record Found

**Workflow:** WF-03 – Customer Lookup  
**Tool:** `lookup_customer`

| Field | Value |
|---|---|
| **Precondition** | No record with email `newperson@test.com` exists |
| **Input** | `{ "email": "newperson@test.com" }` |
| **Expected HTTP Status** | `200 OK` |
| **Expected Response** | `{ "found": false, "message": "No existing record found." }` |
| **Airtable Change** | None |
| **Assistant Behavior** | Proceeds to collect lead qualification data |

**Pass Criteria:** `found: false` returned cleanly without an error.

---

## Test Case 3: RAG Knowledge Search — Answer Found

**Workflow:** WF-02 – RAG Knowledge Search  
**Tool:** `search_knowledge_base`

| Field | Value |
|---|---|
| **Precondition** | Knowledge base has been ingested into Pinecone (WF-08 run) |
| **Input** | `{ "query": "What does SmartLead AI do?" }` |
| **Expected HTTP Status** | `200 OK` |
| **Expected Response** | `{ "answer": "...", "confidence": > 0.6, "knowledgeGap": false }` |
| **Airtable Change** | None (high confidence = no Knowledge Gap record) |
| **Assistant Behavior** | Speaks the grounded answer to the caller |

**Pass Criteria:** `answer` is non-empty, `confidence` ≥ 0.6, no Knowledge Gap created.

---

## Test Case 4: RAG Knowledge Search — Low Confidence (Knowledge Gap)

**Workflow:** WF-02 – RAG Knowledge Search  
**Tool:** `search_knowledge_base`

| Field | Value |
|---|---|
| **Precondition** | Query topic is NOT in the knowledge base |
| **Input** | `{ "query": "Do you integrate with SAP Business One?" }` |
| **Expected HTTP Status** | `200 OK` |
| **Expected Response** | `{ "answer": "I don't have specific information on that...", "confidence": < 0.6, "knowledgeGap": true }` |
| **Airtable Change** | New record in **Knowledge Gaps** table |
| **Assistant Behavior** | Gives an honest, non-hallucinated answer and offers to follow up |

**Pass Criteria:** Knowledge Gap record created in Airtable with the query text.

---

## Test Case 5: Lead Capture — New Lead Created

**Workflow:** WF-01 – Voice Lead Capture  
**Tool:** `capture_lead`

| Field | Value |
|---|---|
| **Precondition** | No existing lead with email `newlead@company.com` |
| **Input** | `{ "name": "Jane Doe", "email": "newlead@company.com", "phone": "+1234567890", "company": "Test Corp", "problem": "We need a better lead gen system" }` |
| **Expected HTTP Status** | `200 OK` |
| **Expected Response** | `{ "success": true, "isNew": true, "leadId": "rec..." }` |
| **Airtable Change** | New record in **Leads** table |
| **Assistant Behavior** | Confirms lead captured and thanks the caller |

**Pass Criteria:** New Leads record visible in Airtable with all fields populated.

---

## Test Case 6: Lead Capture — Duplicate Prevention

**Workflow:** WF-01 – Voice Lead Capture  
**Tool:** `capture_lead`

| Field | Value |
|---|---|
| **Precondition** | Lead with `email: newlead@company.com` already exists (from Test 5) |
| **Input** | `{ "name": "Jane Doe", "email": "newlead@company.com", "company": "Test Corp", "problem": "Follow-up question" }` |
| **Expected HTTP Status** | `200 OK` |
| **Expected Response** | `{ "success": true, "isNew": false, "leadId": "rec..." }` |
| **Airtable Change** | Existing record **updated**, no new record created |
| **Assistant Behavior** | Proceeds normally without creating a duplicate |

**Pass Criteria:** Only ONE record exists in Airtable for this email; `isNew: false` in response.

---

## Test Case 7: Appointment Booking — New Booking

**Workflow:** WF-04 – Appointment Booking  
**Tool:** `book_appointment`

| Field | Value |
|---|---|
| **Precondition** | Google Calendar is connected; no existing appointment for this lead today |
| **Input** | `{ "name": "Jane Doe", "email": "newlead@company.com", "preferredDate": "2025-03-15", "preferredTime": "10:00 AM", "appointmentType": "Discovery Call" }` |
| **Expected HTTP Status** | `200 OK` |
| **Expected Response** | `{ "success": true, "confirmedDate": "2025-03-15", "confirmedTime": "10:00 AM", "meetingLink": "https://meet.google.com/..." }` |
| **Airtable Change** | New record in **Appointments** table |
| **Calendar Change** | New event in Google Calendar |

**Pass Criteria:** Appointment visible in both Airtable and Google Calendar.

---

## Test Case 8: Appointment Booking — Duplicate Prevention

**Workflow:** WF-04 – Appointment Booking  
**Tool:** `book_appointment`

| Field | Value |
|---|---|
| **Precondition** | Appointment already exists for `newlead@company.com` on `2025-03-15` |
| **Input** | Same as Test 7 |
| **Expected HTTP Status** | `200 OK` |
| **Expected Response** | `{ "success": false, "isDuplicate": true, "message": "You already have an appointment on this date..." }` |
| **Airtable Change** | No new record created |
| **Calendar Change** | No new event created |

**Pass Criteria:** `isDuplicate: true` returned; only one Airtable Appointment record for this date/email.

---

## Test Case 9: Human Handoff — Support Ticket Created

**Workflow:** WF-06 – Human Handoff  
**Tool:** `human_handoff`

| Field | Value |
|---|---|
| **Precondition** | No existing open ticket for this caller |
| **Input** | `{ "callerName": "Jane Doe", "callerEmail": "newlead@company.com", "issue": "Billing dispute — was charged twice", "priority": "Urgent" }` |
| **Expected HTTP Status** | `200 OK` |
| **Expected Response** | `{ "success": true, "ticketId": "TKT-XXXX", "isDuplicate": false }` |
| **Airtable Change** | New record in **Support Tickets** table |
| **Assistant Behavior** | Reads out the ticket ID and estimated response time |

**Pass Criteria:** New Support Tickets record with correct fields and `Status: Open`.

---

## Test Case 10: Human Handoff — Duplicate Ticket Prevention

**Workflow:** WF-06 – Human Handoff  
**Tool:** `human_handoff`

| Field | Value |
|---|---|
| **Precondition** | Open ticket already exists for `newlead@company.com` |
| **Input** | Same as Test 9 |
| **Expected HTTP Status** | `200 OK` |
| **Expected Response** | `{ "success": true, "ticketId": "TKT-XXXX", "isDuplicate": true, "message": "You already have an open ticket TKT-XXXX..." }` |
| **Airtable Change** | No new record created |

**Pass Criteria:** `isDuplicate: true`; only one open ticket for this email exists.

---

## Test Case 11: End-of-Call Report Processing

**Workflow:** WF-05 – Call Completion Processor  
**Trigger:** Vapi end-of-call report webhook

| Field | Value |
|---|---|
| **Precondition** | A full call has completed via Vapi |
| **Trigger** | Vapi automatically sends POST to WF-05 server URL |
| **Expected Fields Extracted** | `summary`, `sentiment`, `outcome`, `priority`, `nextAction` |
| **Airtable Change** | New or updated record in **Voice Calls** table |

**How to verify:**
1. Make a test call through Vapi (web client or phone)
2. End the call
3. Wait 10–30 seconds for Vapi to send the report
4. Check the **Voice Calls** table in Airtable — a new record should appear with all extracted fields

**Pass Criteria:** Voice Calls record has `Sentiment`, `Outcome`, `Summary`, and `Priority` populated.

---

## Test Case 12: Error Handler — Error Log Created

**Workflow:** WF-07 – Error Handler

| Field | Value |
|---|---|
| **Precondition** | Deliberately misconfigure one workflow (e.g., wrong Airtable Base ID) |
| **Trigger** | Run the broken workflow |
| **Expected Airtable Change** | New record in **Error Logs** table with `workflowName`, `errorMessage`, `timestamp` |

**How to trigger:**
1. Temporarily set an invalid Base ID in WF-01
2. Send a test webhook to WF-01
3. Check the Error Logs table in Airtable

**Pass Criteria:** Error Log record created with correct workflow name and error message.

---

## Full End-to-End Test

Run this sequence in a single call to verify the complete flow:

```
1. Call → Lookup customer (not found)
2. Ask "What does SmartLead AI do?" → RAG answer returned
3. Provide name, email, company, problem → Lead captured (isNew: true)
4. Request appointment → Booking confirmed in calendar
5. Request human support → Ticket created (TKT-XXXX)
6. End call → Wait 30 seconds → Check Voice Calls table
```

**Expected final Airtable state:**
- 1 new Lead record
- 1 new Appointment record  
- 1 new Support Ticket record
- 1 new Voice Call record (with sentiment, summary, outcome)
- Google Calendar event created

---

## Test Checklist

```
[ ] TC-01: Customer lookup — found
[ ] TC-02: Customer lookup — not found
[ ] TC-03: RAG search — high confidence answer
[ ] TC-04: RAG search — low confidence (knowledge gap logged)
[ ] TC-05: Lead capture — new lead
[ ] TC-06: Lead capture — duplicate prevented
[ ] TC-07: Appointment booking — new booking
[ ] TC-08: Appointment booking — duplicate prevented
[ ] TC-09: Human handoff — ticket created
[ ] TC-10: Human handoff — duplicate ticket prevented
[ ] TC-11: End-of-call report — Airtable updated
[ ] TC-12: Error handler — error log created
[ ] Full end-to-end flow
```
