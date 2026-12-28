# production-ai-platform

End to end AI agent and retrieval platform on AWS, built to production standards: Terraform, EKS, ArgoCD GitOps, FastAPI, the Anthropic API, and full observability. This is my reference build for the platform patterns I run on on-prem Kubernetes at work, rebuilt in the open on managed cloud so the design decisions are visible.

The infrastructure and delivery path are complete: remote state with native locking, an OIDC trust path for CI, VPC and networking, a hand-rolled EKS cluster, ArgoCD, and a kube-prometheus-stack monitoring stack, all driven from a GitHub Actions pipeline that goes code to ECR to git to the cluster. The application layer, an incident knowledge service with retrieval, is in active build.

Status: infrastructure and GitOps delivery done, application layer in progress.

## Architecture

```mermaid
---
title: Present Architecture
---
flowchart LR
    Dev[Local Machine: Terraform]

    subgraph GitHub[GitHub]
        direction LR
        PR[Pull Request] --triggers--> GHA[GitHub Actions: fmt and validate]
        GHAB[Github Actions: build and push]
    end

    subgraph AWS
        direction TB
        S3[(State Bucket)]
        ECR[ECR Repo]
        subgraph VPC
            subgraph EKS[EKS Cluster]
                Argo[ArgoCD]
            end
        end
    end
    Dev -->|remote state| S3
    Dev -->|deploy from local machine| AWS
    Dev -->|opens PR| PR
    GHAB -->|push image| ECR
    Argo --> |watches main, syncs| GitHub
    Argo --> |deploy to| EKS

```

## Stack
- Infrastructure: Terraform, AWS (S3, ECR, EKS)
- Delivery: GitHub Actions, ArgoCD
- App: FastAPI (Python)
- AI: Anthropic API (direct)
- Observability: Prometheus, Grafana

## Running locally
_Will fill in once there is an app to run._

## Phase log
- 06-26-2026  Bootstrap: remote state backend on S3 with native lockfile locking.
- 06-27-2026  Shared: single ECR repository, promoted across envs by SHA tag.
- 06-27-2026  Shared: OIDC provider that allows GHA aws access.
- 06-30-2026  .github/workflows: GHA CI workflow, builds and pushes to ECR
- 07-02-2026  Shared: VPC, IGW, subnets, NAT, rt tables
- 07-05-2026  dev: hand-rolled EKS cluster, node group, pod identity agent, EBS CSI driver, AWS-LBC, metrics server
- 07-05-2026  dev: ArgoCD deployed via Helm
- 07-10-2026  deploy/: first end-to-end GitOps sync. Placeholder image built by CI,
              pushed to ECR, deployed to the cluster by ArgoCD from git. The
              delivery pipeline is connected: code -> CI -> ECR -> git -> ArgoCD -> EKS.
- 07-10-2026  Docs: directory-level READMEs for vpc, ecr, iam, envs/dev, deploy.
              Architecture diagram updated to present state. Tagged v0.2.0.
- 07-11-2026  monitoring: kube-prometheus-stack (Prometheus, Grafana, Alertmanager,
              node-exporter, kube-state-metrics) deployed via ArgoCD Helm source.
              Required ServerSideApply=true, the chart's CRDs exceed the 262KB
              annotation limit that client-side apply relies on.
- 07-11-2026  .github/workflows: Terraform CI restructured into three jobs
              (changes / terraform / terraform-gate). The gate always runs so a
              path filtered required check can never deadlock a PR.
- 07-13-2026  Started the Knowledge Service, a FastAPI application that will become an
              incident knowledge base. I Set up the project with uv using a src layout so
              the package is installed and imported the way production does it, and
              exposed a single /health endpoint. The health check deliberately touches
              no dependencies, because a liveness probe that queries the database will
              report a healthy pod as dead during a transient database blip and
              Kubernetes will kill it.
- 07-13-2026  Wrote a multi stage Dockerfile for the service. The build stage installs
              dependencies from the lockfile before the source is copied, so editing
              application code does not invalidate the dependency layer and rebuilds
              stay fast. The runtime stage copies only the built virtual environment and
              the source, runs as a non root user, and puts the venv on PATH so uvicorn
              runs directly without uv present in the final image.
- 07-13-2026  Cut the pipeline over from the nginx placeholder to the real FastAPI
              service. CI now builds and pushes the Knowledge Service image to ECR,
              and ArgoCD deploys it to the cluster from Git. The full platform is
              now carrying a real application: code to GitHub Actions to ECR to Git to
              ArgoCD to EKS. The placeholder has been removed.
- 07-14-2026  Added typed application configuration (config.py) using pydantic-settings.
              Settings load from environment variables with a .env file for local
              development, and required fields (env_name, database_url) have no defaults,
              so the application fails immediately at startup if configuration is missing
              rather than crashing later. Constrained fields use Literal types, so an
              invalid environment or log level is rejected at load time.
- 07-17-2026  Added structured JSON logging (core/logging_config.py). Configured the
              root logger with a single stdout handler and a JSON formatter that
              includes timestamp, level, and logger name, so every log line is
              machine parseable and ready for the observability stack. Redirected
              uvicorn's own loggers (uvicorn, uvicorn.access, uvicorn.error) to
              propagate to the root logger, so framework logs are structured too and
              not just the application's own. The log level is read from typed
              configuration rather than hardcoded.
- 07-17-2026  Added custom domain exceptions (core/exceptions.py). A base
              KnowledgeServiceError gives every domain error a common parent class and a
              single type a handler can catch, and IncidentNotFoundError carries the
              missing incident's id and builds its own message. The exceptions dont need to
              know anything about HTTP. The service layer raises them in plain domain terms,
              and a handler at the API boundary (which will be added in step 5, once routes exist)
              will translate them into HTTP responses. This keeps business logic
              independent of the web framework.
