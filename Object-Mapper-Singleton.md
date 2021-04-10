# Object Mapper Singleton

Object Mapper Singleton is a collection of benchmarks that measure the throughput of using a singleton ObjectMapper and a prototype ObjectMapper.

# Benchmark Implementation

[ObjectMapperSingleton.java](https://github.com/brentworden/microbenchmarks/blob/main/src/main/java/com/github/brentworden/microbenchmarks/ObjectMapperSingleton.java)

# Running the Benchmark

    java -jar microbenchmarks.jar ObjectMapperSingleton

# Sample Results

## JMH Output

```
Benchmark                                     Mode  Cnt       Score      Error   Units
ObjectMapperSingleton.prototypeObjectMapper  thrpt  200    1821.418 ±   37.379  ops/ms
ObjectMapperSingleton.singletonObjectMapper  thrpt  200  424695.350 ± 4460.157  ops/ms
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
