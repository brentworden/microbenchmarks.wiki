# Microbenchmarks

Microbenchmarks is a collection of JMH benchmarks to measure the throughput of various Java code snippets.  The
collection is compiled mostly from encountering Java code that appears to be sub-optimal. In those situations, a
collection of benchmarks are crafted that produce the same outputs but are implemented using different approaches.

# Benchmark Collections

| Collection | Description |
| :--- | :--- |
| [Coders](Coders) | Collection of benchmarks that measure the throughput of encoding and decoding using various Apache Beam Coder implementations. |
| [Hash Map Value Access](Hash-Map-Value-Access) | Collection of benchmarks that measure the throughput of accessing values from a HashMap. |
| [Hash Map Value Iteration](Hash-Map-Value-Iteration) | Collection of benchmarks that measure the throughput of iterating the values of a HashMap using various techniques. |
| [Json Validation](Json-Validation) | Collection of benchmarks that measure the throughput of validating JSON structure using Jackson. |
| [Lazy Initialize Singleton](Lazy-Initialize-Singleton) | Collection of benchmarks that measure the throughput of accessing a lazy initialized singleton that is created using several approaches. |
| [Object Mapper Singleton](Object-Mapper-Singleton) | Collection of benchmarks that measure the throughput of using a singleton ObjectMapper and a prototype ObjectMapper. |
| [Object Mapper Write Object as Bytes](Object-Mapper-Write-Object-As-Bytes) | Collection of benchmarks that measure the throughput of writing JSON to a byte array using an ObjectMapper. |
| [Regex](Regex) | Collection of benchmarks that measure the throughput of regular expression matching using several approaches. |
| [String Concatenation](String-Concatenation) | Collection of benchmarks that measure the throughput of concatenating strings using several approaches. |

# Benchmark Environment

All benchmark results are determined using the runtime environment described below.  Benchmark results might vary significantly for other runtime environments.

## Computer
```
Model Name:	            MacBook Pro
Model Identifier:	    MacBookPro15,1
Processor Name:	            6-Core Intel Core i7
Processor Speed:	    2.6 GHz
Number of Processors:	    1
Total Number of Cores:	    6
L2 Cache (per Core):	    256 KB
L3 Cache:	            12 MB
Hyper-Threading Technology: Enabled
Memory:	                    16 GB
```

## Java Runtime
```
openjdk version "11.0.7" 2020-04-14
OpenJDK Runtime Environment AdoptOpenJDK (build 11.0.7+10)
OpenJDK 64-Bit Server VM AdoptOpenJDK (build 11.0.7+10, mixed mode)
```
