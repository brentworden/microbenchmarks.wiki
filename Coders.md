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

    Benchmark                 Mode  Cnt      Score    Error   Units
    serializableCoder        thrpt  200    114.820 ±  1.566  ops/ms
    serializableCoder:bytes  thrpt  200  51227.000                #
    avroCoder                thrpt  200    782.516 ± 34.069  ops/ms
    avroCoder:bytes          thrpt  200  20573.000                #
    customCoder              thrpt  200   2779.222 ± 90.477  ops/ms
    customCoder:bytes        thrpt  200  19095.000                #
 
## Relative Throughput Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage increase compared to the worst performer.  _Higher numbers are better._

| Benchmark         | Rel. Improvement |
| ----------------- | ---------------: |                 
| customCoder       | 2320.5%          |
| avroCoder         |  581.5%          |
| serializableCoder |    0.0%          |
 
## Relative Encoding Size Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage decrease compared to the worst performer.  _Lower numbers are better._

| Benchmark               | Rel. Improvement |
| ----------------------- | ---------------: |                 
| customCoder:bytes       | -62.7%           |
| avroCoder:bytes         | -59.8%           |
| serializableCoder:bytes |   0.0%           |
