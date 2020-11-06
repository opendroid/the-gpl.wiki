# Introduction

**Go-routine** is a concurrently executing activity. Golang supports two styles of concurrent programming:
1. CSP (Communicating Sequential Process) concurrency model, in which values are passed between between go-routines (using channels) but variables are confined to single activity.
1. Shared Memory Multithreading: in which shared memories is used using mutex primitives.

**Channels** are communication mechanisms used to pass data among go-routines. A channel is created using 
```go
 ch := make(chan int) // create a synchronous channel to pass ints
```