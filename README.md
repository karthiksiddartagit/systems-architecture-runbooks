# Systems Architecture & Disaster Recovery Runbooks

**Author:** Karthik Madala | **Role:** Systems Architect & Backend Multi-Cloud Infrastructure Engineer  
**Location:** Pune, India (UTC+5:30 • Async-First) | **Contact:** mkarthik1b4u@gmail.com

---

## Overview

This repository documents the architectural patterns, zero-trust network topology, formal verification gates, and disaster recovery runbooks behind my multi-cloud and hybrid bare-metal systems. Production application source code is maintained privately via self-hosted bare Git over key-only SSH inside an encrypted WireGuard overlay; these documents provide a transparent reference of how the infrastructure is designed, hardened, and tested.

## Repository Contents

* **[ARCHITECTURE.md](./ARCHITECTURE.md)** — High-level topology diagram and technical breakdown covering:
  * Multi-cloud zero-trust mesh networking across **Oracle Cloud Infrastructure (OCI)**, **Google Cloud Platform (GCP)**, and **Dell PowerEdge** bare-metal servers (`WireGuard`, `UFW/iptables`, `Caddy/Nginx`).
  * **19-container Docker** microservices isolation with strict private overlay (`10.0.0.1`) and localhost port binding.
  * **Lean 4** formal mathematical invariant proofs and deterministic test-vector parity gates (`Jest`, `fast-check`, `Prisma 7`).
  * Full-stack observability and alerting (**Prometheus**, **Grafana**, **Node Exporter**, **Alertmanager**) and regulatory compliance design (**GDPR**, **India DPDP Act**, **US Privacy**, **GST**, **TRAI/DLT**).

* **[DR-RUNBOOK.md](./DR-RUNBOOK.md)** — Operational recovery procedures and security audit checklists covering:
  * **PostgreSQL 17 Point-in-Time Recovery (PITR)** and automated `WAL` restore drills (`restore:drill`) backed by **OCI Object Storage** and **MinIO**.
  * Post-restore schema migration (`Prisma`) and financial parity verification steps.
  * Host firewall (`UFW`) and **Docker `iptables` bypass prevention** audit checklist (`ss -tulnp`).

---

## Core Technology Stack

* **Backend & Formal Verification:** Node.js, TypeScript, Python (FastAPI, Django), Next.js, Prisma ORM, Lean 4
* **Databases & Storage:** PostgreSQL 17, TimescaleDB, Microsoft SQL Server (2008 R2 – 2025), Redis, PgBouncer, pgBackRest, MinIO (S3)
* **Cloud, Containers & Observability:** Oracle Cloud Infrastructure (OCI), Google Cloud Platform (GCP), Ubuntu 22 LTS, Docker, Nginx, Caddy, Prometheus, Grafana, Alertmanager
* **Security & Bare-Metal:** WireGuard VPN, UFW/iptables, Bare Git over SSH, Dell PowerEdge (iDRAC, Hardware RAID 5, PERC), BarTender IT/OT Integration
