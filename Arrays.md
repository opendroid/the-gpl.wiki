# Go Arrays

An array is a **fixed-length** sequence of zero or more elements of one type. Some features:
1. It is of fixed length. 
1. Two arrays of the same type (same length and element type) can be assigned, and compared with `==` and `!=` if the element type is comparable.
1. An array of comparable elements can be a map key.
1. Arrays are passed and assigned by copying every element, **not** by reference as in C. For a large array, pass a pointer or a slice.
1. An array can't be a constant: Go constants are only booleans, numbers and strings.

## Language Constructs

Declare an array with its length. Every element starts as its type's zero value.

```go
var planetGroup, innerPlanets [4]string // Arrays with 4 planets each.
var outerPlanets [4]string
```
You can access elements using subscript `[#]` notation, a valid index from `0` through `length - 1`. [Go Play with array initialization and access.](https://play.golang.org/p/H7AcNnjXURz) Note the address of variables. Assignment copies all elements not the pointers.

###  Initialization
Array literals notation:

```go
// Declare array of 4 planets
var terrestrialPlanets = [4]string{"Mercury", "Venus", "Earth", "Mars"}
// ellipses ... determine size from number of initializers
var gasPlanets = [...]string{"Jupiter", "Saturn", "Uranus", "Neptune"}

// Ok to compare array of same size and underlying element type, e.g.:
if terrestrialPlanets != gasPlanets {
  fmt.Println("terrestrialPlanets != gasPlanets")
}
```
Example: [go play array initialization](https://play.golang.org/p/1fF40HNLMcj)

You can also use index in literal to denote specific element.
```go
var someNamedPlanets = [8]string{2: "Earth", 5: "Saturn"} 
```

1. [Go play using Arrays as map keys.](https://play.golang.org/p/Lw24QyWEGIS)
1. [Go play array passed as copy.](https://play.golang.org/p/MfaY0BmTuD1)