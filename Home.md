# the-gpl wiki

Companion documentation for [opendroid/the-gpl](https://github.com/opendroid/the-gpl) — a Go learning repository built around exercises from *[The Go Programming Language](https://www.gopl.io/)* (Donovan & Kernighan), extended with a Claude-powered AI tutor and a small collection of CLI/HTTP demos. Live at **https://the-gpl.com** (Cloud Run).

## Repository documentation

| Page | Covers |
|---|---|
| [Architecture](Architecture) | High-level design, `clients.Gateway`, request flow, diagrams |
| [Repository Structure](Repository-Structure) | Every top-level directory and why it exists |
| [CLI Reference](CLI-Reference) | All 15 `the-gpl` subcommands, flags, examples |
| [External Integrations](External-Integrations) | Anthropic, Dialogflow, Google Cloud, Cloud Run, Docker, CI |
| [Configuration](Configuration) | Environment variables, flags, secrets, defaults |
| [Development](Development) | Local setup, build, test, lint, generate, run |
| [Testing](Testing) | Unit tests, mocks, network-restricted tests |
| [Deployment](Deployment) | Cloud Run, Docker, Docker Hub |

Each chapter directory (`chapter1/` … `chapter9/`) also has its own `README.md` in the repo with exercise-level detail — the wiki links to these rather than duplicating them.

## Go language notes

General-purpose notes and Playground links from working through the book, independent of this repo's code — kept as reference material:

- [Arrays](Arrays) · [Slices](Slices) · [Maps](Maps) · [Structs](Structs) · [Methods](Methods) · [Functions](Functions)
- [Go Concurrency — Channels](Go-Concurrency---Channels)
- [JSON](JSON)
- [Go Tools](Go-Tools)

## References

### Free books
- [The Little Go Book](https://openmymind.net/The-Little-Go-Book/), by Carl Seguin
- [Build Web Application with Golang](https://astaxie.gitbooks.io/build-web-application-with-golang/en/)
- [Go Bootcamp](https://www.softcover.io/read/88e295ad/GoBootcamp), by Matt Aimonetti

### Best practices
- [Effective Go](https://golang.org/doc/effective_go.html)
- [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments)
- [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md)
- [Google Go Styleguide](https://google.github.io/styleguide/go/)

Happy learning.
