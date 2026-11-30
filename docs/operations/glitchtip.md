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

Open `http://localhost:8092`, create a project, then place its backend DSN in the ignored local `.env` as `GLITCHTIP_BACKEND_DSN` and browser DSN as `VITE_GLITCHTIP_DSN`. Compose maps the backend value to `SENTRY_DSN`; the frontend reads the browser DSN from a runtime-generated config file, so changing it does not rebuild the image. Blank values keep reporting disabled. Use synthetic events to check ingestion.

After changing those `.env` values, recreate only the reporting workloads to apply them without rebuilding:

```powershell
docker compose -f compose.yaml -f compose.glitchtip.yaml up -d --force-recreate hotel-room-service hotel-stay-service hotel-billing-service hotel-notification-worker hotel-frontend
```

The PostgreSQL 18 volume layout is for a new data directory and does not migrate PostgreSQL 16 data. Preserve the named volume when stopping; back up events before deleting it.

Compose publishes the hotel database and Redis only on loopback. Application containers continue to use their internal Compose network.

## Minikube

After Hotel Premium is up in Minikube, use the unified CLI to create local secrets, provision isolated PostgreSQL 18 storage, and install the pinned chart:

```powershell
.\platform-minikube.ps1 glitchtip -Action install
kubectl port-forward -n glitchtip svc/glitchtip-web 8092:80
```

Create the first user and project at `http://localhost:8092`. Then configure the backend DSN to use the in-cluster service name and the browser DSN to use the forwarded URL:

```powershell
.\platform-minikube.ps1 glitchtip -Action configure -BackendDsn '<cluster-reachable DSN>' -BrowserDsn '<browser-reachable DSN>'
```

The CLI preserves generated Django/database credentials across reruns and writes DSNs to the app namespace Secret. The Hotel frontend serves a runtime config file, so DSN changes do not require rebuilding its image. Use `-Action status` to inspect GlitchTip; its PostgreSQL data persists in a dedicated 2 GiB PVC.

## GKE target deployment (gated)

The official chart values are in `k8s/helm/glitchtip/values-gke.yaml`. GKE rollout remains disabled unless `ENABLE_GCP_DEPLOY=true`, and staging/production require the existing manual approval. Provision the named database and Django secrets through the approved secret path; ingress is disabled and `errors.example.invalid` is a placeholder. No GCP deployment or ingestion test is asserted by these configuration files.

Before a future major-version change, back up PostgreSQL. GlitchTip 7 requires PostgreSQL 15 or newer; installations older than 6.0.9 must migrate through 6.2.6 before upgrading to 7.0. Configure retention and trusted proxy ranges to match the actual data policy and network path.
