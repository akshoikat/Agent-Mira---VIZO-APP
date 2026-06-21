# 06-tool-architecture.md

---

# Purpose

Tool Layer হলো Mira Agent-এর business layer।

Graph শুধু flow control করবে।

সমস্ত business logic, validation, API call, database operation, MCP communication tools-এর ভিতরে থাকবে।

```text
Graph
 ↓
Tool
 ↓
DB / MCP / API
```

---

# Tool Philosophy

```text
Thin Graph

Fat Tools

Pure Functions

Reusable

Independent

Testable
```

Tool কখনো Graph import করবে না।

---

# Tool Categories

```text
tools/

booking/
payment/
availability/
notification/
memory/
support/
settings/
whatsapp/
telegram/
user/
language/
room/
system/
```

---

# High-Level Architecture

```text
Node
 ↓
Tool
 ↓
Repository
 ↓
Database

or

Node
 ↓
Tool
 ↓
MCP
 ↓
External System
```

---

# Tool Folder Structure

```text
packages/tools/

availabilityTool/
bookingTool/
paymentTool/
roomTool/
notificationTool/
memoryTool/
settingsTool/
supportTool/
telegramTool/
whatsappTool/
languageTool/
userTool/
systemTool/
```

---

Example

```text
availabilityTool/

availabilityTool.js
availabilitySchema.js
availabilityMapper.js

index.js
```

---

# Tool Responsibilities

Tool করবে:

* Validation
* Business logic
* Database query
* API call
* MCP call
* Error handling
* Data transformation

Tool করবে না:

* Graph routing
* State creation
* Memory checkpoint

---

# availabilityTool

Purpose:

Room available কিনা check করা।

---

Flow

```text
State

↓

availabilityTool

↓

Room MCP

↓

Booking Database

↓

Result
```

---

Return

```js
{
    checked: true,
    available: true,
    suggestedSlots: []
}
```

---

Folder

```text
availabilityTool/

availabilityTool.js
availabilitySchema.js
index.js
```

---

# bookingTool

Purpose:

Booking create করা।

---

Flow

```text
bookingTool

↓

Validate

↓

Booking Repository

↓

Database

↓

Success
```

---

Return

```js
{
    bookingId,
    status
}
```

---

Folder

```text
bookingTool/

bookingTool.js
bookingSchema.js
index.js
```

---

# paymentTool

Purpose:

Payment status check।

---

Flow

```text
paymentTool

↓

Payment MCP

↓

Payment API

↓

Result
```

---

Return

```js
{
    status,
    verified
}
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

# roomTool

Purpose:

Room information load করা।

---

Return

```js
{
    roomId,
    name,
    capacity
}
```

---

# supportTool

Purpose:

Support information।

---

Return

```js
{
    supportNumber,
    officeHours
}
```

---

PDF অনুযায়ী office hour dashboard controlled হবে। 

---

# notificationTool

Purpose:

Event trigger।

---

Events

```text
payment_pending

payment_confirmed

booking_created

booking_completed
```

---

Flow

```text
notificationTool

↓

Queue

↓

Worker

↓

Telegram
```

Heavy task main graph block করবে না।

---

# telegramTool

Purpose:

Admin notification।

---

Functions

```text
sendMessage()

sendBookingAlert()

sendPaymentAlert()

sendSystemAlert()
```

---

Flow

```text
telegramTool

↓

Telegram Bot API

↓

Admin
```

---

# whatsappTool

Purpose:

Client communication।

---

Functions

```text
sendMessage()

sendImage()

sendDocument()

receiveMessage()
```

---

Flow

```text
whatsappTool

↓

WhatsApp API

↓

Client
```

---

# memoryTool

Purpose:

Conversation history।

---

Functions

```text
saveMemory()

loadMemory()

clearMemory()
```

---

Flow

```text
memoryTool

↓

Postgres

↓

Redis

↓

LangGraph Saver
```

---

# settingsTool

Purpose:

Dynamic configuration।

---

Functions

```text
getAgentSettings()

getOfficeHours()

getRetentionDays()

getApiKeys()
```

---

Everything dashboard driven।

No hardcoded values।

---

# languageTool

Purpose:

User language detect করা।

---

Return

```js
{
    code: "bn"
}
```

---

PDF requirement:

User যে language-এ কথা বলবে Mira সেই language-এ reply করবে। 

---

# userTool

Purpose:

User information।

---

Functions

```text
findUser()

createUser()

updateUser()
```

---

# systemTool

Purpose:

Internal utilities।

---

Functions

```text
getCurrentTime()

generateBookingId()

generateThreadId()

formatDate()
```

---

# Tool Dependencies

Allowed

```text
Tool
 ↓
Repository
 ↓
Database
```

Allowed

```text
Tool
 ↓
MCP
```

Allowed

```text
Tool
 ↓
External API
```

Forbidden

```text
Tool
 ↓
Graph
```

Forbidden

```text
Tool
 ↓
Tool
 ↓
Tool
 ↓
Tool
```

Tool chaining খুব deep করা যাবে না।

---

# Tool Execution Pattern

```js
async function bookingTool(input) {

    validate(input);

    const booking =
        await bookingRepository.create(input);

    return booking;

}
```

---

# Error Pattern

Always return:

```js
{
    success,
    data,
    error
}
```

Example

```js
{
    success: true,

    data: booking,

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

# Tool Schema

Using:

```text
Zod
```

Example

```js
bookingSchema.js

availabilitySchema.js

paymentSchema.js
```

---

# Repository Layer

Tools never access Prisma directly.

Architecture:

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

# Async Jobs

Tool

↓

Queue

↓

Worker

↓

External Service

Example:

```text
notificationTool

↓

notificationQueue

↓

Worker

↓

telegramTool
```

---

# Tool Ownership

| Tool             | Domain                |
| ---------------- | --------------------- |
| availabilityTool | Room availability     |
| bookingTool      | Booking creation      |
| paymentTool      | Payment verification  |
| roomTool         | Room data             |
| supportTool      | Support information   |
| notificationTool | Events                |
| telegramTool     | Admin communication   |
| whatsappTool     | Client communication  |
| memoryTool       | Conversation history  |
| settingsTool     | Dynamic configuration |
| languageTool     | Language detection    |
| userTool         | User management       |
| systemTool       | Utilities             |

---

# Tool Principles

```text
Pure Functions

Reusable

Stateless

Independent

No Graph Knowledge

No Hardcoded Data

Repository Pattern

Schema Validation

Queue Heavy Tasks
```

---

# Final Tool Tree

```text
tools/

availabilityTool
bookingTool
paymentTool
roomTool
supportTool
notificationTool
telegramTool
whatsappTool
memoryTool
settingsTool
languageTool
userTool
systemTool
```

---

# Next Document

```text
07-memory-architecture.md
```

এখানে short-term memory, long-term memory, LangGraph checkpointer, Redis cache, PostgreSQL history, retention policy এবং 7-day cleanup mechanism define করা হবে।
