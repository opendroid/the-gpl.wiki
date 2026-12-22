# Go Structs

A struct is an aggregate type that groups zero or more named values, of any types, into one value. Each value is a `field`.

1. Fields are usually written one per line
1. A field is exported `if it begins with a capital` letter
1. A struct type can't contain a field of its own type; use a pointer to it instead
1. Zero value of struct is zero value of individual fields
1. If all fields are comparable the struct is itself comparable 
1. Comparable structs can be used as `map` keys
1. A struct can have anonymous (embedded) fields
1. Like arrays, structs are passed and assigned by copying. Pass a pointer to let a function change the caller's struct, or to avoid copying a large one

## Struct Literals

Examples of struct literals are as under:
```go
type Point struct {X, Y int} // Define struct
p := Point{X: 1, Y:2} // Specify key explicitly, any order
p1 := Point{1,2} // No keys specified, fields are assumed in order, X first then Y
pp1 := new(Point) // a pointer to a new Point, set to its zero value {0, 0}
*pp1 = Point{5,6} // Equivalent to definition below
pp := &Point{3,4}
```
[Go play with struct definitions.](https://play.golang.org/p/q4klmGUcDMM)

## Struct Embedding

Embedding a struct as an anonymous field is a simple way to compose types. Here is the book's example. A struct can't have two anonymous fields of the same type. From another package, the short form `w.X` works even if the embedded types are unexported, but the long form `w.Circle.Point.X` needs them exported.
```go
type Point struct {
  X, Y int
}
```

Include `Point` in definition of Circle as anonymous field.
```go
type Circle struct {
  Point
  Radius int
}
```

Use `Circle` in definition of wheel as anonymous field:
```go
type Wheel struct {
  Circle
  Spokes int
}
```

Then we can refer to these as:

```go
var w Wheel
w.X = 10; w.Y = 10; w.Radius = 20; w.Spokes = 30
// Not allowed: a positional literal must follow the struct's own fields.
// w1 := Wheel{10, 10, 20, 30}

// Allowed since Go 1.27 (with go 1.27 or later in go.mod): a keyed literal
// can name promoted fields directly. Earlier versions reject it.
w2 := Wheel{X: 10, Y: 10, Radius: 20, Spokes: 30}
```

The nested form works in every Go version, and was the only keyed form before Go 1.27:
```go
 w := Wheel{Circle{Point{X: 10, Y:10}, 20}, 30}
 w1 := Wheel{
   Circle: Circle{
      Point: Point{X: 10, Y:10},
      Radius: 20,
   },
   Spokes: 30, // NOTE: trailing commas
 }
```

## Nameless fields

An embedded field's name is its type's name, so use that to reach it. [See example on playground](https://play.golang.org/p/ZK9S6VU4yuB).

```go
type Celsius float64
type Fahrenheit float64

type temp struct {
  Celsius    // Anonymous field, to access use name of type,  Celsius
  Fahrenheit // Anonymous field, to access use name of type,  Fahrenheit
  float64    // Anonymous field, to access use name of type,  float64
}
```

See [what changed in Go since the book](https://the-gpl.com/chapters/4#change-promoted-keys) for promoted fields in literals.
