# System Architecture & Resilience Overview

**Author:** Karthik Madala | **Focus:** Zero-Trust Multi-Cloud Infrastructure, Formal Verification & Disaster Recovery

## 1. High-Level Topology (Zero-Trust Overlay)

All production and staging workloads operate across **Oracle Cloud Infrastructure (OCI)**, **Google Cloud Platform (GCP)**, and **on-premise Dell PowerEdge bare-metal nodes** connected via an encrypted **WireGuard (`wg0`, `10.0.0.0/24`)** mesh. Public ingress is restricted strictly to encrypted UDP tunnel traffic (`51820/udp`), eliminating public SSH, database, and administrative attack surfaces.

```text
                       [ Public Internet ]
                                │
                      (UDP 51820 Only — UFW/iptables)
                                ▼
              ┌───────────────────────────────────┐
              │   WireGuard Mesh (10.0.0.0/24)    │
              │  • Key-Only SSH (Peer-Restricted) │
              │  • Bare Git over SSH (No Web UI)  │
              └─────┬───────────────────────┬─────┘
                    │                       │
      ┌─────────────▼─────────────┐   ┌─────▼─────────────────────┐
      │   OCI Compute (Ubuntu 22) │   │   GCP Node (Ubuntu 22)    │
      │  • Caddy / Nginx Proxy    │   │  • Multi-Cloud DR Peer    │
      │  • 19-Container Docker    │   │  • Staging & Failover     │
      │    (Bound to 10.0.0.1)    │   └───────────────────────────┘
      │  • WatchOwl / MediaMTX    │
      └──────┬─────────────┬──────┘   ┌───────────────────────────┐
             │             │          │  Bare-Metal (PowerEdge)   │
    ┌────────▼───────┐ ┌───▼────────┐ │  • Out-of-Band iDRAC      │
    │ Data & Storage │ │ Telemetry  │ │  • Hardware RAID 5 (PERC) │
    │ • Postgres 17  │ │ • Prometh. │ │  • BarTender ERP Bridge   │
    │ • TimescaleDB  │ │ • Grafana  │ └───────────────────────────┘
    │ • PgBouncer    │ │ • Alertmgr │
    │ • MinIO (S3)   │ └────────────┘
    └────────────────┘
```

---

## 2. Core Architectural Pillars

### A. Attack-Surface Elimination & Zero-Trust Binding
* **Network Isolation:** Public SSH (`22/tcp`) is closed on external interfaces; SSH access is restricted exclusively to authorized WireGuard peer IPs.
* **Container Interface Binding:** A 19-container Docker stack (APIs, databases, MinIO S3-compatible object storage, MediaMTX RTSP/WebRTC streaming) binds strictly to `10.0.0.1` or `127.0.0.1` behind Nginx and Caddy reverse proxies so Docker's `iptables` rules never expose internal ports publicly.
* **Hardened Source Control:** Replaced web-based Git daemons with **bare Git over key-only SSH** after identifying and blocking external reconnaissance at the firewall (`UFW`), permanently removing web-layer CVE exposure.

### B. Formal Mathematical Verification & Quality Gates (`JewelleryOps` & Fintech ERP)
* **Lean 4 Invariant Proofs:** Core financial rounding, precious-metal purity, and mass-balance rules are formally verified in **Lean 4**, generating deterministic JSON test vectors (`rounding.json`, `purity.json`, `mass-balance.json`).
* **Automated Parity & Schema Safety:** CI/CD verification gates enforce Lean-to-runtime parity checks (`Jest`), property-based testing (`fast-check`), TypeScript strict type-checking, Prisma schema validation, and preflight migration reconciliation scripts before deployment.

### C. Database Engineering & Automated Disaster Recovery
* **High-Concurrency Pooling:** PostgreSQL 17 and TimescaleDB run behind **PgBouncer** to absorb multi-tenant ERP query spikes without exhausting connection limits.
* **Point-in-Time Recovery (PITR) & Restore Drills:** Automated base backups, incremental snapshots, and Write-Ahead Log (`WAL`) archiving replicate to **OCI Object Storage** and self-hosted **MinIO**, validated via scripted restore drills (`restore:drill`).
* **Enterprise RDBMS Recovery:** Full, differential, and granular table-level data recovery workflows maintained across **Microsoft SQL Server (2008 R2 – 2025)**.

### D. Full-Stack Observability & Compliance
* **Telemetry & Alerting:** **Prometheus**, **Node Exporter**, **Grafana**, and **Alertmanager** monitor host resources, container health, and service SLAs across nodes.
* **Regulatory Alignment:** Multi-tenant data isolation, TOTP MFA, encrypted secrets management, and audit trails engineered for **India DPDP Act**, **EU GDPR**, **US privacy frameworks**, **GST e-invoicing**, and **TRAI/DLT** messaging compliance.
