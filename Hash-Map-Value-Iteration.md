# Hash Map Value Iteration

Hash Map Value Iteration is a collection of benchmarks that measure the throughput of iterating the values of a HashMap using various techniques.

This benchmark compares the performance of iterating the values of a Hashmap using various methods:

  1. using `Hashmap#values`.
  2. using `Hashmap#entrySet` and accessing the value from each entry.
  3. using `HashMap#keySet` and accessing the value from the map.

# Benchmark Implementation

[HashMapValueIteration.java](https://github.com/brentworden/microbenchmarks/blob/main/src/main/java/com/github/brentworden/microbenchmarks/HashMapValueIteration.java)

# Running the Benchmark

    java -jar microbenchmarks.jar HashMapValueIteration

# Sample Results

## JMH Output

```
Benchmark                              Mode  Cnt     Score     Error   Units
HashMapValueIteration.iterateEntries  thrpt  200  5883.792 ± 113.216  ops/ms
HashMapValueIteration.iterateKeys     thrpt  200  3827.839 ±  53.065  ops/ms
HashMapValueIteration.iterateValues   thrpt  200  6208.678 ±  41.301  ops/ms
```

## Relative Throughput Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage increase compared to the worst performer.  _Higher numbers are better._

| Benchmark                            | Rel. Improvement |
| ------------------------------------ | ---------------: |                 
| HashMapValueIteration.iterateValues  | 62.2%            |
| HashMapValueIteration.iterateEntries | 53.7%            |
| HashMapValueIteration.iterateKeys    |  0.0%            |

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
