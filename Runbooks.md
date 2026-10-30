# Operational Runbooks & Archive

Central archive of operational procedures, maintenance playbooks, disaster recovery plans, and migration runbooks for sovereign OpenShift services in DITP.

---

## Runbook Catalog

### Database Migrations & Cutovers

| Runbook | Service | Environment | Date | Status | Description |
|---|---|---|---|---|---|
| **[Mediator to Crunchy PostgreSQL Migration](Runbook-Mediator-Crunchy-Migration)** | `didcomm-mediator-credo` | `4a9599-prod` | 2026-10-25 | **Executed & Archived** | Production cutover of the Credo DIDComm Mediator wallet and pickup database from standalone PostgreSQL (`aries-mediator-db`) to HA Crunchy PostgresCluster (`mediator-database`). |
| **Traction Multi-DB Migration (Dev)** | `traction` | `bc0192-dev` | 2026-08-18 | **Executed & Archived** | Migration of Traction ACA-Py agent from single Askar multitenant wallet to per-tenant database architecture. *(Source: `docs/traction-multidb-migration-runbook.md`)* |
| **Traction Multi-DB Migration (Test)** | `traction` | `bc0192-test` | 2026-08-25 | **Executed & Archived** | Test environment cutover and dry-run rehearsal for Traction multi-database architecture. *(Source: `docs/traction-multidb-migration-runbook-test.md`)* |

### Infrastructure & Cluster Operations

| Runbook | Component | Environment | Date | Status | Description |
|---|---|---|---|---|---|
| **SeaweedFS Capacity Expansion** | `seaweedfs` | `ca7f8f-tools` | 2026-06-20 | **Active Runbook** | Procedure for safely resizing object storage PersistentVolumeClaims without storage downtime. *(Source: `docs/seaweedfs-capacity-expansion-runbook.md`)* |

---

## Archiving Guidelines

When planning and executing production operations, migrations, or disaster recovery drills, follow this lifecycle to ensure reproducibility and team transparency:

1. **Pre-flight & Rehearsal**: Draft the runbook in git or the wiki prior to the maintenance window. Validate all CLI commands, resource names, and pod selectors against live cluster state.
2. **Execution**: During the maintenance window, follow phases strictly. Record real timestamps, backup snapshot IDs, and any deviation or unexpected behavior.
3. **Post-Window Archival**: Once the window concludes and post-cutover monitoring has stabilized, archive the finalized runbook here with verified facts, baseline metrics, and outcomes.
4. **Link to Tracking Issues**: Always link the runbook to its corresponding GitHub tracking issue (e.g., [DITP-DevOps#271](https://github.com/bcgov/DITP-DevOps/issues/271)) and related PRs.

---

## Standard Runbook Structure

Every archived runbook should follow this standard format:

- **Metadata Header**: Environment, namespace, cluster, target database/workload, maintenance window date, operator(s), and related issues/PRs.
- **Verified Environment Facts**: Live resource names, pod counts, HPA settings, baseline database sizes, and active connection paths before starting.
- **Critical Hazards & Warnings**: "Read before you start" section highlighting irreversible operations, backup retention hazards, ArgoCD auto-sync behaviors, or network isolation gotchas.
- **Phase-by-Phase Execution**:
  - `Phase 0`: Discovery & Baseline Capture
  - `Phase 1`: Pre-Cutover Preparation (ArgoCD pauses, NetworkPolicies, target cluster readiness)
  - `Phase 2`: Traffic Cut-off & Access Shutdown
  - `Phase 3`: Data Export & Integrity Verification
  - `Phase 4`: Data Import & Restoration into Target
  - `Phase 5`: Configuration & GitOps Cutover (Helm values, connection strings, secrets)
  - `Phase 6`: Workload Restart & Health Validation
  - `Phase 7`: Post-Cutover Monitoring & Backup Configuration
- **Rollback Procedure**: Step-by-step fallback commands in case of abort.
