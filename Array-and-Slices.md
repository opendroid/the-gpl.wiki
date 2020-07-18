# Go Arrays

An array is **fixed-length** sequence of zero of more elements of a particular type. Some salient features:
1. It is of fixed length. 
1. Two same length arrays can be assigned, compared (== and !=) if underlying types are comparable. 
1. Arrays are passed by copy **NOT** by reference as in C. Check if these are efficient for your use-cases.
1. Arrays can not be declared constants, as they are evaluated during runtime not compile time.

## Language Constructs

You can declare arrays as known sized elements.
```go
// Declare array of 4 planets
var terrestrialPlanets = [4]string{"Mercury", "Venus", "Earth", "Mars"}
// ellipses ... determine size from number of initializers
var gasPlanets = [...]string{"Jupiter", "Saturn", "Uranus", "Neptune"}
```

Example: [go play array initialization](https://play.golang.org/p/1fF40HNLMcj)

