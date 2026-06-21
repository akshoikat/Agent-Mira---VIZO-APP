# 13-dashboard-architecture.md

---

# Purpose

Dashboard হলো Mira Agent-এর control center।

এর মাধ্যমে admin dynamically manage করতে পারবে:

* Rooms
* Settings
* Prompts
* Office Hours
* Memory Retention
* API Keys
* Admin Users
* Notifications
* System Monitoring

PDF requirement অনুযায়ী সমস্ত configuration dashboard driven হবে। কোনো hardcoded value থাকবে না। 

---

# Philosophy

```text
Dashboard

↓

Settings Table

↓

MCP

↓

Tools

↓

Graphs

↓

Mira
```

Dashboard কখনো Graph-এর সাথে directly communicate করবে না।

---

# Technology Stack

| Layer      | Technology  |
| ---------- | ----------- |
| Frontend   | Next.js     |
| UI         | TailwindCSS |
| Components | Shadcn UI   |
| State      | Zustand     |
| Auth       | Better Auth |
| API        | Express     |
| Database   | PostgreSQL  |
| ORM        | Prisma      |

---

# High-Level Architecture

```text
Admin

↓

Dashboard

↓

REST API

↓

Repository

↓

Prisma

↓

PostgreSQL
```

---

# Folder Structure

```text
apps/

dashboard/

src/

app/

components/

features/

hooks/

stores/

services/

lib/

types/
```

---

# Feature Structure

```text
features/

dashboard/
settings/
rooms/
bookings/
payments/
admins/
prompts/
notifications/
analytics/
system/
```

---

# Main Pages

```text
Dashboard

Settings

Rooms

Bookings

Payments

Prompts

Admins

Notifications

System Status

Logs
```

---

# Dashboard Home

Route

```text
/
```

Shows

```text
Today's Bookings

Pending Payments

Active Rooms

System Health

Queue Status

Recent Notifications
```

---

# Settings Page

Route

```text
/settings
```

Purpose

Dynamic configuration।

---

Fields

```text
Office Hours

Support Number

Retention Days

Timezone

Default Language

Theme
```

Stored inside:

```text
settings table
```

---

# Prompt Management

Route

```text
/prompts
```

Purpose

Agent prompt customization।

---

Tables

```text
system_prompt

booking_prompt

payment_prompt

support_prompt

followup_prompt
```

---

Flow

```text
Dashboard

↓

settings table

↓

settings-mcp

↓

settingsTool

↓

Graph
```

No prompt hardcoded.

---

# Room Management

Route

```text
/rooms
```

Purpose

Manage rooms।

---

Functions

```text
Create Room

Update Room

Disable Room

Delete Room

View Slots
```

---

Tables

```text
rooms

room_slots
```

---

# Booking Page

Route

```text
/bookings
```

Functions

```text
Search Booking

Cancel Booking

View Details

Filter Status
```

Status

```text
pending

confirmed

completed

cancelled
```

---

# Payment Page

Route

```text
/payments
```

Functions

```text
View Payments

Pending Payments

Failed Payments

Verified Payments
```

---

# Admin Page

Route

```text
/admins
```

Purpose

Manage admins।

---

Functions

```text
Create Admin

Update Role

Disable Admin

Delete Admin
```

---

Roles

```text
Owner

Manager

Support
```

---

Stored in:

```text
admins table
```

---

# Notification Page

Route

```text
/notifications
```

Shows

```text
Booking Events

Payment Events

Telegram Alerts

System Errors
```

---

# Analytics Page

Route

```text
/analytics
```

V2 Feature

Shows

```text
Daily Bookings

Monthly Revenue

Payment Trends

Popular Rooms
```

Not required in V1.

---

# System Page

Route

```text
/system
```

Purpose

Infrastructure monitoring।

---

Shows

```text
Database Status

Redis Status

Worker Status

API Status

Queue Length
```

---

# Logs Page

Route

```text
/logs
```

Shows

```text
Errors

Retries

Webhook Logs

Worker Logs
```

---

# API Key Management

Route

```text
/api-keys
```

Stores

```text
WhatsApp Token

Telegram Bot Token

Payment API Key

OpenAI API Key
```

Encrypted before saving.

---

# Auth Architecture

Technology

```text
Better Auth
```

---

Flow

```text
Admin

↓

Login

↓

Session

↓

Protected Routes
```

---

# Roles

```text
owner

manager

support
```

---

Permissions

| Feature  | Owner | Manager | Support |
| -------- | ----- | ------- | ------- |
| Settings | Yes   | No      | No      |
| Rooms    | Yes   | Yes     | No      |
| Bookings | Yes   | Yes     | Yes     |
| Payments | Yes   | Yes     | Yes     |
| Admins   | Yes   | No      | No      |
| Logs     | Yes   | Yes     | No      |

---

# Dashboard State

Technology

```text
Zustand
```

Stores

```text
user

theme

sidebar

filters

session
```

---

Example

```js
{
    user,
    theme,
    sidebarCollapsed
}
```

---

# API Layer

Folder

```text
services/

settingsService.js

roomService.js

bookingService.js

paymentService.js

adminService.js
```

---

Flow

```text
Dashboard

↓

REST API

↓

Repository

↓

Prisma
```

Dashboard never accesses database directly.

---

# Real-Time Updates

Technology

```text
Socket.IO
```

Used for:

```text
Queue Status

System Health

Notifications

Worker State
```

---

# System Health Widget

Shows

```text
Database

Redis

Workers

WhatsApp

Telegram
```

Status

```text
Healthy

Warning

Offline
```

---

# Theme Management

Stored in:

```text
settings table
```

Themes

```text
light

dark

system
```

---

# Security

Protected Routes

```text
middleware.js
```

Checks:

```text
Session

Role

Permission
```

---

# Audit Logs

Future Table

```text
audit_logs
```

Fields

```text
adminId

action

resource

timestamp
```

Useful for:

```text
tracking changes
```

---

# Dashboard Tree

```text
dashboard/

app/

(settings)
(rooms)
(bookings)
(payments)
(admins)
(prompts)
(notifications)
(system)
(logs)

components/

features/

hooks/

stores/

services/

lib/
```

---

# Complete Flow

```text
Admin

↓

Dashboard

↓

API Server

↓

Repository

↓

Prisma

↓

PostgreSQL

↓

Settings Table

↓

MCP

↓

Tools

↓

Mira
```

---

# Architecture Rules

### Never

```text
Dashboard

↓

Graph
```

---

### Never

```text
Dashboard

↓

MCP
```

---

### Always

```text
Dashboard

↓

REST API

↓

Repository

↓

Database
```

---

# Principles

```text
Dashboard Driven

No Hardcoded Values

Role Based Access

Secure

Real-Time Monitoring

Scalable

Centralized Configuration
```

---

# Final Dashboard Modules

```text
dashboard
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

# Next Document

```text
14-api-server-architecture.md
```

এখানে Express API Server, routes, middleware, controllers, validation, rate limiting, authentication এবং request lifecycle define করা হবে।
