# GlitchTip error tracking

## Scope and safety

GlitchTip 7.0.0 and Helm chart 9.2.0 are pinned. The Go services and React frontend already initialize Sentry-compatible SDKs; their hooks omit request, user, context, extra, breadcrumbs, message, and transaction payloads, redact exception text, and disable trace sampling. GlitchTip supplements the LGTM stack for grouped application errors; it does not replace metrics, logs, or traces. Use synthetic reservations and never send secrets or full payment/reservation records.

GCP/GKE remains an opt-in target. Bitbucket checks `ENABLE_GCP_DEPLOY=true` before GCP authentication and retains manual staging/production promotions. GlitchTip is no longer upgraded as a side effect of every hotel application release; install or upgrade it as a separately reviewed operation when cloud rollout is authorized.

## Docker Compose

The overlay is opt-in, binds only to loopback on port 8092, and uses a dedicated PostgreSQL 18.7 volume. `VALKEY_URL` is explicitly empty, selecting PostgreSQL-backed task/cache storage without adding another service dependency. Use a URL-safe database password because it is embedded in `DATABASE_URL`.

```powershell
$env:GLITCHTIP_DB_PASSWORD = '<URL-safe local password>'
$env:GLITCHTIP_SECRET_KEY = '<generated random secret>'
docker compose -f compose.yaml -f compose.glitchtip.yaml --profile glitchtip up -d glitchtip
```

Open `http://localhost:8092`, create a project, then place the project's backend DSN in the ignored local `.env` as `GLITCHTIP_BACKEND_DSN` and its browser DSN as `VITE_GLITCHTIP_DSN`. The Compose overlay maps the backend value to `SENTRY_DSN` for the Go services and builds the frontend with its browser DSN. Blank values keep reporting disabled. Use synthetic events to check ingestion.

The PostgreSQL 18 volume layout is for a new data directory and does not migrate PostgreSQL 16 data. Preserve the named volume when stopping; back up events before deleting it.

## Minikube

`k8s/helm/glitchtip/values-minikube.yaml` contains local overrides for the official chart but expects `glitchtip-django-secret` (`SECRET_KEY`) and `glitchtip-database-url` (`DATABASE_URL`) to exist. The repository does not currently include a Minikube GlitchTip PostgreSQL provisioner or installer. Provision a local PostgreSQL 15+ service and those secrets before installing chart 9.2.0; port-forward the GlitchTip service to `localhost:8092`. A DSN for server workloads must use a cluster-reachable GlitchTip address, while the browser DSN must use the forwarded host URL. Store each DSN in the correct local environment or namespace Secret; do not commit it.

## GKE target deployment (gated)

The official chart values are in `k8s/helm/glitchtip/values-gke.yaml`. GKE rollout remains disabled unless `ENABLE_GCP_DEPLOY=true`, and staging/production require the existing manual approval. Provision the named database and Django secrets through the approved secret path; ingress is disabled and `errors.example.invalid` is a placeholder. No GCP deployment or ingestion test is asserted by these configuration files.

Before a future major-version change, back up PostgreSQL. GlitchTip 7 requires PostgreSQL 15 or newer; installations older than 6.0.9 must migrate through 6.2.6 before upgrading to 7.0. Configure retention and trusted proxy ranges to match the actual data policy and network path.
