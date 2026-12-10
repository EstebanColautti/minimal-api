# Minimal API

[![CI](https://github.com/EstebanColautti/minimal-api/actions/workflows/ci.yml/badge.svg)](https://github.com/EstebanColautti/minimal-api/actions/workflows/ci.yml)

Task API built with ASP.NET Core on .NET 10. It includes unit tests, PostgreSQL migrations, and a Jenkins pipeline that publishes one container image per commit and promotes it across Kubernetes environments.

## Requirements

- .NET 10 SDK to build and run the tests.
- PostgreSQL for the API data.
- Jenkins with agents labeled `build-agent` and `deploy-agent`.
- Podman, Buildah, and an image registry for the pipeline.
- Kubernetes, kubectl, and Kustomize overlays for dev, QA, and production.

## Build and test

```bash
dotnet restore
dotnet build --configuration Release --no-restore
dotnet test --configuration Release --no-build --logger trx
```

GitHub Actions runs the same build and tests on every push to `main` and on every pull request.

## Configure and run

Set `ConnectionStrings__Todos` to the PostgreSQL connection string. Pass credentials through environment variables or Secrets; the repository does not contain any.

```bash
dotnet run --project src/Api -- migrate
dotnet run --project src/Api
```

The migration creates the tasks table and is safe to run more than once.

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/health/live` | Process status. |
| GET | `/health/ready` | Checks access to the PostgreSQL schema. |
| GET | `/todos` | Lists tasks. |
| GET | `/todos/{id}` | Gets a task. |
| POST | `/todos` | Creates a task with a title of 1 to 200 characters. |
| DELETE | `/todos/{id}` | Deletes a task. |

## Jenkins pipeline

The `Jenkinsfile` uses `checkout scm` to build the revision Jenkins selects.

- Every branch and pull request runs the build and unit tests.
- Only `main` packages and publishes the image `minimal-api:git-<SHA>`.
- The same image is promoted to dev and QA, with migrations, rollout, and HTTP tests.
- Production requires human approval, with a 10-minute timeout.
- The production check is read-only.
- Jenkins archives the TRX results and a summary with the commit, image, and result per environment.
- Workspaces are cleaned at the end of each run.

The build and deploy agents have separate tools and workspaces. The deploy agent receives the kubeconfig as a read-only file. Jenkins runs locally without a public URL, so branches are picked up with a manual multibranch scan instead of webhooks. Agent setup is described in [docs/JENKINS_PIPELINE_ACTIVITIES.md](docs/JENKINS_PIPELINE_ACTIVITIES.md).

## Structure

```text
src/Api/          API and migration command
tests/Api.Tests/  Unit tests
sql/              Migration SQL
k8s/              Base manifests and overlays
scripts/          Deployment, tests, and infrastructure
activities/       Incremental versions of the Jenkinsfile
Jenkinsfile
```
