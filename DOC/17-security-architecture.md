# 17-security-architecture.md

---

# Purpose

Security Architecture-এর লক্ষ্য:

* Authentication
* Authorization
* Secret management
* Data encryption
* Input validation
* Rate limiting
* Webhook verification
* API protection
* Production hardening

Security layer business logic থেকে completely isolated থাকবে।

---

# Philosophy

```text
Trust Nothing

Validate Everything

Encrypt Sensitive Data

Least Privilege Principle
```

---

# High-Level Architecture

```text
Request

↓

Security Layer

↓

Validation

↓

Authentication

↓

Authorization

↓

Controller

↓

Graph
```

---

# Security Components

```text
Authentication

Authorization

Secrets Management

Encryption

Rate Limiting

Webhook Verification

Input Validation

Audit Logs
```

---

# Technology Stack

| Layer            | Technology            |
| ---------------- | --------------------- |
| Auth             | Better Auth           |
| Validation       | Zod                   |
| Encryption       | AES-256               |
| Password Hashing | Argon2                |
| Rate Limit       | express-rate-limit    |
| HTTPS            | Let's Encrypt         |
| Secrets          | Environment Variables |
| Audit Logs       | PostgreSQL            |

---

# Folder Structure

```text
packages/

security/

auth/

authorization/

encryption/

validation/

webhook/

audit/

index.js
```

---

# Authentication

Technology

```text
Better Auth
```

Purpose

```text
Session Management

Identity Verification
```

---

# Flow

```text
Login

↓

Session

↓

Authentication Middleware

↓

Request
```

---

# User Roles

```text
owner

manager

support
```

---

# Authorization

Folder

```text
authorization/
```

---

Flow

```text
Request

↓

Session

↓

Role

↓

Permission

↓

Controller
```

---

# Permission Matrix

| Resource | Owner | Manager | Support |
| -------- | ----- | ------- | ------- |
| Settings | Yes   | No      | No      |
| Rooms    | Yes   | Yes     | No      |
| Payments | Yes   | Yes     | Yes     |
| Bookings | Yes   | Yes     | Yes     |
| Admins   | Yes   | No      | No      |
| Logs     | Yes   | Yes     | No      |

---

# Password Storage

Never:

```text
Plain Text
```

Always:

```text
Argon2 Hash
```

---

Example

```js
hashedPassword = argon2.hash(password);
```

---

# Secrets Management

Never hardcode:

```text
OpenAI API Key

WhatsApp Token

Telegram Token

Database Password

JWT Secret
```

---

Store in:

```text
.env.production
```

---

Example

```env
OPENAI_API_KEY=

WHATSAPP_TOKEN=

DATABASE_URL=

JWT_SECRET=
```

---

# Encryption

Algorithm

```text
AES-256
```

Used for:

```text
API Keys

Tokens

Sensitive Settings
```

---

Flow

```text
Value

↓

Encrypt

↓

Database

↓

Decrypt

↓

Runtime
```

---

# Input Validation

Technology

```text
Zod
```

---

Flow

```text
Request

↓

Schema Validation

↓

Controller
```

---

Example

```js
bookingSchema.parse(input);
```

---

Rejects

```text
Invalid Fields

Missing Values

Unexpected Input
```

---

# SQL Injection Protection

Protection:

```text
Prisma ORM
```

---

Bad

```js
SELECT * FROM users WHERE id = ${input}
```

---

Good

```js
prisma.user.findUnique()
```

---

# XSS Protection

Protect:

```text
Dashboard Inputs

Admin Forms
```

---

Methods

```text
Escape Output

Sanitize Input
```

---

# CSRF Protection

Applies to:

```text
Dashboard

Admin APIs
```

---

Flow

```text
Session

↓

CSRF Token

↓

Request Verification
```

---

# Rate Limiting

Technology

```text
express-rate-limit
```

---

Limit

```text
100 requests/minute
```

Per

```text
IP

Session

Phone
```

---

Response

