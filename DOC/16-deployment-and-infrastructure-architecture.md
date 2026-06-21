# 16-deployment-and-infrastructure-architecture.md

---

# Purpose

Deployment Architecture-এর উদ্দেশ্য:

* High availability
* Fast response
* Fault tolerance
* Easy scaling
* Zero downtime deployment
* Backup and recovery
* Production stability

Mira একটি always-on system।

24/7 availability লক্ষ্য।

---

# Philosophy

```text
Application

↓

Container

↓

Server

↓

Infrastructure

↓

Monitoring

↓

Backup
```

Infrastructure business logic থেকে completely separated থাকবে।

---

# Technology Stack

| Layer           | Technology     |
| --------------- | -------------- |
| Runtime         | Node.js        |
| Process Manager | PM2            |
| Reverse Proxy   | Nginx          |
| Container       | Docker         |
| Database        | PostgreSQL     |
| Cache           | Redis          |
| SSL             | Let's Encrypt  |
| CI/CD           | GitHub Actions |
| Monitoring      | Grafana        |
| Metrics         | Prometheus     |

---

# High-Level Architecture

```text
Internet

↓

Nginx

↓

API Server

↓

Graph

↓

Redis

↓

Workers

↓

PostgreSQL
```

---

# Production Components

```text
api-server

dashboard

worker

redis

postgres

nginx

monitoring
```

---

# Infrastructure Layout

```text
VPS

├── Nginx
├── API Server
├── Dashboard
├── Worker
├── Redis
├── PostgreSQL
└── Monitoring
```

---

# Monorepo Deployment

```text
apps/

api-server

dashboard

worker

packages/

graphs

tools

state

memory

mcp

queues

db
```

---

# Deployment Modes

## Development

```text
Node

↓

npm run dev
```

---

## Staging

```text
Docker

↓

PM2
```

---

## Production

```text
Docker

↓

Nginx

↓

PM2

↓

Monitoring
```

---

# Docker Architecture

```text
Docker

├── api-server
├── dashboard
├── worker
├── redis
└── postgres
```

---

# Docker Network

```text
api-server

↓

redis

↓

postgres

↓

worker
```

Internal communication only।

---

# Container Structure

```text
containers/

api-server

dashboard

worker

redis

postgres
```

---

# Docker Compose

```text
docker-compose.yml
```

Services

```text
api

dashboard

worker

redis

postgres
```

---

# API Server Deployment

Container

```text
api-server
```

Port

```text
3001
```

Runs

```text
Express

LangGraph

Tools
```

---

# Dashboard Deployment

Container

```text
dashboard
```

Port

```text
3000
```

Runs

```text
Next.js
```

---

# Worker Deployment

Container

```text
worker
```

Purpose

```text
BullMQ Workers
```

---

# Redis Deployment

Port

```text
6379
```

Purpose

```text
Queue Broker

Cache

Temporary State
```

---

# PostgreSQL Deployment

Port

```text
5432
```

Purpose

```text
Persistent Storage
```

---

# Reverse Proxy

Technology

```text
Nginx
```

---

Flow

```text
Internet

↓

Nginx

↓

Dashboard

API Server
```

---

# Example Domain Structure

```text
mira.domain.com

api.mira.domain.com
```

---

# SSL

Technology

```text
Let's Encrypt
```

Purpose

```text
HTTPS

Security
```

---

# HTTPS Flow

```text
Client

↓

HTTPS

↓

Nginx

↓

API Server
```

---

# Environment Variables

File

```text
.env
```

Never commit:

```text
API Keys

Tokens

Passwords
```

---

# Environment Files

```text
.env

.env.development

.env.production
```

---

# Example Variables

```env
DATABASE_URL=

REDIS_URL=

OPENAI_API_KEY=

WHATSAPP_TOKEN=

TELEGRAM_TOKEN=

PORT=
```

---

# Process Management

Technology

```text
PM2
```

---

Purpose

```text
Restart Crashed Process

Logs

Monitoring
```

