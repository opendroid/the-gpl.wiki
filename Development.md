# Development

## Setup

```bash
git clone https://github.com/opendroid/the-gpl.git
```

```bash
cd the-gpl && cp .env.example .env
```

Put your key in `.env`, then export it:

```bash
set -a; . ./.env; set +a
```

The module needs Go 1.27.5 or later: `go.mod` says `go 1.27.5`. That line is a security floor, because earlier 1.27 releases have standard-library CVEs this code reaches. With an older Go installed, the `go` command downloads 1.27.5 by itself, unless `GOTOOLCHAIN=local` is set.

## Build

```bash
go build ./...     # check that everything compiles
go install .       # install the-gpl into $GOBIN (or: make install)
make build         # build the binary into $GOBIN
```

## Run

```bash
the-gpl --help
the-gpl server --port=8080            # from the root of the clone
go run . tutor --q="What is a nil map?"
```

The server reads `public/` from the working directory. To start it from elsewhere, set `GPL_PATH`; see [CLI Reference](CLI-Reference#server-the-website).

## Test

```bash
go test ./...            # everything, drills and /modern examples included
go test -race ./...      # with the race detector
go test ./clients -v     # one package
```

See [Testing](Testing) for what the suites cover.

## Format and vet

```bash
gofmt -l .     # list unformatted files; empty output means clean (make fmt)
gofmt -w .     # format them
go vet ./...   # (make vet)
```

## Lint

```bash
GOTOOLCHAIN=local go run github.com/golangci/golangci-lint/v2/cmd/golangci-lint@latest run ./...
```

Keep `GOTOOLCHAIN=local`, and have Go 1.27.5 or later installed. Without it, `go run ...@latest` builds golangci-lint with the older Go that golangci-lint's own `go.mod` names, and golangci-lint then refuses to lint this module. `make lint` runs whatever `golangci-lint` is on your PATH, and fails the same way if that binary was built with a Go older than 1.27. CI uses the `go run` form.

## Generate mocks

Mocks for `AnthropicClient` and `DialogflowBot` are generated into `mocks/clients/` by `go.uber.org/mock`. `mockgen` is a `tool` in `go.mod`, so there's nothing to install:

```bash
go generate ./clients
```

Regenerate after changing either interface. See [Testing](Testing).

## Update drill outputs

After a Go upgrade, or when you change a drill:

```bash
go test ./drills -update
```

This rewrites each drill's output file. Read the diff before committing. See [Site Content](Site-Content#drills).

## Logging

`main.go` sets a JSON `log/slog` logger as the default. Use `log/slog` in new code: the lint config forbids `log.Printf` and `log.Println`.

## All checks at once

```bash
make check   # fmt, vet, lint, test
```

`make check` stops at the lint step if your golangci-lint binary was built with a Go older than 1.27; see [Lint](#lint).

## Next

- [Testing](Testing): what the tests cover
- [Deployment](Deployment): building and shipping the image
