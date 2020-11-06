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
  * a receive on closed channel will fetch unread data and then immediately return zero-value if empty

### Unbuffered or synchronous channels

Create unbuffered channel by using 0 in capacity argument of make. A **Send** operation on a unbuffered channel blocks the sending go-routine until data is read from the channel. 

```go
  ch := make(chan int) // create unbuffered int channel
  wait := make(chan struct{}, 0) // or, create unbuffered message channel

  go func () {
     ch <- 1
     ch <- 2 // Blocks until, 1 ch is read from ch. Blocks forever
     wait <-- struct{}{}
  }()
  <- ch // read 1
  <- ch // wait until 2 is written
  <- wait // for anonymous go-routine to finish. Used to explain concept

```

Buffered channels can be used to synchronize go-routines. 
