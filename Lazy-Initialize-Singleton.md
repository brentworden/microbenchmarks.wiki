# Lazy Initialize Singleton

Lazy Initialize Singleton is a collection of benchmarks that measure the throughput of accessing a lazy initialized singleton that is created using several approaches.

This benchmark compares the performance of lazy initialization of a variable using several approaches:

  1. using an `AtomicReference` object
  1. using double checked locking

# Benchmark Implementation

[LazyInitializeSingleton.java](https://github.com/brentworden/microbenchmarks/blob/main/src/main/java/com/github/brentworden/microbenchmarks/LazyInitializeSingleton.java)

# Running the Benchmark

    java -jar microbenchmarks.jar LazyInitializeSingleton

# Sample Results

## JMH Output

```
Benchmark                                                         Mode  Cnt       Score      Error   Units
LazyInitializeSingleton.lazyInitializeUsingAnAtomicReference     thrpt  200  105076.627 ± 1744.941  ops/ms
LazyInitializeSingleton.lazyInitializeUsingDoubleCheckedLocking  thrpt  200  352109.986 ± 5015.044  ops/ms
```

## Relative Throughput Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage increase compared to the worst performer.  _Higher numbers are better._

| Benchmark                                                       | Rel. Improvement |
| --------------------------------------------------------------- | ---------------: |
| LazyInitializeSingleton.lazyInitializeUsingDoubleCheckedLocking | 235.1%           |
| LazyInitializeSingleton.lazyInitializeUsingAnAtomicReference    |   0.0%           |
