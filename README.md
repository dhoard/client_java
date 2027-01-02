# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2027-01-02T10:36:07Z
- **Commit:** [`afb3852`](https://github.com/dhoard/client_java/commit/afb3852b8cc784fd25f6c20f43fc64c6745c4881)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1021-aws

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 335.21M | ± 5252.53K | ops/s |
| prometheusLabelValuesInc | 174.60M | ± 1436.42K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 123.64M | ± 213.31K | ops/s |
| prometheusLabelValuesIncSingleThread | 83.08M | ± 264.94K | ops/s |
| prometheusNoLabelsInc | 34.25K | ± 388.91 | ops/s |
| prometheusAdd | 34.21K | ± 400.75 | ops/s |
| openTelemetryBoundInc | 33.04K | ± 341.79 | ops/s |
| openTelemetryBoundAdd | 32.90K | ± 110.22 | ops/s |
| prometheusInc | 32.88K | ± 106.12 | ops/s |
| codahaleIncNoLabels | 32.76K | ± 131.66 | ops/s |
| openTelemetryIncNoLabels | 28.97K | ± 171.72 | ops/s |
| openTelemetryInc | 28.94K | ± 242.18 | ops/s |
| openTelemetryAdd | 24.36K | ± 175.31 | ops/s |
| simpleclientInc | 7.57K | ± 14.08 | ops/s |
| simpleclientNoLabelsInc | 7.53K | ± 63.27 | ops/s |
| simpleclientAdd | 7.53K | ± 72.42 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 8.86K | ± 4.33 | ops/s |
| simpleclient | 5.25K | ± 32.19 | ops/s |
| prometheusClassicSingleThread | 4.30K | ± 6.07 | ops/s |
| openTelemetryClassic | 4.06K | ± 2.79K | ops/s |
| prometheusClassic | 3.82K | ± 1.87K | ops/s |
| openTelemetryBoundClassic | 2.97K | ± 1.17K | ops/s |
| prometheusNative | 2.04K | ± 230.62 | ops/s |
| openTelemetryBoundExponential | 392.15 | ± 42.61 | ops/s |
| openTelemetryExponential | 384.20 | ± 17.73 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 25.73K | ± 75.41 | ops/s |
| openMetricsWriteToNull | 25.71K | ± 69.69 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 455.96K | ± 2.72K | ops/s |
| prometheusWriteToByteArray | 450.36K | ± 1.98K | ops/s |
| openMetricsWriteToNull | 417.80K | ± 2.06K | ops/s |
| openMetricsWriteToByteArray | 413.43K | ± 865.72 | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.029 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.039 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.029 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.028 | — | — |
| CounterBenchmark.openTelemetryInc | 0.032 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.032 | — | — |
| CounterBenchmark.prometheusAdd | 0.110 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.115 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.110 | — | — |
| CounterBenchmark.simpleclientAdd | 0.125 | — | — |
| CounterBenchmark.simpleclientInc | 0.124 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.125 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.365 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 2.425 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.312 | — | — |
| HistogramBenchmark.openTelemetryExponential | 2.471 | — | — |
| HistogramBenchmark.prometheusClassic | 1.230 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.920 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.637 | — | — |
| HistogramBenchmark.prometheusNative | 417713.877 | — | — |
| HistogramBenchmark.simpleclient | 0.180 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.137 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.137 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18429.335 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18448.002 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      32762.244    ± 131.659  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      24362.642    ± 175.315  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      32901.091    ± 110.219  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      33035.614    ± 341.788  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      28936.429    ± 242.185  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      28965.498    ± 171.721  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34211.092    ± 400.750  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  335214682.956 ± 5252530.783  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  123635181.169 ± 213309.042  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      32876.417    ± 106.117  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  174596769.680 ± 1436417.900  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   83078813.869 ± 264943.204  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      34251.175    ± 388.905  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7526.263     ± 72.416  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7569.695     ± 14.083  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7533.728     ± 63.269  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2969.194   ± 1166.006  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        392.148     ± 42.606  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4060.736   ± 2788.871  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        384.197     ± 17.733  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3820.922   ± 1869.199  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       8864.445      ± 4.332  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4295.229      ± 6.068  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2039.628    ± 230.618  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5254.556     ± 32.195  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      25706.794     ± 69.692  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      25732.880     ± 75.411  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     413429.704    ± 865.717  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     417797.134   ± 2061.380  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     450357.635   ± 1979.903  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     455963.585   ± 2723.121  ops/s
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
