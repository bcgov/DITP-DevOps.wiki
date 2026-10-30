# Observability Strategy — Wiki

Implementation wiki for the DITP observability spike ([issue #330](https://github.com/bcgov/DITP-DevOps/issues/330)).

Covers infrastructure requirements, per-service instrumentation plans, and Helm chart changes for adding distributed tracing, metrics, profiling, and frontend monitoring across sovereign OpenShift services.

---

## Phase Overview

| Phase | Scope | Effort | Status |
|---|---|---|---|
| **Phase 1 — Infrastructure** | Deploy Tempo + Mimir via ArgoCD; update Alloy config; import dashboards; validate end-to-end pipeline in dev | ~4–5 days | Done |
| **Phase 2 — Service Onboarding** | OTel auto-instrumentation + Helm chart updates for the 8 deployed services | ~33h | Tickets filed, not started |
| **Phase 3 — Profiling & RUM** | Pyroscope profiling + Faro RUM per service | ~27h | Pyroscope deployed; service work not started |
| **Phase 4 — Advanced Instrumentation** | Custom spans, DIDComm context propagation, wallet/crypto tracing | Ongoing | Blueprint only |

---

## Wiki Sections

### Observability Strategy

Documentation for the DITP observability architecture, telemetry pipelines, and service onboarding ([issue #330](https://github.com/bcgov/DITP-DevOps/issues/330)).

- [Architecture & Infrastructure](Architecture-and-Infrastructure)
- [Local Development](Local-Development)
- [Phase 1 — Infrastructure Rollout](Phase-1-Infrastructure-Rollout)
- [Phase 2 — Service Onboarding](Phase-2-Service-Onboarding)
- [Phase 3 — Profiling & RUM](Phase-3-Profiling-and-RUM)
- [Phase 4 — Advanced Instrumentation](Phase-4-Advanced-Instrumentation)
- [Helm Chart Assessments](Helm-Chart-Assessments)

### Operations & Runbooks

Central archive for operational procedures, database migrations, maintenance playbooks, and disaster recovery runbooks.

- **[Runbook Archive](Runbooks)** — Central catalog, archiving guidelines, and template for DITP operations runbooks
- **[Mediator to Crunchy PostgreSQL Migration](Runbook-Mediator-Crunchy-Migration)** — Production database migration runbook for `didcomm-mediator-credo` (`4a9599-prod`)

---

## Services in Scope

| Service | Stack | Faro RUM |
|---|---|---|
| acapy-agent | Python / aiohttp | No |
| acapy-vc-authn-oidc | Python / Nuxt 3 | Yes |
| bcgov/traction | Node.js / Python / Vue 3 | Yes |
| acapy-endorser-service | Python / FastAPI | No |
| didwebvh-server-py | Python / FastAPI / Jinja2 | Yes |
| credo-ts | TypeScript / Node.js (library) | Yes (consumers) |
| didcomm-mediator-credo | TypeScript / Node.js | No |
| bc-wallet-demo | TypeScript / React / Node.js | Yes |
| digital-trust-common-service | NestJS / TypeScript / React | Yes |

`credo-ts` is a library rather than a deployed service — it has no pod of its own, so instrumentation lands in the services that consume it (`didcomm-mediator-credo`, `bc-wallet-demo`). Phase 2 therefore covers the 8 deployed services, and Phases 3 and 4 treat credo-ts the same way, targeting consuming service charts.
