# Microbenchmarks

## Overview

Microbenchmarks is a collection of JMH benchmarks to measure the throughput of various Java code snippets.  The
collection is compiled mostly from encountering Java code that appears to be sub-optimal. In those situations, a
collection of benchmarks are crafted that produce the same outputs but are implemented using different approaches. 

## Benchmark Collections

| Collection | Description |
| :--- | :--- |
| [Coders](coders.md) | Collection of benchmarks that measure the throughput of encoding and decoding using various Apache Beam Coder implementations. |
| [Hash Map Value Access](hashmapaccess.md) | Collection of benchmarks that measure the throughput of accessing values from a HashMap. |
| [Hash Map Value Iteration](hashmapvalueiteration.md) | Collection of benchmarks that measure the throughput of iterating the values of a HashMap using various techniques. |
| [Json Validation](jsonvalidation.md) | Collection of benchmarks that measure the throughput of validating JSON structure using Jackson. |
| [Object Mapper Singleton](objectmappersingleton.md) | Collection of benchmarks that measure the throughput of using a singleton ObjectMapper and a prototype ObjectMapper. |
| [Object Mapper Write String vs. Bytes](objectmapperwrite.md) | Collection of benchmarks that measure the throughput of writing JSON to a byte array using an ObjectMapper. |
| [Regex](regex.md) | Collection of benchmarks that measure the throughput of regular expression matching using several approaches. |
| [String Concatenation](stringconcatenation.md) | Collection of benchmarks that measure the throughput of concatenating strings using several approaches. |
