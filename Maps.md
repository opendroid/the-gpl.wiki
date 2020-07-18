# Go Maps

Maps are a reference to hash-table. It is unordered collection of key-value pairs. It is written as `map[K]v` where all keys `K` are same type and **are comparable**. Similarly all values `V` are similar type. Though floating points are comparable DO NOT use them as keys. 

```go
// Declare a map of strings and floats as:
var shop map[string]float32 
shop = make(map[string]float32) // creates a map

// Access the map using keys as:
shop["Sunnyvale Square Shopping Center"] = 34.56
shop["Rose Cart Florist"] = 34.56
```

## Initialization

1. Declare and then create using `make` as in example above.
1. Use `map literal` to define in place, eg:
```go
shop := map[string]float{
  "Sunnyvale Square Shopping Center": 34.56,
  "Rose Cart Florist": 34.56,
}
```

### Examples
You can choose any `key` type as long as it is comparable and there is no restriction on `value` type.

1. Map of keys of struct and value of struct type
1. Map of keys of struct and value as array type
1. Map of keys of array and value as struct type
1. Map of keys of string type and value of map type

[Go play with simple map example.](https://play.golang.org/p/omuONs6jstu)