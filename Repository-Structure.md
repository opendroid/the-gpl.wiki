# Repository Structure

Every top-level directory, why it exists, and what it demonstrates. See [Architecture](Architecture) for how they connect.

| Directory | Purpose |
|---|---|
| `cmd/` | Cobra root command (`the-gpl`) and shared CLI plumbing. Chapter/feature packages register their subcommands onto this root from `main.go`. |
| `main.go` | Entry point — wires every subcommand (`bot`, `fetch`, `lissajous`, `stt`, `mas`, `bits`, `temp`, `parse`, `degrees`, `count`, `service`, `client`, `du`, `tutor`, `server`) onto the root command. |
| `chapter1/` | Ch.1 tutorial: Lissajous GIF generation (`lissajous/`), concurrent HTTP fetch (`channels/`), maps/arrays/strings (`mas/`), the Dialogflow bot (`bot/`), Speech-to-Text (`livecaption/`). |
| `chapter2/` | Ch.2 program structure: bit counting (`bitsCount/`), temperature conversion (`tempConv/`). |
| `chapter3/` | Ch.3 basic types: Mandelbrot fractal, parametric 3-D surfaces (sinc/egg/valley/square), string utilities (`tstrings/`). |
| `chapter4/` | Ch.4 composite types: arrays/slices/maps/structs, JSON, a GitHub issue-search client. |
| `chapter5/` | Ch.5 functions: HTML traversal, link/image/CSS/script extraction, pretty-printing, web crawling (`parse` command). |
| `chapter6/` | Ch.6 methods: `IntSet` bit-vector type demonstrating pointer vs. value receivers. |
| `chapter7/` | Ch.7 interfaces: temperature conversion via `Stringer`, character/word/line counting (`degrees`, `count` commands). |
| `chapter8/` | Ch.8 goroutines & channels: TCP clock/reverb/chat services and clients (`service`, `client`), concurrent disk usage (`du`), a Google-search demo (`search/`). |
| `chapter9/` | Ch.9 concurrency with shared variables: `sync.Mutex`/`sync.RWMutex` bank examples, `sync.Once` lazy init, a concurrency-safe memoized cache. No CLI command — covered by tests only. |
| `clients/` | Repository-pattern wrappers around external APIs: `AnthropicClient`, `DialogflowBot`, and the `Gateway` that aggregates them. See [Architecture](Architecture). |
| `aitutor/` | The `tutor` CLI command — the Claude-powered Go tutor, built on `clients.Gateway`. |
| `serve/web/` | HTTP server: chapter demo handlers, HTML templates, the `/ask` and `/chapters` pages, static file serving. |
| `mocks/clients/` | `mockgen`-generated mocks (`MockAnthropicClient`, `MockDialogflowBot`) for `clients` interfaces, used by `clients/gateway_test.go` and `chapter1/bot/cli_test.go`. |
| `public/` | Static assets and HTML templates served at `/public/css/`, `/public/images/`, plus `robots.txt`, `sitemap.xml`, `llms.txt`. |
| `.github/workflows/` | CI: build, gofmt, vet, lint, test on every PR and push to `master`. |
| `Dockerfile`, `cloudbuild.yaml`, `.gcloudignore`, `.dockerignore` | Multi-stage Docker build and Cloud Build config — see [Deployment](Deployment). |
| `Makefile` | Local dev shortcuts: `build`, `fmt`, `vet`, `lint`, `test`, `check`, `clean` — see [Development](Development). |
| `.golangci.yml` | Lint config: `govet`, `errcheck`, `staticcheck`, `errorlint`, `forbidigo` (forbids `log.Printf`/`log.Println` — use `log/slog`), `gofmt`. |
| `.env.example` | Template for local secrets (`ANTHROPIC_API_KEY`) — copy to `.env`, never commit `.env`. |

## Next

- [Architecture](Architecture) — how these packages relate at runtime
- [CLI Reference](CLI-Reference) — command-by-command detail
