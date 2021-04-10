# Json Validation

Json Validation is a collection of benchmarks that measure the throughput of validating JSON structure using [Jackson](https://github.com/FasterXML).

This benchmark compares the performance of validating JSON structure using Jackson:

  1. using `ObjectMapper`
  1. using `JsonParser`

# Benchmark Implementation

[JsonValidation.java](https://github.com/brentworden/microbenchmarks/blob/main/src/main/java/com/github/brentworden/microbenchmarks/JsonValidation.java)

# Running the Benchmark

    java -jar microbenchmarks.jar JsonValidation

# Sample Results

## JMH Output

```
Benchmark                                                             Mode  Cnt     Score     Error   Units
JsonValidation.validationUsingJsonParser_InvalidBeginning            thrpt  200   387.858 ±   3.698  ops/ms
JsonValidation.validationUsingJsonParser_InvalidEnding               thrpt  200   186.465 ±   7.426  ops/ms
JsonValidation.validationUsingJsonParser_InvalidMiddle               thrpt  200   218.676 ±   9.069  ops/ms
JsonValidation.validationUsingJsonParser_Valid                       thrpt  200   641.663 ±  71.000  ops/ms
JsonValidation.validationUsingObjectMapperReadTree_InvalidBeginning  thrpt  200  7046.947 ± 226.101  ops/ms
JsonValidation.validationUsingObjectMapperReadTree_InvalidEnding     thrpt  200   135.004 ±   6.245  ops/ms
JsonValidation.validationUsingObjectMapperReadTree_InvalidMiddle     thrpt  200   151.141 ±   7.485  ops/ms
JsonValidation.validationUsingObjectMapperReadTree_Valid             thrpt  200   378.662 ±  44.031  ops/ms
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
