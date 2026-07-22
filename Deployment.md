# Deployment

The live instance runs at **https://the-gpl.com** as a Cloud Run service (`the-gpl-book`), `min-instances=1 max-instances=1` (single container — request state, e.g. `serve/web`'s counter, is in-process and not safe to scale horizontally without changes). The image is also published to Docker Hub for local use.

## Docker image

Multi-stage build (`Dockerfile`):

```dockerfile
FROM golang:1.26 as builder
# go mod download, go test ./..., go build -> ./the-gpl

FROM alpine:3
# ca-certificates, copy the binary + public/ assets
EXPOSE 8080
CMD ["/the-gpl", "server", "--port=8080"]
```

The builder stage runs `go test ./...` as part of the image build — a broken test fails the Docker build itself, in addition to CI. `.dockerignore` excludes `.git`, `.idea`, the autocomplete script, and root-level `*.md` files (nested `.md` files like `clients/prompt.md` are **not** excluded — a bare `*.md` pattern in `.dockerignore` only matches the build-context root, unlike `.gitignore` semantics).

### Build locally

```bash
docker build -t the-gpl:v1 .
docker image ls
docker history the-gpl:v1
```

### Run locally

```bash
docker run --rm the-gpl:v1 ./the-gpl mas --fn=array
docker run --rm the-gpl:v1 ./the-gpl bits --n=0xBAD0FACE
docker run -d -p 8080:8080 the-gpl:v1
```

Mount a log directory if needed:
```bash
export DEV_LOGS="~/Logs/DevLogs/"
docker run -d -p 8080:8080 -v $DEV_LOGS:/app/logs the-gpl:v1
```

### Housekeeping

```bash
docker container ls
docker container prune
docker image prune
```

## Cloud Build (CI/CD for the deployed image)

`cloudbuild.yaml` builds and tags the image on push to `master` — it does **not** itself deploy to Cloud Run:

```yaml
steps:
  - id: build
    name: "gcr.io/cloud-builders/docker"
    args: ['build', '--tag=gcr.io/the-gpl/book', '.']
images: ['gcr.io/the-gpl/book']
```

This reports a Cloud Build check on commits (separate from the [GitHub Actions CI](External-Integrations) pre-merge gate, which runs on PRs). Note this fires **post-merge**, with no PR status check of its own.

To build the same image manually:
```bash
gcloud builds submit --tag gcr.io/the-gpl/book:v1
gcloud container images list --repository=gcr.io/the-gpl
```

## Deploying to Cloud Run

Deployment itself is a separate step from Cloud Build — either via the [Cloud Console](https://console.cloud.google.com) (create/update the `the-gpl-book` service from the built image) or the CLI:

```bash
gcloud auth login
gcloud config set project the-gpl
gcloud run deploy the-gpl-book \
  --image gcr.io/the-gpl/book:latest \
  --platform managed \
  --allow-unauthenticated \
  --port=8080
```

Set `ANTHROPIC_API_KEY` (or `GOOGLE_CLOUD_PROJECT` for Secret Manager) and `GOOGLE_APPLICATION_CREDENTIALS` as needed — see [Configuration](Configuration).

## Docker Hub

The image is also published to [hub.docker.com/r/uopendocker/the-gpl](https://hub.docker.com/r/uopendocker/the-gpl):

```bash
docker tag the-gpl:v1 uopendocker/the-gpl:v1
docker push uopendocker/the-gpl:v1
```

## Next

- [Configuration](Configuration) — required environment variables for the deployed service
- [External Integrations](External-Integrations) — Cloud Run/Docker/CI context
