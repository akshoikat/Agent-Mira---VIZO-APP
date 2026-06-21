# 09-mcp-architecture.md

---

# Purpose

MCP (Model Context Protocol) layer Mira Agent-এর dynamic data access layer।

Goal:

* External systems integration
* Dynamic information access
* Decoupled architecture
* Reusable tools
* No hardcoded business logic

PDF requirement অনুযায়ী Mira কোনো static data ব্যবহার করবে না। সমস্ত information Web App, API, MCP Tool এবং Booking Database থেকে আসবে। 

---

# MCP Philosophy

```text
LLM

↓

Graph

↓

Tool

↓

MCP

↓

Business System
```

MCP হলো external systems-এর gateway।

---

# Why MCP?

Without MCP:

```text
Tool

↓

API

↓

Database
```

সব logic tools-এর ভিতরে চলে যাবে।

---

With MCP:

```text
Tool

↓

MCP

↓

API

↓

Database
```

Business systems completely isolated থাকবে।

---

# MCP Architecture

```text
Mira

↓

Tool Layer

↓

MCP Layer

↓

External Systems
```

---

# Folder Structure

```text
packages/mcp/

booking-mcp/
payment-mcp/
room-mcp/
settings-mcp/
notification-mcp/

shared/

index.js
```

---

# High-Level Architecture

```text
Graph

↓

Tool

↓

MCP Server

↓

Business APIs

↓

Database
```

---

# MCP Server Structure

Example:

```text
booking-mcp/

server.js

tools/

schemas/

services/

index.js
```

---

## tools

Exposed MCP tools।

```text
tools/

createBookingTool.js

cancelBookingTool.js

getBookingTool.js
```

---

## schemas

Validation layer।

```text
schemas/

createBookingSchema.js

cancelBookingSchema.js
```

Using:

```text
Zod
```

---

## services

Actual business operations।

```text
services/

bookingService.js
```

---

# booking-mcp

Purpose:

Booking operations।

---

Exposed Tools

```text
createBooking

getBooking

updateBooking

cancelBooking
```

---

Flow

```text
bookingTool

↓

booking-mcp

↓

bookingService

↓

PostgreSQL
```

---

Return

```js
{
    success: true,

    bookingId: "BK001"
}
```

---

# room-mcp

Purpose:

Room information and slot availability।

---

Exposed Tools

```text
getRooms

getRoom

getAvailableSlots

checkAvailability
```

---

Flow

```text
availabilityTool

↓

room-mcp

↓

roomService

↓

Database
```

---

Example

```js
{
    available: true,

    roomId: "R001",

    slots: [

        "12:00-16:00"

    ]
}
```

---

# payment-mcp

Purpose:

Payment status।

---

Tools

```text
verifyPayment

getPaymentStatus

updatePaymentStatus
```

---

Flow

```text
paymentTool

↓

payment-mcp

↓

Payment API

↓

Response
```

---

Example

```js
{
    status: "paid",

    verified: true
}
```

---

# settings-mcp

Purpose:

Dynamic configuration।

---

Tools

```text
getOfficeHours

getRetentionDays

getSupportNumber

getTheme

getPrompt
```

---

Flow

```text
settingsTool

↓

settings-mcp

↓

settings table
```

---

Nothing hardcoded।

Everything dashboard driven।

---

# notification-mcp

Purpose:

Event communication।

---

Tools

```text
sendTelegramAlert

sendWhatsappNotification

createReminder
```

---

Flow

```text
notificationTool

↓

notification-mcp

↓

Queue

↓

Worker
```

---

# Shared Folder

Common resources।

```text
shared/

errors/

validators/

responseBuilder/

logger/
```

---

# Server Registration

```text
booking-mcp

↓

registerTools()

↓

MCP Server
```

---

Example

```js
server.tool(

    "createBooking",

    schema,

    handler

);
```

---

# Tool Call Flow

```text
Node

↓

Tool

↓

MCP Tool

↓

Service

↓

Repository

↓

Prisma

↓

Database
```

---

# Service Layer

MCP servers contain:

```text
Service Layer
```

Example

```text
bookingService

↓

BookingRepository

↓

Prisma
```

---

# Repository Layer

Never:

```text
MCP

↓

Prisma directly
```

Always:

```text
MCP

↓

Service

↓

Repository

↓

Prisma
```

---

# Response Pattern

Success

```js
{
    success: true,

    data,

    error: null
}
```

Failure

```js
{
    success: false,

    data: null,

    error: "ROOM_NOT_AVAILABLE"
}
```

---

# Error Handling

Standard errors:

```text
NOT_FOUND

VALIDATION_ERROR

PAYMENT_PENDING

ROOM_NOT_AVAILABLE

BOOKING_FAILED

INTERNAL_ERROR
```

---

# Authentication

Internal MCP servers:

```text
No Authentication
```

External MCP servers:

```text
API Key

Bearer Token
```

---

# Communication Pattern

### Synchronous

```text
Tool

↓

MCP

↓

Response
```

Used for:

```text
availability

payment

settings
```

---

### Asynchronous

```text
Tool

↓

MCP

↓

Queue

↓

Worker
```

Used for:

```text
telegram notification

reminders

followup
```

---

# Future MCP Servers

V2

```text
calendar-mcp

crm-mcp

analytics-mcp

voice-mcp

image-mcp

email-mcp
```

No architecture change required।

---

# MCP Ownership

| MCP Server       | Domain              |
| ---------------- | ------------------- |
| booking-mcp      | Booking             |
| room-mcp         | Room & Availability |
| payment-mcp      | Payment             |
| settings-mcp     | Configuration       |
| notification-mcp | Events              |

---

# Complete Flow

```text
User

↓

WhatsApp

↓

API Server

↓

Graph

↓

Tool

↓

MCP

↓

Service

↓

Repository

↓

Prisma

↓

PostgreSQL

↓

Response
```

---

# Architecture Rules

### Never

```text
Graph

↓

MCP
```

---

### Never

```text
LLM

↓

Database
```

---

### Never

```text
Tool

↓

Prisma
```

---

### Always

```text
Tool

↓

MCP

↓

Service

↓

Repository
```

---

# Final MCP Tree

```text
mcp/

booking-mcp/
│
├── tools
├── schemas
├── services
└── server.js

room-mcp/
│
├── tools
├── schemas
├── services
└── server.js

payment-mcp/
│
├── tools
├── schemas
├── services
└── server.js

settings-mcp/
│
├── tools
├── schemas
├── services
└── server.js

notification-mcp/
│
├── tools
├── schemas
├── services
└── server.js
```

---

# Architecture Principles

```text
Domain Driven

Decoupled

Dynamic Data

Reusable

Service Layer

Repository Pattern

No Hardcoded Business Logic

No Direct Database Access
```

---

# Next Document

```text
10-queue-and-worker-architecture.md
```

এখানে BullMQ, Redis, Worker, Retry Mechanism, Delayed Jobs, Cleanup Jobs, Reminder Jobs এবং Background Processing architecture define করা হবে।
