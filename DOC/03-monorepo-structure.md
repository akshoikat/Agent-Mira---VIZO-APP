# 03-monorepo-structure.md

---

# Purpose

Mira project একটি Turborepo-based monorepo architecture follow করবে।

Goal:

* Modular development
* Independent services
* Shared packages
* Clean dependency flow
* High scalability
* Easy maintenance

---

# Root Structure

```text
mira-agent/

apps/
packages/
docs/

.env
.env.example

turbo.json
package.json
pnpm-workspace.yaml

README.md
```

---

# apps

Apps folder-এর ভিতরে executable services থাকবে।

```text
apps/

dashboard-web/
api-server/
worker/
```

---

# dashboard-web

Purpose:

Admin control panel।

Technology:

```text
React
Tailwind
```

Responsibilities:

* Agent settings
* API settings
* Room management
* Prompt customization
* Memory settings
* Integrations
* Theme settings

---

Structure

```text
apps/dashboard-web/

src/

components/
pages/
hooks/
services/
store/
utils/

public/

package.json
vite.config.js
```

---

# api-server

Main application server।

সব graph execution এখানে হবে।

Technology:

```text
Node.js
Express
LangGraph
```

---

Structure

```text
apps/api-server/

src/

controllers/
routes/
middlewares/
services/
webhooks/
server.js

package.json
```

---

# worker

Background jobs handle করবে।

Technology:

```text
BullMQ
Redis
```

---

Structure

```text
apps/worker/

src/

queues/
jobs/
workers/

worker.js

package.json
```

---

# packages

Packages folder-এ reusable modules থাকবে।

```text
packages/

graphs/
states/
tools/
memory/
mcp/
db/
queues/
gateways/
prompts/
config/
shared/
types/
```

---

# graphs

Conversation flow।

```text
packages/graphs/

bookingGraph/
paymentGraph/
supportGraph/
followupGraph/
notificationGraph/
```

---

Booking Graph example

```text
bookingGraph/

nodes/
edges/

bookingGraph.js
index.js
```

---

Nodes

```text
nodes/

collectDateNode.js
collectDurationNode.js
availabilityNode.js
paymentNode.js
bookingNode.js
completeNode.js
```

---

Edges

```text
edges/

bookingEdges.js
```

---

# states

Shared states।

```text
packages/states/

conversationState.js
bookingState.js
paymentState.js
memoryState.js

index.js
```

---

# tools

Business logic layer।

```text
packages/tools/

availabilityTool/
bookingTool/
paymentTool/
memoryTool/
notificationTool/
telegramTool/
whatsappTool/
configTool/
settingsTool/
supportTool/
```

---

Example

```text
availabilityTool/

availabilityTool.js
availabilitySchema.js

index.js
```

---

# memory

Memory system।

```text
packages/memory/

checkpointer/
history/
cleanup/
```

---

Structure

```text
memory/

checkpointer/

postgresSaver.js

history/

conversationHistory.js

cleanup/

cleanupMemory.js
```

---

# mcp

MCP servers।

```text
packages/mcp/

booking-mcp/
payment-mcp/
room-mcp/
settings-mcp/
notification-mcp/
```

---

Example

```text
booking-mcp/

server.js
tools/

getBookingTool.js
createBookingTool.js

index.js
```

---

# db

Database layer।

```text
packages/db/

prisma/

schema.prisma

repositories/

userRepository.js
bookingRepository.js
paymentRepository.js

client.js

index.js
```

---

# queues

BullMQ queue definitions।

```text
packages/queues/

telegramQueue.js
whatsappQueue.js
reminderQueue.js
cleanupQueue.js
notificationQueue.js

index.js
```

---

# gateways

External communication।

```text
packages/gateways/

whatsapp/
telegram/
```

---

WhatsApp

```text
whatsapp/

receiveMessage.js
sendMessage.js
webhookHandler.js

index.js
```

---

Telegram

```text
telegram/

sendNotification.js
botHandler.js

index.js
```

---

# prompts

Agent prompts।

```text
packages/prompts/

systemPrompt.js
bookingPrompt.js
paymentPrompt.js
supportPrompt.js
followupPrompt.js

index.js
```

---

# config

Application configs।

```text
packages/config/

env.js
constants.js

index.js
```

---

# shared

Common utilities।

```text
packages/shared/

logger/
helpers/
validators/
errors/
constants/
```

---

Example

```text
shared/

logger/

logger.js

helpers/

formatDate.js

validators/

phoneValidator.js

errors/

AppError.js
```

---

# types

Common schemas।

```text
packages/types/

bookingSchema.js
paymentSchema.js
conversationSchema.js

index.js
```

Using:

```text
Zod
```

---

# docs

All documentation।

```text
docs/

01-project-overview.md
02-system-architecture.md
03-monorepo-structure.md
04-state-architecture.md
05-graph-architecture.md
06-tool-architecture.md
07-memory-architecture.md
08-database-schema.md
09-mcp-architecture.md
10-queue-system.md
11-whatsapp-architecture.md
12-telegram-architecture.md
13-dashboard-architecture.md
14-prompt-system.md
15-deployment.md
```

---

# Dependency Rules

Allowed:

```text
apps
    ↓
packages
```

---

Allowed:

```text
graphs
    ↓
tools
```

---

Allowed:

```text
tools
    ↓
db
```

---

Allowed:

```text
tools
    ↓
mcp
```

---

Forbidden:

```text
db
 ↓
graphs
```

---

Forbidden:

```text
tools
 ↓
graphs
```

---

Forbidden:

```text
apps
 ↓
apps
```

---

Architecture Rule

```text
apps

↓
graphs

↓
tools

↓
db / mcp

↓
postgres
```

Unidirectional dependency flow maintain করতে হবে।

---

# Naming Convention

Folders:

```text
camelCase
```

Example:

```text
bookingGraph
paymentTool
memoryState
```

---

Files:

```text
camelCase
```

Example:

```text
bookingNode.js
paymentTool.js
conversationState.js
```

---

Classes:

```text
PascalCase
```

Example:

```js
BookingRepository
PaymentRepository
AppError
```

---

# Architecture Principles

```text
Single Responsibility

Shared Packages

Reusable Components

No Circular Dependencies

No Business Logic Inside Graph

Everything Modular

Everything Testable
```

---

# Next Document

```text
04-state-architecture.md
```

এখানে Mira-এর complete shared state design, thread memory, messages, booking data, payment state, language handling এবং graph state transition design define করা হবে।
