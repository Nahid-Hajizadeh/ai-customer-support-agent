# AI Customer Support Agent

An AI-powered customer support automation built with **n8n, AI Agents, RAG, Qdrant, Gmail, Slack, and Data Tables**.

The system receives customer questions through a webhook, searches a company knowledge base using RAG, generates an answer when sufficient information is available, and automatically creates and escalates a support ticket when human assistance is required.

---

## 🚀 Project Overview

Traditional customer support systems often require human agents to handle repetitive questions and manually escalate issues that cannot be answered immediately.

This project automates that process.

The AI Customer Support Agent:

* Receives customer requests through a REST webhook
* Uses an AI Agent to understand the customer's question
* Searches a Qdrant vector database for relevant company information
* Uses structured output to make the AI response predictable
* Maintains short-term conversation memory
* Answers questions when the knowledge base contains sufficient information
* Detects when human assistance is required
* Automatically creates a support ticket
* Stores tickets in an n8n Data Table
* Sends an email notification
* Logs the conversation
* Sends a real-time notification to Slack
* Returns a JSON response to the customer

---

## 🏗️ Architecture

```text
Customer / Postman
        │
        ▼
    ┌─────────┐
    │ Webhook │
    └────┬────┘
         │
         ▼
   ┌───────────┐
   │ AI Agent  │
   └─────┬─────┘
         │
    ┌────┼───────────────┐
    │    │               │
    ▼    ▼               ▼
  Chat  Memory         Qdrant
 Model                Knowledge
                       Base
         │
         ▼
 ┌─────────────────┐
 │ Structured      │
 │ Output Parser   │
 └────────┬────────┘
          │
          ▼
        ┌────┐
        │ IF │
        └─┬──┘
          │
     ┌────┴─────┐
     │          │
   Known      Unknown
     │          │
     ▼          ▼
Conversation   Create Ticket
   Log            │
     │            ▼
     │       Data Table
     │            │
     │       ┌────┴────┐
     │       ▼         ▼
     │     Gmail     Slack
     │       │         │
     └───────┴────┬────┘
                  ▼
           Conversation Log
                  │
                  ▼
          Webhook Response
```

---

## ✨ Key Features

### AI Customer Support

The AI Agent processes customer questions and generates support responses using an LLM.

### RAG Knowledge Base

The agent searches a company-specific knowledge base instead of relying solely on general model knowledge.

### Qdrant Vector Search

Qdrant is used as the vector database for retrieving relevant knowledge base information.

The configured collection is:

```text
customer_support_knowledge
```

### Structured AI Output

The AI Agent uses a structured output parser with the following fields:

```json
{
  "needs_human": false,
  "response": "...",
  "ticket_subject": "...",
  "ticket_message": "..."
}
```

This makes downstream workflow logic predictable.

### Conversation Memory

The agent uses a memory buffer with:

```text
Session ID: customer email
Context Window: 10
```

This allows the workflow to maintain short-term conversation context.

### Automatic Ticket Creation

When the knowledge base does not contain enough information, the AI sets:

```text
needs_human = true
```

The workflow then creates a support ticket automatically.

### Multi-Channel Notifications

New tickets are:

* Stored in a Data Table
* Sent by Gmail
* Sent to Slack

### Conversation Logging

Both AI-handled conversations and human-escalated conversations are logged.

---

# 🔄 Workflow

The main workflow follows this process:

```text
Webhook
   ↓
AI Agent
   ↓
IF
   ├── Human assistance NOT required
   │       ↓
   │   Conversation Log
   │       ↓
   │   Respond to Webhook
   │
   └── Human assistance required
           ↓
       Edit Fields
           ↓
       Insert Ticket
           ↓
       Gmail Notification
           ↓
       Conversation Log
           ↓
       Slack Notification
           ↓
       Respond to Webhook
```

---

# 🧩 Main Nodes

## 1. Webhook

**Purpose:** Entry point of the application.

