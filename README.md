# n8n Ops Manager AI Assistant

An AI-powered automation workflow built with **n8n** to help Operations Managers review and analyze incidents using natural language queries.

Instead of manually navigating dashboards or ticket systems, this workflow allows managers to ask questions and receive clean, decision-ready insights.

This project was built as a **learning exercise to explore AI agents, automation orchestration, and workflow design using n8n.**

---

## Demo

A short demo video is included in the repository showing how the workflow responds to operational queries.

Example queries:

- How many incidents are assigned today?
- Show incidents with SLA breach
- List high priority incidents
- How many open incidents exist?

---

## Architecture Overview

The workflow uses **n8n as the orchestration layer** connecting AI agents and data sources.

Core workflow components:

1. **Webhook Trigger**
   - Receives chat queries from the frontend interface.

2. **AI Agent – Intent Detection**
   - Interprets the user's request and identifies the operation required.

3. **Code Node**
   - Applies filters such as date, priority, or team.

4. **Supabase Integration**
   - Data is retrieved using **HTTP node** queries.
   - Database used in this demo is **simulated for learning purposes**.

5. **Formatter Agent**
   - Converts raw data into manager-friendly responses.

6. **Webhook Response**
   - Sends the final answer back to the chat interface.

---

## Frontend

The interface was prototyped using **Lovable AI** to create a simple chat-based interaction layer while **n8n handles the backend logic**.

---

## Files in this Repository

| File | Description |
|-----|-------------|
| `Ticket Analyzer for Ops Manager - Lovable.ai.json` | n8n workflow export |
| `Ticket Analyzer for Ops Manager - Lovable.ai.PNG` | Workflow screenshot |
| `Ops Manager table schema.csv` | Demo database schema |
| `Ops Manager with n8n and Lovable demo.mp4` | Project demonstration |

---

## Key Learnings

- Building **AI agent orchestration using n8n**
- Connecting **Supabase via HTTP nodes**
- Implementing **intent-based automation**
- Structuring workflows for **operations analytics**
- Designing automation that produces **decision-ready outputs**

---

## Current Version

**Version 1.0**

The current version demonstrates the core concept and workflow architecture.  
Future enhancements may include improved UI, conversation memory, and more dynamic query handling.

---

## Tech Stack

- **n8n**
- **Supabase**
- **AI Agents**
- **Lovable AI (frontend prototype)**

---

## Purpose

This project was created as part of an ongoing journey to explore **AI-driven automation for operations and service management workflows**.

---

## Author

**Sanket Gawankar**

Communication Systems & Automation Enthusiast  
Exploring AI-driven automation using n8n.
