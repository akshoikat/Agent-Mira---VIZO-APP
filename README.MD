Below is a project-level README overview for **Agent Mira**, focused on architecture, components, and execution flow.

# Agent Mira

AI-powered WhatsApp booking and customer support system built with Graph Architecture, Tool Layer, MCP Layer, Queue Workers, and Dashboard-driven configuration.

---

# Overview

Agent Mira is a production-ready conversational AI system designed to automate:

* Room booking
* Payment handling
* Customer support
* Follow-up reminders
* Notifications
* Admin operations

The system is designed for:

* Multi-user concurrency
* High availability
* Fault tolerance
* Horizontal scaling
* Zero hardcoded configuration

---

# Core Principles

* Graph-driven execution
* Tool-first business logic
* Dashboard-driven settings
* Queue-based background processing
* Stateless API server
* Persistent database storage
* Fast response time
* Production observability

---

# Monorepo Structure

```txt
apps/
│
├── api-server
├── dashboard
└── worker

packages/
│
├── graphs
├── tools
├── state
├── memory
├── repositories
├── mcp
├── db
├── queues
├── observability
└── security
```

---

# High-Level Architecture

```txt
                Client

                   │

         WhatsApp / Dashboard

                   │

            API Server (Express)

                   │

               Controllers

                   │

                Graphs

                   │

                 Tools

                   │

                  MCP

                   │

             Repositories

                   │

                 Prisma

                   │

              PostgreSQL
```

---

# Execution Flow

```txt
User Message

↓

Webhook

↓

API Server

↓

Controller

↓

Graph Router

↓

Graph

↓

Tool

↓

MCP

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

# Graph Layer

```txt
graphs/

bookingGraph
paymentGraph
supportGraph
followupGraph
routerGraph
```

Responsibilities:

* Conversation flow
* Routing
* State transitions
* Node execution

Graphs do NOT contain business logic.

---

# Tool Layer

```txt
tools/

availabilityTool
bookingTool
paymentTool
notificationTool
memoryTool
settingsTool
telegramTool
whatsappTool
```

Responsibilities:

* Business logic
* Validation
* External service calls

Tools are reusable.

---

# MCP Layer

```txt
mcp/

room-mcp
booking-mcp
payment-mcp
settings-mcp
memory-mcp
admin-mcp
```

Responsibilities:

* Data access abstraction
* Resource providers
* Shared services

---

# Database Layer

```txt
PostgreSQL
```

Main tables:

```txt
users
rooms
room_slots
bookings
payments
settings
admins
memories
notifications
```

---

# State Layer

```txt
state/

bookingState
paymentState
supportState
followupState
```

Responsibilities:

* Conversation state
* Context tracking
* Temporary information

---

# Memory Layer

```txt
memory/

short-term
long-term
episodic
semantic
```

Responsibilities:

* User preferences
* Previous conversations
* Booking history

---

# Queue Architecture

```txt
Redis

↓

BullMQ

↓

Workers
```

Queues:

```txt
notificationQueue
telegramQueue
followupQueue
cleanupQueue
```

---

# Worker Architecture

```txt
workers/

notificationWorker
telegramWorker
followupWorker
cleanupWorker
```

Workers process background jobs asynchronously.

---

# WhatsApp Flow

```txt
User

↓

WhatsApp

↓

Webhook

↓

Controller

↓

Graph

↓

Tool

↓

Response

↓

WhatsApp
```

---

# Telegram Flow

```txt
Event

↓

notificationTool

↓

telegramQueue

↓

telegramWorker

↓

Telegram Bot

↓

Admin
```

---

# Dashboard Architecture

```txt
Admin

↓

Dashboard

↓

REST API

↓

Repository

↓

Database
```

Modules:

```txt
settings
rooms
bookings
payments
admins
prompts
notifications
system
logs
api-keys
```

---

# Observability

```txt
Application

↓

Pino Logger

↓

Prometheus

↓

Grafana

↓

Telegram Alerts
```

Components:

```txt
logging
metrics
tracing
health checks
error tracking
monitoring
```

---

# Security

```txt
Validation

↓

Authentication

↓

Authorization

↓

Controller
```

Features:

* Better Auth
* Argon2
* AES-256
* HTTPS
* Rate Limiting
* Webhook Verification
* Audit Logs

---

# Deployment Architecture

```txt
Internet

↓

Nginx

↓

API Server

↓

Graphs

↓

Redis

↓

Workers

↓

PostgreSQL
```

Infrastructure:

```txt
Docker
PM2
Redis
PostgreSQL
Nginx
Prometheus
Grafana
```

---

# Testing Pyramid

```txt
             E2E

      Integration Tests

          Unit Tests
```

Tools:

```txt
Vitest
Supertest
Playwright
k6
```

---

# Production Stack

```txt
Frontend
--------
Next.js
TailwindCSS
Shadcn UI

Backend
-------
Node.js
Express

AI
--
LangGraph

Database
--------
PostgreSQL
Prisma

Queue
-----
BullMQ
Redis

Monitoring
----------
Prometheus
Grafana
Pino
Sentry

Authentication
--------------
Better Auth

Deployment
----------
Docker
PM2
Nginx
GitHub Actions
```

---

# Complete System Visualization

```txt
                         User
                           │
                     WhatsApp Webhook
                           │
                    API Server (Express)
                           │
                     Controller Layer
                           │
                      Router Graph
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
 Booking Graph       Payment Graph      Support Graph
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                         Tools
                           │
                          MCP
                           │
                     Repository Layer
                           │
                         Prisma
                           │
                      PostgreSQL
                           │
──────────────────────────────────────────

                     Background Jobs

                         BullMQ
                           │
             ┌─────────────┼─────────────┐
             │             │             │
      Notification     Telegram      Followup
         Worker          Worker        Worker

──────────────────────────────────────────

                      Monitoring

          Logger → Metrics → Grafana

──────────────────────────────────────────

                        Admin

                          │

                      Dashboard

                          │

                       REST API

                          │

                       Database
```

---

# Architecture Goals

```txt
Fast

Scalable

Fault Tolerant

Multi-user

Dashboard Driven

Queue Based

Tool Oriented

Production Ready

Maintainable

Extensible
```
