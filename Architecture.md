# Architecture

## Overview

`the-gpl` is one Go binary (module `github.com/opendroid/the-gpl`, `go 1.27.5`). It is a CLI built with [cobra](https://github.com/spf13/cobra), and one of its commands, `server`, runs the website. [`main.go`](https://github.com/opendroid/the-gpl/blob/master/main.go) registers all 16 commands. See [CLI Reference](CLI-Reference).

```mermaid
flowchart TB
    subgraph Entrypoints
        CLI["the-gpl CLI<br/>(cobra commands)"]
        HTTP["the-gpl server<br/>(serve/web)"]
    end

    CLI --> Chapters["chapter1 … chapter9<br/>programs"]
    CLI --> Tutor["aitutor<br/>(tutor command)"]
    HTTP --> Pages["page data: modern, drills,<br/>chapter pages, demos"]
    HTTP --> Tutor2["/ask handler"]

    Tutor --> Caching["clients.CachingAsker"]
    Tutor2 --> Caching
    Caching --> Claude["Anthropic Claude API"]
    CLI --> DF["clients.Gateway.Converse<br/>(bot command)"] --> Dialogflow["Google Dialogflow ES"]
    HTTP --> Search["/search handler"] --> WS["clients.Gateway.Search"] --> Wikipedia["Wikipedia search API"]
```

## The `clients` package

`package clients` wraps the external APIs behind interfaces, so tests can use mocks:

```go
// The three clients, each behind its own interface.
type AnthropicClient interface {
    Ask(ctx context.Context, systemPrompt, userContent string) (string, error)
}
type DialogflowBot interface {
    Converse(s *DialogflowSession, q string) ([]string, error)
}
type WikiSearcher interface { // made by NewWikiSearch()
    Search(ctx context.Context, query string) ([]WikiResult, error)
}

// Gateway holds them and forwards calls. A caller sets only the clients it uses.
type Gateway struct {
    Dialogflow DialogflowBot
    Anthropic  AnthropicClient
    Wiki       WikiSearcher
}
func NewGateway(dialogflow DialogflowBot, anthropic AnthropicClient, wiki WikiSearcher) *Gateway
func (g *Gateway) Ask(ctx context.Context, question, chapterContext string) (string, error)
func (g *Gateway) Converse(s *DialogflowSession, q string) ([]string, error)
func (g *Gateway) Search(ctx context.Context, query string) ([]WikiResult, error)

// Asker is the seam the tutor is built on. *Gateway satisfies it.
type Asker interface {
    Ask(ctx context.Context, question, chapterContext string) (string, error)
}
```

Each client keeps its own interface: generating one answer, holding a conversation and searching have different shapes. `chapter8/search` asks only for a `Searcher` (one `Search` method), which `*Gateway` satisfies, so its tests pass a fake. Source: `clients/gateway.go`, `clients/anthropic.go`, `clients/dialogflow.go`, `clients/wikisearch.go`, `clients/tutor.go`.

## The tutor's request path

The site (`/ask`) and the CLI (`the-gpl tutor`) share one cache and one implementation of it. A question answered on the site costs nothing when asked again from the CLI, and the other way round.

```
askHandler (serve/web/web.go)  ─┐
                                ├─► clients.CachingAsker ─► clients.TutorCache
tutor CLI (aitutor/cli.go)     ─┘         │                  (Firestore | memory)
                                          └─► [limitedAsker, web only] ─► clients.LazyGateway ─► Gateway.Ask ─► Claude
```

- **`CachingAsker`** (`clients/tutor.go`) is the only place caching happens. It wraps any `Asker`; `Gateway` itself knows nothing about caching. Its `Ask` returns `(answer, cached, error)`.
- **Cache key**: `sha256(chapter + "\n" + normalized question)`. The question is lower-cased and its whitespace collapsed. The chapter id ("8", or "" for none) is part of the key. The chapter context prose sent to the model is not, so rewording it doesn't invalidate cached answers. Matching is exact: a reworded question misses.
- **`LazyGateway`** creates the Anthropic client only when a cache miss needs it. A cache hit is served even when no API key is available.
- **`limitedAsker`** (`serve/web/ratelimit.go`) sits between the cache and the gateway on the web path only. Cache hits are never limited; model calls are limited per client, per instance and per day. Limits: [Configuration](Configuration#limits-on-ask).
- **Cache failures are never fatal.** A failed read counts as a miss. A failed write is logged, and the answer is still returned.
- **Model**: `clients.TutorMessageParams` builds every request: Claude Haiku 5.5, adaptive thinking at low effort, at most 4096 output tokens, thinking included. An answer cut off at that limit is shown with a note and is not cached. The system prompt is `clients/prompt.md`, embedded at compile time.

The web handler answers `GET /ask?q=...&chapter=N` with JSON `{"answer": "...", "cached": true|false}`.

## The Dialogflow bot

```mermaid
sequenceDiagram
    participant User
    participant CLI as the-gpl bot
    participant GW as clients.Gateway
    participant DF as Google Dialogflow ES

    User->>CLI: the-gpl bot --project=... --chat
    CLI->>GW: clients.NewDialogflowClient(ctx, logger, project, lang)
    loop each line of input
        CLI->>GW: gateway.Converse(session, question)
        GW->>DF: DetectIntent(...)
        DF-->>GW: fulfillment messages
        GW-->>CLI: []string responses
    end
```

`NewDialogflowClient` returns `(DialogflowBot, error)`. The caller (`chapter1/bot/cli.go`) decides what to do when the connection fails.

## The web server

`web.Start` (`serve/web/web.go`) does this, in order:

1. If `GPL_PATH` is set, it changes into that directory, so every relative path the server reads resolves there (`serve/web/sitedir.go`).
2. It parses the page templates from `public/templates/`. If there are none, the `server` command exits with code 1 and prints how to run it from a clone or with `GPL_PATH`.
3. It registers every route in the `handlers` map and listens.

Nothing reads `public/` before `Start`, so the CLI's other commands run from any directory.

Routes, by kind:

| Kind | Paths |
|---|---|
| Pages | `/`, `/chapters`, `/chapters/1` to `/chapters/9`, `/modern`, `/ask-page`, `/demos`, `/about` |
| Demos | `/lis`, `/mandel`, `/mandelbw`, `/sinc`, `/sq`, `/egg`, `/valley`, plus the images and SVGs they load; `/search` (Wikipedia search with a `context` deadline, sent with `X-Robots-Tag: noindex`) |
| Tutor API | `/ask` (JSON) |
| Generated from Go data | `/sitemap.xml`, `/feed.xml` |
| Files | `/robots.txt`, `/llms.txt`, `/BingSiteAuth.xml`, favicons, `/public/css/`, `/public/images/` |
| Tools | `/post` and `/index` (request inspector, sent with `X-Robots-Tag: noindex`), `/who`, `/counter`, `/test` |

## Package relationships

```mermaid
flowchart LR
    main.go --> cmd
    main.go --> chapter1
    main.go --> chapter2
    main.go --> chapter5
    main.go --> chapter7
    main.go --> chapter8
    main.go --> aitutor
    main.go --> serve_web["serve/web"]

    serve_web --> clients
    serve_web --> modern
    serve_web --> drills
    serve_web --> chapter3
    serve_web --> chapter1_lis["chapter1/lissajous"]
    serve_web --> chapter8_search["chapter8/search"]
    chapter8_search --> clients
    aitutor --> clients
    chapter1_bot["chapter1/bot"] --> clients
    tutorcompare["tools/tutorcompare"] --> clients
    tutorcompare --> serve_web
```

`chapter3` has no CLI command; its programs run as the web demos. `chapter4`, `chapter6` and `chapter9` have no CLI command either. Their code is exercised by tests and shown on the chapter pages. See [Repository Structure](Repository-Structure).

## Next

- [Site Content](Site-Content): how the chapter pages, `/modern` and drills are built and checked
- [CLI Reference](CLI-Reference): every command
- [External Integrations](External-Integrations): Anthropic, Firestore, Dialogflow, Cloud Run
