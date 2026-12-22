# JSON in Go

JSON (JavaScript Object Notation) encodes JavaScript values (strings, numbers, booleans, arrays and objects) as Unicode text. It is specified in [RFC 8259](https://datatracker.ietf.org/doc/html/rfc8259), which replaced RFC 4627.

Marshaling, converting a Go value to JSON, uses reflection. A struct's field names become the object's keys, unless a field tag names the key. Only exported fields are marshaled. For example:

```go
type Planet struct {
  Name     string  `json:"name"`
  GasGiant bool    `json:"gas_giant,omitempty"`
}
```

Converting JSON to a Go value is unmarshaling, also done with reflection. Field tags such as `json:"name"` above are string literals that packages read at run time, so the same mechanism serves XML, databases and other formats. [Go play struct tags](https://play.golang.org/p/2CmBDG99RSA).

## [import "encoding/json"](https://golang.org/pkg/encoding/json/)

The `encoding/json` package converts between Go values and JSON in two ways.

### Marshal and Unmarshal

These convert a whole value at once.

`json.Marshal` turns a Go value into a `[]byte` of JSON. `json.Unmarshal` does the reverse.

1. [Go play with json.MarshalIndent.](https://play.golang.org/p/klMqZUXZ3GL)
1. [Go play with json.Unmarshal.](https://play.golang.org/p/bRLzJl9Ii9P)

### Encoder and Decoder
`json.NewEncoder` and `json.NewDecoder` work on streams: they write JSON to an `io.Writer` and read it from an `io.Reader`, such as an HTTP response or request body. For example:

```go
// handler decodes the JSON in a request and echoes it back.
func handler(w http.ResponseWriter, r *http.Request) {
	var data map[string]any
	if err := json.NewDecoder(r.Body).Decode(&data); err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}
	w.Header().Set("Content-Type", "application/json")
	if err := json.NewEncoder(w).Encode(data); err != nil {
		slog.Error("encode response", "err", err)
	}
}
```

## Since the book

- **`omitzero`** (Go 1.24): a field tag option that leaves out a field whose value is zero, structs included. `omitempty` never leaves out a struct, so a zero `time.Time` came out as `"0001-01-01T00:00:00Z"`.
- **`encoding/json/v2`** (Go 1.27): rejects duplicate object names and invalid UTF-8 by default, and takes options on every call. `encoding/json` keeps its API and behavior, but now runs on the v2 code.

Both are shown, with checked examples, on [chapter 4's page](https://the-gpl.com/chapters/4#changes).
