# Packages
Go offers reuse through packages. The language provides workspace construct to compose large programs by composing it into packages.
A package can be reused by using keyword `import`.

## import
A go program may `import` parts of a package, single package or multiple packages. The imports may be grouped by introducing blank lines..
To avoid namespace confusion a go import may be _renamed_. 

A blank import implements a compile-time mechanism where main program can import additional features by importing additional packages. eg:

```go
import (
  "image"
  "image/jpeg"
  _ "image/png" // registers the PNG decoder with package image
)
```

## Packages Best Practices

1. Keep package name as short but not cryptic.
1. Be descriptive and unambiguous where possible.
1. Use singular forms. Notable exceptions: bytes, strings (to avoid conflict with go keywords)
1. Avoid package name that have other connotations eg temp (temporary or temperature)
1.  Consider how `package.Method` describes a member.


# The Go Tool

The [go command](https://pkg.go.dev/cmd/go) downloads, queries, formats, builds, tests and installs Go code.

This sections describes some of the following `go tools` commands, described in `Chapter 10: Packages and Go Tool`:
* go build
* go get
* go doc
* go list

The full list of commands, from `go help` in Go 1.27.5:

```
$ go help
Go is a tool for managing Go source code.
...
The commands are:

	bug         start a bug report
	build       compile packages and dependencies
	clean       remove object files and cached files
	doc         show documentation for package or symbol
	env         print Go environment information
	fix         apply fixes suggested by static checkers
	fmt         gofmt (reformat) package sources
	generate    generate Go files by processing source
	get         add dependencies to current module and install them
	install     compile and install packages and dependencies
	list        list packages or modules
	mod         module maintenance
	run         compile and run Go program
	telemetry   manage telemetry data and settings
	test        test packages
	tool        run specified go tool
	version     print Go version
	vet         report likely mistakes in packages
	work        workspace maintenance
```

### Environment _go env_
Go code lives in **modules**: a directory tree with a `go.mod` file at its root, which names the module and the modules it needs. Modules have been the default since Go 1.16. The old GOPATH workspace, with every project under `$GOPATH/src`, is the mode the book describes; you don't need it now. GOPATH still holds two things:
- `$GOPATH/pkg/mod`: the module cache, where downloaded dependencies are kept.
- `$GOPATH/bin`: where `go install` puts commands, unless `GOBIN` is set.

`go env` prints every Go setting, or the ones you name:
```sh
go env GOPATH GOMODCACHE GOPROXY GOTOOLCHAIN
```

`GOROOT` is where the Go distribution and its standard library are installed. `GOTOOLCHAIN` decides what happens when a module needs a newer Go than the one installed: by default the `go` command downloads that version.

### Dependencies and commands: _go get_ and _go install_
`go get` adds, upgrades or removes a module's dependencies in `go.mod`. It no longer builds or installs anything; it did in the book's time.

```sh
go get github.com/stretchr/testify@latest   # add or upgrade a dependency
go get example.com/old@none                 # remove one
```

To install a command, use `go install` with a version. It ignores the current module:

```sh
go install golang.org/x/tools/cmd/goimports@latest
```

A tool a module's developers need, such as a code generator, can be recorded in `go.mod` with `go get -tool` and run with `go tool`. This repo runs `mockgen` that way: `go tool mockgen`.

`golint`, which older guides install, is deprecated and frozen. Use `go vet`, plus [staticcheck](https://staticcheck.dev) or [golangci-lint](https://golangci-lint.run).

#### Managing Modules
A module is a collection of related Go packages, versioned together as one unit. Dependencies are downloaded to the module cache, `$GOPATH/pkg/mod`, when a build needs them. Some handy commands, run in the module's root directory:

```shell script
go mod init github.com/opendroid/the-gpl # start a module
go mod tidy # do before release
go mod vendor # Optional creates a vendor directory
go clean -modcache # Clean up packages cache
go mod graph # list all dependencies
go list -u -m all # list available upgrades (minor and patch)
go get -u ./... # upgrade the dependencies of every package in the module
```

### Documentation _go doc_
The _go doc_ commands prints declarations and doc comments of specified entity. eg

```sh
# Print sort package documentation
$ go doc sort
package sort // import "sort"

Package sort provides primitives for sorting slices and user-defined
collections.

func Float64s(a []float64)
func Float64sAreSorted(a []float64) bool
func Ints(a []int)
...

# Print documentation for sort.Sort
$ go doc sort.Sort
package sort // import "sort"

func Sort(data Interface)
    Sort sorts data. It makes one call to data.Len to determine n, and
    O(n*log(n)) calls to data.Less and data.Swap. The sort is not guaranteed to
    be stable
```

The Go uses comment for documentation.

#### Go Comments
Go documentation comments are for `package` and exported entities. The `doc comment` are always complete sentences, and first sentence
is summary of name being declared. A good documentation need not be verbose. Go favors brevity and simplicity.

#### Web Documentation _pkgsite_
`go doc -http` serves the same documentation as web pages, for the current package. The _pkgsite_ tool, which replaced _godoc_ and runs pkg.go.dev, serves a whole module's cross-linked pages. In addition to [Go Doc Comments](https://tip.golang.org/doc/comment) it uses Examples to illustrate uses.
```sh
# Install the package:
go install golang.org/x/pkgsite/cmd/pkgsite@latest
# runt he command
pkgsite -http=localhost:6060 # start a documentation server on localhost
```

Run it in a module's root, then open a package, such as `http://localhost:6060/github.com/opendroid/the-gpl/chapter6`.

**Note** that _godoc_ is [deprecated](https://github.com/golang/go/issues/49212).

### Query Packages _go list_
_go list_ reports information about packages.

```sh
$ go list github.com/opendroid/the-gpl # the module's root package
$ go list github.com/opendroid/the-gpl/... # every package in the module
$ go list std # every package in the standard library
$ go list all # every package the module's packages import, directly or not
```

The command also provides metadata using `-json` flag. 
```sh
$ go list -json
```

The `-f` flag formats each package's output with a `text/template` template.
```sh
$ go list -f '{{join .Deps "\n"}}' # every package it depends on, one per line
$ go list -f '{{join .Imports "\n"}}' # Lists all imports line by line
$ go list -f '{{range $idx, $f :=  .Imports}} {{printf "%d: %s\n" $idx $f}}{{end}}'  # show imports as 0: .. 1: .. 2: ...
```

## References
* [Command go](https://pkg.go.dev/cmd/go)
* [An Overview of Go's Tooling](https://www.alexedwards.net/blog/an-overview-of-go-tooling)
* [Go Modules Reference](https://go.dev/ref/mod)
