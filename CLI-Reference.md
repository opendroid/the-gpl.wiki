# CLI Reference

All 16 commands are subcommands of the `the-gpl` binary (cobra), registered in [`main.go`](https://github.com/opendroid/the-gpl/blob/master/main.go). Each command's source is in its package's `cli.go`. For built-in help, run `the-gpl --help` or `the-gpl <command> --help`. Cobra also adds `completion` and `help`.

Write flags with two dashes: `--port=8080`. Cobra reads a single dash followed by several letters as a group of shorthand flags.

Every command runs from any directory except `server`, which needs the site's files (see below).

## `server`: the website

Serves the site: chapter pages, `/modern`, the tutor, the demos. It reads the page templates and static files from `public/`, so run it from the root of a clone, or set `GPL_PATH` to one.

| Flag | Default | Description |
|---|---|---|
| `--port` | `8080` | Port to listen on |

```bash
the-gpl server --port=8080
```

```bash
GPL_PATH=$HOME/src/the-gpl the-gpl server --port=8080
```

Started anywhere else, it exits with code 1 and prints both ways to run it.

## `tutor`: ask the Go tutor

Asks the Claude-powered tutor a question and prints the answer. Answers are cached and shared with the site's `/ask`; see [Architecture](Architecture#the-tutors-request-path). A cache miss needs an Anthropic key; see [Configuration](Configuration).

| Flag | Default | Description |
|---|---|---|
| `--q` | required | The question |
| `--chapter` | `0` (none) | Chapter, 1 to 9. Scopes the cache key, and adds `chapterN/README.md` from the working directory as context when that file exists. |

```bash
the-gpl tutor --q="What is a goroutine?"
```

```bash
the-gpl tutor --chapter=5 --q="How does HTML traversal work?"
```

## `bot`: Dialogflow agent

Chats with a Dialogflow ES agent, running a canned conversation or reading from stdin. Needs `GOOGLE_APPLICATION_CREDENTIALS`; see [Configuration](Configuration).

| Flag | Default | Description |
|---|---|---|
| `--project` | `your-gcp-project-id` | GCP project ID |
| `--lang` | `en` | Bot language: `en` or `en-US` |
| `--chat` | `false` | Read from stdin instead of running the canned conversation |
| `--env` | `DRAFT` | Dialogflow environment: `DRAFT`, `STAGING` or `PROD` |

```bash
the-gpl bot --project=my-gcp-project --chat
```

## `stt`: Speech-to-Text

Listens for RTP audio and prints a live transcript from Google Speech-to-Text. Start the audio source first. The `ffmpeg` line below is for macOS; `:1` is the audio device's index.

| Flag | Default | Description |
|---|---|---|
| `--port` | `9999` | RTP port to listen on |

```bash
ffmpeg -f avfoundation -i ":1" -acodec pcm_s16le -ar 48000 -f s16le udp://localhost:9999
```

```bash
the-gpl stt --port=9999
```

## `fetch`: concurrent HTTP fetch

Fetches URLs concurrently and prints each one's time and size. With `--body` it prints each page's body instead, fetching them one after another.

| Flag | Default | Description |
|---|---|---|
| `--site` | built-in list | URL to fetch; repeat the flag or separate URLs with commas |
| `--body` | `false` | Print each page's body instead of its timing |

```bash
the-gpl fetch --site=https://go.dev --site=https://pkg.go.dev
```

## `lissajous`: Lissajous GIF

| Flag | Default | Description |
|---|---|---|
| `--cycles` | `2` | Number of oscillations |
| `--size` | `512` | Half the width and height in pixels: `256` makes a 512×512 GIF |
| `--frames` | `10` | Number of frames |
| `--file` | `lis.gif` | Output file |

```bash
the-gpl lissajous --file=lis.gif --size=256 --frames=5 --cycles=3
```

A flag below 1, or a file it can't write, is an error: the command exits 1 and leaves no partial file.

## `dup`: duplicate lines

Prints each line that occurs more than once, with its count, the most frequent first. It reads the files it is given, or standard input when there are none. Given files, it also prints the files each line is in (Exercise 1.4). A file it can't read is reported, the rest are still counted, and the command exits 1. No flags.

```bash
printf 'go\nrust\ngo\n' | the-gpl dup
the-gpl dup notes.txt todo.txt
```

## `mas`: maps, arrays and slices

| Flag | Default | Description |
|---|---|---|
| `--fn` | `array` | One of `array`, `comp`, `slice` |
| `--n1` | `123` | First number, for `comp` |
| `--n2` | `-46` | Second number, for `comp` |

```bash
the-gpl mas --fn=comp --n1=123 --n2=345
```

## `bits`: count 1 bits

| Flag | Default | Description |
|---|---|---|
| `--n` | `0xBAD0FACEC0FFEE` | A 64-bit unsigned integer; `0x` for hex |

```bash
the-gpl bits --n=0xBAD0FACE
```

Prints `There are 19 one bits in 0X00000000BAD0FACE`.

## `temp`: temperature conversion (chapter 2)

Converts all three values to the other two scales. A value you don't set is 0, and is printed too.

| Flag | Default | Description |
|---|---|---|
| `--c`, `--f`, `--k` | `0` | A temperature in Celsius, Fahrenheit or Kelvin |

```bash
the-gpl temp --c=100 --f=212 --k=0
```

## `degrees`: temperature flags (chapter 7)

Each flag is a `flag.Value` that accepts a number with a unit, `C`, `F` or `K`, and shows it on the flag's own scale. Only the flags you set are printed. With no flags, it prints its help.

| Flag | Description |
|---|---|
| `--c` (`-c`) | Show a temperature in Celsius, such as `212F` or `300K` |
| `--f` (`-f`) | Show a temperature in Fahrenheit, such as `100C` |
| `--k` (`-k`) | Show a temperature in Kelvin, such as `0C` |

```bash
the-gpl degrees --c=212F --k=0C
```

Prints `Celsius = 100.00°C` and `Kelvin = 273.15K`. Kelvin takes no degree sign, though `°K` is accepted as input.

## `count`: count bytes, words and lines

Counts with the chapter 7 `io.Writer` counters.

| Flag | Default | Description |
|---|---|---|
| `--text` | a sample with Chinese characters | Text to count |

```bash
the-gpl count --text="hello, world"
```

Prints `Bytes=12, Words=2, lines=1`.

## `parse`: HTML parsing and crawling

Needs network access to the site you name. An unknown `--type` is an error that lists the valid ones.

| Flag | Default | Description |
|---|---|---|
| `--type` | `outline` | One of `outline`, `links`, `images`, `scripts`, `css`, `pretty`, `crawl` |
| `--site` | `https://www.yahoo.com/` | Page to parse |
| `--dir` | `~/Downloads/` | Where `crawl` saves pages. A leading `~` means your home directory |

```bash
the-gpl parse --type=links --site=https://go.dev
```

`crawl` fetches the pages that `--site` links to on the same host, four at a time, and saves each one under `<dir>/<host>/`, creating that folder. A path such as `/docs/b.html` is saved as `docs.b.html`. This is Exercise 5.13.

## `service` and `client`: TCP services (chapter 8)

`service` starts a clock, reverb, FTP or chat server. `client` connects to a clock, reverb or chat server. `nc` works as a client too.

| Command | Flag | Default | Form |
|---|---|---|---|
| `service` | `--sp` | `clock:9999` | `type:port`, type one of `clock`, `reverb`, `ftp`, `chat` |
| `client` | `--cp` | `clock:9999` | `type:port`, type one of `clock`, `reverb`, `chat` |

```bash
the-gpl service --sp=chat:9998
```

In a second terminal:

```bash
the-gpl client --cp=chat:9998
```

## `du`: concurrent disk usage

| Flag | Default | Description |
|---|---|---|
| `--dir` | `.` | Directory to measure |
| `--v` | `false` | Print a running total every second while it walks |

```bash
the-gpl du --dir="$HOME/go" --v
```

## Shell completion

`the-gpl completion zsh` prints a zsh completion script. The repo's `the-gpl-autocomplete.sh` is that output.

## Next

- [Configuration](Configuration): the environment variables these commands use
- [External Integrations](External-Integrations): Anthropic, Dialogflow and Speech-to-Text setup
