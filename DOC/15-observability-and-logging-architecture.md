# 15-observability-and-logging-architecture.md

---

# Purpose

Observability layer-এর লক্ষ্য:

* Production monitoring
* Error tracking
* Debugging
* Health checks
* Metrics collection
* Distributed tracing
* Alerting

Production issue হলে system কোথায় fail করেছে তা কয়েক সেকেন্ডের মধ্যে identify করা যাবে।

---

# Philosophy

```text
Observe Everything

Log Everything

Measure Everything

Trace Everything
```

Monitoring system business logic থেকে completely separated থাকবে।

---

# High-Level Architecture

```text
Application

↓

Logger

↓

Metrics

↓

Tracing

↓

Storage

↓

Dashboard

↓

Alerts
```

---

# Components

```text
Logging

Metrics

Tracing

Health Checks

Alerting

Monitoring Dashboard
```

---

# Technology Stack

| Layer          | Technology    |
| -------------- | ------------- |
| Logger         | Pino          |
| Metrics        | Prometheus    |
| Visualization  | Grafana       |
| Error Tracking | Sentry        |
| Tracing        | OpenTelemetry |
| Health Checks  | Express       |
| Alerting       | Telegram      |

---

# Folder Structure

```text
packages/

observability/

logger/

metrics/

tracing/

alerts/

health/

index.js
```

---

# Architecture

```text
Request

↓

Logger

↓

Metrics

↓

Tracing

↓

Storage

↓

Dashboard
```

---

# Logging Layer

Purpose

Structured logging।

---

Folder

```text
logger/

logger.js

requestLogger.js

errorLogger.js
```

---

Technology

```text
Pino
```

---

Log Levels

```text
fatal

error

warn

info

debug
```

---

Example

```js
logger.info({

    requestId,

    route,

    duration

});
```

---

# Request Logging

Store

```text
requestId

method

path

status

duration

timestamp
```

---

Example

```json
{
  "requestId": "req_001",
  "path": "/message",
  "status": 200
}
```

---

# Error Logging

Store

```text
error

stack

requestId

timestamp
```

---

Example

```json
{
  "error": "REDIS_DOWN"
}
```

---

# Correlation ID

Every request gets:

```text
requestId
```

Example

```text
req_23931
```

Used for tracing।

---

Flow

```text
Request

↓

requestId

↓

Logger

↓

Graph

↓

Tool

↓

Worker

↓

Response
```

---

# Metrics Layer

Purpose

Performance monitoring।

---

Folder

```text
metrics/

httpMetrics.js

queueMetrics.js

workerMetrics.js

systemMetrics.js
```

---

Technology

```text
Prometheus
```

---

Collected Metrics

```text
Request Count

Response Time

Error Count

Queue Size

Worker Count

Memory Usage

CPU Usage
```

---

# HTTP Metrics

Examples

```text
GET /health

POST /message

POST /booking
```

---

Measure

```text
count

latency

success

errors
```

---

# Queue Metrics

Monitor

```text
waiting jobs

active jobs

failed jobs

completed jobs
```

---

Flow

```text
BullMQ

↓

Prometheus

↓

Grafana
```

---

# Worker Metrics

Measure

```text
worker uptime

processed jobs

failed jobs

retry count
```

---

# System Metrics

Measure

```text
CPU

RAM

Disk

Redis

PostgreSQL
```

---

# Tracing Layer

Purpose

Request path tracking।

---

Technology

```text
OpenTelemetry
```

---

Folder

```text
tracing/

trace.js

spanBuilder.js
```

---

Flow

```text
Request

↓

Middleware

↓

Controller

↓

Graph

↓

Tool

↓

MCP

↓

Repository

↓

Database
```

---

Example

```text
POST /message

↓

messageController

↓

bookingGraph

↓

availabilityTool

↓

room-mcp

↓

Prisma

↓

PostgreSQL
```

Every step generates spans।

---

# Distributed Trace

Contains

```text
traceId

spanId

duration

status
```

---

Example

```json
{
  "traceId": "trace_001"
}
```

---

# Health Checks

Folder

```text
health/

databaseHealth.js

redisHealth.js

workerHealth.js

apiHealth.js
```

---

Endpoint

```text
GET /health
```

Returns

```json
{
  "database": true,
  "redis": true,
  "workers": true,
  "uptime": 12930
}
```

---

# Health Flow

```text
Health Endpoint

↓

Database

Redis

Workers

Queues

↓

Response
```

---

# Error Tracking

Technology

```text
Sentry
```

---

Captures

```text
Unhandled Errors

Exceptions

Stack Trace

Worker Failures
```

---

Example

```js
Sentry.captureException(error);
```

---

# Alerting Layer

Folder

```text
alerts/

telegramAlert.js

systemAlert.js
```

---

Critical Events

```text
Database Down

Redis Down

Worker Crash

Webhook Failure

Queue Overflow
```

---

Flow

```text
Error

↓

Alert Service

↓

telegramQueue

↓

telegramWorker

↓

Admin
```

---

# Alert Severity

HIGH

```text
database_down

redis_down

worker_crash
```

---

MEDIUM

```text
high_queue_size

slow_response
```

---

LOW

```text
warning_logs
```

---

# Monitoring Dashboard

Technology

```text
Grafana
```

---

Widgets

```text
Requests/sec

Latency

CPU Usage

Memory Usage

Queue Size

Worker Status

Error Rate
```

---

# Slow Request Detection

Threshold

```text
1000 ms
```

---

Flow

```text
Request

↓

Measure Duration

↓

Over Limit?

↓

Log Warning
```

---

# Queue Monitoring

Tracks

```text
waiting

active

completed

failed

delayed
```

---

# Worker Monitoring

Tracks

```text
uptime

errors

retries

processed jobs
```

---

# Log Storage

Recommended

```text
stdout

files

cloud logging
```

---

Retention

```text
30 days
```

---

# Environment Logging

Development

```text
debug
```

Production

```text
info
```

---

# Audit Logs

Future Table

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

# Dashboard Monitoring

Route

```text
/system
```

Shows

```text
API Status

Redis Status

Database Status

Worker Status

Queue Size

CPU Usage
```

---

# Failure Recovery

Worker crash

```text
Redis

↓

Job Persisted

↓

New Worker

↓

Resume
```

No job loss।

---

# Complete Flow

```text
Request

↓

Middleware

↓

Logger

↓

Metrics

↓

Tracing

↓

Controller

↓

Graph

↓

Tools

↓

MCP

↓

Database

↓

Response

↓

Monitoring
```

---

# Architecture Rules

### Never

```text
Business Logic

↓

Logger
```

---

### Never

```text
Graph

↓

Sentry
```

---

### Always

```text
Middleware

↓

Logger

↓

Metrics
```

---

### Always

```text
Worker

↓

Error Tracker
```

---

# Final Tree

```text
observability/

logger/
metrics/
tracing/
alerts/
health/

index.js
```

---

# Principles

```text
Structured Logs

Metrics First

Trace Everything

Alert Critical Failures

Health Monitoring

Production Debugging

Fault Visibility
```

---

# Final Architecture

```text
Application

↓

Logs

↓

Metrics

↓

Tracing

↓

Monitoring

↓

Alerts

↓

Admin
```

---

# Next Document

```text
16-deployment-and-infrastructure-architecture.md
```

এখানে Docker, PM2, VPS, Nginx, SSL, CI/CD, Environment Variables, Backup Strategy এবং Production Deployment Architecture define করা হবে।
