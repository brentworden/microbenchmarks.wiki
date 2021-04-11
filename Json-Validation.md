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

### Valid JSON

| Benchmark                                                | Rel. Improvement |
| -------------------------------------------------------- | ---------------: |
| JsonValidation.validationUsingJsonParser_Valid           | 69.46%           |
| JsonValidation.validationUsingObjectMapperReadTree_Valid |  0.00%           |

## Invalid JSON at the beginning

| Benchmark                                                           | Rel. Improvement |
| ------------------------------------------------------------------- | ---------------: |
| JsonValidation.validationUsingObjectMapperReadTree_InvalidBeginning | 1717%            |
| JsonValidation.validationUsingJsonParser_InvalidBeginning           |    0%            |

## Invalid JSON at the ending

| Benchmark                                                        | Rel. Improvement |
| ---------------------------------------------------------------- | ---------------: |
| JsonValidation.validationUsingJsonParser_InvalidEnding           | 38.12%           |
| JsonValidation.validationUsingObjectMapperReadTree_InvalidEnding |  0.00%           |

## Invalid JSON in the middle

| Benchmark                                                        | Rel. Improvement |
| ---------------------------------------------------------------- | ---------------: |
| JsonValidation.validationUsingJsonParser_InvalidMiddle           | 44.68%           |
| JsonValidation.validationUsingObjectMapperReadTree_InvalidMiddle |  0.00%           |
