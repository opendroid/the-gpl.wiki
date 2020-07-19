# JSON in Go

JSON (JavaScript Object Notation) is an encoding of JavaScript values - strings, numbers, booleans, arrays and objects as unicode text. Marshaling, converting from struct to JSON, uses Go struct fields names for JSON object keys through reflection.  Only exported fields are marshaled. eg:

```go
typedef Planets struct {
  Name     string  `json:"name"`
  GasGiant bool    `json:"gas_giant,omitempty"`
}
```

Conversion from JSON to struct fields is called Un-marshaling. It is enabled by golang reflection on struct tags. These string literal tags (eg: `json:"name"` above) enable encoding/decoding from various formats like XML, ORM or your custom format. [Go play struct tags.](https://play.golang.org/p/2CmBDG99RSA). 

## [import "encoding/json"](https://golang.org/pkg/encoding/json/)

JSON encoding golang package provides helpers to encode and decode structs types to json. `json.Marshal()` converts a Golang struct into `[]byte` of JSON values. The reverse operation of JSON to struct type is accomplished by `json.Unmarshal()` json package. For better throughput json package also provides `json.Encoder()` and `json.Decoder()` stream interface APIs.

1. [Go play with json.MarshalIndent.](https://play.golang.org/p/klMqZUXZ3GL)
1. [Go play with json.Unmarshal.](https://play.golang.org/p/bRLzJl9Ii9P)
