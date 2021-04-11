# String Concatenation

String Concatenation is a collection of benchmarks that measure the throughput of concatenating strings using several approaches.

This benchmark compares the performance of concatenating strings using several approaches:

  1. using `+` operator
  1. using a `StringBuilder` with default initial capacity
  1. using a `StringBuilder` with an exact initial capacity
  1. using a `StringBuilder` with a larger than needed initial capacity
  1. using a `StringBuilder` with a smaller than needed initial capacity

# Benchmark Implementation

[StringConcatenation.java](https://github.com/brentworden/microbenchmarks/blob/main/src/main/java/com/github/brentworden/microbenchmarks/StringConcatenation.java)

# Running the Benchmark

    java -jar microbenchmarks.jar StringConcatenation

# Sample Results

## JMH Output

```
Benchmark                                                                     Mode  Cnt      Score     Error   Units
StringConcatenation.concatenationUsingAddition                               thrpt  200  15337.434 ± 116.103  ops/ms
StringConcatenation.concatenationUsingStringBuilder                          thrpt  200  14945.796 ± 272.852  ops/ms
StringConcatenation.concatenationUsingStringBuilderWithExactInitialCapacity  thrpt  200  23816.678 ± 159.994  ops/ms
StringConcatenation.concatenationUsingStringBuilderWithLargeInitialCapacity  thrpt  200  24129.512 ± 327.488  ops/ms
StringConcatenation.concatenationUsingStringBuilderWithSmallInitialCapacity  thrpt  200  18219.978 ± 186.871  ops/ms
```

## Relative Throughput Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage increase compared to the worst performer.  _Higher numbers are better._

| Benchmark                                                                   | Rel. Improvement |
| --------------------------------------------------------------------------- | ---------------: |
| StringConcatenation.concatenationUsingStringBuilderWithLargeInitialCapacity | 61.45%           |
| StringConcatenation.concatenationUsingStringBuilderWithExactInitialCapacity | 59.35%           |
| StringConcatenation.concatenationUsingStringBuilderWithSmallInitialCapacity | 21.91%           |
| StringConcatenation.concatenationUsingAddition                              |  2.62%           |
| StringConcatenation.concatenationUsingStringBuilder                         |  0.00%           |
