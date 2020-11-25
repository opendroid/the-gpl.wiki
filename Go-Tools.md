# The Go Tool

The go tool is a comprehensive package for downloading, querying,  formatting, building, testing and installing packages of Go code.

This sections describes some of the following `go tools` commands, described in `Chapter 10: Packages and Go Tool`:
* go build
* go get
* go doc
* go list

Complete list of go tool commands are:

```
$ go
Go is a tool for managing Go source code.
...
The commands are:

	bug         start a bug report
	build       compile packages and dependencies
	clean       remove object files and cached files
	doc         show documentation for package or symbol
	env         print Go environment information
	fix         update packages to use new APIs
	fmt         gofmt (reformat) package sources
	generate    generate Go files by processing source
	get         add dependencies to current module and install them
	install     compile and install packages and dependencies
	list        list packages or modules
	mod         module maintenance
	run         compile and run Go program
	test        test packages
	tool        run specified go tool
	version     print Go version
	vet         report likely mistakes in packages
```

# Imports
A go program may `import` parts of a package, single package or multiple packages. The imports may be grouped by introducing blank lines..
To avoid namespace confusion a go import may be _renamed_. 

A blank import implements a compile-time mechanism where main program can import additional features by importing additional packages. eg:

```go
import (
  "image"
  "image/jpeg"
  _ "image/png" // Registers PNG decoders. Similar to initCLI in this repo where we register extra functionlity.
)
```

### Goog Blogs

* [An Overview of Go's Tooling](https://www.alexedwards.net/blog/an-overview-of-go-tooling)

