# 05-graph-architecture.md

---

# Purpose

Graph layer Mira Agent-এর conversation orchestration system।

Graph-এর কাজ:

* Flow control
* State transition
* Routing
* Tool execution trigger

Graph-এর ভিতরে business logic থাকবে না।

```text
Graph
    ↓
Tools
    ↓
Database / MCP
```

---

# Graph Philosophy

```text
One Main Agent

Multiple Graphs

Shared State

Conditional Routing

No Sub Agents

No Business Logic
```

---

# Graph List

```text
packages/graphs/

bookingGraph/
paymentGraph/
supportGraph/
followupGraph/
notificationGraph/
```

---

# High-Level Architecture

```text
                Mira
                  │
         Graph Router Node
                  │
      ┌───────────┼───────────┐
      │           │           │
 booking      support      payment
  Graph         Graph        Graph
      │           │           │
      └───────────┼───────────┘
                  │
          notificationGraph
                  │
            followupGraph
```

---

# Graph Router

Main entry point।

File:

```text
graphRouter.js
```

Responsibility:

Determine which graph should run.

Example:

```js
if (booking intent)
    bookingGraph

if (payment intent)
    paymentGraph

if (support intent)
    supportGraph
```

---

# bookingGraph

Main booking flow।

Directory:

```text
bookingGraph/

nodes/
edges/

bookingGraph.js
```

---

## Nodes

```text
collectDateNode

collectDurationNode

availabilityNode

suggestAlternativeNode

paymentCheckNode

bookingNode

confirmationNode
```

---

# Booking Flow

```text
START

↓

collectDateNode

↓

collectDurationNode

↓

availabilityNode

↓

Available ?
```

---

### YES

```text
paymentCheckNode

↓

bookingNode

↓

confirmationNode

↓

END
```

---

### NO

```text
suggestAlternativeNode

↓

collectDurationNode

↓

availabilityNode
```

---

# Complete Flow

```text
START
 ↓

collectDate

 ↓

collectDuration

 ↓

availability

 ↓

Available?

 ├── NO
 │
 │ suggestAlternative
 │
 └── YES
      ↓

paymentCheck

 ↓

booking

 ↓

confirmation

 ↓

END
```

PDF booking flow-এর সাথে align করবে। 

---

# paymentGraph

Purpose:

Payment verification।

Directory:

```text
paymentGraph/

nodes/
edges/

paymentGraph.js
```

---

## Nodes

```text
paymentStatusNode

verifyPaymentNode

adminContactNode

waitPaymentNode
```

---

# Flow

```text
START

↓

paymentStatusNode

↓

Verified?
```

---

YES

```text
verifyPaymentNode

↓

END
```

---

NO

```text
adminContactNode

↓

waitPaymentNode

↓

END
```

PDF requirement অনুযায়ী payment pending হলে admin contact দিতে হবে। 

---

# supportGraph

Purpose:

General support।

---

Nodes

```text
officeHourNode

afterMidnightNode

faqNode
```

---

Flow

```text
START

↓

officeHourNode

↓

Office Open?
```

---

YES

```text
faqNode

↓

END
```

---

NO

```text
afterMidnightNode

↓

END
```

PDF অনুযায়ী 12 AM-এর পরে special response থাকবে। 

---

# followupGraph

Purpose:

Post-booking actions।

---

Nodes

```text
bookingReminderNode

paymentReminderNode

attendanceInstructionNode
```

---

Flow

```text
START

↓

Booking Complete?

↓

attendanceInstructionNode

↓

END
```

PDF অনুযায়ী booking complete হলে NID এবং required documents-এর কথা জানাতে হবে। 

---

# notificationGraph

Purpose:

Admin communication।

---

Nodes

```text
paymentPendingNotificationNode

bookingCreatedNotificationNode

paymentConfirmedNotificationNode
```

---

Flow

```text
START

↓

Event Trigger

↓

Select Notification Node

↓

Telegram Tool

↓

END
```

---

# Graph Folder Structure

```text
bookingGraph/

nodes/
edges/

bookingGraph.js

index.js
```

---

# Nodes

```text
nodes/

collectDateNode.js

collectDurationNode.js

availabilityNode.js

suggestAlternativeNode.js

paymentCheckNode.js

bookingNode.js

confirmationNode.js
```

---

# Edges

```text
edges/

bookingEdges.js
```

---

# Node Responsibility

Node-এর কাজ:

* Read state
* Call tools
* Update state
* Return state

Node-এর ভিতরে business logic থাকবে না।

---

Example

```js
async function availabilityNode(state) {

    const availability =
        await availabilityTool(state);

    return {

        ...state,

        availability

    };

}
```

---

# Conditional Edges

Example

```text
availabilityNode

↓

available?
```

YES

```text
paymentCheckNode
```

NO

```text
suggestAlternativeNode
```

---

# State Ownership

| Graph             | Primary State |
| ----------------- | ------------- |
| bookingGraph      | booking       |
| paymentGraph      | payment       |
| supportGraph      | support       |
| followupGraph     | memory        |
| notificationGraph | metadata      |

All graphs can access the whole ConversationState.

---

# Graph Switching

Graph transition allowed।

Example:

```text
bookingGraph

↓

paymentGraph

↓

notificationGraph

↓

followupGraph
```

---

# Parallel Graph Execution

Not recommended.

Reason:

```text
Simple Workflow

Fast Response

Less Complexity

Easy Debugging
```

Single active graph per thread।

---

# Retry Strategy

Every node:

```text
retryCount = 3
```

Failure:

```text
Node Retry

↓

Fallback Response

↓

END
```

---

# Graph Execution Lifecycle

```text
Receive Message

↓

Load State

↓

Route Graph

↓

Execute Node

↓

Call Tool

↓

Update State

↓

Save Memory

↓

Return Response
```

---

# Future Graphs

Later we may add:

```text
analyticsGraph

feedbackGraph

crmGraph

calendarGraph

voiceGraph

imageGraph
```

Without changing existing graphs.

---

# Architecture Principles

```text
Thin Graph

Fat Tools

Shared State

Conditional Routing

No Circular Graph

No Business Logic In Nodes

Sequential Execution
```

---

# Final Graph Tree

```text
graphs/

bookingGraph
│
├── nodes
├── edges
└── bookingGraph.js

paymentGraph
│
├── nodes
├── edges
└── paymentGraph.js

supportGraph
│
├── nodes
├── edges
└── supportGraph.js

followupGraph
│
├── nodes
├── edges
└── followupGraph.js

notificationGraph
│
├── nodes
├── edges
└── notificationGraph.js
```

---

# Next Document

```text
06-tool-architecture.md
```

এখানে Mira-এর পুরো business layer define করা হবে, কারণ আসল intelligence graph-এর মধ্যে না, tools-এর মধ্যে থাকবে।