Configuration:

```text
Method: POST
Path: /support
Response Mode: responseNode
```

The workflow expects customer information through the webhook request.

Example:

```json
{
  "name": "John",
  "email": "john@test.com",
  "question": "Can I request a refund after 20 days?"
}
```

---

## 2. AI Agent

The AI Agent is the core decision-making component.

Its instructions are designed to:

1. Search the knowledge base.
2. Answer when sufficient information is available.
3. Avoid inventing information.
4. Mark requests requiring human assistance.
5. Generate a ticket subject.
6. Generate a ticket message.

The Agent returns structured information rather than an uncontrolled text response.

---

## 3. Chat Models

The workflow contains AI language model connections for the Agent.

### Google Gemini

The workflow includes a Google Gemini Chat Model.

### OpenRouter

The workflow also includes an OpenRouter Chat Model using:

```text
qwen/qwen3-30b-a3b
```

This provides an alternative model connection for the Agent.

---

## 4. Simple Memory

The workflow uses:

```text
Session ID Type: customKey
Session Key: customer email
Context Window Length: 10
```

The customer's email is used as the session identifier.

Example:

```text
john@test.com
```

This allows messages from the same customer to share short-term context.

---

## 5. Qdrant Vector Store

Qdrant provides the RAG retrieval layer.

Collection:

```text
customer_support_knowledge
```

The Vector Store is configured as a retrieval tool for the AI Agent.

The Agent uses it when answering company-specific questions.

---

## 6. Gemini Embeddings

The Qdrant Vector Store uses Gemini embeddings.

Configured embedding model:

```text
models/gemini-embedding-2
```

The embedding model converts text into vectors that can be searched in Qdrant.

---

## 7. Structured Output Parser

The AI Agent uses a manual structured output schema:

```json
{
  "type": "object",
  "properties": {
    "needs_human": {
      "type": "boolean"
    },
    "response": {
      "type": "string"
    },
    "ticket_subject": {
      "type": "string"
    },
    "ticket_message": {
      "type": "string"
    }
  },
  "required": [
    "needs_human",
    "response",
    "ticket_subject",
    "ticket_message"
  ]
}
```

This gives the downstream nodes predictable fields.

---

# 🔀 Decision Logic

The `IF` node checks:

```text
$json.output.needs_human
```

against:

```text
true
```

### If `needs_human = false`

The request is handled automatically.

```text
AI Agent
   ↓
Conversation Log
   ↓
Respond to Webhook
```

### If `needs_human = true`

The workflow creates and escalates a ticket.

```text
AI Agent
   ↓
Edit Fields
   ↓
Insert Ticket
   ↓
Gmail
   ↓
Conversation Log
   ↓
Slack
   ↓
Respond to Webhook
```

---

# 🎫 Ticket Creation

The workflow generates a unique ticket ID using:

```javascript
'TICKET-' + Date.now()
```

Example:

```text
TICKET-1786917646675
```

The ticket contains:

```text
ticket_id
email
subject
message
status
```

The initial status is:

```text
open
```

---

# 🗄️ Ticket Data Table

Support tickets are stored in an n8n Data Table named:

```text
support_tickets
```

Fields include:

```text
ticket_id
email
subject
message
status
```

This provides a simple persistent ticket store without requiring an external CRM or database.

---

# 📧 Gmail Notification

When a ticket is created, the workflow sends an email notification.

The email contains:

```text
Ticket ID
Customer
Subject
Message
Status
```

Example subject:

```text
New Support Ticket - TICKET-XXXXXXXX
```

---

# 💬 Slack Notification

New support tickets are also sent to the support team's Slack channel.

Example:

```text
🚨 New Support Ticket

Ticket: TICKET-XXXXXXXX

Customer: john@test.com

Subject: Duplicate Credit Card Charge Investigation

Message:
The customer is asking why their credit card
was charged twice.

Status: OPEN
```

This allows the support team to see new escalations immediately.

