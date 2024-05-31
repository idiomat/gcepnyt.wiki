The fan-out, fan-in pattern is used to distribute tasks among multiple workers (fan-out) and then aggregate the results (fan-in).

## Key Concepts

1. Fan-Out: Distributes tasks from a single input channel to multiple worker goroutines.
2. Fan-In: Collects results from multiple workers into a single output channel.

## Example

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func main() {
    in := make(chan int)
    out := make(chan int)
    numWorkers := 3

    var wg sync.WaitGroup
    wg.Add(numWorkers)

    // Fan-out: Start multiple worker goroutines
    for i := 0; i < numWorkers; i++ {
        go worker(in, out, &wg)
    }

    // Fan-in: Collect results from workers
    go func() {
        wg.Wait()
        close(out)
    }()

    // Send tasks to workers
    go func() {
        for i := 1; i <= 10; i++ {
            in <- i
        }
        close(in)
    }()

    // Print results from workers
    for result := range out {
        fmt.Println("Result:", result)
    }
}

func worker(in <-chan int, out chan<- int, wg *sync.WaitGroup) {
    defer wg.Done()
    for n := range in {
        time.Sleep(time.Second) // Simulate work
        out <- n * n
    }
}
```

## Benefits
- Concurrency: Efficiently utilizes multiple goroutines for processing tasks.
- Scalability: Easily scales by adjusting the number of worker goroutines.
- Modularity: Clear separation of task distribution and result aggregation.

## Exercise 6: Bringing back concurrent scanning

The pipeline reintroduced a sequential scan into our port scanner. Let's use the fan-out/fan-in pattern to bring back the concurrent scanning.  [Head on over](https://github.com/idiomat/gcepnyt/wiki/Exercises).