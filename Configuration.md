# Configuration

## Environment variables

These are the only environment variables the code reads.

| Variable | Used by | What it does | When unset |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | `tutor`, `/ask` | Anthropic API key. Used for local development, and as the fallback when Secret Manager can't be read. | A cache miss fails with `ANTHROPIC_API_KEY not set and Secret Manager unavailable`. Cache hits still work. |
| `GOOGLE_CLOUD_PROJECT` | `tutor`, `/ask` | Reads the key from Secret Manager, and keeps the answer cache and the daily budget in Firestore. Cloud Run sets it. | The key comes from `ANTHROPIC_API_KEY`; the cache and budget live in memory, for one process. |
| `GOOGLE_APPLICATION_CREDENTIALS` | `bot`; also every Google client in the process | Path to a service-account JSON key. | `bot` fails at once. Other Google clients fall back to your own credentials (`gcloud auth application-default login`). |
| `GPL_PATH` | `server` | The root of a clone, the directory that holds `public/`. Lets you start the server from anywhere. | The server reads `public/` from the working directory. Cloud Run leaves it unset, because the server starts in the image root. |

`tools/tutorcompare` also reads `GOOGLE_CLOUD_PROJECT`, as the default for its `--project` flag.

## Secrets

- **Local development**: copy `.env.example` to `.env`, set `ANTHROPIC_API_KEY`, and export it before you run the binary. `.env` is in `.gitignore`; never commit it.
- **Cloud Run**: the key is the Secret Manager secret `ANTHROPIC_API_KEY`, read from `projects/{project}/secrets/ANTHROPIC_API_KEY/versions/latest`. The Cloud Run service account needs `roles/secretmanager.secretAccessor` on it, and `roles/datastore.user` for Firestore.
  ```bash
  printf %s "$ANTHROPIC_API_KEY" | gcloud secrets versions add ANTHROPIC_API_KEY --data-file=-
  ```
  This sends the key you already exported, so it never appears in your shell history. The code trims white space around the secret, so a trailing newline from `echo` or an editor does no harm. An empty secret counts as a failed read, and the code falls back to `ANTHROPIC_API_KEY`.
- **Dialogflow and Speech-to-Text**: a service-account key file locally (`GOOGLE_APPLICATION_CREDENTIALS`), or the Cloud Run service account in production. Never commit key files.

### Local gotcha: one key file for every Google client

`GOOGLE_APPLICATION_CREDENTIALS` picks the credentials for every Google client in the process, the tutor's Firestore and Secret Manager clients included. If that service account was made for Dialogflow and lacks the two roles above, the tutor quietly falls back to the in-memory cache and to `ANTHROPIC_API_KEY`. Answers stay correct, but every local run misses the cache and pays for a model call. The sign is two warnings at startup:

```
"tutor cache: firestore unreachable, falling back to memory"  err=...PermissionDenied
"anthropic key: Secret Manager read failed, trying environment"  err=...denied
```

Either grant that account the two roles, or leave the key file out for tutor runs:

```bash
env -u GOOGLE_APPLICATION_CREDENTIALS GOOGLE_CLOUD_PROJECT=the-gpl \
  go run . tutor --chapter=4 --q="What is a nil map?"
```

## Limits on `/ask`

Set in `serve/web/ratelimit.go`. Only model calls (cache misses) are limited; cache hits never are. The CLI has no limits.

| Limit | Value | Refusal |
|---|---|---|
| Question length | 500 characters | 400 |
| Chapter | must be 1 to 9, or none | 400 |
| Per client, per instance | burst of 5, then 1 every 12 s | 429, `Retry-After: 60` |
| Per instance | burst of 20, then 1 every 3 s | 429, `Retry-After: 60` |
| Per day, all instances | 500 model calls per UTC day, counted in Firestore (`tutor_budget`) | 429, `Retry-After` set to the seconds until 00:00 UTC |

The client is the right-most `X-Forwarded-For` address. On Cloud Run's domain mapping, Google appends exactly one entry, the caller's real address, after anything the caller sent. A load balancer in front would break this.

## Defaults

| Setting | Value | Where |
|---|---|---|
| Tutor model | Claude Haiku 5.5, low effort, 4096 max output tokens | `clients/anthropic.go` |
| Server port | `8080` | `serve/web/cli.go`; the Dockerfile exposes 8080 |
| Dialogflow language | `en` (or `en-US`) | `clients/dialogflow_constants.go` |
| Dialogflow time zone | `America/Los_Angeles` | `clients/dialogflow_constants.go` |
| Dialogflow timeout | 10 s | `clients/dialogflow_constants.go` |
| `bot --project` | `your-gcp-project-id`, a placeholder | `chapter1/bot/cli.go` |

## Next

- [External Integrations](External-Integrations): each service in context
- [Development](Development): local setup
