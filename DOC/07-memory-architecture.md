# 07-memory-architecture.md

---

# Purpose

Memory architecture-এর লক্ষ্য:

* Multi-user support
* Conversation resume
* Booking continuity
* Fast response
* Automatic cleanup
* Configurable retention

PDF অনুযায়ী Mira conversation মনে রাখবে এবং configurable period পরে memory clear হবে। Default retention 7 days। 

---

# Memory Philosophy

```text
Short-Term Memory
+
Long-Term Memory
+
Persistent Booking Records
+
Automatic Cleanup
```

Mira নিজে কোনো information invent করবে না।

সব memory derive হবে:

```text
Web App
Database
API
MCP Result
```

PDF memory rules-এর সাথে aligned। 

---

# Memory Layers

```text
User

↓

Short Memory

↓

Long Memory

↓

Booking Database
```

---

# High-Level Architecture

```text
Client

↓

ConversationState

↓

LangGraph Checkpointer

↓

Redis Cache

↓

PostgreSQL History

↓

Cleanup Worker
```

---

# Layer 1 — Short-Term Memory

Purpose:

Current conversation context।

Technology:

```text
LangGraph Checkpointer
```

Stores:

```text
messages

nextStep

current graph

runtime state
```

---

Example

```js
{
    threadId,

    messages,

    nextStep,

    metadata
}
```

---

Benefits

```text
Resume Support

Graph Continuation

Fast Access
```

---

# Thread Isolation

Every client has its own thread।

Example:

```text
whatsapp_880171111111

whatsapp_880181111111

whatsapp_880191111111
```

No memory collision।

Supports:

```text
100+

1000+

users
```

---

# Layer 2 — Redis Cache

Purpose:

Temporary fast storage।

Technology:

```text
Redis
```

Stores:

```text
session cache

tool cache

recent state
```

---

Example

```js
key:

state:whatsapp_88017xxxx

value:

{
    nextStep: "collectDuration"
}
```

---

TTL

Recommended:

```text
1 hour
```

Redis is not source of truth.

---

# Layer 3 — Long-Term Memory

Purpose:

Conversation history।

Technology:

```text
PostgreSQL
```

Stores:

```text
conversation history

important facts

booking context
```

---

Example

```js
{
    userId,

    bookingId,

    conversation,

    createdAt
}
```

---

Purpose

User যদি disconnect হয়:

```text
resume conversation
```

possible হবে।

---

# Layer 4 — Booking Database

Purpose:

Permanent business data।

Tables

```text
users

bookings

payments

rooms

room_slots

notifications
```

Never deleted automatically।

---

# Memory Hierarchy

```text
LangGraph

↓

Redis

↓

PostgreSQL

↓

Business Database
```

---

# Memory Folder

```text
packages/memory/

checkpointer/

history/

cache/

cleanup/

index.js
```

---

# checkpointer

Structure

```text
checkpointer/

postgresSaver.js

redisSaver.js

index.js
```

Purpose

Save graph state।

---

# history

Structure

```text
history/

saveConversation.js

loadConversation.js

index.js
```

Purpose

Conversation history।

---

# cache

Structure

```text
cache/

stateCache.js

toolCache.js

index.js
```

Purpose

Redis operations।

---

# cleanup

Structure

```text
cleanup/

cleanupMemory.js

cleanupConversation.js

index.js
```

Purpose

Expired memory remove।

---

# Memory State

Located in:

```js
ConversationState.memory
```

Structure

```js
memory: {

    shortTerm,

    longTerm

}
```

---

Example

```js
memory: {

    shortTerm: [

    ],

    longTerm: [

    ]

}
```

---

# Messages

LangGraph stores:

```js
messages: [

HumanMessage,

AIMessage,

ToolMessage

]
```

Example

```text
User:

Tomorrow room lagbe

↓

AI

↓

Tool

↓

AI
```

---

# Resume Flow

```text
Receive Message

↓

Find threadId

↓

Load Checkpoint

↓

Load State

↓

Continue Graph

↓

Reply
```

User disconnect হলেও graph restart হবে না।

---

# nextStep Recovery

Stored inside:

```js
state.nextStep
```

Example

```js
nextStep:

"paymentPending"
```

User 2 hours পরে ফিরে আসলে:

```text
paymentPending
```

step থেকেই শুরু হবে।

---

# Important Facts Memory

Example

```js
{
    preferredLanguage: "bn",

    preferredDuration: 4,

    lastBookingDate: "2026-07-12"
}
```

Used for:

```text
better experience
```

Not for business decisions।

---

# Retention Policy

Default

```text
7 days
```

PDF requirement অনুযায়ী retention configurable হবে। 

---

Config Source

```text
Dashboard Settings
```

Example

```js
settings: {

    retentionDays: 7

}
```

---

# Cleanup Flow

```text
Cron

↓

cleanupQueue

↓

Worker

↓

Memory Cleanup

↓

Delete Expired Conversations
```

Heavy work background-এ চলবে।

---

# Cleanup Rules

Delete:

```text
conversation history

short memory

cache
```

Keep:

```text
users

bookings

payments

rooms
```

Business records never removed automatically।

---

# Queue Architecture

```text
cleanupQueue

↓

cleanupWorker

↓

cleanupMemory()
```

Technology:

```text
BullMQ
```

---

# Memory Tool API

Functions

```text
saveMemory()

loadMemory()

updateMemory()

clearMemory()
```

---

Example

```js
await saveMemory({

    threadId,

    state

});
```

---

# Search Memory

Future Support

```text
semantic memory

vector memory

RAG

embeddings
```

Not required in V1.

Reason:

Booking workflow system doesn't need vector memory.

---

# Recommended V1 Stack

| Layer        | Technology             |
| ------------ | ---------------------- |
| Short Memory | LangGraph Checkpointer |
| Cache        | Redis                  |
| History      | PostgreSQL             |
| Queue        | BullMQ                 |
| Cleanup      | Worker                 |
| Retention    | Dashboard Config       |

---

# Architecture Principles

```text
Thread Isolated

Fast Access

No Memory Collision

Auto Cleanup

Persistent Booking Data

No Vector DB

No RAG

Configurable Retention
```

---

# Final Memory Architecture

```text
User

↓

ConversationState

↓

LangGraph Checkpointer

↓

Redis Cache

↓

PostgreSQL History

↓

Business Database

↓

Cleanup Worker
```

---

# Next Document

```text
08-database-architecture.md
```

এখানে Prisma schema, tables, relationships, indexes, repositories এবং booking database design define করা হবে।
