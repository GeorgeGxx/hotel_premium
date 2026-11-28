# Target State Architecture — `hotel_premium`

> **Provider and rollout status:** GCP/GKE is the target defined by the repository's Terraform and Bitbucket pipeline. Cloud deployment is disabled unless `ENABLE_GCP_DEPLOY=true`; this target topology is not a claim of live infrastructure. See [Cloud Deployment Status](../cloud-deployment-status.md). AWS-only text in older architecture notes is superseded.

## 1. Architectural Vision

The target state of `hotel_premium` is a cloud-native, zero-trust, observable hospitality platform running on **Google Kubernetes Engine (GKE)** (cloud target) and **Minikube / Docker Compose** (local development), adhering strictly to Domain-Driven Design (DDD), Clean Architecture, and DevSecOps automation. GKE deployment remains gated and is not asserted as live.

### Non-Negotiable Stack Constraints
- **Cloud & IaC**: GCP (GKE, Cloud SQL for PostgreSQL, Memorystore, the configured managed Kafka integration, Artifact Registry, Cloud KMS, and Workload Identity), defined in modular **Terraform** and packaged via **Helm**. Cloud resources require an approved plan/apply and are not implied to exist.
- **Backend**: **Go 1.26**, **Gin v1.12.0**, **GORM v1.31.2** (`gorm.io/driver/postgres v1.6.3`), native Go concurrency (`goroutines`, `channels`, `context`, `sync.WaitGroup`, `singleflight`).
- **Frontend**: **React 19** + **TypeScript 5.7** + **Tailwind CSS v4** with strict type safety, WCAG accessibility, real backend API integration, idempotency keys, and billing/folio management.
- **API Gateway & Service Mesh Separation**:
  - **Kong Gateway v3.9.4** (North-South): Edge entry point, routing, rate limiting, CORS, security headers, correlation IDs, header sanitization, and OIDC/JWT integration.
  - **Istio 1.31.2 + Kiali v2.33.0** (East-West): Workload identity (SPIFFE), `PeerAuthentication` with `STRICT` mTLS, `DestinationRule` with `ISTIO_MUTUAL` and outlier detection, and least-privilege `AuthorizationPolicy`.
- **Observability Pipeline**: **Grafana Alloy** (`:3300` / `:4317`) as the unified telemetry collector forwarding distributed traces to **Grafana Tempo** (`:3200`), structured JSON logs to **Grafana Loki** (`:3100`), and metrics to **Prometheus** (`:9090`), visualized in **Grafana** (`:3000`) and **Kiali** (`:20001`).
- **CI/CD**: **Bitbucket Pipelines** for tests, security/IaC/policy checks, immutable image/SBOM build, and gated GCP delivery. `ENABLE_GCP_DEPLOY` must be true for cloud auth and deployment; staging/production retain manual approval.

---

## 2. Target Architecture Topology

