# External Integrations

## Anthropic (Claude)

**Used for**: the tutor, through `the-gpl tutor` and the site's `/ask`.

**How it's built**: `clients.NewAnthropicClient(ctx)` (`clients/anthropic.go`) finds the key and creates a client with the [Anthropic Go SDK](https://github.com/anthropics/anthropic-sdk-go). `clients.TutorMessageParams` builds every request:
- Model `TutorModel`, Claude Haiku 5.5.
- Adaptive thinking at `TutorEffort`, low.
- At most `TutorMaxTokens` (4096) output tokens, thinking included.
- System prompt `clients/prompt.md`, which asks for answers of about 400 to 500 words.

`AnswerText` joins the answer's text blocks. With thinking on, the first block is a thinking block, so code must never read only the first block.

How a call can end:
- A `refusal` stop is an error.
- A `max_tokens` stop returns the partial answer with a note, plus `ErrTruncated`. That answer is shown but not cached.

**Key**: see `clients/anthropic_secrets.go`.
1. If `GOOGLE_CLOUD_PROJECT` is set, it reads the secret `ANTHROPIC_API_KEY` from Secret Manager.
2. If that's unset or fails, it reads the `ANTHROPIC_API_KEY` environment variable.

**Choosing a model**: `tools/tutorcompare` replays the newest cached questions on the production settings and on an older model, and writes the answers, stop reasons, tokens, latency and cost side by side to `tutor-compare.html`. Run it before changing the model, effort, `TutorMaxTokens` or `prompt.md`:

```bash
env -u GOOGLE_APPLICATION_CREDENTIALS go run ./tools/tutorcompare --n 20
```

## Firestore

**Used for**: two things the tutor shares across Cloud Run instances.

| Collection | Holds | Code |
|---|---|---|
| `tutor_cache` | Cached answers, one document per cache key | `clients/tutorcache.go` |
| `tutor_budget` | Model calls per UTC day, one document per day, updated in a transaction | `clients/tutorbudget.go` |

Both are used only when `GOOGLE_CLOUD_PROJECT` is set. `NewTutorCache` probes the database before reporting `firestore`, because creating a Firestore client never contacts the server. Without the probe it would report success for a project with no database. If Firestore is unreachable, both fall back to memory for that process. Needs `roles/datastore.user` on the service account.

## Secret Manager

**Used for**: the Anthropic key on Cloud Run, so it isn't a plain environment variable. Needs `roles/secretmanager.secretAccessor`. See [Configuration](Configuration#secrets).

## Reading the tutor's logs

Each external dependency logs which source it used, so a misconfiguration shows up while the site still works.

| Log message | Meaning |
|---|---|
| `askHandler: tutor cache initialised` with `backend=firestore` | Probed and writable; answers persist |
| the same with `backend=memory` | No Firestore, or unreachable; the cache lasts only as long as the process |
| `tutor cache: hit` | Answered without a model call |
| `anthropic: answered` with `model`, `stop`, `in`, `out`, `thinking` | One model call and its token counts |
| `tutor: answer cut off, returned but not cached` | An answer hit `TutorMaxTokens` |
| `askHandler: tutor budget initialised` with `backend=firestore` | The daily cap is counted across all instances |
| the same with `backend=memory` | The daily cap is counted per instance only |
| `askHandler: model call rate-limited` | A miss got 429 from the per-client or per-instance limit |
| `askHandler: daily model-call cap reached` | The day's budget is spent; misses get 429 until 00:00 UTC |
| `anthropic key: read from Secret Manager` | The key came from Secret Manager |
| `anthropic key: read from environment` | Secret Manager unavailable; the environment variable was used |

## Dialogflow ES

**Used for**: the `bot` command, a chapter 1 conversational agent.

**How it's built**: `clients.NewDialogflowClient(ctx, logger, gcpProject, language)` (`clients/dialogflow.go`) creates a Dialogflow sessions client from the key file in `GOOGLE_APPLICATION_CREDENTIALS`. It returns an error rather than logging and returning nil; the caller (`chapter1/bot/cli.go`) decides what to do.

**Errors you may see**:
- `required env variable GOOGLE_APPLICATION_CREDENTIALS not set`: export it with your key file's path.
- `credentials file "..." does not exist`: check the path.

Session paths differ by environment (`clients/dialogflow_session.go`):
- `DRAFT` uses `projects/{project}/agent/sessions/{id}`.
- `STAGING` and `PROD` use `projects/{project}/agent/environments/{env}/users/{user}/sessions/{id}`.

## Google Cloud Speech-to-Text

**Used for**: the `stt` command, a chapter 1 live-caption demo.

**How it's built**: `chapter1/livecaption` calls `speech.NewClient(ctx)` with no credentials option, so it uses Application Default Credentials. Locally, run `gcloud auth application-default login` or set `GOOGLE_APPLICATION_CREDENTIALS`.

## Cloud Run

**Used for**: the live site at **https://the-gpl.com**, service `the-gpl-book` in `us-central1`. See [Deployment](Deployment).

## GitHub Actions (CI)

**Used for**: checking every pull request and every push to `master`. `.github/workflows/ci.yml`:
1. Installs the Go version named in `go.mod`.
2. `go build ./...`
3. `gofmt -l .`, which fails if any file is unformatted.
4. `go vet ./...`
5. `golangci-lint run --new-from-rev=<base>`, so only issues the change introduces fail. It runs with `GOTOOLCHAIN=local`: without it, `go run ...@latest` builds golangci-lint with the older Go its own `go.mod` names, and golangci-lint then refuses to lint a Go 1.27 module.
6. `go test ./...`

## Dependabot

`.github/dependabot.yml` opens one grouped pull request a week (Monday 06:00 Pacific) each for Go modules, GitHub Actions and the Dockerfile's base images. Dependabot security updates are turned on in the repository settings.

## Next

- [Configuration](Configuration): environment variables, secrets and limits
- [Deployment](Deployment): Cloud Run and Docker
- [Development](Development): running the checks locally
