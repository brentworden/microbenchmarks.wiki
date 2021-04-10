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
Coders.avroCoder                thrpt  200   1190.121 ±  44.961  ops/ms
Coders.avroCoder:bytes          thrpt  200  21920.000                 #
Coders.customCoder              thrpt  200   6122.284 ± 131.688  ops/ms
Coders.customCoder:bytes        thrpt  200  19907.000                 #
Coders.serializableCoder        thrpt  200    200.262 ±   2.040  ops/ms
Coders.serializableCoder:bytes  thrpt  200  52778.000                 #
```

## Relative Throughput Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage increase compared to the worst performer.  _Higher numbers are better._

| Benchmark                | Rel. Improvement |
| ------------------------ | ---------------: |                 
| Coders.customCoder       | 2957%            |
| Coders.avroCoder         |  494%            |
| Coders.serializableCoder |    0%            |

## Relative Encoding Size Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage decrease compared to the worst performer.  _Lower numbers are better._

| Benchmark.                     | Rel. Improvement |
| ------------------------------ | ---------------: |                 
| Coders.customCoder:bytes       | -62.28%          |
| Coders.avroCoder:bytes         | -58.47%          |
| Coders.serializableCoder:bytes |   0.00%          |

## Environment

### Computer

```
Model Name:	MacBook Pro
Model Identifier:	MacBookPro15,1
Processor Name:	6-Core Intel Core i7
Processor Speed:	2.6 GHz
Number of Processors:	1
Total Number of Cores:	6
L2 Cache (per Core):	256 KB
L3 Cache:	12 MB
Hyper-Threading Technology:	Enabled
Memory:	16 GB
```

### Java Runtime
```
openjdk version "11.0.7" 2020-04-14
OpenJDK Runtime Environment AdoptOpenJDK (build 11.0.7+10)
OpenJDK 64-Bit Server VM AdoptOpenJDK (build 11.0.7+10, mixed mode)
```
