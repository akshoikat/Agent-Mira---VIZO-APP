# 08-database-architecture.md

---

# Purpose

Database layer Mira Agent-এর persistent storage।

Responsibilities:

* User management
* Room management
* Booking records
* Payment status
* Conversation history
* Notifications
* Settings
* Memory retention

Database business logic handle করবে না।

সব access হবে:

```text
Tool
 ↓
Repository
 ↓
Prisma
 ↓
PostgreSQL
```

---

# Database Stack

| Layer      | Technology |
| ---------- | ---------- |
| Database   | PostgreSQL |
| ORM        | Prisma     |
| Validation | Zod        |
| Cache      | Redis      |
| Queue      | BullMQ     |

---

# Architecture

```text
Graph

↓

Tool

↓

Repository

↓

Prisma

↓

PostgreSQL
```

Tools কখনো Prisma directly call করবে না।

---

# Folder Structure

```text
packages/db/

prisma/

repositories/

client.js

index.js
```

---

# Prisma

```text
prisma/

schema.prisma

migrations/

seed.js
```

---

# Repository Layer

```text
repositories/

userRepository.js

bookingRepository.js

paymentRepository.js

roomRepository.js

notificationRepository.js

settingsRepository.js

conversationRepository.js
```

---

# Entity Relationship

```text
User

│

├── Bookings

├── Payments

├── Conversations

└── Notifications
```

---

# Main Tables

```text
users

rooms

room_slots

bookings

payments

conversations

notifications

admins

settings
```

---

# users Table

Purpose:

Client information।

---

Fields

```prisma
id

name

phone

language

channel

createdAt

updatedAt
```

---

Example

```json
{
  "id": "u_001",
  "name": "Ratul",
  "phone": "88017xxxx",
  "language": "bn",
  "channel": "whatsapp"
}
```

---

Index

```prisma
@@unique([phone])
```

---

Relationship

```text
User

↓

Many Bookings

↓

Many Conversations
```

---

# rooms Table

Purpose:

Room master data।

---

Fields

```prisma
id

name

capacity

description

active

createdAt
```

---

Example

```json
{
  "name": "Room A",
  "capacity": 6
}
```

---

Relationship

```text
Room

↓

Many Slots

↓

Many Bookings
```

---

# room_slots Table

Purpose:

Available time slots।

---

Fields

```prisma
id

roomId

date

startTime

endTime

status
```

---

Status

```text
available

reserved

blocked
```

---

Example

```json
{
  "date": "2026-07-15",
  "startTime": "12:00",
  "endTime": "16:00",
  "status": "available"
}
```

---

Relationship

```text
Room

↓

Room Slots
```

---

# bookings Table

Purpose:

Booking records।

---

Fields

```prisma
id

userId

roomId

slotId

date

duration

status

createdAt

updatedAt
```

---

Status

```text
pending

confirmed

completed

cancelled
```

---

Example

```json
{
  "id": "BK001",
  "status": "confirmed"
}
```

---

Relationship

```text
Booking

↓

Payment

↓

User

↓

Room
```

---

# payments Table

Purpose:

Payment status।

---

Fields

```prisma
id

bookingId

transactionId

amount

status

verified

createdAt
```

---

Status

```text
pending

paid

failed

cancelled
```

---

Example

```json
{
  "transactionId": "TX123",
  "status": "paid",
  "verified": true
}
```

---

# conversations Table

Purpose:

Long-term memory।

---

Fields

```prisma
id

userId

threadId

messages

expiresAt

createdAt
```

---

Purpose

Conversation resume।

---

Thread Example

```text
whatsapp_88017xxxx
```

---

Retention

Default:

```text
7 days
```

PDF requirement অনুযায়ী configurable retention থাকবে। 

---

# notifications Table

Purpose:

Event tracking।

---

Fields

```prisma
id

userId

type

status

payload

createdAt
```

---

Types

```text
booking_created

payment_pending

payment_confirmed

booking_completed
```

---

# admins Table

Purpose:

Admin information।

---

Fields

```prisma
id

name

telegramId

phone

role
```

---

Relationship

```text
Admin

↓

Notification
```

---

# settings Table

Purpose:

Dynamic configuration।

---

Fields

```prisma
id

key

value

updatedAt
```

---

Examples

```text
retention_days

office_start

office_end

support_number

payment_methods

telegram_bot_token

whatsapp_token
```

Nothing hardcoded।

Everything dashboard driven।

---

# Prisma Schema Relationship

```text
User

│

├── Booking

│       │

│       └── Payment

│

├── Conversation

│

└── Notification
```

---

# Index Strategy

### users

```prisma
phone
```

---

### bookings

```prisma
userId

roomId

status
```

---

### payments

```prisma
transactionId

bookingId
```

---

### conversations

```prisma
threadId

expiresAt
```

---

### room_slots

```prisma
roomId

date
```

---

# Soft Delete

Recommended:

```prisma
deletedAt
```

for:

```text
rooms

bookings

users
```

Avoid hard delete।

---

# Repository Pattern

Example

```text
bookingTool

↓

BookingRepository

↓

Prisma

↓

PostgreSQL
```

---

# Example Repository

```js
class BookingRepository {

    create()

    findById()

    update()

    cancel()

}
```

---

# Database Rules

### Never

```text
Graph → Prisma
```

---

### Never

```text
Tool → Prisma
```

---

### Always

```text
Tool

↓

Repository

↓

Prisma
```

---

# Cleanup Policy

Delete:

```text
conversations
```

after retention period।

Keep forever:

```text
users

bookings

payments

rooms
```

Business records shouldn't disappear automatically।

---

# Future Tables

V2

```text
feedbacks

analytics

voice_messages

attachments

crm_contacts

calendar_events

audit_logs
```

---

# Final Database Tree

```text
users

rooms
│
└── room_slots

bookings
│
└── payments

conversations

notifications

admins

settings
```

---

# Architecture Principles

```text
Repository Pattern

No Direct Prisma Access

Indexed Queries

Soft Delete

Thread Based Memory

Dashboard Driven Settings

Persistent Business Data
```

---

# Next Document

```text
09-mcp-architecture.md
```

এখানে Mira-এর MCP servers, tools exposure, external API access, dynamic data flow এবং MCP communication design define করা হবে।
