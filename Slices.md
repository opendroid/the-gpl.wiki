# Go Slices

A slice is a lightweight view of part of an underlying array. Its type is `[]T` for elements of type `T`, and several slices can share one array. A slice has three parts:
* A pointer to its first element, which need not be the array's first element
* Its length: the number of elements in the slice
* Its capacity: the number of elements from its start to the end of the array

`s = append(s, a, b)` adds elements, and `s = append(s, other...)` adds all of another slice; one call can't mix the two forms. When the array has no room left, `append` copies the elements to a new, larger array, so the slice it returns may point somewhere else. Always assign the result back.

Unlike arrays, slices are **not** comparable: `==` and `!=` work only against `nil`, and a slice can't be a map key. To compare two slices, use `slices.Equal` (Go 1.21). To key a map by a slice, turn it into a comparable value first, such as a string or an array.

## Example

Create various slices over underlying space objects. Note that since all slices in this example are overlaying same array, if one of them over-writes a element, it will be reflected in all slices and array. 

![Slices overlaying array](https://lh3.googleusercontent.com/pw/ACtC-3fAthoKwiWBp4kajEyq0p8vndMGi9vaOFs3yNC4obU9LTMWBo1PNafWORQCtTJyzWm85wFFjHHQKXZckrFFdHeKiuwgk_5RE_YoF-Gl1AzNly8MO5cMwdqMzLPIOBm4W5zQzJldR1lvI26rH6tfxryZlg=w1630-h1666-no?authuser=0)

```go
// Underlying array: bodies: 13 of them
bodies := [...]string{"Sun", "Mercury", "Venus", "Earth", "Mars", "Jupiter", "Saturn",
                      "Uranus", "Neptune", "Pluto", "Haumea", "Makemake", "Gonggong"}
var planets []string = bodies[1:9] // Explicit []string slice, idx 9 not included
var inner []string                 // Inner planets, explicit, nil slice not defined yet
var outer []string                 // Outer planets, nil slice not defined yet
tno := bodies[9:13]                // Trans-Neptune objects, notice 13.
```
[Go play slices overlying an array of space objects.](https://play.golang.org/p/FJacez6VARh) 

Notice that:
1. Slices `planets` and `inner` have same pointer address.
1. Array has same `len()` and `cap()`

## Passing slices to functions
A slice is passed by value, but the value is only its header: pointer, length and capacity. So a function that receives a slice [sees and can change the caller's elements](https://play.golang.org/p/wYlisi7smtm). It can't change the caller's length: if it appends, the caller doesn't see the new elements unless the function returns the new slice.

## Strings and Byte arrays
Strings in Go are immutable. To change a string's bytes, convert it to a `[]byte`, which copies it. Here is an example that picks anagrams in a array of words. [See playground](https://play.golang.org/p/zR4tsDPtRnT)