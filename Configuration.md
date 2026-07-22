# Configuration

## Environment variables

| Variable | Required for | Purpose | Default / fallback |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | `tutor` command, `/ask` endpoint | Anthropic API key | none — falls back only if `GOOGLE_CLOUD_PROJECT` Secret Manager lookup fails |
| `GOOGLE_CLOUD_PROJECT` | Anthropic (optional) | Enables reading `ANTHROPIC_API_KEY` from Secret Manager instead of the environment. Set automatically on Cloud Run. | unset (uses `ANTHROPIC_API_KEY` directly) |
| `GOOGLE_APPLICATION_CREDENTIALS` | `bot` command | Path to a service-account JSON key with Dialogflow API access | none — command fails fast if unset |

These are the only environment variables read anywhere in the codebase (confirmed via `grep -rn "os.Getenv"`).

## CLI flags

Every command's flags are documented per-command in [CLI Reference](CLI-Reference). There is no separate flags/config file mechanism — cobra flags with hardcoded defaults are the only configuration surface for CLI behavior.

## Secrets

- **Local development**: copy `.env.example` to `.env`, set `ANTHROPIC_API_KEY=sk-ant-...`, and export it into your shell before running the binary. `.env` is gitignored — never commit it.
- **Cloud Run**: store the key in Secret Manager and grant the Cloud Run service account `roles/secretmanager.secretAccessor`:
  ```bash
  echo -n "sk-ant-..." | gcloud secrets versions add ANTHROPIC_API_KEY --data-file=-
  gcloud secrets add-iam-policy-binding ANTHROPIC_API_KEY \
    --member="serviceAccount:<service-account>@<project>.iam.gserviceaccount.com" \
    --role="roles/secretmanager.secretAccessor"
  ```
  `GOOGLE_CLOUD_PROJECT` is set automatically by Cloud Run — no extra config needed.
- **Dialogflow / Speech-to-Text**: use a service-account JSON key file (`GOOGLE_APPLICATION_CREDENTIALS`) locally, or Application Default Credentials (the Cloud Run service account) in production. Never commit key files.

## Defaults worth knowing

| Constant | Value | Where |
|---|---|---|
| `DefaultDialogflowLanguage` | `en` | `clients/dialogflow_constants.go` |
| `DialogflowENUSLanguage` | `en-US` | `clients/dialogflow_constants.go` |
| `DefaultDialogflowTimeZone` | `America/Los_Angeles` | `clients/dialogflow_constants.go` |
| `DefaultDialogflowTimeout` | `10s` | `clients/dialogflow_constants.go` |
| `defaultGCPProjectID` | `your-gcp-project-id` (placeholder) | `chapter1/bot/cli.go` — override with `--project` |
| server port | `8080` | `serve/web/cli.go`, matches `Dockerfile`'s `EXPOSE 8080` |

## Next

- [External Integrations](External-Integrations) — what each variable is for, in context
- [Development](Development) — local setup checklist