```json
{
  "success": false,
  "error": "RATE_LIMITED"
}
```

---

# Webhook Verification

Folder

```text
webhook/
```

Files

```text
verifyWhatsappWebhook.js

verifyTelegramWebhook.js
```

---

Flow

```text
Webhook

↓

Signature Validation

↓

Controller
```

---

Reject

```text
Fake Requests

Unknown Sources
```

---

# HTTPS Enforcement

Technology

```text
Nginx + SSL
```

---

Flow

```text
HTTP

↓

Redirect

↓

HTTPS
```

---

# Secure Headers

Use

```text
Helmet
```

---

Adds

```text
X-Frame-Options

Content-Security-Policy

Strict-Transport-Security
```

---

# CORS

Allow only

```text
Dashboard Domain

API Domain
```

---

Reject

```text
Unknown Origins
```

---

# Session Security

Properties

```text
HttpOnly

Secure

SameSite
```

---

Prevents

```text
XSS

Session Theft
```

---

# API Key Encryption

Database

```text
settings table
```

Stored

```text
encrypted_value
```

Never:

```text
plain_text_value
```

---

# Redis Security

Allow

```text
Internal Network
```

Block

```text
Public Access
```

---

# PostgreSQL Security

Allow

```text
Application Containers
```

Block

```text
Internet Access
```

---

# Docker Security

Run

```text
Non-root User
```

Never

```text
Root Container
```

---

# File Upload Security

Validate

```text
MIME Type

File Size

Extension
```

---

Allow

```text
jpg

png

pdf
```

Reject

```text
exe

sh

bat
```

---

# Maximum File Size

Recommended

```text
10 MB
```

---

# Logging Sensitive Data

Never log:

```text
Passwords

API Keys

Tokens

Credit Card Data
```

---

Log only:

```text
requestId

route

status
```

---

# Audit Logs

Table

```text
audit_logs
```

Fields

```text
id

adminId

action

resource

timestamp
```

---

Examples

```text
UPDATE_SETTINGS

DELETE_ROOM

CREATE_ADMIN
```

---

# Security Alerts

Critical Events

```text
Multiple Failed Logins

Webhook Forgery

Unauthorized Access

Rate Limit Abuse
```

---

Flow

```text
Security Event

↓

telegramQueue

↓

telegramWorker

↓

Admin
```

---

# Backup Security

Encrypt

```text
Database Backups
```

Retention

```text
30 Days
```

---

# Dependency Security

Run

```text
npm audit
```

CI/CD Step

```text
Install

↓

Audit

↓

Build
```

---

# Environment Separation

```text
Development

Staging

Production
```

Separate:

```text
Database

Redis

Secrets
```

---

# Zero Trust Principle

Every request must pass:

```text
Validation

↓

Authentication

↓

Authorization
```

---

# Complete Flow

```text
Request

↓

Validation

↓

Authentication

↓

Authorization

↓

Controller

↓

Graph

↓

Response
```

---

# Architecture Rules

### Never

```text
Store Passwords Plain Text
```

---

### Never

```text
Hardcode Secrets
```

---

### Never

```text
Expose Redis
```

---

### Never

```text
Expose PostgreSQL
```

---

### Always

```text
Encrypt Sensitive Data
```

---

### Always

```text
Validate Inputs
```

---

### Always

```text
Use HTTPS
```

---

### Always

```text
Verify Webhooks
```

---

# Final Security Tree

```text
security/

auth/

authorization/

encryption/

validation/

webhook/

audit/

index.js
```

---

# Principles

```text
Zero Trust

Least Privilege

Defense In Depth

Encryption First

Input Validation

Secure By Default

Auditability

Production Hardened
```

---

# Final Architecture

```text
Client

↓

Security Layer

↓

Controller

↓

Graph

↓

Tools

↓

Database
```

---

# Next Document

```text
18-testing-architecture.md
```

এখানে Unit Test, Integration Test, E2E Test, Mocking Strategy, Coverage এবং Production Validation Architecture define করা হবে।
