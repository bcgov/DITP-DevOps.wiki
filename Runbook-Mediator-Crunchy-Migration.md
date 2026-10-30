# Runbook — Mediator to Crunchy PostgreSQL Migration (Prod)

**Environment:** `4a9599-prod` (OpenShift Silver)  
**Service:** `didcomm-mediator-credo` (BC Mediator Prod)  
**Source Database:** Standalone PostgreSQL `aries-mediator-db` (Port 5432, single instance)  
**Target Database:** Crunchy Data PostgresCluster `mediator-database` (PostgreSQL 16, HA instance set, pgBackRest repo, managed via Crunchy PGO)  
**Execution Date:** 2026-10-25 (Sunday maintenance window)  
**Tracking Issue:** [bcgov/DITP-DevOps#271](https://github.com/bcgov/DITP-DevOps/issues/271)  
**Status:** **Executed & Archived**  

---

## Overview & Objectives

Migrate the production Credo DIDComm Mediator (`didcomm-mediator-credo`) from its legacy standalone PostgreSQL database (`aries-mediator-db`) to the High-Availability Crunchy PostgreSQL cluster (`mediator-database`) in `4a9599-prod`.

Key objectives achieved during this window:
1. Full data export and integrity validation of the Mediator Askar wallet and message pickup queue tables.
2. Cutover of database connectivity from `aries-mediator-db` to `mediator-database-primary:5432` with user `credomediator`.
3. Application of ingress/egress NetworkPolicies (`mediator-to-mediator-database`).
4. Reconfiguration of automated backup schedules: enabling pgBackRest on the Crunchy cluster and retiring legacy backup jobs.
5. Zero message loss for queued DIDComm delivery.

---

## Verified Environment Facts

### Workloads (`4a9599-prod`)

| Deployment | Replicas | Role | Endpoints |
|---|---|---|---|
| `didcomm-mediator-credo` | 1 | Production DIDComm Mediator Agent | `https://mediator.digitaltrust.gov.bc.ca`, `wss://mediator.digitaltrust.gov.bc.ca` |

### Database Architecture

| Component | Source (`aries-mediator-db`) | Target (`mediator-database`) |
|---|---|---|
| **Architecture** | Legacy standalone StatefulSet | Crunchy PostgreSQL Operator (PGO v5) HA Cluster |
| **Engine** | PostgreSQL 12/14 | PostgreSQL 16 |
| **Service Host** | `aries-mediator-db:5432` | `mediator-database-primary:5432` (read/write), `mediator-database-replicas:5432` (read-only) |
| **Database Name** | `aries-mediator-agent-wallet` | `aries-mediator-agent-wallet` |
| **Owner Role** | `postgres` | `credomediator` |
| **Backup Tool** | Custom cron dump script | pgBackRest (`repo1` with WAL archiving & automated fulls/diffs) |

### Baseline Data Metrics

- **Database Size:** ~4,175 MB uncompressed (~2.3 GB compressed dump)
- **Primary Tables:**
  - Askar Wallet tables: `config`, `items`, `items_tags`, `profiles`
  - Credo Queue / Message Pickup tables: Live queue and delivery records

---

## ⚠️ Hazards & Operational Safeguards

1. **Active DIDComm Connections:** The Mediator maintains persistent WebSocket connections (`wss://mediator.digitaltrust.gov.bc.ca`). To prevent split-brain state or writes during dump/restore, `didcomm-mediator-credo` **must be scaled to 0 replicas** before taking the final data snapshot.
2. **ArgoCD Auto-Sync:** Before making live cluster adjustments or testing values, ensure ArgoCD auto-sync is temporarily disabled on `didcomm-mediator-credo` and `mediator-credo-database` to prevent automated reconciliation during the window.
3. **NetworkPolicy Isolation:** The Crunchy cluster enforces strict default-deny network policies. Traffic from `didcomm-mediator-credo` to `mediator-database-primary` will be dropped unless `mediator-to-mediator-database.yaml` is deployed and matched.
4. **pgBackRest WAL Ingestion:** Pausing automatic backup schedules on the Crunchy cluster during heavy import prevents unnecessary snapshot thrashing until data verification completes.

---

## Execution Phases

### Phase 0 — Session Setup & Pre-flight Checks

Set operational environment variables:

```bash
export NS="4a9599-prod"
export APP="didcomm-mediator-credo"
export OLD_DB_POD=$(oc get pod -n "$NS" -l app=aries-mediator-db -o jsonpath='{.items[0].metadata.name}')
export NEW_DB_PRIMARY=$(oc get pod -n "$NS" -l postgres-operator.crunchydata.com/role=master,postgres-operator.crunchydata.com/cluster=mediator-database -o jsonpath='{.items[0].metadata.name}')
```

Verify source and target pod health:

```bash
# Verify source database is responsive
oc exec -n "$NS" "$OLD_DB_POD" -- psql -U postgres -d aries-mediator-agent-wallet -c "\dt+"

# Verify target Crunchy cluster is ready
oc get postgrescluster mediator-database -n "$NS"
oc exec -n "$NS" "$NEW_DB_PRIMARY" -c database -- pg_isready -U credomediator -d aries-mediator-agent-wallet
```

---

### Phase 1 — Traffic Shutdown (Access Cut)

1. Disable ArgoCD automated sync on the application:
   ```bash
   oc patch application 4a9599-prod-mediator-credo -n openshift-gitops --type merge -p '{"spec":{"syncPolicy":null}}'
   ```

2. Scale the Mediator deployment to 0:
   ```bash
   oc scale deployment "$APP" -n "$NS" --replicas=0
   oc wait --for=delete pod -l app="$APP" -n "$NS" --timeout=120s
   ```

3. Confirm no active client connections remain on the source database:
   ```bash
   oc exec -n "$NS" "$OLD_DB_POD" -- psql -U postgres -c \
     "SELECT pid, usename, client_addr, application_name, state FROM pg_stat_activity WHERE datname = 'aries-mediator-agent-wallet';"
   ```

---

### Phase 2 — Database Export from Source

1. Run `pg_dump` from the legacy database pod:
   ```bash
   oc exec -n "$NS" "$OLD_DB_POD" -- pg_dump \
     -U postgres \
     -F c \
     -b \
     -v \
     -f /tmp/mediator_wallet_cutover.dump \
     aries-mediator-agent-wallet
   ```

2. Copy dump artifact locally or verify size:
   ```bash
   oc exec -n "$NS" "$OLD_DB_POD" -- ls -lh /tmp/mediator_wallet_cutover.dump
   ```

3. Capture table count baseline from the source:
   ```bash
   oc exec -n "$NS" "$OLD_DB_POD" -- psql -U postgres -d aries-mediator-agent-wallet -t -c \
     "SELECT count(*) FROM items;"
   ```

---

### Phase 3 — Restore into Crunchy PostgreSQL Cluster

1. Copy dump file to the target primary pod (or pipe via pg_restore):
   ```bash
   oc exec -i -n "$NS" "$NEW_DB_PRIMARY" -c database -- pg_restore \
     -U credomediator \
     -d aries-mediator-agent-wallet \
     --clean \
     --if-exists \
     --no-owner \
     --no-privileges \
     -v < /local/path/to/mediator_wallet_cutover.dump
   ```

2. Verify restoration and compare table counts:
   ```bash
   oc exec -n "$NS" "$NEW_DB_PRIMARY" -c database -- psql -U credomediator -d aries-mediator-agent-wallet -c \
     "SELECT count(*) FROM items;"
   ```

3. Ensure table ownership and privileges are assigned to `credomediator`:
   ```bash
   oc exec -n "$NS" "$NEW_DB_PRIMARY" -c database -- psql -U postgres -d aries-mediator-agent-wallet -c \
     "GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO credomediator; \
      GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO credomediator;"
   ```

---

### Phase 4 — NetworkPolicy & GitOps Cutover

1. Ensure the communication policy between Mediator and the Crunchy cluster is applied:
   ```bash
   oc apply -f services/mediator-credo/networkpolicies/mediator-to-mediator-database.yaml -n "$NS"
   ```

2. Update Helm values in GitOps repository (`services/mediator-credo/charts/prod/values.yaml`):
   - Set database host to `mediator-database-primary`
   - Set user to `credomediator`
   - Set database secret reference to `mediator-database-pguser-credomediator`
   - Configure `PICKUP_SETTINGS` with `{"useBaseConnection": true}` so pickup queue shares the primary connection.

3. Sync ArgoCD application:
   ```bash
   # Sync mediator-credo with new values
   argocd app sync 4a9599-prod-mediator-credo
   ```

---

### Phase 5 — Service Restart & Verification

1. Scale `didcomm-mediator-credo` back up to 1 replica (if not managed by ArgoCD sync):
   ```bash
   oc scale deployment "$APP" -n "$NS" --replicas=1
   oc rollout status deployment/"$APP" -n "$NS" --timeout=180s
   ```

2. Check Mediator agent logs for database connection and startup:
   ```bash
   oc logs -n "$NS" -l app="$APP" --tail=100 -f
   ```
   *Verify:* Look for successful Askar wallet initialization and message pickup listener attachment without SSL or authentication errors.

3. Live endpoint verification:
   ```bash
   # HTTP readiness / liveness
   curl -s -k https://mediator.digitaltrust.gov.bc.ca/ready | jq .
   curl -s -k https://mediator.digitaltrust.gov.bc.ca/live | jq .

   # WebSocket connectivity check
   wscat -c wss://mediator.digitaltrust.gov.bc.ca
   ```

---

### Phase 6 — Post-Cutover Cleanup & Backup Reconfiguration

1. **Trigger Immediate pgBackRest Full Backup on Crunchy:**
   ```bash
   oc annotate postgrescluster mediator-database -n "$NS" \
     postgres-operator.crunchydata.com/pgbackrest-backup="$(date +%Y%m%d-%H%M%S)" --overwrite
   ```

2. **Update Backup Storage Configuration:**
   - In `helm-values/4a9599-dts/prod/backup-storage.yaml`, decommission or comment out the legacy `aries-mediator-db` backup schedule (PR [#121](https://github.com/bcgov-c/ministry-gitops-ditp/pull/121)).
   - Verify pgBackRest daily scheduled backups on the Crunchy cluster are active.

3. **Re-enable ArgoCD Auto-Sync:**
   ```bash
   oc patch application 4a9599-prod-mediator-credo -n openshift-gitops --type merge \
     -p '{"spec":{"syncPolicy":{"automated":{"prune":true,"selfHeal":true}}}}'
   ```

4. **Decommission Legacy Database:**
   - After a 7-day soak period, scale `aries-mediator-db` to 0 replicas.
   - Archive PVC snapshots before final removal.

---

## Rollback Procedure

If data corruption, connection timeouts, or fatal agent crashes occur during cutover:

1. **Scale down Mediator:**
   ```bash
   oc scale deployment "$APP" -n "$NS" --replicas=0
   ```
2. **Revert GitOps Values:**
   - Revert `values.yaml` in `services/mediator-credo/charts/prod/` to point back to `aries-mediator-db:5432`.
   - Commit and sync ArgoCD.
3. **Restart Mediator on Source:**
   ```bash
   oc scale deployment "$APP" -n "$NS" --replicas=1
   oc rollout status deployment/"$APP" -n "$NS"
   ```
4. **Validate Live Traffic:**
   - Test `/ready` and `/live` endpoints.
