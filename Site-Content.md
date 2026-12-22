# Site Content

The site's pages are built from Go data, not from hand-written HTML. Tests check every piece, so a mistake fails CI instead of reaching the site. This page covers where each piece lives and what checks it.

One rule applies to all of it: summaries, key ideas and drill answers are in our own words. Never paste the book's text, and never use its section titles. Cite exercises and sections by number.

## Chapter pages: `/chapters/1` to `/chapters/9`

Source: `serve/web/chapterpage.go`, template `public/templates/chapter.gohtml`.

Each page has a `chapterPage` entry in `chapterPages`, with:

- **Summary**: a paragraph on the chapter, in our own words.
- **KeyIdeas**: 5 to 7 of the chapter's main points (7 on every page today, 63 in all). Each one is tagged with the book section it comes from, such as `8.4.1`. It can link to a drill and a `/modern` change on the same page that cover the same point.
- **Programs**: the repo's code for the chapter. Each has the exercises it answers, by number; the commands to run it; and a demo page on the site where one exists.

The page adds the chapter's `/modern` changes, its drills and its tutor questions by itself. The questions link to `/ask-page?chapter=N&q=...`, which only fills in the form, so a crawler following them makes no model calls.

Checks (`serve/web/chapterpage_test.go`):
- Every chapter has a page, so no card on `/chapters` leaves the site.
- On every page, the key ideas:
  - number 5 to 7;
  - come from the page's own chapter, in book order;
  - each end with a full stop and run at most 300 characters;
  - link only to drills and changes from the same chapter.
- Every demo path has a handler.

When adding a command to a page, run it first, and write long flags with two dashes: cobra reads `-sp=...` as the shorthands `-s` and `-p`.

## What changed since the book: `/modern`

Source: `modern/`, page `serve/web/modernpage.go`.

`modern/changes.go` holds 46 changes, in book section order, filed under the book's chapters 1 to 13. The code each change shows is a real `Example`, `Test`, `Fuzz` or `Benchmark` function in `modern/chNN_test.go`. The package embeds those files and pulls out each declaration a change names, and an example's `// Output:` comment becomes the output shown. So `go test` checks every example on the page, in CI and in the Docker build.

To add a change:
1. Write the example in that chapter's test file.
2. Add a `Change` that names it.
3. Link `Notes` to the anchor for it in that Go release's notes.

`modern/modern_test.go` fails on:
- a declaration no change uses, or a change naming one that doesn't exist;
- an example with no output;
- a chapter or section out of order;
- a malformed field.

## Drills

Source: `drills/`. Shown on chapter pages 5, 8 and 9, 10 drills each.

A drill is a short program, a question about what it prints, and an answer behind a "Show the answer" reveal. `drills/data.go` holds the text. `drills/testdata/<id>/main.go` is the program, and `output.txt` is what it prints under the latest Go.

The harness (`drills/drills_test.go`, part of `go test ./...`):
- Runs every drill in a temporary module whose `go.mod` names the Go version, with `GOTOOLCHAIN=local` and `GOWORK=off`.
- Fails if the output differs from the file.
- For a drill about older behavior: the drill lists the older `go` lines in `Older`, with an `output-go1.N.txt` for each, and the harness checks those too.

`go test ./drills -update` rewrites the output files. Read them before committing. The page shows the same embedded programs and outputs the harness checked. A Go upgrade needs no data change: the harness reruns every drill and flags any whose output changed.

## Sitemap and feed

Source: `serve/web/sitemap.go`, `serve/web/feed.go`.

`/sitemap.xml` and `/feed.xml` are generated:
- `sitemapPaths` lists the pages search engines should index.
- `feedItems` is the site's update log for RSS, newest first.

When a page ships, add its path to `sitemapPaths` and add a `feedItems` entry. Tests fail if either names a path with no handler, or if `feedItems` is out of order.

Date a new feed item with `feedTime`, at about the UTC time you commit it and later than every item already served. The feed's `Last-Modified` is the newest date, and a reader who already has that date gets `304 Not Modified` and never sees an item dated earlier. Don't redate an older item: its date is part of its guid, so readers would see it twice.

## Next

- [Architecture](Architecture): how the server serves these pages
- [Testing](Testing): running the checks
