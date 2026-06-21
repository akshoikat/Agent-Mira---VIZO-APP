# 11-whatsapp-architecture.md

---

# Purpose

WhatsApp Architecture-এর লক্ষ্য:

* Multi-user support
* Thread isolation
* Fast message handling
* Media support
* Conversation resume
* High concurrency

WhatsApp হলো Mira-এর primary client channel।

PDF requirement অনুযায়ী client WhatsApp-এর মাধ্যমে Mira-এর সাথে communicate করবে। 

---

# Philosophy

```text
Client

↓

WhatsApp

↓

Webhook

↓

API Server

↓

Graph

↓

Response

↓

WhatsApp
```

WhatsApp শুধুমাত্র communication layer।

Business logic এখানে থাকবে না।

---

# High-Level Architecture

```text
Client

↓

WhatsApp Cloud API

↓

Webhook

↓

API Server

↓

Graph Router

↓

Tools

↓

Response

↓

WhatsApp API

↓

Client
```

---

# Folder Structure

```text
packages/

gateways/

whatsapp/

receiveMessage.js

sendMessage.js

sendImage.js

sendDocument.js

downloadMedia.js

webhookHandler.js

index.js
```

---

# Main Components

```text
Webhook

Receiver

Message Parser

Thread Mapper

Message Sender

Media Handler
```

---

# Webhook Flow

```text
WhatsApp

↓

Webhook

↓

webhookHandler

↓

messageController

↓

Graph Router
```

---

# API Server

Location

```text
apps/api-server/
```

Structure

```text
controllers/

messageController.js

routes/

whatsappRoute.js

webhooks/

whatsappWebhook.js
```

---

# Message Lifecycle

```text
User Message

↓

Webhook

↓

Parse Message

↓

Find threadId

↓

Load State

↓

Run Graph

↓

Save Memory

↓

Send Reply
```

---

# Thread Mapping

Each user gets a unique thread.

Example

```text
threadId:

whatsapp_880171111111
```

Another user

```text
whatsapp_880181111111
```

No conversation collision.

Supports:

```text
100+

1000+

Users
```

---

# Thread Generator

Example

```js
function generateThreadId(phone) {

    return `whatsapp_${phone}`;

}
```

---

# Message Types

Supported

```text
text

image

audio

document

location

interactive button
```

---

# Text Message

Example

```text
Tomorrow room lagbe
```

Flow

```text
Text

↓

messageParser

↓

Graph

↓

Reply
```

---

# Image Message

Flow

```text
Image

↓

downloadMedia()

↓

Store

↓

image metadata

↓

Graph
```

---

Folder

```text
storage/

images/
```

---

# Document Message

Flow

```text
PDF

↓

downloadMedia()

↓

storage/documents/

↓

Tool
```

Examples

```text
NID

Passport

Payment receipt
```

---

# Audio Message

V2 Feature

Flow

```text
Audio

↓

Speech-to-Text

↓

Graph
```

Not required in V1.

---

# Location Message

Example

```text
Latitude

Longitude
```

Flow

```text
Location

↓

Parser

↓

State
```

---

# Interactive Buttons

Example

```text
YES

NO

Confirm Booking

Cancel Booking
```

Flow

```text
Button

↓

Payload

↓

Graph
```

---

# Message Parser

File

```text
messageParser.js
```

Purpose

Normalize all message formats.

Example

Input

```json
{
    "type": "text"
}
```

Output

```js
{
    type: "text",

    content: "Tomorrow room lagbe"
}
```

---

# Sender

File

```text
sendMessage.js
```

Functions

```text
sendText()

sendImage()

sendDocument()

sendButtons()
```

---

# Media Handler

File

```text
downloadMedia.js
```

Purpose

Download incoming files.

Folder

```text
storage/

images/

documents/
```

---

# State Flow

```text
Message

↓

Find threadId

↓

Load ConversationState

↓

Run Graph

↓

Update State

↓

Save Memory

↓

Reply
```

---

# Multi-user Support

User 1

```text
880171111111
```

User 2

```text
880181111111
```

User 3

```text
880191111111
```

All conversations are isolated.

---

# Concurrent Requests

Architecture

```text
Webhook

↓

API Server

↓

Redis

↓

LangGraph

↓

Response
```

Supports:

```text
100+

1000+

Concurrent users
```

---

# Retry Mechanism

Failed send:

```text
sendMessage()

↓

whatsappQueue

↓

Worker

↓

Retry
```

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

# Outgoing Message Flow

```text
Graph

↓

whatsappTool

↓

sendMessage

↓

WhatsApp API

↓

Client
```

---

# Async Operations

Use Queue

```text
image sending

document sending

reminders

followups
```

---

# Sync Operations

No Queue

```text
simple text reply
```

Reason:

Fast response।

---

# Session Recovery

User sends:

```text
Room lagbe
```

State

```text
nextStep:

collectDate
```

User returns after 2 hours

```text
Kalke
```

System loads:

```text
ConversationState
```

Continues from:

```text
collectDate
```

No restart.

---

# Error Handling

Standard Errors

```text
INVALID_MESSAGE

MEDIA_DOWNLOAD_FAILED

WHATSAPP_SEND_FAILED

THREAD_NOT_FOUND

INTERNAL_ERROR
```

---

# Security

Validate

```text
Webhook signature
```

Reject

```text
Unknown requests
```

---

# Rate Limiting

Recommended

```text
100 requests/minute
```

per phone number.

---

# Logging

Store

```text
message id

threadId

phone

timestamp

status
```

Purpose

Debugging and monitoring.

---

# WhatsApp Gateway Tree

```text
gateways/

whatsapp/

receiveMessage.js

sendMessage.js

sendImage.js

sendDocument.js

downloadMedia.js

messageParser.js

webhookHandler.js

index.js
```

---

# Complete Flow

```text
Client

↓

WhatsApp

↓

Webhook

↓

Message Parser

↓

Thread Mapper

↓

ConversationState

↓

Graph

↓

Tools

↓

Response

↓

WhatsApp API

↓

Client
```

---

# Principles

```text
Thread Isolated

Multi-user Ready

Fast Response

Media Support

Queue Heavy Tasks

Resume Support

Stateless API

Scalable
```

---

# Final Architecture

```text
User

↓

WhatsApp

↓

Webhook

↓

API Server

↓

Graph

↓

Tools

↓

State

↓

Memory

↓

Response

↓

WhatsApp
```

---

# Next Document

```text
12-telegram-architecture.md
```

এখানে Telegram Bot, Admin Notification System, Alert Flow, Worker Communication এবং Admin Commands architecture define করা হবে।
