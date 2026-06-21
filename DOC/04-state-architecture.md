# 04-state-architecture.md

---

# Purpose

State Architecture-এর উদ্দেশ্য হলো:

* Multiple clients handle করা
* Shared graph execution
* Memory maintain করা
* Resume support
* Thread isolation
* Fast execution

সব graph একই state share করবে।

```text
One State
Multiple Graphs
```

---

# Design Principles

### Single Source Of Truth

পুরো agent-এর জন্য একটি state থাকবে।

```js
ConversationState
```

---

### Thread Isolation

প্রতিটি client-এর state completely independent হবে।

```text
client_1
client_2
client_3
client_4
```

একজনের conversation অন্যজনের সাথে mix হবে না।

---

### Shared State

সব graph access করতে পারবে।

```text
bookingGraph
paymentGraph
supportGraph
followupGraph
notificationGraph
```

↓

```js
ConversationState
```

---

# State Flow

```text
User Message

↓
Load State

↓
Run Graph

↓
Update State

↓
Save Memory

↓
Return Response
```

---

# Main State

```js
ConversationState
```

---

Structure

```js
{
    threadId,

    client,

    language,

    booking,

    availability,

    payment,

    support,

    memory,

    session,

    settings,

    messages,

    metadata,

    nextStep
}
```

---

# threadId

Unique conversation identifier।

Example:

```js
threadId: "whatsapp_88017xxxxxxx"
```

Used for:

* Checkpointer
* Memory
* Resume
* Parallel users

---

# Client State

```js
client
```

Structure

```js
client: {
    id,
    name,
    phone,
    channel
}
```

Example

```js
client: {
    id: "u_001",
    name: "Ratul",
    phone: "88017xxxx",
    channel: "whatsapp"
}
```

---

# Language State

Requirement অনুযায়ী user যে ভাষায় কথা বলবে Mira সেই ভাষায় উত্তর দিবে। 

Structure

```js
language: {
    code,
    detected
}
```

Example

```js
language: {
    code: "bn",
    detected: true
}
```

Possible values

```text
bn
en
hi
ar
```

---

# Booking State

সব booking information এখানে থাকবে।

```js
booking
```

Structure

```js
booking: {
    roomId,

    date,

    startTime,

    endTime,

    duration,

    status
}
```

Example

```js
booking: {
    roomId: null,
    date: "2026-07-10",
    startTime: "12:00",
    endTime: "16:00",
    duration: 4,
    status: "pending"
}
```

---

Possible Status

```text
pending
available
reserved
completed
cancelled
```

---

# Availability State

```js
availability
```

Structure

```js
availability: {
    checked,
    available,
    suggestedSlots
}
```

Example

```js
availability: {
    checked: true,
    available: false,

    suggestedSlots: [
        "14:00-18:00",
        "18:00-22:00"
    ]
}
```

---

# Payment State

```js
payment
```

Structure

```js
payment: {
    status,
    transactionId,
    verified
}
```

Example

```js
payment: {
    status: "pending",
    transactionId: null,
    verified: false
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

# Support State

```js
support
```

Structure

```js
support: {
    officeOpen,
    supportNumber
}
```

Example

```js
support: {
    officeOpen: true,
    supportNumber: "+8801xxxxxxx"
}
```

---

# Memory State

Conversation history।

```js
memory
```

Structure

```js
memory: {
    shortTerm,
    longTerm
}
```

---

Short Term

LangGraph Checkpointer।

```js
memory: {
    shortTerm: []
}
```

---

Long Term

Database history।

```js
memory: {
    longTerm: []
}
```

---

# Session State

Runtime information।

```js
session
```

Structure

```js
session: {
    startedAt,
    updatedAt
}
```

Example

```js
session: {
    startedAt: Date,
    updatedAt: Date
}
```

---

# Settings State

Dashboard driven configuration।

```js
settings
```

Structure

```js
settings: {
    retentionDays,
    officeHours
}
```

Example

```js
settings: {
    retentionDays: 7,
    officeHours: {
        start: "07:00",
        end: "24:00"
    }
}
```

PDF অনুযায়ী retention configurable হবে এবং office hour maintain করতে হবে।  

---

# Messages State

LangGraph messages।

```js
messages
```

Structure

```js
messages: [
    HumanMessage,
    AIMessage,
    ToolMessage
]
```

---

Example

```js
messages: [
    HumanMessage,
    AIMessage,
    ToolMessage,
    AIMessage
]
```

---

# Metadata State

Internal runtime data।

```js
metadata
```

Structure

```js
metadata: {
    graph,
    node,
    retryCount
}
```

Example

```js
metadata: {
    graph: "bookingGraph",
    node: "availabilityNode",
    retryCount: 0
}
```

---

# nextStep

সবচেয়ে গুরুত্বপূর্ণ field।

এটা graph resume support দিবে।

Example

```js
nextStep: "collectDate"
```

Possible values

```text
collectDate

collectDuration

checkAvailability

suggestAlternative

paymentPending

bookingConfirmed

completed
```

---

# State Lifecycle

```text
Create State

↓

Update State

↓

Save State

↓

Resume State

↓

Delete State
```

---

# State Persistence

Short-term

```text
LangGraph Checkpointer
```

Long-term

```text
PostgreSQL
```

Cache

```text
Redis
```

---

# State Ownership

| Graph             | Own State |
| ----------------- | --------- |
| bookingGraph      | booking   |
| paymentGraph      | payment   |
| supportGraph      | support   |
| followupGraph     | memory    |
| notificationGraph | metadata  |

সব graph পুরো state access করতে পারবে, কিন্তু primary responsibility আলাদা থাকবে।

---

# State Rules

### No Global Variables

সব state ConversationState-এর মধ্যে থাকবে।

---

### Immutable Updates

সবসময়:

```js
return {
    ...state,
    booking: updatedBooking
}
```

---

### Never Store Static Information

সব data আসবে:

```text
Database

API

MCP

Dashboard Settings
```

PDF-এর memory rules অনুযায়ী agent নিজে তথ্য তৈরি করবে না। 

---

# Final State Model

```text
ConversationState

├── threadId
├── client
├── language
├── booking
├── availability
├── payment
├── support
├── memory
├── session
├── settings
├── messages
├── metadata
└── nextStep
```

---

# Next Document

```text
05-graph-architecture.md
```

এখানে bookingGraph, paymentGraph, supportGraph, followupGraph, notificationGraph, nodes, edges, conditional routing এবং graph execution flow define করা হবে।
