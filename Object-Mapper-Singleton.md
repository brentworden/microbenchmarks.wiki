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

| Benchmark                                   | Rel. Improvement |
| ------------------------------------------- | ---------------: |
| ObjectMapperSingleton.singletonObjectMapper | 23217%           |
| ObjectMapperSingleton.prototypeObjectMapper |     0%           |
