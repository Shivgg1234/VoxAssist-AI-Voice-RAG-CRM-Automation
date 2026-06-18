# VoxAssist AI — Project Summary

## Overview

**VoxAssist AI** is an end-to-end voice AI automation system built for **SmartLead AI**, a B2B SaaS company. It replaces a traditional phone receptionist with an intelligent, always-on AI voice assistant that qualifies inbound leads, answers product questions from a curated knowledge base, books consultation appointments, and escalates complex issues to the human support team — all in a single phone call.

Every interaction is automatically logged to an Airtable CRM with structured data including call summaries, sentiment analysis, lead qualification scores, and next-action recommendations.

---

## Business Problem

| Pain Point | Impact |
|---|---|
| Missed calls outside business hours | Lost qualified leads |
| Manual, inconsistent lead data entry | Duplicate and incomplete CRM records |
| Repetitive product Q&A by sales reps | Wasted sales capacity |
| No structured escalation process | Poor customer experience |
| Slow follow-up on consultation requests | Lower conversion rates |

---

## Solution: VoxAssist AI

VoxAssist AI is deployed as a Vapi-powered voice assistant connected to a series of n8n automation workflows. When a prospect calls, the assistant:

1. Greets the caller and identifies if they are an existing customer (Customer Lookup)
2. Answers product and pricing questions using a RAG pipeline (Knowledge Search)
3. Collects qualification data and creates a CRM record (Lead Capture)
4. Books a consultation slot in Google Calendar (Appointment Booking)
5. Creates a human support ticket if escalation is needed (Human Handoff)
6. After the call ends, processes the full transcript and logs structured analytics (Call Completion)

---

## Key Outcomes

- **Zero missed leads** — system operates 24/7
- **Accurate knowledge answers** — RAG grounding prevents hallucinations
- **Clean CRM data** — duplicate prevention at every step
- **Full call analytics** — sentiment, outcome, and next-action for every call
- **Knowledge base improvement loop** — knowledge gap tracking identifies content to add

---

## Project Scope

This project was designed and built as part of an AI automation internship. It demonstrates:

- Production-grade n8n workflow architecture
- Vapi tool-calling integration pattern
- RAG implementation with Pinecone and OpenAI
- Airtable as a structured CRM backend
- LLM-powered call analysis with Groq
- Centralized error handling and logging
- Security best practices for credential management

---

## Internship Learning Areas

- Voice AI agent design with Vapi
- No-code/low-code automation with n8n
- Retrieval-Augmented Generation (RAG) pipeline design
- CRM data modeling and automation
- API integration and webhook architecture
- Prompt engineering for structured LLM outputs
- Error handling and observability in automation systems

---

*See [architecture.md](architecture.md) for the full technical design, and [setup-guide.md](setup-guide.md) for deployment instructions.*
