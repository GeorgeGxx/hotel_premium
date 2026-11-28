# Deployment Strategy & Promotion Pipeline — `hotel_premium`

> **Status:** GCP/GKE is the target in this repository. Bitbucket cloud publishing/deployment is disabled unless `ENABLE_GCP_DEPLOY=true`. Staging and production retain manual approval. Terraform in this pipeline is offline format/validation, not cloud apply. See [Cloud Deployment Status](../cloud-deployment-status.md).

## 1. Environment profiles

| Profile | Intended runtime | Helm values | Current status |
|---|---|---|---|
| Local / dev | Docker Compose or Minikube | `values-dev.yaml` | Available for local development and validation. |
| Staging | GKE target | `values-staging.yaml` | Not deployed by default; manual Bitbucket step plus explicit GCP opt-in. |
| Production | GKE target | `values-prod.yaml` | Not deployed by default; manual Bitbucket step plus explicit GCP opt-in and cloud-owner approval. |

Cloud database, cache, Kafka, registry, and ingress resources must be verified from the GCP Terraform plan and account. Values files describe configuration; they do not prove resources exist or service-level targets have been measured.

## 2. CI and gated delivery

The current pipeline is `bitbucket-pipelines.yml`:

```mermaid
flowchart LR
    PR[Pull request] --> Tests[Unit tests and frontend build]
    Tests --> Security[SAST, secret, IaC and image checks]
    Security --> Policy[Helm and policy validation]
    Policy --> Terraform[Offline GCP Terraform validation]
    Main[master pipeline] --> Build[Build local candidate images and SBOM]
    Build --> Gate{ENABLE_GCP_DEPLOY=true?}
    Gate -->|No| Stop[Exit before GCP authentication]
    Gate -->|Yes| Manual[Manual staging or production step]
    Manual --> Deploy[GKE and GAR deployment]
    Deploy --> QA[Optional configured post-deploy QA]
```

The default is fail-closed: the deploy step exits before GCP authentication unless `ENABLE_GCP_DEPLOY=true`. If enabled for an approved change, it additionally requires the GCP service-account key and project/cluster configuration. Staging and production pipeline steps are manual. Keep both controls in place.

## 3. Rollout and rollback

For an authorized future GKE rollout, first confirm the exact GCP project, cluster, region, namespace, and Terraform state. Verify image provenance/digest and render the selected Helm values; inspect the diff and migration compatibility before the manual step is approved. Use Helm `--atomic --wait` in the pipeline for deployment recovery and verify service health and business workflows before promotion.

Do not present GKE rollback commands as routine operations until a rollout exists in the target cluster. For local Minikube releases, use the local Helm/rollback commands in the operations runbook.

## 4. Data migration

Database changes must be backward compatible across the rolling upgrade. Use an expand-and-contract migration, verify the GCP Cloud SQL maintenance/backup configuration in the approved plan, and define a tested restore point before enabling a production release.
