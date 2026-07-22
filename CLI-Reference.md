# CLI Reference

All commands are subcommands of the root `the-gpl` binary (cobra). Run `the-gpl --help` or `the-gpl <command> --help` for built-in help. Source: each command's `cli.go`, registered in [`main.go`](https://github.com/opendroid/the-gpl/blob/master/main.go).

## `server` — HTTP server

Starts the HTTP server (chapter demo pages, `/ask`, `/chapters`, static assets). See [External Integrations](External-Integrations) and [Deployment](Deployment).

| Flag | Default | Description |
|---|---|---|
| `--port` | `8080` | Port number |

```bash
the-gpl server --port=8080
```

## `tutor` — AI Go tutor (Claude)

Asks the Claude-powered Go tutor a question, optionally with a chapter's `README.md` as context. Requires `ANTHROPIC_API_KEY` (or Secret Manager — see [Configuration](Configuration)).

| Flag | Default | Description |
|---|---|---|
| `--q` | *(required)* | Question to ask |
| `--chapter` | `0` | Chapter number (1–9) to load `chapterN/README.md` as context |

```bash
the-gpl tutor --q="What is a goroutine?"
the-gpl tutor --chapter=5 --q="How does HTML traversal work?"
```

## `bot` — Dialogflow conversational agent

Chats with a Dialogflow ES agent, either running a canned conversation or reading from stdin. Requires `GOOGLE_APPLICATION_CREDENTIALS` (see [Configuration](Configuration)).

| Flag | Default | Description |
|---|---|---|
| `--project` | `your-gcp-project-id` | GCP project ID |
| `--lang` | `en` | Bot language (`en` or `en-US`) |
| `--chat` | `false` | Read from stdin instead of the canned conversation |
| `--env` | `DRAFT` | Dialogflow environment (`DRAFT`, `STAGING`, `PROD`) |

```bash
the-gpl bot --project=my-gcp-project           # canned conversation
the-gpl bot --project=my-gcp-project --chat    # chat via stdin
the-gpl bot --project=my-gcp-project --chat --lang=en-US
```

## `stt` — Speech to Text

Streams RTP audio to Google Speech-to-Text and prints live transcription. Start the RTP source first.

| Flag | Default | Description |
|---|---|---|
| `--port` | `9999` | RTP port to listen on |

```bash
ffmpeg -f avfoundation -i ":1" -acodec pcm_s16le -ar 48000 -f s16le udp://localhost:9999
the-gpl stt --port=9999
```

## `fetch` — Concurrent HTTP fetch

Fetches one or more URLs concurrently, reporting timing or full body content.

| Flag | Default | Description |
|---|---|---|
| `--site` | built-in test sites | Repeatable; URL(s) to fetch |
| `--body` | `false` | Print full page body instead of timing |

```bash
the-gpl fetch --site=https://google.com --site=https://www.facebook.com
the-gpl fetch --site=https://google.com --body
```

## `lissajous` — Lissajous GIF generator

| Flag | Default | Description |
|---|---|---|
| `--cycles` | `2` | Number of cycles |
| `--size` | `512` | Image size (pixels) |
| `--frames` | `10` | Number of frames |
| `--file` | `lis.gif` | Output file path |

```bash
the-gpl lissajous --file=~/Downloads/lis.gif --size=1024 --frames=20 --cycles=10
```

## `mas` — Maps, Arrays, Slices examples

| Flag | Default | Description |
|---|---|---|
| `--fn` | `array` | One of `array`, `comp`, `slice` |
| `--n1` | `123` | First number (for `comp`) |
| `--n2` | `-46` | Second number (for `comp`) |

```bash
the-gpl mas --fn=array
the-gpl mas --fn=comp --n1=123 --n2=345
the-gpl mas --fn=slice
```

## `bits` — Bit counting

| Flag | Default | Description |
|---|---|---|
| `--n` | `0xBAD0FACEC0FFEE` | 64-bit integer to count 1-bits in |

```bash
the-gpl bits --n=0xBAD0FACE
```

## `temp` — Temperature conversion

| Flag | Default | Description |
|---|---|---|
| `--c`, `--f`, `--k` | freezing point | Celsius / Fahrenheit / Kelvin input |

```bash
the-gpl temp --c=12 --f=12 --k=12
```

## `degrees` — Temperature conversion (chapter 7, `Stringer`-based)

| Flag | Default | Description |
|---|---|---|
| `--c`, `--f`, `--k` | `-20` | Celsius / Fahrenheit / Kelvin input |

```bash
the-gpl degrees --c=-20 --f=-20 --k=-20
```

## `count` — Character/word/line counting

| Flag | Default | Description |
|---|---|---|
| `--text` | sample text | Text to count |

```bash
the-gpl count --text="some text"
```

## `parse` — HTML parsing / crawling

| Flag | Default | Description |
|---|---|---|
| `--type` | `outline` | One of `outline`, `links`, `images`, `scripts`, `css`, `pretty`, `crawl` |
| `--site` | `https://www.yahoo.com/` | Site to parse |
| `--dir` | `~/Downloads/` | Download directory (for `crawl`) |

```bash
the-gpl parse --type=outline --site=https://www.airbnb.com
the-gpl parse --type=links --site=https://images.google.com
the-gpl parse --type=crawl --site=https://www.google.com --dir=/Users/guest/Downloads
```

## `service` / `client` — TCP demo services

Clock, reverb, ftp, and chat services from chapter 8.

| Flag | Default | Description |
|---|---|---|
| `--sp` (service) | `clock:9999` | `service-type:port` — `clock`, `reverb`, `ftp`, or `chat` |
| `--cp` (client) | `clock:9999` | `client-type:port` — `clock` or `reverb` |

```bash
the-gpl service --sp="clock:9999"
the-gpl client  --cp="clock:9999"
nc localhost 9999   # or connect directly with netcat

the-gpl service --sp="chat:9997"
nc localhost 9997   # join the chat as a client
```

## `du` — Concurrent disk usage

| Flag | Default | Description |
|---|---|---|
| `--dir` | `.` | Directory to measure |
| `-v` | `false` | Verbose output |

```bash
the-gpl du --dir=$HOME/gocode
```

## Next

- [Configuration](Configuration) — environment variables these commands depend on
- [External Integrations](External-Integrations) — Anthropic/Dialogflow/Speech-to-Text setup
