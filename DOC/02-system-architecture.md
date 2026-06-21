# 02-system-architecture.md

---

# Purpose

System architecture-এর লক্ষ্য হলো Mira-কে high-performance, lightweight এবং scalable রাখা।

Design Principle:

```text
One Agent
Multiple Graphs
Multiple Tools
Shared State
Queue Based Processing
Dynamic Configuration
```

Sub-agent architecture ব্যবহার করা হবে না।

---

# Overall Architecture

```text
                Client
                  │
             WhatsApp API
                  │
             Webhook Server
                  │
             API Server
                  │
            Graph Router
                  │
         ┌────────┼────────┐
         │        │        │
    Booking   Support   Payment
     Graph      Graph     Graph
         │        │        │
         └────────┼────────┘
                  │
               Tools
                  │
      ┌───────────┼───────────┐
      │           │           │
 Database      MCP         APIs
                  │
               Redis
                  │
              BullMQ
                  │
              Workers
                  │
      Telegram / Notification
```

---

# Monorepo Architecture

```text
root/

apps/
packages/
docs/
```

---

# Apps Layer

Apps হচ্ছে executable services।

```text
apps/

dashboard-web/
api-server/
worker/
```

---

## dashboard-web

Purpose:

Admin dashboard।

Technology:

```text
React
Tailwind
```

Responsibilities:

* Agent configuration
* API keys
* Prompt customization
* Room management
* Memory settings
* Payment settings
* WhatsApp settings
* Telegram settings

---

## api-server

Main brain।

সব webhook এবং graph execution এখানে হবে।

Responsibilities:

```text
Receive WhatsApp message

Load state

Run graph

Execute tools

Return response

Store memory
```

Technology:

```text
Node.js
Express
LangGraph
```

---

## worker

Background jobs handle করবে।

Responsibilities:

```text
Reminder

Cleanup

Retry

Notification

Scheduled task
```

Technology:

```text
BullMQ
Redis
```

Worker chat flow block করবে না।

---

# Packages Layer

Reusable modules থাকবে।

```text
packages/

graphs/
states/
tools/
memory/
mcp/
db/
queues/
gateways/
prompts/
config/
shared/
```

---

# Graph Layer

Purpose:

Conversation flow control।

```text
graphs/

bookingGraph
paymentGraph
supportGraph
followupGraph
notificationGraph
```

Graph business logic contain করবে না।

---

# Tool Layer

Business logic এখানে থাকবে।

```text
tools/

availabilityTool
bookingTool
paymentTool
notificationTool
memoryTool
configTool
telegramTool
whatsappTool
```

Graph → Tool → Data Source

Pattern follow করবে।

---

# State Layer

Single shared state।

```js
ConversationState
```

Contains:

```js
threadId

language

client

booking

payment

availability

memory

messages

nextStep
```

সব graph একই state share করবে।

---

# Database Layer

Main storage:

```text
PostgreSQL
```

ORM:

```text
Prisma
```

Stores:

```text
Users

Bookings

Payments

Conversations

Settings

Rooms

Notifications
```

---

# Cache Layer

Technology:

```text
Redis
```

Purpose:

* Queue backend
* Fast temporary storage
* Session cache

---

# Queue Layer

Technology:

```text
BullMQ
```

Queues:

```text
telegramQueue

whatsappQueue

notificationQueue

cleanupQueue

reminderQueue
```

Heavy tasks queue-তে যাবে।

Chat response slow হবে না।

---

# Memory Layer

### Short Memory

LangGraph Checkpointer

Stores:

```text
Current conversation
```

---

### Long Memory

PostgreSQL

Stores:

```text
Bookings

Conversation history

User information
```

---

### Cleanup

Worker:

```text
cleanupQueue
```

Default:

```text
7 days
```

Configurable from dashboard.

---

# Gateway Layer

## WhatsApp Gateway

Client communication।

```text
Client
 ↓
WhatsApp
 ↓
Webhook
 ↓
API Server
```

---

## Telegram Gateway

Admin communication।

```text
Worker
 ↓
Telegram Bot
 ↓
Admin
```

---

# MCP Layer

Purpose:

Dynamic external data।

Servers:

```text
booking-mcp

payment-mcp

room-mcp

settings-mcp

notification-mcp
```

Mira never trusts static information.

Everything comes from:

* Database
* API
* MCP tools

যা PDF requirement-এর সাথে match করে। 

---

# Data Flow

```text
Client

↓
WhatsApp

↓
Webhook

↓
API Server

↓
Load State

↓
Run Graph

↓
Tool Call

↓
Database / MCP

↓
Update State

↓
Save Memory

↓
Send Response
```

---

# Scalability Target

Concurrent Users:

```text
100-1000+
```

Architecture:

```text
Stateless API Server

Shared Redis

Shared PostgreSQL

Multiple Workers
```

Horizontal scaling possible।

---

# Service Communication

```text
Dashboard
      │
      ▼
PostgreSQL
      ▲
      │
API Server
      │
      ▼
Redis
      │
      ▼
Worker
      │
      ▼
Telegram
```

---

# Core Philosophy

```text
No Sub Agents

No Hardcoded Data

No Business Logic Inside Graph

Everything Dynamic

Everything Configurable

Queue Heavy Tasks

Shared State

Fast Response
```

---

# Next Document

```text
03-monorepo-structure.md
```

এখানে পুরো Turborepo structure, apps, packages, naming convention, dependency rules এবং folder hierarchy define করা হবে।
