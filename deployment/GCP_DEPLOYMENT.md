# TrafQuest platform: Google Cloud deployment plan

**Last updated:** 23 December 2026 · **Status:** Plan agreed with TrafQuest (email of 11 December 2026), hosting not built yet

This is how we set up, deploy and hand over the platform on TrafQuest's own Google Cloud account. The app-side settings (storage, OCR, Gemini, worker) are already documented in `Trafquest-backend/docs/deployment.md`. This file covers the hosting around them and the work still to do.

## 1. What is ready and what is missing

| Area | State |
|---|---|
| File storage on Cloud Storage (`STORAGE_BACKEND=object_store`) | Built (B06a) |
| Job queue and worker (Procrastinate on PostgreSQL) | Built (B06b) |
| OCR: Document AI Enterprise OCR, `eu`, online requests only | Built (B07) |
| Gemini on Vertex AI, `eu`, service-account auth, no caching or grounding in code | Built (B09) |
| Health page for database, storage and inference | Built (B20) |
| Backups and restore runbook | Written (`Trafquest-backend/docs/backup-restore.md`) |
| Dockerfiles (API/worker, frontend) | **Missing** |
| Infrastructure as code (Terraform) | **Missing** |
| Deploy pipeline (CI to Cloud Run) | **Missing** |
| Cloud SQL, Cloud Run, load balancer, Secret Manager, monitoring | **Missing** |

## 2. Target architecture

```
                    tg.<trafquest-domain>  (DNS: TrafQuest)
                               │
              Global external HTTPS load balancer
              managed TLS cert · Cloud Armor policy
                 │                               │
            /api/*                           everything else
                 │                               │
        Cloud Run: tq-api                Cloud Run: tq-web
        (FastAPI, SA tq-api)             (nginx, static Vite build)
                 │
   ┌─────────────┼─────────────────┬────────────────────┐
   │             │                 │                    │
Cloud SQL     Cloud Storage    Document AI (eu)    Vertex AI Gemini (eu)
PostgreSQL    private bucket   Enterprise OCR
(private IP)       ▲                ▲                    ▲
   ▲               └────────────────┴────────────────────┘
   │                                │
   └──────────── tq-worker (Procrastinate, SA tq-worker)
                 LibreOffice + bubblewrap

Cloud Run job tq-migrate: alembic upgrade head before each release
Secret Manager: database credentials and app secrets
Cloud Logging / Monitoring: logs, uptime checks, alerts
```

- **Region:** `europe-west1` for Cloud Run, Cloud SQL and the bucket. Document AI and Vertex AI use the `eu` location.
- **Projects:** `trafquest-dev` and `trafquest-prod`, each with the same layout. Production is changed only through the pipeline.
- **One origin:** the load balancer serves the API and the frontend from one domain, so `CORS_ALLOWED_ORIGINS` is that one origin and session cookies stay first-party.

## 3. Phase 0: needed from TrafQuest (blocks everything)

| # | Item | Why |
|---|---|---|
| 1 | Organisation, plus projects `trafquest-dev` and `trafquest-prod` | Their account, their ownership |
| 2 | **Invoiced** billing account linked to both projects | Required for the abuse-monitoring exemption |
| 3 | Owner on both projects for bgajipara@pragetx.com and spatoliya@pragetx.com | We set up, deploy and run the platform until handover |
| 4 | Abuse-monitoring logging exemption request, filed by the account owner | Zero data retention for Gemini prompts |
| 5 | Monthly budget cap | Budget alert on the project |
| 6 | Subdomain and DNS access (for example `tg.trafquest.com`) | Load balancer certificate and DNS record |
| 7 | Optional: Google confirmation letter on no training (Vertex AI and Document AI) | Written proof for their compliance file |

Keep every confirmation (exemption, letter, processor location) in the handover pack.

## 4. Phase 1: project foundation (each project)

