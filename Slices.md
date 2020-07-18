# Go Slices

Slice is lightweight data-structure that provides access to sub-sequence of underlying array. It is defined as `[]T` for element of type `T`. Multiple slices can have same underlying array. It has three elements:
* Pointer to first element (not necessarily first element of underlying array)
* Length of number if elements in slice
* Capacity of number of elements a slice can hold. 

Typically `newSlice = append(toSlice, anElement)` MAY copy underlying array to a new one with increase capacity, if it runs off space. For safety, unlike arrays, slices are NOT comparable. It means that we can-not apply `==` or `!=` operators and can-not use them as map keys. However, to use `[]string` slices as keys you can transform slices to a key type (e.g. string or struct) such that `transform(slice) == transform(key)`.

## Example

Create various slices over underlying space objects. Note that since all slices in this example are overlaying same array, if one of them over-writes a element, it will be reflected in all slices and array. 

![Slices overlaying array](https://lh3.googleusercontent.com/Es43Yher4l_F2Uv1ceDvrxN3wE-Dz-P0982sCzOIiiRFti50uxVdMsaBcKzvVaMKkU1qSss4hXfJRDcVa16tPM99MD57KWYMqaCBeIwLOumla9F_jyiX1kzVNEX23ta4E_PA6XQYjpqhXO7iZT23i5SH9lHnC4yEQVIp2ucJQf6LSxvCVyqQ3IPMqM2UCTv1HPe9I41E6QG5nL3T5RNkMrFa-gL-X8CxAJXGB39FD_blyS2PJ6gq1wcXzVFlEB1pooI3EJ-7-ULklCBw4nk1Gt1cG7hNVUFLsVRkTBFOHkDcTMCToijR9-3Y6sGpF4x_s18GPzylxyKLmjuxuiiTukoztgjW6XukLE9fI6iHIH0GB2zBompfIZCZU4qms3kQ_DbuU6yJhI4suhA-nFL6H-8Qv6lvnuK67D5MszWS-FR_T8FWAk5Norr29IMk6Di2QWLlZb6CbhIX7GgADASA94crbc6pPrEzMKeMu8H34L2AXLwWROPN6zSiEuCe4cWff3ujrFlvMG845lBtKikgRYlRLHLh29Z6cjL1K5LTTJIepro8CCpIUGMJJarTiRb6ViX2nAfitch6SA6jnjwC_XksuJ55vpXnDk4-FWW6oTFtV3FwzJiuOSfQEMlEixCEAngWSaakYXcJvgZ7fvoscb-j9GtS5n4aen3sUpuzEJ2N_hM1nnriRAN3xxi53gU=w1580-h1616-no?authuser=0)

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

