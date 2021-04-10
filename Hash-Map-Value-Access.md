# Hash Map Value Access

Hash Map Value Access is a collection of benchmarks that measure the throughput of accessing values from a HashMap.

This benchmark compares the performance of `HashMap` value access using two approaches:

  1. map.containsKey(key) with a conditional map.get(key)
  1. map.get(key) with a conditional null value check.

# Benchmark Implementation

[HashMapAccess.java](https://github.com/brentworden/microbenchmarks/blob/main/src/main/java/com/github/brentworden/microbenchmarks/HashMapAccess.java)

# Running the Benchmark

    java -jar microbenchmarks.jar HashMapAccess

# Sample Results

## JMH Output

```
Benchmark                       Mode  Cnt      Score      Error   Units
HashMapAccess.containsAndGet   thrpt  200  81827.845 ± 1041.885  ops/ms
HashMapAccess.getAndNullCheck  thrpt  200  88250.427 ±  823.571  ops/ms
```

## Relative Throughput Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage increase compared to the worst performer.  _Higher numbers are better._

| Benchmark                | Rel. Improvement |
| ------------------------ | ---------------: |
| HashMapAccess.getAndNullCheck | 7.849%      |
| HashMapAccess.containsAndGet  | 0.000%      |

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