1. **APIs:** `run`, `sqladmin`, `storage`, `documentai`, `aiplatform`, `secretmanager`, `artifactregistry`, `cloudbuild`, `cloudscheduler`, `compute`, `servicenetworking`, `monitoring`, `logging`.
2. **Service accounts.** Neither uses a key file. Cloud Run attaches them.

   | Account | Roles |
   |---|---|
   | `tq-api` | `cloudsql.client`, `secretmanager.secretAccessor` (on its secrets), `storage.objectUser` (on the bucket), `aiplatform.user` |
   | `tq-worker` | as `tq-api`, plus `documentai.apiUser` |
   | `tq-deployer` (CI, via Workload Identity Federation from GitHub) | `run.developer`, `artifactregistry.writer`, `iam.serviceAccountUser` on the two runtime accounts |

3. **Artifact Registry:** one Docker repo in `europe-west1`.
4. **Network:** one VPC, a private services connection for Cloud SQL, and Direct VPC egress from Cloud Run so the database has no public IP.
5. **Org policies:** no service-account key creation, uniform bucket access, resource locations limited to EU.

## 5. Phase 2: data and AI services

**Cloud SQL for PostgreSQL**
- Production: HA (regional), private IP only, automated daily backups kept 30 days, point-in-time recovery on, deletion protection on, a maintenance window out of working hours. Dev: single zone, smaller tier.
- Enable `vector` (pgvector). Use PostgreSQL 18 if Cloud SQL offers it in the region. Otherwise use 17 and run the test suite against it before go-live.
- Database role `trafquest`, password in Secret Manager. The test role with `CREATEDB` stays in dev only.

**Cloud Storage:** commands in `Trafquest-backend/docs/deployment.md`: EU location, uniform access, public access prevention, versioning. Add a lifecycle rule that deletes noncurrent versions after 30 days.

**Document AI:** create an Enterprise Document OCR processor in `eu`. Save the processor GET response, which shows `locations/eu`, as residency proof.

**Vertex AI:**
- Turn off data caching for the project.
- No request-response logging.
- Confirm the abuse-monitoring exemption is granted.
- Check quota: it must cover `AI_MAX_CONCURRENT` × worker instances.

**Secret Manager:** `DATABASE_URL` (or the password alone) and any app secret. Mount them into Cloud Run as env vars pinned to a version. Rotate them at handover.

## 6. Phase 3: code and pipeline work (our side, session B24)

1. **Backend Dockerfile:** Python 3.15, `requirements.txt` with hashes, non-root user, `app/` and `alembic/`. A `worker` target adds `libreoffice-writer-nogui`, `libreoffice-calc-nogui` and `bubblewrap`. The API image leaves them out.
2. **Frontend Dockerfile:** `npm ci && npm run build`, served by nginx with the same security headers as `npm run preview`. `VITE_API_BASE_URL=/api/v1`.
3. **Cloud Run services and job**

   | Name | Type | Settings |
   |---|---|---|
   | `tq-api` | service | min 1 instance in prod (no cold start), ingress through the load balancer only, startup and liveness probes on the health route |
   | `tq-worker` | worker pool, or service with always-on CPU | min 1, CPU not throttled, runs `procrastinate --app=app.jobs.app worker --queues=pipeline,output,default --concurrency=2`, termination grace long enough to finish a stage |
   | `tq-web` | service | ingress through the load balancer only |
   | `tq-migrate` | job | `alembic upgrade head`, run before each release |

4. **Load balancer:** global external HTTPS, Google-managed certificate for the subdomain, HTTP to HTTPS redirect, serverless NEGs for `tq-api` and `tq-web`, Cloud Armor (OWASP preset rules and a rate limit on the sign-in route).
5. **Terraform:** everything in phases 1 to 3 written as code in a `Trafquest-infra` repo, with state in a GCS bucket in each project. Run it as-is for dev and as-is for prod, so the two match and the setup can be rebuilt.
6. **Deploy pipeline (GitHub Actions, Workload Identity Federation, no keys):**
   - Merge to `develop`: build and push images tagged with the commit, run `tq-migrate` on dev, deploy to dev, smoke test.
   - Release tag on `main`: deploy the **same image digests** to prod after a manual approval, migrate first, then roll out with traffic on the new revision. Keep the previous revision for one-command rollback.
   - Migrations must be backward compatible (expand, then contract) so a rollback of the app never needs a database rollback.
