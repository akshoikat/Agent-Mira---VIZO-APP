আমি এই project-টা **execution-first roadmap** হিসেবে সাজাতাম। যেন মাঝপথে architecture change করতে না হয় এবং LeadGenAI-এর মতো clean এবং scalable থাকে।

---

# Phase 0 — Project Documentation

প্রথমে documentation complete করতে হবে। Coding শুরু করার আগে architecture freeze করা উচিত।

```text
docs/

01-project-overview.md
02-system-architecture.md
03-monorepo-structure.md
04-state-architecture.md
05-graph-flow.md
06-tool-architecture.md
07-memory-system.md
08-mcp-servers.md
09-database-schema.md
10-whatsapp-integration.md
11-telegram-integration.md
12-dashboard-architecture.md
13-background-jobs.md
14-env-variables.md
15-deployment.md
16-customization-system.md
17-security.md
18-future-roadmap.md
```

---

# Phase 1 — Core Architecture

Goal:

* One Main Agent
* Tool Driven System
* Multi Graph
* Shared State

Architecture:

```text
Client
   ↓
Whatsapp
   ↓
Mira
   ↓
Graph Router
   ↓
Tools
   ↓
Database / MCP
```

No sub-agents.

---

# Phase 2 — Monorepo Setup

```text
apps/
packages/
docs/
```

---

## apps

```text
apps/

dashboard-web/
api-server/
worker/
```

---

## packages

```text
packages/

graphs/
states/
tools/
memory/
mcp/
db/
prompts/
queues/
gateways/
config/
shared/
```

---

# Phase 3 — Database Design

Tables:

```text
users
conversations
bookings
payments
rooms
room_slots
notifications
settings
admins
memories
```

Stack:

```text
PostgreSQL
Prisma
```

---

# Phase 4 — State Architecture

Main State:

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

nextStep

messages
```

State split:

```text
conversationState.js
bookingState.js
paymentState.js
memoryState.js
```

---

# Phase 5 — Graph Architecture

Create:

```text
graphs/

bookingGraph/
paymentGraph/
supportGraph/
followupGraph/
notificationGraph/
```

---

## bookingGraph

```text
START
 ↓
Date
 ↓
Duration
 ↓
Availability Tool
 ↓
Payment Check
 ↓
Booking
 ↓
Finish
```

---

## supportGraph

Handles:

* Operating hours
* After midnight reply
* FAQ

---

## followupGraph

Handles:

* Booking reminder
* Payment reminder

---

## notificationGraph

Handles:

* Telegram admin notification
* Internal events

---

# Phase 6 — Tool Layer

No business logic inside nodes.

Everything becomes tools.

```text
tools/

availabilityTool.js
bookingTool.js
paymentTool.js
paymentStatusTool.js
roomTool.js
memoryTool.js
configTool.js
settingsTool.js
languageTool.js
userTool.js
telegramTool.js
whatsappTool.js
notificationTool.js
followupTool.js
supportTool.js
```

---

# Phase 7 — Memory System

Short-term:

```text
LangGraph Checkpointer
```

Long-term:

```text
Postgres
```

Cleanup:

```text
BullMQ + Cron
```

After:

```text
7 days
```

Delete conversation automatically.

Retention configurable from dashboard.

---

# Phase 8 — MCP Servers

Separate MCP servers:

```text
mcp/

booking-mcp
payment-mcp
room-mcp
settings-mcp
notification-mcp
```

Purpose:

* External API access
* Dynamic data
* No hardcoded information

---

# Phase 9 — WhatsApp Layer

```text
Client
 ↓
Whatsapp Gateway
 ↓
Webhook
 ↓
API Server
 ↓
Graph
```

Package:

```text
gateways/

whatsapp/
```

Responsibilities:

* Receive message
* Send message
* Media support
* Session mapping

---

# Phase 10 — Telegram Admin Layer

```text
Admin
 ↓
Telegram Bot
 ↓
Notification Graph
```

Functions:

* Payment pending alert
* Booking alert
* Manual approval

---

# Phase 11 — Queue System

Using:

```text
BullMQ + Redis
```

Queues:

```text
telegramQueue
whatsappQueue
reminderQueue
cleanupQueue
notificationQueue
```

Heavy jobs never block chat.

---

# Phase 12 — Dashboard

React

Sections:

### Agent

```text
Prompt
Language
Behavior
```

---

### Booking

```text
Rooms
Slots
Duration
```

---

### Payment

```text
Status
Methods
Admin Contact
```

---

### Integrations

```text
Whatsapp
Telegram
OpenAI
Anthropic
```

---

### Memory

```text
Retention Days
```

---

### Environment

Dynamic settings

---

# Phase 13 — Prompts

```text
prompts/

systemPrompt.js
bookingPrompt.js
paymentPrompt.js
supportPrompt.js
followupPrompt.js
```

---

# Phase 14 — Worker

Separate process:

```text
apps/

worker
```

Handles:

* reminders
* cleanup
* notifications
* retry jobs

---

# Phase 15 — Deployment

Services:

```text
dashboard-web

api-server

worker

postgres

redis
```

Dockerized.

---

# Phase 16 — Customization Engine

Everything dynamic.

Never hardcoded.

Settings table controls:

```text
office hours
support number
payment methods
retention days
prompts
API keys
theme
```

---

# Final Architecture

```text
apps
│
├── dashboard-web
├── api-server
└── worker

packages
│
├── graphs
├── states
├── tools
├── memory
├── mcp
├── db
├── queues
├── gateways
├── prompts
├── config
└── shared

docs
```

আমি এই roadmap-টা ২০+ phase পর্যন্ত নিয়ে complete execution documentation বানাতাম। প্রথম phase হবে `01-project-overview.md`, তারপর `02-system-architecture.md`, এভাবে একেকটা document production level detail-এ তৈরি করা হবে।