---

Processes

```text
api-server

worker

dashboard
```

---

# PM2 Flow

```text
Crash

↓

PM2

↓

Restart
```

---

# Cluster Mode

Supports

```text
api-server

↓

4 instances
```

Example

```text
PM2 Cluster

↓

Instance 1

Instance 2

Instance 3

Instance 4
```

---

# Worker Scaling

Single Worker

```text
1 Worker
```

---

Horizontal Scaling

```text
3 Workers

↓

Redis

↓

Shared Jobs
```

BullMQ automatically distributes jobs।

---

# Database Backup

Frequency

```text
Daily
```

---

Stores

```text
users

bookings

payments

settings
```

---

Backup Flow

```text
Cron

↓

pg_dump

↓

Compressed Backup

↓

Storage
```

---

# Backup Retention

Daily

```text
7 days
```

Weekly

```text
4 weeks
```

Monthly

```text
6 months
```

---

# Restore Flow

```text
Backup

↓

pg_restore

↓

PostgreSQL
```

---

# Redis Recovery

Redis data loss:

```text
No permanent data loss
```

Because business data exists in PostgreSQL.

---

# CI/CD

Technology

```text
GitHub Actions
```

---

Flow

```text
Push

↓

Tests

↓

Build

↓

Deploy
```

---

# Deployment Pipeline

```text
GitHub

↓

Actions

↓

Docker Build

↓

Server

↓

Restart
```

---

# Zero Downtime Deployment

Flow

```text
New Container

↓

Health Check

↓

Switch Traffic

↓

Remove Old Container
```

---

# Health Checks

Monitor

```text
API

Redis

Postgres

Workers
```

Endpoint

```text
GET /health
```

---

# Monitoring Stack

```text
Prometheus

↓

Grafana

↓

Telegram Alerts
```

---

# Failure Recovery

API Crash

```text
PM2

↓

Restart
```

---

Worker Crash

```text
PM2

↓

Restart
```

---

Redis Crash

```text
Restart Container
```

---

Database Failure

```text
Restore Backup
```

---

# Log Storage

Sources

```text
PM2

Pino

Docker
```

Retention

```text
30 days
```

---

# Resource Recommendation

## Small Deployment

Supports

```text
100-300 users
```

Server

```text
2 CPU

4 GB RAM

50 GB SSD
```

---

## Medium Deployment

Supports

```text
1000+ users
```

Server

```text
4 CPU

8 GB RAM

100 GB SSD
```

---

## Large Deployment

Supports

```text
5000+ users
```

Server

```text
8 CPU

16 GB RAM

200 GB SSD
```

---

# Security

Allow

```text
80

443

22
```

Block

```text
5432

6379
```

from public internet.

---

# Deployment Tree

```text
Server

├── nginx
├── dashboard
├── api-server
├── worker
├── redis
├── postgres
├── prometheus
└── grafana
```

---

# Complete Flow

```text
Client

↓

Nginx

↓

API Server

↓

Graph

↓

Tool

↓

Redis

↓

Worker

↓

PostgreSQL

↓

Response
```

---

# Architecture Rules

### Never

```text
Expose Redis publicly
```

---

### Never

```text
Expose PostgreSQL publicly
```

---

### Always

```text
Use HTTPS
```

---

### Always

```text
Keep Backups
```

---

### Always

```text
Monitor Infrastructure
```

---

# Principles

```text
Containerized

Fault Tolerant

Scalable

Secure

Recoverable

Monitored

Zero Downtime

Production Ready
```

---

# Final Infrastructure

```text
Internet

↓

Nginx

↓

API Server

↓

Graph

↓

Redis

↓

Workers

↓

PostgreSQL

↓

Monitoring

↓

Backup
```

---

# Next Document

```text
17-security-architecture.md
```

এখানে Authentication, Authorization, Secrets Management, Encryption, Webhook Verification, Rate Limiting, Input Validation এবং Production Security Architecture define করা হবে।