---

# 📝 Conversation Logs

The workflow maintains a `conversation_logs` Data Table.

For automatically answered requests:

```text
needs_human = false
```

For escalated requests:

```text
needs_human = true
```

The log contains:

```text
email
question
response
needs_human
ticket_id
```

This provides a basic audit trail of customer interactions.

---

# 🧪 Testing with Postman

The workflow can be tested using Postman.

### Method

```text
POST
```

### Endpoint

```text
https://YOUR-N8N-DOMAIN/webhook/support
```

### Header

```text
Content-Type: application/json
```

### Example Request

```json
{
  "name": "John",
  "email": "john@test.com",
  "question": "Can I request a refund after 20 days?"
}
```

---

# ✅ Test Case 1 — Known Question

Example:

```text
Can I request a refund after 20 days?
```

Expected flow:

```text
Postman
   ↓
Webhook
   ↓
AI Agent
   ↓
Qdrant
   ↓
Knowledge Found
   ↓
AI Response
   ↓
Conversation Log
   ↓
Webhook Response
```

The customer receives an automated answer based on the knowledge base.

---

# 🚨 Test Case 2 — Unknown Question

Example:

```text
Why was my credit card charged twice?
```

If the knowledge base does not contain sufficient information, the Agent should set:

```text
needs_human = true
```

Expected flow:

```text
Postman
   ↓
Webhook
   ↓
AI Agent
   ↓
Qdrant
   ↓
Insufficient Knowledge
   ↓
needs_human = true
   ↓
Create Ticket
   ↓
Data Table
   ├── Gmail
   ├── Conversation Log
   └── Slack
```

The system does not invent an answer.

---

# 🔐 Security

Credentials are intentionally not included in the public workflow export.

Before importing the workflow into another n8n instance, configure your own:

* Google Gemini credential
* OpenRouter credential
* Qdrant credential
* Gmail credential
* Slack credential

Never commit API keys, OAuth tokens, passwords, or other secrets to GitHub.

---

# 🛠️ Tech Stack

| Technology    | Purpose                       |
| ------------- | ----------------------------- |
| n8n           | Workflow automation           |
| AI Agent      | AI decision-making            |
| Google Gemini | LLM + embeddings              |
| OpenRouter    | Alternative LLM provider      |
| Qdrant        | Vector database               |
| RAG           | Knowledge retrieval           |
| Slack         | Support notifications         |
| Gmail         | Email notifications           |
| Data Tables   | Ticket & conversation storage |
| Postman       | API testing                   |
| JSON          | Data exchange                 |

---

# 📂 Repository Structure

```text
ai-customer-support-agent/
│
├── README.md
│
├── ai-customer-support-agent-sanitized.json
│
├── docs/
│   └── project-handbook.md
│
├── knowledge-base/
│   └── README.md
│
└── screenshots/
    ├── workflow.png
    ├── qdrant.png
    └── slack-ticket.png
```

---

# 🎯 Project Goals

This project demonstrates practical experience with:

* AI workflow automation
* n8n
* AI Agents
* RAG architecture
* Vector databases
* Qdrant
* LLM integration
* Webhooks
* REST APIs
* Structured AI outputs
* Conditional workflow logic
* Ticket automation
* Email automation
* Slack integration
* Conversation logging

---

# 📌 Portfolio Summary

**AI Customer Support Agent** is an end-to-end AI automation workflow designed to automate customer support operations.

It combines **n8n, AI Agents, RAG, Qdrant, structured outputs, automated ticket creation, Gmail, Slack, and conversation logging** into a single workflow.

The key design principle is:

> **Answer when the knowledge base provides enough information. Escalate when it does not.**

This prevents the AI from confidently inventing company-specific information and creates a practical human-support fallback.

---

## 📸 Demo

Screenshots and workflow demonstrations can be added to the repository as the project portfolio is expanded.

---

## 📄 License

This project is provided for portfolio and educational purposes.
