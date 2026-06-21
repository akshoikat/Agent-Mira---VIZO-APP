# 14-api-server-architecture.md

---

# Purpose

API Server হলো Mira System-এর entry point।

Responsibilities:

* Receive requests
* Authentication
* Validation
* Controller execution
* State loading
* Response handling
* Rate limiting

API Server business logic execute করবে না।

সব business logic tools layer-এর ভিতরে থাকবে।

---

# Philosophy

```text
Client

↓

API Server

↓

Controller

↓

Graph

↓

Tools

↓

Response
```

API Server শুধুমাত্র orchestration layer।

---

# Technology Stack

| Layer      | Technology         |
| ---------- | ------------------ |
| Runtime    | Node.js            |
| Framework  | Express            |
| Validation | Zod                |
| Rate Limit | express-rate-limit |
| Auth       | Better Auth        |
| Logging    | Pino               |
| Queue      | BullMQ             |
| Cache      | Redis              |

---

# High-Level Architecture

```text
Client

↓

Express Server

↓

Middleware

↓

Controller

↓

Graph

↓

Tool

↓

Response
```

---

# Folder Structure

```text
apps/

api-server/

src/

controllers/

routes/

middlewares/

validators/

services/

utils/

webhooks/

server.js
```

---

# Main Structure

```text
api-server/

controllers/

routes/

middlewares/

validators/

webhooks/

server.js
```

---

# Server Startup

File

```text
server.js
```

Responsibilities

```text
Load Config

Connect Database

Connect Redis

Register Routes

Start Server
```

---

# Request Lifecycle

```text
Request

↓

Middleware

↓

Validation

↓

Controller

↓

Graph

↓

Tools

↓

Response

↓

Client
```

---

# Controllers

Folder

```text
controllers/
```

Files

```text
messageController.js

bookingController.js

paymentController.js

adminController.js

healthController.js
```

Controller contains:

```text
request parsing

response formatting
```

Controller does NOT contain:

```text
business logic
```

---

# Routes

Folder

```text
routes/
```

Files

```text
messageRoute.js

bookingRoute.js

paymentRoute.js

adminRoute.js

healthRoute.js
```

---

Example

```js
router.post(

    "/message",

    messageController

);
```

---

# Middleware Layer

Folder

```text
middlewares/
```

Files

```text
authMiddleware.js

rateLimitMiddleware.js

errorMiddleware.js

loggerMiddleware.js

validationMiddleware.js
```

---

# Authentication Middleware

Technology

```text
Better Auth
```

Flow

```text
Request

↓

Session

↓

Verify User

↓

Next
```

---

# Authorization

Roles

```text
owner

manager

support
```

---

Flow

```text
Request

↓

Session

↓

Role

↓

Permission

↓

Controller
```

---

# Rate Limiting

Technology

```text
express-rate-limit
```

---

Recommended

```text
100 requests/minute
```

Per:

```text
IP

Phone

Session
```

---

Flow

```text
Request

↓

Rate Limit Middleware

↓

Allowed?
```

YES

```text
Controller
```

NO

```text
429
```

---

# Validation Layer

Folder

```text
validators/
```

Files

```text
messageSchema.js

bookingSchema.js

paymentSchema.js
```

Technology

```text
Zod
```

---

Example

```js
bookingSchema.parse(input);
```

---

# Webhook Layer

Folder

```text
webhooks/
```

Files

```text
whatsappWebhook.js

telegramWebhook.js
```

Purpose

Receive external events।

---

Flow

```text
WhatsApp

↓

Webhook

↓

Controller

↓

Graph
```

---

# Health Endpoint

Route

```text
GET /health
```

Returns

```json
{
    "database": true,
    "redis": true,
    "workers": true
}
```

---

# Message Endpoint

Route

```text
POST /message
```

Flow

```text
Client

↓

messageController

↓

Graph Router

↓

Tools

↓

Response
```

---

# Booking Endpoint

Route

```text
POST /booking
```

Functions

```text
Create Booking

Cancel Booking

Get Booking
```

---

# Payment Endpoint

Route

```text
POST /payment
```

Functions

```text
Verify Payment

Get Status
```

---

# Admin Endpoint

Route

```text
/admim
```

Functions

```text
Dashboard APIs

Settings

Rooms

Users
```

---

# Health Endpoint

Route

```text
/health
```

Functions

```text
Database Status

Redis Status

Worker Status
```

---

# Logging

Technology

```text
Pino
```

Stores

```text
requestId

method

status

timestamp

duration
```

---

# Error Handling

Middleware

```text
errorMiddleware.js
```

---

Response

```js
{
    success: false,

    error: "INTERNAL_ERROR"
}
```

---

Standard Errors

```text
VALIDATION_ERROR

NOT_FOUND

UNAUTHORIZED

FORBIDDEN

RATE_LIMITED

INTERNAL_ERROR
```

---

# Async Jobs

Controllers never call workers directly.

Good

```text
Controller

↓

Tool

↓

Queue

↓

Worker
```

Bad

```text
Controller

↓

Worker
```

---

# Redis Usage

Used for:

```text
Cache

Queue Broker

Temporary State
```

---

# Request Context

Example

```js
req.context = {

    requestId,

    user,

    session

};
```

Available everywhere.

---

# API Versioning

Routes

```text
/api/v1
```

Example

```text
/api/v1/message

/api/v1/booking

/api/v1/payment
```

---

# CORS

Allowed Origins

```text
dashboard

whatsapp

telegram
```

---

# Timeout

Recommended

```text
10 sec
```

After timeout

```text
Return Error

Background jobs continue
```

---

# Monitoring

Health checks:

```text
Database

Redis

Queues

Workers
```

---

# Server Scaling

Supports:

```text
Single Instance

↓

PM2

↓

Docker

↓

Kubernetes
```

---

# API Server Tree

```text
api-server/

controllers/
│
├── messageController.js
├── bookingController.js
├── paymentController.js
├── adminController.js
└── healthController.js

routes/
│
├── messageRoute.js
├── bookingRoute.js
├── paymentRoute.js
├── adminRoute.js
└── healthRoute.js

middlewares/
│
├── authMiddleware.js
├── rateLimitMiddleware.js
├── validationMiddleware.js
├── loggerMiddleware.js
└── errorMiddleware.js

validators/

webhooks/

server.js
```

---

# Complete Flow

```text
Client

↓

API Server

↓

Middleware

↓

Controller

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
Controller

↓

Prisma
```

---

### Never

```text
Controller

↓

Worker
```

---

### Never

```text
Middleware

↓

Database
```

---

### Always

```text
Controller

↓

Graph

↓

Tool
```

---

# Principles

```text
Thin Controllers

Middleware Driven

Versioned APIs

Validated Requests

Rate Limited

Scalable

Stateless

Secure
```

---

# Final Architecture

```text
Request

↓

Express

↓

Middleware

↓

Controller

↓

Graph

↓

Tools

↓

Response
```

---

# Next Document

```text
15-observability-and-logging-architecture.md
```

এখানে Logging, Monitoring, Health Checks, Metrics, Tracing, Error Tracking এবং Production Debugging Architecture define করা হবে।