7. **Production env:** `ENVIRONMENT=production`, `STORAGE_BACKEND=object_store`, `STORAGE_BUCKET`, `INFERENCE_BACKEND=vertex`, `GOOGLE_CLOUD_PROJECT`, `VERTEX_LOCATION=eu`, `DOCUMENTAI_*`, `DEPLOYMENT_MODE=cloud`, `CORS_ALLOWED_ORIGINS=https://tg.<domain>`, `GEMINI_STRONG_ENABLED=false`, `QUALITY_REAL_DATA_ALLOWED=false`.

## 7. Phase 4: operations

**Monitoring and alerts** (to the PragetX on-call email until handover, then to TrafQuest):
- Uptime check on the public URL and `/api/v1` health route.
- API 5xx rate, p95 latency.
- Worker: no heartbeat, queue depth, jobs failed.
- Cloud SQL CPU, memory, storage and connection count.
- `llm.cost_limit_passed` log-based metric.
- Budget alerts at 50 %, 90 % and 100 %.

**Logging:** structured JSON logs (already redacted in `app/core/logging`), no RFP text in logs. Log retention 30 days by default. Audit trail stays in the database.

**Backups and recovery:**
- Cloud SQL backups and PITR, plus bucket versioning, as in `backup-restore.md`.
- Targets: RPO 15 minutes, RTO 4 hours.
- Test a restore into dev before go-live and every quarter.

**Security:**
- Cloud Armor, private database, no service-account keys, least-privilege roles.
- Dependency audit in CI (already weekly), Artifact Registry vulnerability scanning on images.
- Data Access audit logs on for Storage and Secret Manager.

## 8. Phase 5: go-live checklist

- [ ] Every item in the Vertex AI checklist in `Trafquest-backend/docs/deployment.md` (caching off, exemption granted, invoiced billing, budget alert, strong model off, embedding price set, EU surcharge checked)
- [ ] Health page green for database, storage and inference in prod
- [ ] bubblewrap sandbox proven on the worker runtime (see risks)
- [ ] Restore test done and timed
- [ ] Load test: 10 RFPs of 40 pages processed at once without stalled jobs or quota errors
- [ ] Quality runs (B23) on real RFPs in dev, W8 written confirmation received
- [ ] Real cost per RFP from `llm_call` compared with the estimate (USD 0.40–1.20 per RFP)
- [ ] Alerts fire to the right inbox (trigger one by hand)
- [ ] Runbook written: deploy, rollback, restore, rotate secrets, scale worker

## 9. Phase 6: handover

1. Move alert recipients and the on-call contact to TrafQuest.
2. Rotate every secret and the database password.
3. Hand over the Terraform repo, the runbook and the compliance pack (exemption, no-training letter, processor location proof).
4. Remove all PragetX IAM bindings and the GitHub deploy identity, or move it to TrafQuest's GitHub org.
5. TrafQuest confirms in writing that access is removed.

## 10. Estimated cost (billed to TrafQuest)

| Item | Estimate |
|---|---|
| AI and OCR | about USD 0.0025–0.004 per page, USD 0.40–1.20 per RFP of 20–40 pages (2027 Gemini Flash prices) |
| Fixed hosting, one project | about USD 80–200 a month. Prod HA Cloud SQL, the load balancer with Cloud Armor and an always-on worker push it towards the top of that range. Dev adds about USD 40–80 a month. |

Confirm both against real usage in the first month.

## 11. Risks and open checks

| Risk | What to do |
|---|---|
| bubblewrap needs unprivileged user namespaces, which Cloud Run may not allow | Test first in dev. If it fails, run `tq-worker` on a small Compute Engine VM (Container-Optimized OS, managed instance group of 1) or GKE Autopilot |
| Request-driven Cloud Run with CPU throttling stalls background jobs | Worker pool, or always-on CPU with min 1 instance |
| PostgreSQL 18 not yet offered on Cloud SQL | Run on 17 and test before go-live |
| Abuse-monitoring exemption takes weeks | File it on day one. Keep real RFPs out of prod until it is granted |
| Vertex AI quota lower than worker concurrency | Request a quota increase before the load test |
| Owner role for PragetX is broader than needed | Accepted for setup. Remove at handover (phase 6) |
