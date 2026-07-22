# Development

## Setup

```bash
git clone https://github.com/opendroid/the-gpl.git
cd the-gpl
cp .env.example .env   # fill in ANTHROPIC_API_KEY
export $(cat .env | xargs)
```

Requires Go 1.26 (`go.mod`'s `go 1.26.0` directive).

## Build

```bash
go build ./...              # build everything, verify it compiles
make build                  # build the the-gpl binary into $GOBIN
go install .                # or: make install
```

## Test

```bash
go test ./...                # run all tests
make test                    # same, via Makefile
go test ./clients/... -v     # a single package, verbose
```

Some tests require live network access or real GCP credentials and are either skipped unconditionally (`t.Skip(...)` — e.g. `clients/dialogflow_test.go`'s `TestNewDialogflowClient`) or will fail in network-restricted environments (chapter1/channels, chapter4, chapter5 fetch real external sites). See [Testing](Testing) for details.

## Format

```bash
gofmt -l .        # list files needing formatting (empty output = clean)
gofmt -w .        # actually format
make fmt          # same as gofmt -l .
```

## Vet

```bash
go vet ./...
make vet
```

## Lint

```bash
golangci-lint run --new-from-rev=origin/master   # matches CI's scoping
make lint
```

CI installs golangci-lint fresh via `go run github.com/golangci/golangci-lint/v2/cmd/golangci-lint@latest` rather than a pinned binary — public golangci-lint releases can lag behind very new Go versions, and building from source against the active Go toolchain avoids version-mismatch errors. Locally, prefer the same approach if your installed `golangci-lint` predates Go 1.26.

## Generate (mocks)

Mocks live in `mocks/clients/`, generated from the interfaces in `clients/anthropic.go` and `clients/dialogflow.go` via `//go:generate` directives:

```bash
go install github.com/golang/mock/mockgen@v1.6.0
go generate ./clients/...
```

Regenerate after changing `AnthropicClient` or `DialogflowBot`'s method signatures. See [Testing](Testing) for how the mocks are used.

## Run

```bash
the-gpl --help                       # list all commands
the-gpl server --port=8080           # start the HTTP server
the-gpl tutor --q="What is a goroutine?"
```

Full command list: [CLI Reference](CLI-Reference).

## Debug

- `go run main.go <command> --flags` — run without building a binary first.
- `slog` is the structured logger used throughout `serve/web` and newer code (`log/slog`); `.golangci.yml`'s `forbidigo` rule forbids `log.Printf`/`log.Println` to keep this consistent — use `log/slog` in new code.
- For the Dialogflow bot, `chatWithBot` logs each step (`ExecCmd: ...`) via the package-level `*log.Logger`.

## Release / deploy

See [Deployment](Deployment) for Docker and Cloud Run steps.

## Check everything at once

```bash
make check   # fmt + vet + lint + test
```

## Next

- [Testing](Testing) — mocks, network-restricted tests, coverage
- [Deployment](Deployment) — building and shipping the Docker image
