# Architecture

## Overview

`the-gpl` is a single Go binary (`module github.com/opendroid/the-gpl`, Go 1.26) that acts as both a CLI (via [cobra](https://github.com/spf13/cobra)) and an HTTP server. Every feature — chapter exercises, the Dialogflow bot, the Claude-powered tutor — is registered as a subcommand from [`main.go`](https://github.com/opendroid/the-gpl/blob/master/main.go).

```mermaid
flowchart TB
    subgraph Entrypoints
        CLI["the-gpl CLI\n(cobra commands)"]
        HTTP["serve/web HTTP server\n(the-gpl server)"]
    end

    CLI --> Gateway["clients.Gateway"]
    HTTP --> Gateway

    Gateway --> Anthropic["clients.AnthropicClient"]
    Gateway --> Dialogflow["clients.DialogflowBot"]

    Anthropic --> Claude["Anthropic Claude API"]
    Dialogflow --> DFCloud["Google Dialogflow ES"]
```

## The `clients` package — repository pattern

External API calls are wrapped behind interfaces in `package clients` (flattened from earlier `clients/anthropic` and `clients/df` subpackages) so callers can inject mocks in tests:

```go
type AnthropicClient interface {
    Ask(ctx context.Context, systemPrompt, userContent string) (string, error)
}

type DialogflowBot interface {
    Converse(s *DialogflowSession, q string) ([]string, error)
}

type Gateway struct {
    Dialogflow DialogflowBot
    Anthropic  AnthropicClient
}

func NewGateway(dialogflow DialogflowBot, anthropic AnthropicClient) *Gateway
func (g *Gateway) Ask(ctx context.Context, question, chapterContext string) (string, error)
func (g *Gateway) Converse(s *DialogflowSession, q string) ([]string, error)
```

`Gateway` is a thin, pointer-receiver aggregator — it holds both client interfaces and forwards calls, taking a caller-supplied `context.Context` rather than creating its own. Anthropic and Dialogflow are **not** forced behind one common interface: prompt-based generation and session-oriented conversation have different shapes, so each keeps its own interface. See [External Integrations](External-Integrations) for how each client is constructed and configured.

Source: `clients/gateway.go`, `clients/anthropic.go`, `clients/dialogflow.go`.

## Dependency injection pattern

Both consumers of `Gateway` follow the same package-level-variable pattern, so tests can substitute a mock before invoking a command or handler:

```go
// chapter1/bot/chat.go, aitutor/cli.go, serve/web/web.go all follow this shape
var gateway *clients.Gateway

func handler(...) {
    if gateway == nil || gateway.Anthropic == nil {
        client, err := clients.NewAnthropicClient(ctx)
        ...
        gateway = clients.NewGateway(dialogflowBot, client)
    }
    answer, err := gateway.Ask(ctx, question, chapterContext)
}
```

Tests replace `gateway` (or one of its fields) with a `mocks/clients` mock built by [gomock](https://github.com/golang/mock) — see [Testing](Testing).

## Request flow: the AI tutor

```mermaid
sequenceDiagram
    participant User
    participant CLI as the-gpl tutor (cobra)
    participant Web as GET /ask (HTTP)
    participant GW as clients.Gateway
    participant Claude as Anthropic API

    User->>CLI: the-gpl tutor --q="..."
    CLI->>GW: gateway.Ask(cmd.Context(), question, chapterCtx)
    User->>Web: GET /ask?q=...&chapter=N
    Web->>GW: gateway.Ask(r.Context(), question, chapterCtx)
    GW->>Claude: Messages.New(systemPrompt, userContent)
    Claude-->>GW: answer text
    GW-->>CLI: answer
    GW-->>Web: {"answer": "..."}
```

The system prompt is embedded at compile time via `//go:embed prompt.md` in `clients/gateway.go`, reading `clients/prompt.md`.

## Request flow: the Dialogflow bot

```mermaid
sequenceDiagram
    participant User
    participant CLI as the-gpl bot (cobra)
    participant GW as clients.Gateway
    participant DF as Google Dialogflow ES

    User->>CLI: the-gpl bot --project=... --chat
    CLI->>GW: clients.NewDialogflowClient(ctx, logger, project, lang)
    GW->>DF: dialogflow.NewSessionsClient(...)
    loop each line of input
        CLI->>GW: gateway.Converse(session, question)
        GW->>DF: DetectIntent(...)
        DF-->>GW: fulfillment messages
        GW-->>CLI: []string responses
    end
```

`NewDialogflowClient` returns `(DialogflowBot, error)` — it does not log-and-return-nil. The caller (`chapter1/bot/cli.go`) decides how to handle a failed connection (it logs and leaves the bot unset, so `chatWithBot` degrades gracefully instead of crashing).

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

    chapter1_bot["chapter1/bot"] --> clients
    aitutor --> clients
    serve_web --> clients
    clients --> mocks_clients["mocks/clients (tests only)"]
```

`chapter3`, `chapter4`, `chapter6`, `chapter9` are self-contained (no dependency on `clients`) — see [Repository Structure](Repository-Structure) for what each chapter demonstrates.

## Next

- [Repository Structure](Repository-Structure) — what lives in each directory
- [CLI Reference](CLI-Reference) — every command that drives this architecture
- [External Integrations](External-Integrations) — Anthropic/Dialogflow/Cloud Run details
