# Go Slices

Slice is lightweight data-structure that provides access to sub-sequence of underlying array. It is defined as `[]T` for element of type `T`. Multiple slices can have same underlying array. It has three elements:
* Pointer to first element (not necessarily first element of underlying array)
* Length of number if elements in slice
* Capacity 

## Example

Create various slices over underlying space objects.

![Slices overlaying array](https://lh3.googleusercontent.com/RUuZUZUVBvBTCjKY9wxz9RX7q2PFNIMSA16Wd8ScWLPE5YLJD7oWKgFX7fJwvuorZqexJk-UK5LFH5tcXnmQmJA0-1vmJ29ebLLzueeAfsA6F0m7iU3yZvwkOz2i7cKazPy6O0BiY_d68bD7tMlnjhF-Ssj9TkeX5GK2sa7AONnuG964hL7EyY72C_PW9wW3Zhk33DljNmbF0k_5Wz8V8k0g7p3mH1iOex5_21SO6Z1M6VTQ_C700VkaMjzVuTdJ5m3E7GJCrrNBdNxag0iFa4wcreje270InDUqWymU7TqoXyWQku9ne_QAphOctZgpbX4O4UINT2cpCl1bTTYnNNYL7bDFvj49BTJxYI419tmEsAn53fiZJe8owwNtDJw5ZXWKwXTOUuusbe190YRidUF3t2N96Tnw81_HRAfVcYiJEzUV9-7Khc4xodEKXED0pEAIczlGz9Lwtvy1L0dhJJnnDEvOvuoY7c3wdYIf9Q-4yXC3tQHc1KmHx2KUsWHkbOhwgmdExKmAjrb6LGkq9vhEpyDAi9jJ-N2FHsFTpR2kPm0SmCBeZvsJk2ZUT6t1LKk_X6PCJCXZwjFp71ickPhHFGNc3QhjJbYm3U2jtAZ1WXLd0RtqaSIj6UlSu8daMrOizDeKcUOoT8AFpRA0Q__NWET27pOjdGKVXdgRFIZHveQG9nVc8tltpjcagqY=w1630-h1616-no?authuser=0)

```go
// Underlying array: bodies: 13 of them
bodies := [...]string{"Sun", "Mercury", "Venus", "Earth", "Mars", "Jupiter", "Saturn",
                      "Uranus", "Neptune", "Pluto", "Haumea", "Makemake", "Gonggong"}
var planets []string = bodies[1:9] // Implicit slice, 9 not included
var inner []string                 // Inner planets, explicit, nil slice not defined yet
var outer []string                 // Outer planets, nil slice not defined yet
tno := bodies[9:13]                // Trans-Neptune objects, notice 13.
```

