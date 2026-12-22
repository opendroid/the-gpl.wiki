# Introduction

A **goroutine** is a concurrently executing activity. Go supports two styles of concurrent programming:
1. CSP (Communicating Sequential Processes): goroutines pass values to each other over channels, and each variable is confined to one goroutine.
1. Shared-memory multithreading: goroutines share variables and guard them with locks such as `sync.Mutex`.


## Channels

**Channels** are how goroutines pass data to each other. Create one with `make`:
```go
 ch := make(chan int) // create a synchronous channel to pass ints
 type ints chan<-int
 integers := make(chan ints) // create a synchronous channel, of int channels
```

Like a map, a channel is a reference to a runtime structure. Its zero value is `nil`. Two channels of the same type can be compared with `==`, which is `true` if both refer to the same channel.

Channels support three operations:
1. **send** `ch <- value` sends a value to channel, ch
1. **receive** `value = <-ch` receives a value from channel `ch`
1. `close(ch)`, closes a channel:
  * a send on closed channel will cause panic and 
  * a receive on a closed channel returns any values still buffered, then returns the zero value at once

### Unbuffered or synchronous channels

`make(chan int)` and `make(chan int, 0)` both make an unbuffered channel. A **send** on an unbuffered channel blocks the sending goroutine until another goroutine receives the value, [Playground example](https://play.golang.org/p/vR7joIGicW3).

```go
  ch := make(chan int) // create unbuffered int channel
  wait := make(chan struct{}, 0) // or, create unbuffered message channel

  go func() {
     ch <- 1            // blocks until main receives 1
     ch <- 2            // blocks until main receives 2
     wait <- struct{}{} // blocks until main receives from wait
  }()
  <-ch   // receive 1
  <-ch   // receive 2
  <-wait // wait for the goroutine to finish
```

Channels can be used to:
1. Synchronize goroutines: an unbuffered send and receive happen together.
1. Build pipelines of goroutines.
1. Restrict direction, with receive-only (`<-chan T`) and send-only (`chan<- T`) channel types.

Example of unidirectional channel:
```go
// printers argument is a read only "in" channel. It can not write "in" channel.
func printers (in <-chan int) {}

// squares writes squares in "out" channel of corresponding ints "in" channel. It can not read "out" channel
func squares (out chan<- int, in <-chan int) {}
```


### Closing channels
You don't have to close a channel: the garbage collector reclaims one that nothing refers to. Close a channel only to tell receivers that no more values will come, and only from the sending side. A receiver learns that a channel is closed in two ways:
1. A `range` loop over the channel ends.
2. `v, ok := <-ch` sets `ok` to `false`.

A receive on a closed channel also returns the zero value at once, but the zero value alone proves nothing: a sender may have sent it.

See an [example of closing a channel](https://play.golang.org/p/cvS7zpn_jqS).

### Using ok Pattern
As with maps, the second result `ok` is `true` when a value was received, and `false` when the channel is closed and empty.
```go
readInts:
for {
	select {
	case x, ok := <-ints:
		if ok {
			fmt.Printf("%d ", x)
		} else {
			fmt.Printf("\n2. readInts: Channel is closed.")
			break readInts // channel closed, break out of `readInts:` block
		}
	}
}
```

### Checking whether a channel is closed

Go has no function that reports whether a channel is closed without receiving from it. A version of this page had this:

```go
// Wrong: this is not a closed check.
func isClosed(ch chan int) bool {
	select {
	case <-ch:
		return true
	default:
		return false
	}
}
```

It returns `true` for an open channel that has a value ready, and it takes that value, so the real receiver never gets it. What it can tell you is whether a receive would succeed right now:

```go
// tryReceive receives from ch without blocking. received is false if no value
// was ready. When received is true, ok is false if ch is closed and empty.
func tryReceive(ch <-chan int) (v int, ok, received bool) {
	select {
	case v, ok = <-ch:
		return v, ok, true
	default:
		return 0, false, false
	}
}
```

Even a correct answer goes stale at once, because another goroutine can close the channel right after you check. Design so receivers don't need to ask: `range` over the channel, or treat a close as a broadcast to every receiver. The [close-broadcast drill](https://the-gpl.com/chapters/8#drill-close-broadcast) shows the pattern.
