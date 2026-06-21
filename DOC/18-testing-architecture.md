# 18-testing-architecture.md

---

# Purpose

Testing Architecture-এর লক্ষ্য:

* Reliability
* Bug prevention
* Regression protection
* Safe refactoring
* Production confidence
* Continuous validation

Mira Project-এর প্রতিটি layer independently testable হতে হবে।

---

# Philosophy

```text
Write Tests

Before Bugs Reach Production
```

Testing business logic থেকে separated থাকবে।

---

# Testing Pyramid

```text
                E2E

         Integration Tests

             Unit Tests
```

Unit tests সর্বাধিক।

E2E tests সর্বনিম্ন।

---

# Technology Stack

| Layer        | Technology  |
| ------------ | ----------- |
| Test Runner  | Vitest      |
| Assertions   | Vitest      |
| Mocking      | Vitest Mock |
| API Testing  | Supertest   |
| E2E Testing  | Playwright  |
| Coverage     | c8          |
| Load Testing | k6          |

---

# Folder Structure

```text
tests/

unit/

integration/

e2e/

fixtures/

mocks/

helpers/

setup/

vitest.config.js
```

---

# High-Level Architecture

```text
Application

↓

Unit Tests

↓

Integration Tests

↓

E2E Tests

↓

Production
```

---

# Test Categories

```text
Unit Tests

Integration Tests

E2E Tests

Load Tests

Smoke Tests
```

---

# Unit Tests

Purpose

Test single component isolation।

---

Examples

```text
Tools

State

Repositories

Services

Validators

Utilities
```

---

Folder

```text
tests/unit/
```

---

Example

```text
tests/unit/

availabilityTool.test.js

bookingState.test.js

dateParser.test.js
```

---

Flow

```text
Function

↓

Input

↓

Expected Output
```

---

Example

```js
expect(

    parseDate("tomorrow")

)

.toEqual(expected);
```

---

# Graph Tests

Purpose

Graph node behavior validation।

---

Examples

```text
bookingGraph

paymentGraph

followupGraph
```

---

Test

```text
Node Transition

State Update

Conditional Routing
```

---

Flow

```text
State

↓

Graph

↓

Next Node
```

---

Example

```js
expect(

result.nextNode

)

.toBe("collectDate");
```

---

# Tool Tests

Purpose

Business logic validation।

---

Examples

```text
availabilityTool

bookingTool

paymentTool

notificationTool
```

---

Verify

```text
Input

Output

Errors
```

---

Folder

```text
tests/unit/tools/
```

---

# State Tests

Purpose

Conversation state validation।

---

Verify

```text
Initialization

Update

Persistence
```

---

Folder

```text
tests/unit/state/
```

---

# Repository Tests

Purpose

Database layer validation।

---

Verify

```text
Create

Read

Update

Delete
```

---

Folder

```text
tests/unit/repositories/
```

---

Mock Prisma.

Never hit production database.

---

# Validator Tests

Purpose

Zod schema validation।

---

Verify

```text
Valid Input

Invalid Input

Edge Cases
```

---

Example

```js
bookingSchema.parse(validInput);
```

---

Reject

```text
Missing Fields

Invalid Types
```

---

# Integration Tests

Purpose

Multiple components together।

---

Folder

```text
tests/integration/
```

---

Examples

```text
Graph + Tool

Tool + Repository

Controller + Graph

Queue + Worker
```

---

Flow

```text
Request

↓

Controller

↓

Graph

↓

Tool

↓

Response
```

---

# API Tests

Technology

```text
Supertest
```

---

Folder

```text
tests/integration/api/
```

---

Test Routes

```text
POST /message

POST /booking

POST /payment

GET /health
```

---

Example

```js
request(app)

.post("/booking")

.expect(200);
```

---

# Database Integration Tests

Use

```text
Test PostgreSQL
```

Never

```text
Production Database
```

---

Flow

```text
Repository

↓

Prisma

↓

Test Database
```

---

