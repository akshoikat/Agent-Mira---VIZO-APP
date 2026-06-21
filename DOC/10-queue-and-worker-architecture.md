# 10-queue-and-worker-architecture.md

---

# Purpose

Queue & Worker architecture-এর মূল উদ্দেশ্য:

* Fast response
* Non-blocking operations
* Retry support
* Delayed jobs
* Scheduled tasks
* Background processing
* Multi-user scalability

Heavy কাজ chat flow-এর মধ্যে execute হবে না।

সব background কাজ Queue → Worker model follow করবে।

---

# Philosophy

```text
User

↓

API Server

↓

Immediate Response

↓

Queue

↓

Worker

↓

External Service
```

User কখনো background কাজের জন্য wait করবে না।

---

# Technology Stack

| Layer      | Technology |
| ---------- | ---------- |
| Queue      | BullMQ     |
| Broker     | Redis      |
| Worker     | Node.js    |
| Scheduler  | BullMQ     |
| Retry      | Built-in   |
| Delay Jobs | BullMQ     |
| Monitoring | Bull Board |

---

# High-Level Architecture

```text
API Server

↓

Queue

↓

Redis

↓

Worker

↓

External Systems
```

---

# Folder Structure

```text
packages/

queues/

notificationQueue.js
telegramQueue.js
whatsappQueue.js
cleanupQueue.js
reminderQueue.js

apps/

worker/

src/

workers/
jobs/

worker.js
```

---

# Queue Categories

```text
notificationQueue

telegramQueue

whatsappQueue

cleanupQueue

reminderQueue

followupQueue

systemQueue
```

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

Queue

↓

Redis

↓

Worker

↓

External Service
```

---

# notificationQueue

Purpose:

General notifications।

---

Events

```text
booking_created

payment_pending

payment_confirmed

booking_completed
```

---

Flow

```text
notificationTool

↓

notificationQueue

↓

notificationWorker

↓

telegramTool
```

---

Job Example

```js
{
    type: "booking_created",

    bookingId: "BK001"
}
```

---

# telegramQueue

Purpose:

Admin notifications।

---

Flow

```text
Telegram Queue

↓

Telegram Worker

↓

Telegram Bot API

↓

Admin
```

---

Functions

```text
sendBookingAlert

sendPaymentAlert

sendSystemAlert
```

---

# whatsappQueue

Purpose:

Async WhatsApp messages।

---

Examples

```text
document sending

image sending

reminders

followups
```

---

Flow

```text
whatsappQueue

↓

whatsappWorker

↓

WhatsApp API
```

---

# reminderQueue

Purpose:

Delayed reminders।

---

Examples

```text
booking reminder

payment reminder

attendance reminder
```

---

Flow

```text
reminderQueue

↓

delay

↓

reminderWorker

↓

whatsappTool
```

---

Example

```js
{
    type: "attendance",

    bookingId: "BK001",

    delay: 12 hours
}
```

---

# cleanupQueue

Purpose:

Expired memory cleanup।

---

Flow

```text
Cron

↓

cleanupQueue

↓

cleanupWorker

↓

Delete Conversation
```

---

Deletes

```text
conversation history

cache

temporary state
```

---

Keeps

```text
users

bookings

payments

rooms
```

Business data never removed automatically।

---

# followupQueue

Purpose:

Post-booking tasks।

---

Examples

```text
thank you message

feedback request

attendance instructions
```

---

Flow

```text
followupQueue

↓

followupWorker

↓

WhatsApp API
```

---

# systemQueue

Purpose:

Internal maintenance।

---

Examples

```text
sync settings

refresh cache

health checks
```

---

# Worker Structure

```text
apps/worker/

src/

workers/

notificationWorker.js
telegramWorker.js
whatsappWorker.js
cleanupWorker.js
reminderWorker.js
followupWorker.js

jobs/

notificationJob.js
telegramJob.js
cleanupJob.js

worker.js
```

---

# Main Worker

```js
worker.js
```

Purpose:

Start all workers।

Example:

```text
worker

├── notificationWorker
├── telegramWorker
├── whatsappWorker
├── reminderWorker
├── cleanupWorker
└── followupWorker
```

---

# Job Lifecycle

```text
Add Job

↓

Redis

↓

Worker Pick

↓

Process Job

↓

Success?

├── YES
│
└── Complete

NO
│
Retry
│
Fail
```

---

# Retry Strategy

Default:

```js
attempts: 3
```

Backoff:

```js
{
    type: "exponential",

    delay: 5000
}
```

Retry sequence:

```text
5 sec

10 sec

20 sec
```

---

# Delayed Jobs

Example

```js
await reminderQueue.add(

    "attendance-reminder",

    data,

    {

        delay: 1000 * 60 * 60 * 12

    }

);
```

---

# Priority Support

High

```text
payment_pending

system_alert
```

Medium

```text
booking_created
```

Low

```text
feedback_request
```

---

# Queue Configuration

Example

```js
{
    removeOnComplete: 100,

    removeOnFail: 100,

    attempts: 3
}
```

---

# Redis Architecture

```text
API Server

↓

Redis

↓

Workers
```

Redis acts as:

```text
Queue Broker

Cache Layer

Temporary Storage
```

---

# Worker Scaling

Single Worker

```text
1 Queue

↓

1 Worker
```

---

Horizontal Scaling

```text
notificationQueue

↓

3 Workers

↓

Parallel Processing
```

BullMQ automatically distributes jobs।

---

# Multi-User Support

Supports:

```text
100+

1000+

Users
```

Because heavy tasks never block graph execution।

---

# Failure Recovery

Worker crash:

```text
Job

↓

Redis

↓

New Worker

↓

Resume Processing
```

No data loss।

---

# Monitoring

Tool:

```text
Bull Board
```

Can monitor:

```text
completed jobs

failed jobs

active jobs

waiting jobs

delayed jobs
```

---

# Queue Ownership

| Queue             | Worker             |
| ----------------- | ------------------ |
| notificationQueue | notificationWorker |
| telegramQueue     | telegramWorker     |
| whatsappQueue     | whatsappWorker     |
| reminderQueue     | reminderWorker     |
| cleanupQueue      | cleanupWorker      |
| followupQueue     | followupWorker     |
| systemQueue       | systemWorker       |

---

# Synchronous Tasks

Should NOT use queue:

```text
availability check

payment status check

room information

settings lookup
```

These should return immediately।

---

# Asynchronous Tasks

Should use queue:

```text
telegram notification

reminders

cleanup

followup

image sending

document sending
```

---

# Queue Rules

### Never

```text
Graph

↓

Worker
```

---

### Never

```text
LLM

↓

Worker
```

---

### Always

```text
Tool

↓

Queue

↓

Worker
```

---

# Final Architecture

```text
User

↓

API Server

↓

Graph

↓

Tool

↓

Queue

↓

Redis

↓

Worker

↓

External Services
```

---

# Principles

```text
Fast Response

Background Processing

Retry Support

Delayed Jobs

Scalable

Fault Tolerant

Non Blocking

Horizontal Scaling
```

---

# Final Queue Tree

```text
queues/

notificationQueue
telegramQueue
whatsappQueue
reminderQueue
cleanupQueue
followupQueue
systemQueue
```

```text
workers/

notificationWorker
telegramWorker
whatsappWorker
reminderWorker
cleanupWorker
followupWorker
systemWorker
```

---

# Next Document

```text
11-whatsapp-architecture.md
```

এখানে WhatsApp Webhook, message lifecycle, media handling, thread mapping, session management এবং multi-user conversation flow define করা হবে।
