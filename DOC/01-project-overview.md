# 01-project-overview.md

---

# Project Name

**VIZO Booking Agent (Mira)**

---

# Purpose

Mira হচ্ছে VIZO App-এর AI Booking Assistant।

Client WhatsApp-এর মাধ্যমে Mira-এর সাথে কথা বলবে এবং Mira step-by-step room booking process complete করতে সাহায্য করবে।

Mira কোনো static information ব্যবহার করবে না। সব তথ্য Web Application, Database, API এবং MCP Tool থেকে dynamically সংগ্রহ করবে। 

---

# Main Goals

* Human-like conversation
* Multi-language support
* Dynamic data access
* Booking automation
* Payment verification
* Admin notification
* Memory support
* Dashboard customization
* High performance
* Multi-user support

---

# Communication Channels

### Client

```text
WhatsApp
```

### Admin

```text
Telegram
```

PDF requirement অনুযায়ী client WhatsApp-এ এবং admin Telegram-এর মাধ্যমে communicate করবে। 

---

# Core Principles

### One Main Agent

Mira system-এ শুধুমাত্র একটি Main Agent থাকবে।

```text
Mira
```

Sub-agent architecture ব্যবহার করা হবে না।

---

### Tool Driven System

Business logic tools-এর ভিতরে থাকবে।

```text
availabilityTool
bookingTool
paymentTool
notificationTool
memoryTool
configTool
```

---

### Multi Graph Architecture

Graph level separation থাকবে।

```text
bookingGraph
paymentGraph
supportGraph
followupGraph
notificationGraph
```

সব graph একই shared state ব্যবহার করবে।

---

### Dynamic Information

Mira কখনো নিজের থেকে তথ্য বানাবে না।

Information Sources:

```text
Web App
API Result
MCP Tool Result
Booking Database
```

এটি PDF-এর memory rules-এর সাথে মিল রাখে। 

---

# High-Level Flow

```text
Client
    ↓
WhatsApp
    ↓
Webhook
    ↓
API Server
    ↓
Mira
    ↓
Graph Router
    ↓
Tools
    ↓
Database / MCP
    ↓
Response
```

---

# Booking Flow

```text
START

↓
Collect Date

↓
Collect Duration

↓
Availability Check

↓
Available?

├── NO
│
└── Suggest Alternative Time
      ↓
      Wait User Choice

YES
↓
Payment Verification

↓
Payment Confirmed?

├── NO
│
├── Give Admin Contact
│
└── Notify Admin

YES
↓
Create Booking

↓
Update App

↓
Send Final Instructions

↓
END
```

এই flow PDF-এর booking example-এর সাথে align করে। 

---

# Memory Policy

### Short Memory

Conversation history

### Long Memory

Booking records

### Retention

Default:

```text
7 days
```

৭ দিন পরে conversation cleanup হবে এবং dashboard থেকে configurable হবে। 

---

# Performance Target

### Response Time

```text
1~3 seconds
```

---

### Concurrent Users

```text
100+
```

---

### Architecture Goal

* Lightweight
* Fast
* Horizontally scalable
* Event-driven
* Queue based

---

# Technology Stack

| Layer           | Technology             |
| --------------- | ---------------------- |
| Language        | JavaScript             |
| Agent Framework | LangGraph              |
| Repository      | Turborepo              |
| Dashboard       | React                  |
| Database        | PostgreSQL             |
| ORM             | Prisma                 |
| Cache           | Redis                  |
| Queue           | BullMQ                 |
| Memory          | LangGraph Checkpointer |
| Messaging       | WhatsApp API           |
| Admin           | Telegram Bot           |
| MCP             | Custom MCP Servers     |
| Deployment      | Docker                 |

---

# Future Scalability

Later Mira may support:

```text
Voice Messages

Image Messages

Multiple Branches

Multi-room Support

Calendar Integration

Google Meet Integration

Payment Gateway

Email Notification

Analytics

CRM Integration
```

---

# Architecture Philosophy

```text
One Agent

Multiple Graphs

Multiple Tools

Shared State

Dynamic Data

Background Workers

Zero Hardcoded Business Logic
```

---

# Next Document

```text
02-system-architecture.md
```

এখান থেকে পুরো production architecture, apps, packages, workers, gateways, queue এবং data flow detail level-এ define করা হবে।
