# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-31T10:40:36Z
- **Commit:** [`afb3852`](https://github.com/dhoard/client_java/commit/afb3852b8cc784fd25f6c20f43fc64c6745c4881)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 735.87M | ± 1121.96K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 223.56M | ± 849.64K | ops/s |
| prometheusLabelValuesInc | 209.21M | ± 3376.53K | ops/s |
| prometheusLabelValuesIncSingleThread | 98.68M | ± 481.39K | ops/s |
| prometheusInc | 69.79K | ± 231.16 | ops/s |
| prometheusNoLabelsInc | 68.38K | ± 403.48 | ops/s |
| codahaleIncNoLabels | 65.35K | ± 3.62K | ops/s |
| prometheusAdd | 59.67K | ± 2.08K | ops/s |
| openTelemetryBoundInc | 55.40K | ± 169.23 | ops/s |
| openTelemetryBoundAdd | 49.08K | ± 293.21 | ops/s |
| openTelemetryIncNoLabels | 35.75K | ± 786.42 | ops/s |
| openTelemetryInc | 35.06K | ± 911.32 | ops/s |
| openTelemetryAdd | 31.02K | ± 589.97 | ops/s |
| simpleclientNoLabelsInc | 11.26K | ± 73.19 | ops/s |
| simpleclientInc | 11.17K | ± 220.82 | ops/s |
| simpleclientAdd | 10.46K | ± 373.43 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 15.58K | ± 45.49 | ops/s |
| prometheusClassic | 10.61K | ± 64.91 | ops/s |
| simpleclient | 7.02K | ± 220.27 | ops/s |
| openTelemetryClassic | 6.65K | ± 2.06K | ops/s |
| prometheusNative | 4.79K | ± 446.74 | ops/s |
| prometheusClassicSingleThread | 4.54K | ± 20.19 | ops/s |
| openTelemetryBoundClassic | 4.48K | ± 357.51 | ops/s |
| openTelemetryBoundExponential | 1.12K | ± 14.48 | ops/s |
| openTelemetryExponential | 1.08K | ± 21.80 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 36.52K | ± 384.66 | ops/s |
| openMetricsWriteToNull | 36.10K | ± 681.82 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToByteArray | 829.46K | ± 20.60K | ops/s |
| openMetricsWriteToNull | 782.30K | ± 62.18K | ops/s |
| prometheusWriteToNull | 770.41K | ± 102.70K | ops/s |
| openMetricsWriteToByteArray | 721.51K | ± 18.53K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.014 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.030 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.019 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.017 | — | — |
| CounterBenchmark.openTelemetryInc | 0.027 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.026 | — | — |
| CounterBenchmark.prometheusAdd | 0.062 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.053 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.054 | — | — |
| CounterBenchmark.simpleclientAdd | 0.090 | — | — |
| CounterBenchmark.simpleclientInc | 0.085 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.084 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.213 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.839 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.152 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.877 | — | — |
| HistogramBenchmark.prometheusClassic | 0.348 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.529 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.609 | — | — |
| HistogramBenchmark.prometheusNative | 335792.820 | — | — |
| HistogramBenchmark.simpleclient | 0.134 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.098 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.097 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18496.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18485.334 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      65352.620   ± 3616.032  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      31021.163    ± 589.972  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      49080.751    ± 293.206  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      55395.521    ± 169.229  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      35059.010    ± 911.322  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      35748.914    ± 786.416  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      59668.751   ± 2078.856  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  735869024.418 ± 1121956.279  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  223561822.617 ± 849638.875  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      69789.145    ± 231.165  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  209206125.415 ± 3376525.794  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   98684692.018 ± 481386.357  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      68376.932    ± 403.481  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15      10460.546    ± 373.426  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      11173.394    ± 220.821  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      11259.968     ± 73.188  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       4478.101    ± 357.506  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1122.728     ± 14.476  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       6649.135   ± 2060.980  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15       1081.484     ± 21.801  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15      10612.903     ± 64.907  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      15576.093     ± 45.488  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4535.167     ± 20.194  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       4792.191    ± 446.738  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       7019.810    ± 220.267  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      36098.053    ± 681.824  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      36522.866    ± 384.658  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     721508.330  ± 18526.683  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     782295.208  ± 62181.985  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     829461.684  ± 20599.265  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     770410.442 ± 102700.577  ops/s
```

## Notes

- **Score** = the JMH primary metric; throughput is higher-is-better and latency is lower-is-better.
- **Error** = 99.9% confidence interval
- Scores for different benchmark methods are not ranked against one another; they may measure different workloads.

## Benchmark Descriptions

| Benchmark | Description |
|:----------|:------------|
| **CounterBenchmark** | Counter updates and label-value lookup (selected methods only) |
| **HistogramBenchmark** | Histogram observation performance (classic vs native/exponential) |
| **TextFormatUtilBenchmark** | Metric exposition format writing speed |
