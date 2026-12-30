# Disaster Recovery & Zero-Trust Infrastructure Runbook

**Maintainer:** Karthik Madala  
**Scope:** PostgreSQL 17 Point-in-Time Recovery (PITR), Automated Restore Drills & Multi-Cloud Zero-Trust Firewall Hardening (OCI / GCP)

---

## 1. Recovery Objectives & Backup Architecture

* **Target RPO (Recovery Point Objective):** `< 5 minutes` (continuous Write-Ahead Log `WAL` segment archiving)
* **Target RTO (Recovery Time Objective):** `< 15 minutes` (automated base backup + WAL replay into isolated staging/failover instance)
* **Storage Targets:** Primary off-site replication to **Oracle Cloud Infrastructure (OCI) Object Storage** and secondary S3-compatible local/overlay replication to **MinIO** (`10.0.0.1`).

---

## 2. PostgreSQL 17 WAL Restore Drill (`restore:drill`)

Run this drill periodically against an isolated staging container or test instance to verify backup integrity without touching live databases.

### Phase 1: Pre-Drill Verification
1. **Verify Base Backup & WAL Archive Continuity:**
   ```bash
   # Confirm latest base backup and archived WAL segments exist in object storage
   npm run db:verify
   # Or inspect archive directory / S3 bucket directly:
   aws --endpoint-url http://10.0.0.1:9000 s3 ls s3://backups/wal/
   ```
2. **Record Baseline State:** Capture row counts and double-entry ledger trial balance totals from the source database before simulating failure.

### Phase 2: Isolated Restore & WAL Replay
1. **Provision Clean Target Directory / Container:**
   ```bash
   mkdir -p /var/lib/postgresql/17/dr-test
   chmod 0700 /var/lib/postgresql/17/dr-test
   ```
2. **Extract Latest Base Backup & Incremental Chain:**
   ```bash
   npm run db:basebackup -- --target=/var/lib/postgresql/17/dr-test
   # Or restore via pgBackRest:
   pgbackrest --stanza=main --delta --target-action=promote restore
   ```
3. **Configure Point-in-Time Recovery (`postgresql.auto.conf`):**
   ```ini
   restore_command = 'aws --endpoint-url http://10.0.0.1:9000 s3 cp s3://backups/wal/%f %p'
   recovery_target_time = '2026-12-30 06:00:00+05:30'
   recovery_target_action = 'promote'
   ```
   Create the recovery signal file and start the isolated PostgreSQL 17 instance:
   ```bash
   touch /var/lib/postgresql/17/dr-test/recovery.signal
   pg_ctl -D /var/lib/postgresql/17/dr-test -o "-p 5545" start
   ```

### Phase 3: Post-Restore Integrity & Parity Check
1. **Verify Promotion & Logs:** Confirm `pg_is_in_recovery()` returns `false` and no corrupt WAL headers appear in startup logs.
2. **Validate Schema & Financial Invariants:**
   ```bash
   DATABASE_URL="postgresql://app_user@127.0.0.1:5545/erp_dr_test" npx prisma migrate status
   DATABASE_URL="postgresql://app_user@127.0.0.1:5545/erp_dr_test" npm run verify:parity
   ```
3. **Teardown Test Cluster:** Stop the isolated `5545` test instance, wipe `/var/lib/postgresql/17/dr-test`, and log actual RTO/RPO metrics.

---

## 3. Zero-Trust Firewall & Container Hardening Checklist

Use this checklist when provisioning or auditing any Ubuntu 22 node across **OCI** or **GCP**.

### A. Host Firewall (`UFW` / `iptables`)
- [ ] **Default Deny Policy:** Set `ufw default deny incoming` and `ufw default allow outgoing` (plus explicit bidirectional `DENY` rules for known abusive/scanner IPs).
- [ ] **Single Public Entrypoint:** Allow only `51820/udp` (WireGuard) on the public network interface (`ens3` / `eth0`).
- [ ] **Zero Public SSH:** Remove any public `22/tcp` rules on both host `UFW` and cloud VPC Security Lists / Firewall Rules; allow `22/tcp on wg0` strictly from authorized peer IPs.
- [ ] **Overlay-Only Service Ports:** Restrict HTTP/HTTPS (`80`, `443`), object storage (`9000`), telemetry (`9090`, `9093`, `9100`), and application ports exclusively to `on wg0`.

### B. Docker Network Isolation (Preventing `iptables` Bypass)
Because Docker modifies the `DOCKER` `iptables` chain directly (bypassing `UFW` `INPUT` rules for `0.0.0.0` bindings), verify every `docker-compose.yml` service adheres to:
- [ ] **Explicit Interface Binding:** Bind all host-mapped ports strictly to `10.0.0.1:<port>:<port>` or `127.0.0.1:<port>:<port>`—never `0.0.0.0:<port>`.
- [ ] **Verify Live Sockets:** Audit active listeners after every container deployment:
  ```bash
  ss -tulnp | grep -vE '127\.0\.0\.1|10\.0\.0\.1|51820'
  ```
  *(Expected output: zero unexpected public TCP/UDP listeners.)*

### C. Source Control & Secrets Hygiene
- [ ] **No Web-Facing Git Daemons:** Host repositories via **bare Git over key-only SSH** over `wg0` (`PasswordAuthentication no`, `PermitRootLogin no`).
- [ ] **Encrypted Secrets:** Keep database credentials, API keys, and backup encryption keys out of `.env` files in version control; inject via encrypted secrets storage with `0600` permissions.
