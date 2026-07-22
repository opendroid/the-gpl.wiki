# External Integrations

## Anthropic (Claude)

**Why**: powers the `tutor` CLI command and the `/ask` HTTP endpoint — a Go tutor that answers questions, optionally grounded in a chapter's `README.md`.

**How it's configured**: `clients.NewAnthropicClient(ctx)` (in `clients/anthropic.go`) resolves credentials, then constructs the [official Anthropic Go SDK](https://github.com/anthropics/anthropic-sdk-go) client. It calls `Messages.New` with model `claude-haiku-4-5`, `MaxTokens: 1024`, and the embedded system prompt (`clients/prompt.md`).

**Credentials** (see `clients/anthropic_secrets.go`):
1. If `GOOGLE_CLOUD_PROJECT` is set, reads the key from Google Cloud Secret Manager at `projects/{project}/secrets/ANTHROPIC_API_KEY/versions/latest`.
2. Otherwise falls back to the `ANTHROPIC_API_KEY` environment variable.

**Environment variables**: `ANTHROPIC_API_KEY`, `GOOGLE_CLOUD_PROJECT` (optional, enables Secret Manager).

**Troubleshooting**:
- `"ANTHROPIC_API_KEY not set and Secret Manager unavailable"` — set `ANTHROPIC_API_KEY` locally, or ensure the Cloud Run service account has `roles/secretmanager.secretAccessor` on the secret.
- Local dev: copy `.env.example` to `.env`, set `ANTHROPIC_API_KEY`, and export it before running `the-gpl tutor` or `the-gpl server`.

## Dialogflow ES

**Why**: powers the `bot` CLI command — a conversational agent demo from chapter 1.

**How it's configured**: `clients.NewDialogflowClient(ctx, logger, gcpProject, language)` (in `clients/dialogflow.go`) builds a `dialogflow.NewSessionsClient` using `option.WithAuthCredentialsFile(option.ServiceAccount, gcpAuthFile)`. Unlike the older implementation, it **returns an error** instead of logging and returning `nil` — the caller (`chapter1/bot/cli.go`) decides how to log/handle a failed connection.

**Credentials**: `GOOGLE_APPLICATION_CREDENTIALS` must point to a service-account JSON key file with Dialogflow API access. The constructor checks the file exists before connecting.

**Environment variables**: `GOOGLE_APPLICATION_CREDENTIALS`.

**Troubleshooting**:
- `"required env variable GOOGLE_APPLICATION_CREDENTIALS not set"` — export the variable to your key file path.
- `"credentials file %q does not exist"` — check the path is correct and readable.
- Session paths differ by environment: `DialogflowDraft` uses `projects/{project}/agent/sessions/{id}`; `Staging`/`Production` use `projects/{project}/agent/environments/{env}/users/{user}/sessions/{id}` (see `clients/dialogflow_session.go`).

## Google Cloud Speech-to-Text

**Why**: powers the `stt` command (chapter 1 live-caption demo) — streams RTP audio and transcribes it in real time.

**How it's configured**: `chapter1/livecaption` uses `speech.NewClient(ctx)` with **no explicit credentials option** — it relies on Application Default Credentials (ADC). Locally, run `gcloud auth application-default login` or set `GOOGLE_APPLICATION_CREDENTIALS`; on Cloud Run, ADC comes from the attached service account automatically.

## Google Cloud Secret Manager

**Why**: lets `ANTHROPIC_API_KEY` be stored centrally instead of as a plain environment variable on Cloud Run.

**How it's configured**: only engaged when `GOOGLE_CLOUD_PROJECT` is set (automatic on Cloud Run). See the Anthropic section above for the exact secret path and required IAM role.

## Cloud Run

**Why**: hosts the live deployment at **https://the-gpl.com** as the `the-gpl-book` service.

See [Deployment](Deployment) for build/deploy commands and required service configuration (port, service account permissions).

## Docker

**Why**: packages the binary for both Cloud Run and Docker Hub distribution.

See [Deployment](Deployment) for the multi-stage `Dockerfile` and build commands.

## GitHub Actions (CI)

**Why**: gates every pull request and push to `master` with build/format/vet/lint/test — separate from the Cloud Build pipeline that only runs post-merge.

**How it's configured** (`.github/workflows/ci.yml`):
1. `go build ./...`
2. `gofmt -l .` (fails if any file is unformatted)
3. `go vet ./...`
4. `golangci-lint run` — scoped with `--new-from-rev` so only issues introduced by the current diff fail the build (pre-existing debt doesn't block unrelated PRs)
5. `go test ./...`

Lint rules are in `.golangci.yml`: `govet`, `errcheck`, `staticcheck`, `errorlint`, `forbidigo` (forbids `log.Printf`/`log.Println` — use `log/slog`), and the `gofmt` formatter.

## Next

- [Configuration](Configuration) — full list of environment variables and defaults
- [Deployment](Deployment) — Cloud Run and Docker deploy steps
- [Development](Development) — running lint/tests locally
