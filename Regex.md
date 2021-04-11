# Regex

Regex is a collection of benchmarks that measure the throughput of regular expression matching using several approaches.

This benchmark compares the performance of regular expression matching using several approaches:

  1. using `String.matches(exp)`
  1. using `Pattern.compile(string).matches()`

# Benchmark Implementation

[Regex.java](https://github.com/brentworden/microbenchmarks/blob/main/src/main/java/com/github/brentworden/microbenchmarks/Regex.java)

# Running the Benchmark

    java -jar microbenchmarks.jar Regex

# Sample Results

## JMH Output

```
Benchmark                   Mode  Cnt      Score     Error   Units
Regex.matchesUsingPattern  thrpt  200  19846.143 ± 327.685  ops/ms
Regex.matchesUsingString   thrpt  200   5634.205 ±  86.594  ops/ms
```

## Relative Throughput Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage increase compared to the worst performer.  _Higher numbers are better._

| Benchmark                 | Rel. Improvement |
| ------------------------- | ---------------: |
| Regex.matchesUsingPattern | 252.2%           |
| Regex.matchesUsingString  |   0.0%           |
