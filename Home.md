# the-gpl wiki

Companion documentation for [opendroid/the-gpl](https://github.com/opendroid/the-gpl): worked examples and exercises from *[The Go Programming Language](https://www.gopl.io/)* (Donovan & Kernighan), and the website built on them. The site is live at **https://the-gpl.com** (Google Cloud Run).

## The website

The site is a companion to the book. It doesn't copy the book's text.

| Page | What it shows |
|---|---|
| [/chapters](https://the-gpl.com/chapters) | One page per chapter, 1 to 9. Each page has seven key ideas tagged with book sections, what changed in Go since the book, the repo's programs with commands to run them, and questions for the tutor. Chapters 5, 8 and 9 also have 10 drills each. |
| [/modern](https://the-gpl.com/modern) | 46 changes to Go since the book's Go 1.5, filed under the book's chapters. Every example on the page is a Go test that CI runs. |
| [/ask-page](https://the-gpl.com/ask-page) | A Go tutor that answers questions with Claude. |
| [/demos](https://the-gpl.com/demos) | Chapter 1 and 3 programs running in the browser: Lissajous figures, Mandelbrot sets, 3-D surfaces. |
| [/feed.xml](https://the-gpl.com/feed.xml) | RSS feed of what's new on the site. |

How these pages are built, and how to add to them: [Site Content](Site-Content).

## Repository documentation

| Page | Covers |
|---|---|
| [Architecture](Architecture) | The single binary, the `clients` package, the tutor's request path, package relationships |
| [Site Content](Site-Content) | Chapter pages, key ideas, `/modern`, drills, sitemap and feed: where each lives and how it's checked |
| [Repository Structure](Repository-Structure) | Every top-level directory and why it exists |
| [CLI Reference](CLI-Reference) | All 15 `the-gpl` commands, their flags, examples |
| [External Integrations](External-Integrations) | Anthropic, Firestore, Secret Manager, Dialogflow, Speech-to-Text, Cloud Run, CI |
| [Configuration](Configuration) | Environment variables, secrets, defaults and limits |
| [Development](Development) | Setup, build, test, lint, generate, run |
| [Testing](Testing) | Test layout, mocks, the drill harness, subprocess tests |
| [Deployment](Deployment) | Docker image, Cloud Build, Cloud Run |

Each chapter directory (`chapter1/` to `chapter9/`) also has its own `README.md` with exercise-level notes. The wiki links to these rather than repeating them.

## Go language notes

Notes and Playground links from working through the book. They stand apart from this repo's code:

- [Arrays](Arrays) · [Slices](Slices) · [Maps](Maps) · [Structs](Structs) · [Methods](Methods) · [Functions](Functions)
- [Go Concurrency: Channels](Go-Concurrency---Channels)
- [JSON](JSON)
- [Go Tools](Go-Tools)

## References

### Free books
- [The Little Go Book](https://openmymind.net/The-Little-Go-Book/), by Karl Seguin
- [Build Web Application with Golang](https://astaxie.gitbooks.io/build-web-application-with-golang/en/)
- [Go Bootcamp](https://www.softcover.io/read/88e295ad/GoBootcamp), by Matt Aimonetti

### Best practices
- [Effective Go](https://go.dev/doc/effective_go)
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
- [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md)
- [Google Go Style Guide](https://google.github.io/styleguide/go/)

Happy learning.
