# 12-telegram-architecture.md

---

# Purpose

Telegram Architecture-এর উদ্দেশ্য হলো:

* Admin communication
* System alerts
* Booking notifications
* Payment notifications
* Manual intervention
* Monitoring

PDF requirement অনুযায়ী Admin Telegram-এর মাধ্যমে communicate করবে। 

---

# Philosophy

```text
Client → WhatsApp

Admin → Telegram
```

Telegram client communication channel না।

Telegram শুধুমাত্র:

* Notifications
* Alerts
* Admin commands
* Monitoring

এর জন্য ব্যবহৃত হবে।

---

# High-Level Architecture

```text
Event

↓

notificationTool

↓

telegramQueue

↓

telegramWorker

↓

telegramTool

↓

Telegram Bot API

↓

Admin
```

---

# Folder Structure

```text
packages/

gateways/

telegram/

sendMessage.js

sendBookingAlert.js

sendPaymentAlert.js

sendSystemAlert.js

commandHandler.js

botHandler.js

index.js
```

---

# Main Components

```text
Telegram Bot

Command Handler

Alert Sender

Worker

Queue
```

---

# Architecture

```text
Graph

↓

Tool

↓

Queue

↓

Worker

↓

telegramTool

↓

Telegram Bot API

↓

Admin
```

---

# Why Queue?

Admin notifications কখনো chat flow block করবে না।

Bad:

```text
Graph

↓

Telegram API
```

Good:

```text
Graph

↓

Queue

↓

Worker

↓

Telegram API
```

---

# Event Sources

Events generated from:

```text
bookingGraph

paymentGraph

followupGraph

systemGraph
```

---

# Supported Alerts

```text
booking_created

payment_pending

payment_confirmed

booking_completed

system_error

worker_failed
```

---

# booking_created

Flow

```text
Booking Complete

↓

notificationTool

↓

telegramQueue

↓

telegramWorker

↓

Telegram Bot
```

---

Message Example

```text
New Booking

Booking ID: BK001

User: Ratul

Date: 10 July

Duration: 4 Hours
```

---

# payment_pending

Purpose

Manual verification support।

Flow

```text
Payment Pending

↓

notificationTool

↓

telegramQueue

↓

Admin
```

PDF requirement অনুযায়ী payment সমস্যা হলে admin contact provide করতে হবে। 

---

# payment_confirmed

Flow

```text
Payment Verified

↓

telegramQueue

↓

Admin
```

---

# booking_completed

Flow

```text
Booking Finished

↓

Followup Graph

↓

notificationTool

↓

Telegram
```

---

# system_error

Purpose

Critical failures।

Examples

```text
Database down

Redis unavailable

Worker crash

Webhook failure
```

Priority:

```text
HIGH
```

---

# worker_failed

Flow

```text
Job Failed

↓

telegramQueue

↓

Admin Alert
```

---

# telegramQueue

Purpose

Telegram related jobs।

---

Job Example

```js
{
    type: "payment_pending",

    bookingId: "BK001"
}
```

---

# telegramWorker

Location

```text
apps/worker/src/workers/
```

File

```text
telegramWorker.js
```

Purpose

Process Telegram jobs।

---

Flow

```text
Redis

↓

telegramWorker

↓

telegramTool

↓

Telegram Bot API
```

---

# telegramTool

Location

```text
packages/tools/telegramTool/
```

Functions

```text
sendMessage()

sendBookingAlert()

sendPaymentAlert()

sendSystemAlert()

sendWorkerAlert()
```

---

# botHandler

Purpose

Receive commands from Admin.

File

```text
botHandler.js
```

---

# Command Flow

```text
Admin

↓

Telegram Bot

↓

Command Handler

↓

API Server

↓

Response
```

---

# Supported Commands

```text
/status

/bookings

/payments

/errors

/help
```

---

# /status

Returns:

```text
API Status

Redis Status

Worker Status

Database Status
```

---

# /bookings

Returns:

```text
Today's Bookings

Pending Bookings

Completed Bookings
```

---

# /payments

Returns

```text
Pending Payments

Failed Payments

Verified Payments
```

---

# /errors

Returns

```text
Latest Errors

Failed Jobs

Retry Count
```

---

# /help

Returns

```text
Available Commands
```

---

# Admin Table

```text
admins
```

Fields

```text
id

name

telegramId

role
```

---

# Authorization

Only registered admins can use commands.

Flow

```text
Command

↓

Find telegramId

↓

admins table

↓

Authorized?
```

---

YES

```text
Execute Command
```

---

NO

```text
Reject
```

---

# Multi Admin Support

Supports:

```text
Owner

Manager

Support Team
```

Example

```text
admin_1

admin_2

admin_3
```

Same alert can go to multiple admins.

---

# Broadcast Flow

```text
Event

↓

telegramQueue

↓

telegramWorker

↓

Admin 1

Admin 2

Admin 3
```

---

# Retry Strategy

Attempts

```js
3
```

Backoff

```text
5 sec

10 sec

20 sec
```

---

# Priority Levels

HIGH

```text
system_error

worker_failed
```

---

MEDIUM

```text
payment_pending
```

---

LOW

```text
booking_completed
```

---

# Message Format

Recommended

```text
━━━━━━━━━━

Event

Details

Timestamp

━━━━━━━━━━
```

---

# Logging

Store

```text
telegramId

messageId

status

timestamp

retryCount
```

Purpose

```text
Debugging

Audit

Monitoring
```

---

# Monitoring

Worker monitors:

```text
Failed jobs

Retries

Queue length

Telegram API failures
```

---

# Failure Recovery

Telegram API unavailable

```text
telegramWorker

↓

Retry

↓

Redis

↓

Resume
```

No event loss।

---

# Complete Flow

```text
Graph

↓

notificationTool

↓

telegramQueue

↓

Redis

↓

telegramWorker

↓

telegramTool

↓

Telegram Bot API

↓

Admin
```

---

# Gateway Tree

```text
gateways/

telegram/

sendMessage.js

sendBookingAlert.js

sendPaymentAlert.js

sendSystemAlert.js

commandHandler.js

botHandler.js

index.js
```

---

# Principles

```text
Asynchronous

Queue Based

Non Blocking

Retry Support

Multi Admin

Authorized Commands

High Availability

Fault Tolerant
```

---

# Final Architecture

```text
Event

↓

Tool

↓

Queue

↓

Worker

↓

Telegram Bot

↓

Admin
```

---

# Next Document

```text
13-dashboard-architecture.md
```

এখানে React dashboard, settings management, prompt customization, API keys, room management এবং configuration system define করা হবে।