```mermaid
flowchart TB
    subgraph GCP["GCP target (private VPC; deployment gated)"]
        subgraph PublicSubnets["Public Subnets"]
            NLB["External HTTPS Load Balancer / Cloud Armor"]
        end

        subgraph PrivateAppSubnets["Private application subnets (GKE Autopilot)"]
            Kong["Kong Gateway v3.9.4 (North-South API Gateway)"]

            subgraph IstioMesh["Istio Service Mesh (STRICT mTLS + AuthorizationPolicy)"]
                FE["hotel-frontend (React 19 / Nginx Non-Root :80 & :5173)"]
                RoomSvc["hotel-room-service (Go 1.26 / Gin / GORM :8081)"]
                StaySvc["hotel-stay-service (Go 1.26 / Gin / GORM :8082)"]
                BillSvc["hotel-billing-service (Go 1.26 / Gin / GORM :8083)"]
                NotifSvc["hotel-notification-worker (Go 1.26 / Kafka Consumer :8084)"]
            end

            subgraph SecurityPlane["Identity & Secrets Plane"]
                KC["Keycloak 26.8.1 (OIDC / RBAC)"]
                Vault["HashiCorp Vault"]
                ESO["External Secrets Operator"]
            end

            subgraph ObsPlane["Observability Plane (observability namespace)"]
                Alloy["Grafana Alloy v1.21.0 (:3300 / :4317)"]
                Prom["Prometheus v3.14.0 (:9090)"]
                Tempo["Grafana Tempo 3.0.5 (:3200)"]
                Loki["Grafana Loki 3.7.8 (:3100)"]
                Grafana["Grafana 13.2.3 (:3000)"]
                Kiali["Kiali v2.33.0 (:20001)"]
            end
        end

        subgraph PrivateDataSubnets["Private Data Subnets (KMS Encrypted)"]
            RDS[("Cloud SQL PostgreSQL 18 (btree_gist)")]
            ElastiCache[("Memorystore for Redis (TLS + Auth)")]
            MSK[["Managed Kafka integration (TLS)"]]
        end
    end

    NLB --> Kong
    Kong -->|"/"| FE
    Kong -->|"/api/v1/rooms"| RoomSvc
    Kong -->|"/api/v1/stays & /api/v1/events/live"| StaySvc
    Kong -->|"/api/v1/billing"| BillSvc
    Kong -->|"/api/v1/notifications"| NotifSvc
    Kong -->|"/auth"| KC

    ESO -->|"Sync Secrets"| Vault
    RoomSvc & StaySvc & BillSvc --> RDS
    RoomSvc & StaySvc & BillSvc --> ElastiCache
    StaySvc -->|"Transactional Outbox"| MSK
    MSK -->|"Consumer + DLQ"| NotifSvc

    RoomSvc & StaySvc & BillSvc & NotifSvc -.->|"OTLP Traces/Logs/Metrics"| Alloy
    Alloy -.-> Tempo & Loki & Prom
    Prom & Tempo & Loki --> Grafana
    Prom & Tempo --> Kiali
```

---

## 3. Bounded Contexts & Domain Responsibilities

| Bounded Context | Service | Aggregate Root(s) | Key Invariants & Persistence Patterns |
| :--- | :--- | :--- | :--- |
| **Inventory & Housekeeping** | `hotel-room-service` | `Room`, `RoomCategory` | Valid status state machine (`AVAILABLE` ↔ `OCCUPIED` ↔ `CLEANING` ↔ `MAINTENANCE`); positive floor and base price; Redis read-through cache (`singleflight`) invalidated on state/price mutation. |
| **Reservations & Stays** | `hotel-stay-service` | `Stay`, `Guest` | Check-out strictly after check-in; zero temporal overlap enforced by PostgreSQL GiST exclusion constraint (`stays_room_period_exclusion`); atomic room state transition + `stay_outbox_events` + `audit_logs` insertion within a single GORM transaction. |
| **Folios & POS Billing** | `hotel-billing-service` | `StayCharge`, `Product`, `CashShift` | `total_price` computed by PostgreSQL `GENERATED ALWAYS AS (quantity * unit_price) STORED`; atomic stay `total_amount` increment and product `stock` decrement; single open `CashShift` per receptionist. |
| **Guest Communications & Telemetry** | `hotel-notification-worker` | `StayLifecycleEvent` | Idempotent event processing (Redis deduplication key `notif:dedup:<event_id>`); bounded worker pool; exponential backoff with jitter; unrecoverable payloads routed to `hotel.stays.lifecycle.v1.dlq`. |

---

## 4. Separation of Concerns: Kong vs. Istio

| Responsibility | Kong Gateway v3.9.4 (North-South) | Istio 1.31.2 + Kiali (East-West) |
| :--- | :--- | :--- |
| **Traffic Direction** | External client (`Browser`, `API Consumer`) into the cluster | Pod-to-pod communication inside the cluster |
| **Authentication & Identity** | OIDC/JWT validation, stripping spoofed client `X-Internal-*` headers, injecting verified claims | SPIFFE workload identity (`cluster.local/ns/dev/sa/<service>-sa`) and `STRICT` mTLS |
| **Traffic Protection** | Edge rate limiting, request size limiting, CORS, security response headers | Circuit breaking (`DestinationRule` outlier detection), connection pool limits, retry budgets, timeouts (`VirtualService`) |
| **Authorization** | Route-level API access control | L4/L7 `AuthorizationPolicy` (default-deny + explicit allow from `kong-gateway` and authorized peer services) |
| **Observability** | Edge HTTP access logs, status codes, latency metrics, W3C `traceparent` propagation | Envoy sidecar mTLS telemetry, service topology graph, and trace correlation in Kiali |
