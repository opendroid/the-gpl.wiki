# Go Maps

A map is a reference to a hash table: an unordered collection of key-value pairs. Its type is written `map[K]V`. All keys have type `K`, which must be **comparable** with `==`, and all values have type `V`. Floating-point keys are allowed but a bad idea: `NaN` is not equal to itself, so a `NaN` key can never be found again.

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
shop := map[string]float32{
  "Sunnyvale Square Shopping Center": 34.56,
  "Rose Cart Florist": 34.56,
}
```

## Maps passing to func
A function that receives a map can add, change and delete the caller's entries. Read [If a map isn’t a reference variable, what is it?](https://dave.cheney.net/2017/04/30/if-a-map-isnt-a-reference-variable-what-is-it) In short:
1. A map value is a pointer to the runtime's hash table. (The article names `runtime.hmap`; Go 1.24 replaced the implementation with Swiss tables, but a map value is still a pointer.)
1. Maps and channels are single pointers to runtime structures. A slice is a three-word header instead.

See [example in playground](https://play.golang.org/p/ruk-pSnjgtQ):
```go
// addSomeUSStates will add or override these keys in caller
func addSomeUSStates(m map[string]string) {
	m["al"] = "ALABAMA"
	m["ca"] = "CALIFORNIA"
	m["co"] = "COLORADO"
	m["fl"] = "FLORIDA"
}

func main() {
	// Create a map and add some values to it.
	m := make(map[string]string)
	m["ga"] = "GEORGIA" // Some initial values
	m["nv"] = "NEVADA"

	addSomeUSStates(m) // Note that more k/v will be added.
}
```


### Examples
You can choose any `key` type as long as it is comparable and there is no restriction on `value` type.

1. Map of keys of struct and value of struct type
1. Map of keys of struct and value as array type
1. Map of keys of array and value as struct type
1. Map of keys of string type and value of map type

[Go play with simple map example.](https://play.golang.org/p/omuONs6jstu)

## Reading, deleting, iterating

```go
v := m["tx"]     // a missing key gives the zero value, here ""
v, ok := m["tx"] // ok reports whether the key was there
delete(m, "nv")  // deleting a missing key is fine
clear(m)         // remove every entry (Go 1.21)
```

A loop over a map visits keys in no fixed order, and the order changes from run to run on purpose. To visit them in order, sort the keys: `for _, k := range slices.Sorted(maps.Keys(m))` (Go 1.23). [Chapter 4 on the site](https://the-gpl.com/chapters/4#changes) lists these and other changes to maps since the book.