# Queue Tests

Verify

```text
Job Creation

Retries

Delays

Failures
```

---

Examples

```text
notificationQueue

telegramQueue

cleanupQueue
```

---

Folder

```text
tests/integration/queues/
```

---

# Worker Tests

Verify

```text
Processing

Retry Logic

Failure Handling
```

---

Folder

```text
tests/integration/workers/
```

---

# Webhook Tests

Verify

```text
WhatsApp

Telegram
```

---

Cases

```text
Valid Signature

Invalid Signature

Malformed Payload
```

---

Folder

```text
tests/integration/webhooks/
```

---

# E2E Tests

Purpose

Entire system behavior।

---

Technology

```text
Playwright
```

---

Folder

```text
tests/e2e/
```

---

Scenarios

```text
Booking Flow

Payment Flow

Reminder Flow

Conversation Resume

Admin Dashboard
```

---

# Booking Flow Test

Scenario

```text
User

↓

WhatsApp

↓

Graph

↓

Booking Created

↓

Telegram Alert

↓

Database Updated
```

Everything verified.

---

# Dashboard E2E

Verify

```text
Login

Settings Update

Room Creation

Payment View
```

---

# Mocking Strategy

Folder

```text
tests/mocks/
```

---

Mock

```text
OpenAI

Telegram

WhatsApp

Redis

Payment API
```

---

Never call:

```text
Real External Services
```

during tests.

---

# Fixtures

Folder

```text
tests/fixtures/
```

---

Examples

```json
user.json

booking.json

payment.json
```

---

Purpose

Reusable sample data.

---

# Test Setup

Folder

```text
tests/setup/
```

Files

```text
setupTest.js

setupDatabase.js
```

---

Runs before tests.

---

# Coverage

Technology

```text
c8
```

---

Target

| Layer        | Coverage |
| ------------ | -------- |
| Tools        | 90%      |
| Graphs       | 90%      |
| Services     | 90%      |
| Repositories | 80%      |
| Controllers  | 80%      |
| Workers      | 80%      |

---

Overall target

```text
85%
```

---

# Smoke Tests

Purpose

Quick production validation।

---

Verify

```text
API

Redis

Database

Workers
```

---

Route

```text
GET /health
```

---

# Load Testing

Technology

```text
k6
```

---

Measure

```text
Response Time

Concurrency

Throughput

Error Rate
```

---

Scenario

```text
1000 users

↓

POST /message

↓

Response Time
```

---

Threshold

```text
< 1 sec
```

average response.

---

# Regression Tests

Purpose

Prevent old bugs.

---

Flow

```text
Bug Fixed

↓

Add Test

↓

Never Return Again
```

---

# CI Pipeline

```text
Push

↓

Install

↓

Unit Tests

↓

Integration Tests

↓

Coverage

↓

Build

↓

Deploy
```

---

Deployment blocked if:

```text
Tests Failed
```

---

# Test Environment

Separate

```text
Development

Testing

Production
```

Separate

```text
Redis

Database

Secrets
```

---

# Architecture Rules

### Never

```text
Run Tests Against Production Database
```

---

### Never

```text
Call Real APIs During Tests
```

---

### Always

```text
Mock External Services
```

---

### Always

```text
Use Fixtures
```

---

### Always

```text
Automate Tests
```

---

# Final Tree

```text
tests/

unit/
integration/
e2e/
fixtures/
mocks/
helpers/
setup/

vitest.config.js
```

---

# Principles

```text
Isolation

Repeatability

Automation

Fast Feedback

Regression Protection

High Coverage

Production Confidence
```

---

# Final Architecture

```text
Code

↓

Unit Tests

↓

Integration Tests

↓

E2E Tests

↓

Coverage

↓

CI

↓

Production
```

---

# Next Document

```text
19-ci-cd-architecture.md
```

এখানে GitHub Actions, Build Pipeline, Quality Gates, Automated Deployment, Rollback Strategy এবং Release Workflow define করা হবে।
