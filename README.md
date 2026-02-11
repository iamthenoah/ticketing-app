# Scaling Approaches for Ticket Booking System

This document outlines two ways to scale the ticket booking platform using Kubernetes and supporting cloud services. Both designs run the same core components but differ in where the Node.js services are hosted and how scaling is handled.

---

## System Overview

In the current system, these are the different components involved:

- **Java Booking Service**: Entry point for booking requests and workflow coordination
- **Node.js Services**
  - Seat reservation
  - Ticket generation
  - Payment processing

- **Camunda Cloud (Zeebe)**: External workflow engine
- **RabbitMQ**: Asynchronous message broker
- **SQL Database**: Booking data persistence

The two approaches below show different deployment and scaling strategies for these pieces.

---

# Diagram 1 — Kubernetes + Cloudflare Workers

![diagram](./docs/hybrid.png)

## Architecture

- Java service runs inside Kubernetes (as EC2 in a EKS cluster)
- RabbitMQ (AmazonMQ)
- Database is managed (AWS RDS)
- Node.js services run as Cloudflare Workers outside the cluster

---

## Scaling Behavior

### Java Service

- Scales via Kubernetes EKS
- More EC2 instances spin up as CPU/memory increases

### Cloudflare Workers

- Scale automatically
- No replica management required
- Concurrency handled by Cloudflare

---

## Pros

- Less Kubernetes overhead
- No need to manage Node.js deployments
- Pay‑per‑execution pricing for Workers
- Automatic scaling handled externally (partially)
- Reduced cluster resource usage

---

## Cons

- Vendor dependency on Cloudflare
- Cold start delays possible
- Execution time limits
- External network latency between services
- Split monitoring/logging environments

---

# Diagram 2 — Fully Kubernetes‑Hosted

![diagram](./docs/aws.png)

## Architecture Summary

All services run inside the same Kubernetes cluster:

- Java booking service (Deployment)
- Seat reservation service (Deployment)
- Ticket generation service (Deployment)
- Payment service (Deployment)
- RabbitMQ (AmazonMQ)
- Database (AWS RDS)

---

## Scaling Behavior

Each service scales independently.

- Scales based on API traffic
- Scales via Kubernetes EKS
- More EC2 instances spin up as CPU/memory increases

---

## Pros

- Full microservices scaling control
- Low‑latency in‑cluster communication
- Unified monitoring and logging
- No external vendor lock‑in
- Fine‑grained CPU/memory allocation
- Strong fault isolation

---

## Cons

- More Kubernetes resources to manage
- Higher operational complexity
- Idle services still consume compute
- Requires cluster capacity planning
- More manifests and infra configuration
