# Object Mapper Write Object as Bytes

Object Mapper Write Object as Bytes is a collection of benchmarks that measure the throughput of writing JSON to a byte array using an ObjectMapper.

This benchmark compares the performance of using a ObjectMapper to:

  1. serialize an object to a String and then converting the String to a byte array.
  2. serialize an object directly to a byte array.

# Benchmark Implementation

[ObjectMapperWriteObjectAsBytes.java](https://github.com/brentworden/microbenchmarks/blob/main/src/main/java/com/github/brentworden/microbenchmarks/ObjectMapperWriteObjectAsBytes.java)

# Running the Benchmark

    java -jar microbenchmarks.jar ObjectMapperWriteObjectAsBytes

# Sample Results

## JMH Output

```
Benchmark                                                  Mode  Cnt    Score    Error   Units
ObjectMapperWriteObjectAsBytes.writeBytes                 thrpt  200  469.461 ± 47.937  ops/ms
ObjectMapperWriteObjectAsBytes.writeStringConvertToBytes  thrpt  200  593.914 ± 56.297  ops/ms
```

## Relative Throughput Improvement
Benchmarks are listed in order from best performer to worst performer.  Relative improvement is based on the percentage increase compared to the worst performer.  _Higher numbers are better._

| Benchmark                | Rel. Improvement |
| ------------------------ | ---------------: |                 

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
