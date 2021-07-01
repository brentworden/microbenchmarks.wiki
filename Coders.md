# Coders

Coders is a collection of benchmarks that measure the throughput of encoding and decoding using various [Apache Beam](https://beam.apache.org/) `Coder` implementations.

This benchmark compares the performance of several Apache Beam `Coder` approaches:

  1. using `SerializableCoder`
  1. using `AvroCoder`
  1. using a custom `AtomicCoder`

# Benchmark Implementation

[Coders.java](https://github.com/brentworden/microbenchmarks/blob/main/src/main/java/com/github/brentworden/microbenchmarks/Coders.java)

# Running the Benchmark

    java -jar microbenchmarks.jar Coders

# Sample Results

## JMH Output

```
Benchmark                        Mode  Cnt      Score     Error   Units
Coders.avroCoder                thrpt  200   1197.705 ± 47.137  ops/ms
Coders.avroCoder:bytes          thrpt  200  20168.000                #
Coders.customCoder              thrpt  200   3515.005 ± 90.937  ops/ms
Coders.customCoder:bytes        thrpt  200  19417.000                #
Coders.serializableCoder        thrpt  200    208.449 ±  3.483  ops/ms
Coders.serializableCoder:bytes  thrpt  200  53037.000                #
```

## Relative Throughput Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage increase compared to the worst performer.  _Higher numbers are better._

| Benchmark                | Rel. Improvement |
| ------------------------ | ---------------: |
| Coders.customCoder       | 1586%            |
| Coders.avroCoder         |  475%            |
| Coders.serializableCoder |    0%            |

## Relative Encoding Size Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage decrease compared to the worst performer.  _Lower numbers are better._

| Benchmark.                     | Rel. Improvement |
| ------------------------------ | ---------------: |                 
| Coders.customCoder:bytes       | -63.39%          |
| Coders.avroCoder:bytes         | -61.97%          |
| Coders.serializableCoder:bytes |   0.00%          |
