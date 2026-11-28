# Cloud Deployment Status — `hotel_premium`

Last reviewed: 2026-11-28

## Decision summary

| Topic | Current repository position |
|---|---|
| Cloud provider retained for this project | Google Cloud Platform (GCP) |
| Local development and validation | Docker Compose and Minikube; Bitbucket Pipelines validation |
| Cloud infrastructure code | GCP Terraform root `terraform/environments/gcp/` and modules under `terraform/modules/gcp/` |
| Cloud deployment status | Disabled unless Bitbucket variable `ENABLE_GCP_DEPLOY=true`; keep it false while rollout is paused. Staging and production pipeline steps also require manual approval. |
| AWS in this repository | No AWS Terraform root or AWS deployment pipeline is present in the current project. AWS-only documentation is stale and must not be treated as a supported target. |

GCP is the intended cloud architecture for this repository, not a claim that GCP resources are provisioned or serving traffic. This review verifies checked-in configuration only; it did not inspect GCP projects, service accounts, Terraform state, or live deployments. The Bitbucket pipeline runs validation and provides a gated GKE/GAR deployment path.

## Current pipeline behavior

- Pull requests run unit tests, SAST/IaC and policy checks, and offline GCP Terraform validation.
- The `master` pipeline runs the validation/build sequence and exposes manual staging and production deployment steps.
- The deploy script exits before cloud authentication unless `ENABLE_GCP_DEPLOY=true`; it also requires `GCP_SA_KEY` and GCP project/cluster configuration.
- `platform-minikube.ps1` and Docker Compose are the local execution paths.

A successful Bitbucket run or Terraform validation is not evidence of a live GKE rollout. Preserve manual approvals and keep the opt-in false until the cloud owner authorizes a specific deployment.

## Reactivation checklist

Confirm GCP project/region, Terraform backend/state/workspace, service account scope, GKE/GAR and managed dependencies, secrets, backup/restore, budget alerts, and network/ingress controls. Review the Terraform plan, immutable image digests, rendered Helm manifests, and rollback procedure. Then change the deployment variable only for an approved rollout; do not bypass staging/production manual steps. No deployment was enabled by this documentation change.
