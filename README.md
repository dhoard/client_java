# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-26T09:52:53Z
- **Commit:** [`1431ebb`](https://github.com/dhoard/client_java/commit/1431ebb64aa19e868efa76eba60925f9d392d81a)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1021-aws

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 341.75M | ± 1371.97K | ops/s |
| prometheusLabelValuesInc | 173.29M | ± 1417.41K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 124.18M | ± 52.82K | ops/s |
| prometheusLabelValuesIncSingleThread | 83.13M | ± 149.34K | ops/s |
| prometheusNoLabelsInc | 34.07K | ± 645.89 | ops/s |
| prometheusAdd | 33.71K | ± 1.11K | ops/s |
| codahaleIncNoLabels | 33.69K | ± 1.42K | ops/s |
| openTelemetryBoundInc | 33.29K | ± 315.28 | ops/s |
| prometheusInc | 33.20K | ± 180.92 | ops/s |
| openTelemetryBoundAdd | 32.74K | ± 264.19 | ops/s |
| openTelemetryInc | 29.09K | ± 88.50 | ops/s |
| openTelemetryIncNoLabels | 28.50K | ± 358.24 | ops/s |
| openTelemetryAdd | 24.41K | ± 180.41 | ops/s |
| simpleclientAdd | 7.66K | ± 64.77 | ops/s |
| simpleclientInc | 7.62K | ± 17.11 | ops/s |
| simpleclientNoLabelsInc | 7.55K | ± 27.07 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 8.46K | ± 13.89 | ops/s |
| simpleclient | 5.26K | ± 17.36 | ops/s |
| prometheusClassic | 4.64K | ± 1.47K | ops/s |
| prometheusClassicSingleThread | 4.24K | ± 19.17 | ops/s |
| openTelemetryClassic | 3.07K | ± 704.28 | ops/s |
| openTelemetryBoundClassic | 2.64K | ± 663.90 | ops/s |
| prometheusNative | 1.93K | ± 221.83 | ops/s |
| openTelemetryBoundExponential | 393.01 | ± 11.88 | ops/s |
| openTelemetryExponential | 357.01 | ± 34.16 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 25.79K | ± 33.29 | ops/s |
| openMetricsWriteToNull | 25.70K | ± 31.42 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 452.11K | ± 5.07K | ops/s |
| prometheusWriteToByteArray | 443.06K | ± 2.33K | ops/s |
| openMetricsWriteToNull | 411.16K | ± 2.27K | ops/s |
| openMetricsWriteToByteArray | 408.40K | ± 1.96K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.028 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.038 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.029 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.028 | — | — |
| CounterBenchmark.openTelemetryInc | 0.032 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.033 | — | — |
| CounterBenchmark.prometheusAdd | 0.113 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.114 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.110 | — | — |
| CounterBenchmark.simpleclientAdd | 0.122 | — | — |
| CounterBenchmark.simpleclientInc | 0.123 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.125 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.384 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 2.394 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.328 | — | — |
| HistogramBenchmark.openTelemetryExponential | 2.656 | — | — |
| HistogramBenchmark.prometheusClassic | 0.890 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.971 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.655 | — | — |
| HistogramBenchmark.prometheusNative | 335793.979 | — | — |
| HistogramBenchmark.simpleclient | 0.180 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.137 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.137 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18458.668 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18458.668 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      33691.633   ± 1416.452  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      24412.828    ± 180.412  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      32735.865    ± 264.195  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      33290.847    ± 315.282  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      29091.767     ± 88.496  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      28496.147    ± 358.239  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33714.923   ± 1110.616  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  341750978.757 ± 1371968.428  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  124175233.274  ± 52823.324  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33195.992    ± 180.924  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  173290406.143 ± 1417408.706  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   83129836.213 ± 149336.818  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      34066.404    ± 645.893  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7657.756     ± 64.771  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7618.574     ± 17.106  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7545.146     ± 27.068  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2637.545    ± 663.899  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        393.008     ± 11.880  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       3069.506    ± 704.281  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        357.005     ± 34.157  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       4642.553   ± 1468.268  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       8457.268     ± 13.885  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4235.437     ± 19.172  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1932.194    ± 221.835  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5259.028     ± 17.362  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      25701.302     ± 31.422  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      25794.563     ± 33.290  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     408400.211   ± 1964.661  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     411160.037   ± 2272.126  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     443060.178   ± 2326.231  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     452107.976   ± 5067.225  ops/s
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
