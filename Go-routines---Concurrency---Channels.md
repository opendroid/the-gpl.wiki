# Introduction

**Go-routine** is a concurrently executing activity. Golang supports two styles of concurrent programming:
1. CSP (Communicating Sequential Process) concurrency model, in which values are passed between between go-routines (using channels) but variables are confined to single activity.
1. Shared Memory Multithreading: in which shared memories is used using mutex primitives.


## Channels

Go uses, **Channels** as communication mechanisms used to pass data among go-routines.  A channel is created as: 
```go
 ch := make(chan int) // create a synchronous channel to pass ints
```

Like `maps` a `channel` is a reference type. A zero value is nil. Two channels of same type are comparable using `==`, `true` if both reference same underlying data structure.

Channels support three operations:
1. **send** `ch <- value` sends a value to channel, ch
1. **receive** `value = <- ch` receives a value from channel, ch
1. `close(ch)`, closes a channel:
  * a send on closed channel will cause panic and 
  * a receive on closed channel will fetch unread data or immediately return zero-value if empty