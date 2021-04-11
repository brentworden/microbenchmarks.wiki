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

| Benchmark                                                | Rel. Improvement |
| -------------------------------------------------------- | ---------------: |
| ObjectMapperWriteObjectAsBytes.writeStringConvertToBytes | 26.51%           |
| ObjectMapperWriteObjectAsBytes.writeBytes                |  0.00%           |
