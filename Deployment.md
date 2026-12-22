# Deployment

The live site at **https://the-gpl.com** is the Cloud Run service `the-gpl-book` in `us-central1`. `the-gpl.com` is a Cloud Run domain mapping, with no load balancer in front.

## How a change reaches the site

1. A pull request runs two checks: GitHub Actions CI (see [External Integrations](External-Integrations#github-actions-ci)) and the Cloud Build check `the-gpl`, which builds the Docker image and so runs `go test ./...` again.
2. A merge to `master` starts a Cloud Build trigger that builds the image and deploys it to Cloud Run. The new version has been live about 5 to 6 minutes after a merge.

`cloudbuild.yaml` in the repo only builds and pushes the image, `gcr.io/the-gpl/book`. The deploy step belongs to the trigger, which is set up in the Google Cloud console, not in the repo.

## Scaling

The service scales to at most 20 instances, each taking up to 80 requests at once (checked 2026-12-21). Anything kept in memory is per instance: the `/ask` per-minute rate limits, the `/counter` page. What must be shared lives in Firestore: the tutor's answer cache and its daily model-call budget. See [External Integrations](External-Integrations#firestore).

## The Docker image

`Dockerfile`, two stages:

```dockerfile
FROM golang:1.27-alpine AS builder
ENV CGO_ENABLED=0
# go mod download && go mod verify, then:
RUN go test ./... && GOOS=linux go build -mod=readonly -v -o the-gpl

FROM alpine:3
RUN apk add --no-cache ca-certificates
COPY --from=builder /app/the-gpl /the-gpl
COPY --from=builder /app/public /public
EXPOSE 8080
CMD ["/the-gpl", "server", "--port=8080"]
```

- The `golang:1.27-alpine` tag floats to the newest 1.27 release. If the image is older than `go.mod`'s `go 1.27.5`, the `go` command downloads 1.27.5 rather than build with the older toolchain.
- `CGO_ENABLED=0`: the alpine builder has no C compiler, and the binary stays static.
- The builder runs `go test ./...`, so a failing test fails the image build.
- The server starts in `/`, where `public/` was copied, so it needs no `GPL_PATH`.
- `.dockerignore` leaves out `.git`, `.idea`, the completion script and `*.md` at the root of the build context. In `.dockerignore` a bare `*.md` matches only the root, so nested files such as `clients/prompt.md`, which the binary embeds, are still copied.

### Build and run locally

```bash
docker build -t the-gpl:local .
```

```bash
docker run --rm -p 8080:8080 the-gpl:local
```

```bash
docker run --rm the-gpl:local /the-gpl bits --n=0xBAD0FACE
```

The container doesn't have your credentials. The tutor answers only if you pass a key, for example `-e ANTHROPIC_API_KEY`.

An old image on Docker Hub, `uopendocker/the-gpl`, is not this build: nothing in the repo publishes to Docker Hub, so it may be older than the code. Build your own as above.

## Deploying by hand

Not needed for normal work; merging deploys. For a one-off:

```bash
gcloud builds submit --tag gcr.io/the-gpl/book
```

```bash
gcloud run deploy the-gpl-book --image gcr.io/the-gpl/book --region us-central1
```

A deploy with `gcloud run deploy` keeps the service's existing settings (service account, scaling, environment) unless you change them with flags.

The runtime service account needs `roles/secretmanager.secretAccessor` (the Anthropic key) and `roles/datastore.user` (Firestore). Cloud Run sets `GOOGLE_CLOUD_PROJECT` itself. See [Configuration](Configuration).

## Next

- [Configuration](Configuration): environment variables and secrets for the service
- [External Integrations](External-Integrations): Cloud Run, Firestore and CI in context
