# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-25T10:13:18Z
- **Commit:** [`1431ebb`](https://github.com/dhoard/client_java/commit/1431ebb64aa19e868efa76eba60925f9d392d81a)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 717.80M | ± 14809.62K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 216.96M | ± 2894.62K | ops/s |
| prometheusLabelValuesInc | 201.28M | ± 2389.97K | ops/s |
| prometheusLabelValuesIncSingleThread | 94.97M | ± 504.34K | ops/s |
| prometheusInc | 67.89K | ± 1.29K | ops/s |
| prometheusNoLabelsInc | 64.74K | ± 920.31 | ops/s |
| prometheusAdd | 57.27K | ± 2.23K | ops/s |
| openTelemetryBoundInc | 52.84K | ± 786.30 | ops/s |
| codahaleIncNoLabels | 52.40K | ± 12.43K | ops/s |
| openTelemetryBoundAdd | 47.26K | ± 505.37 | ops/s |
| openTelemetryIncNoLabels | 35.21K | ± 1.10K | ops/s |
| openTelemetryInc | 33.89K | ± 322.34 | ops/s |
| openTelemetryAdd | 30.07K | ± 431.02 | ops/s |
| simpleclientNoLabelsInc | 10.56K | ± 168.37 | ops/s |
| simpleclientInc | 10.55K | ± 193.37 | ops/s |
| simpleclientAdd | 10.20K | ± 214.85 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 15.09K | ± 191.97 | ops/s |
| prometheusClassic | 8.52K | ± 2.26K | ops/s |
| openTelemetryClassic | 7.40K | ± 1.87K | ops/s |
| simpleclient | 6.72K | ± 61.74 | ops/s |
| openTelemetryBoundClassic | 5.93K | ± 2.24K | ops/s |
| prometheusNative | 4.70K | ± 231.89 | ops/s |
| prometheusClassicSingleThread | 4.42K | ± 48.50 | ops/s |
| openTelemetryExponential | 1.12K | ± 64.13 | ops/s |
| openTelemetryBoundExponential | 1.11K | ± 69.76 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 35.61K | ± 796.97 | ops/s |
| prometheusWriteToNull | 35.17K | ± 591.03 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToByteArray | 854.73K | ± 22.96K | ops/s |
| prometheusWriteToNull | 783.15K | ± 40.91K | ops/s |
| openMetricsWriteToNull | 739.33K | ± 53.21K | ops/s |
| openMetricsWriteToByteArray | 729.35K | ± 16.67K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.019 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.031 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.020 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.018 | — | — |
| CounterBenchmark.openTelemetryInc | 0.028 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.027 | — | — |
| CounterBenchmark.prometheusAdd | 0.065 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.054 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.057 | — | — |
| CounterBenchmark.simpleclientAdd | 0.093 | — | — |
| CounterBenchmark.simpleclientInc | 0.089 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.089 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.178 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.856 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.135 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.843 | — | — |
| HistogramBenchmark.prometheusClassic | 0.465 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.536 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.634 | — | — |
| HistogramBenchmark.prometheusNative | 417712.822 | — | — |
| HistogramBenchmark.simpleclient | 0.140 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.099 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.100 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18466.667 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18504.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      52403.750  ± 12430.047  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      30072.900    ± 431.018  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      47263.343    ± 505.375  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      52840.923    ± 786.301  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      33888.386    ± 322.339  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      35214.364   ± 1098.106  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      57269.123   ± 2233.436  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  717795338.647 ± 14809619.528  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  216964015.449 ± 2894619.561  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      67891.609   ± 1293.583  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  201277134.365 ± 2389974.266  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   94974341.323 ± 504336.214  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      64744.767    ± 920.306  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15      10203.231    ± 214.846  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      10552.946    ± 193.370  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      10563.014    ± 168.367  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       5931.611   ± 2244.160  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1113.528     ± 69.758  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       7396.990   ± 1867.481  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15       1124.453     ± 64.127  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       8521.265   ± 2257.674  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      15085.230    ± 191.972  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4424.476     ± 48.497  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       4700.051    ± 231.885  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       6719.241     ± 61.741  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      35607.950    ± 796.967  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      35172.895    ± 591.032  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     729348.285  ± 16671.866  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     739331.678  ± 53207.381  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     854730.883  ± 22963.818  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     783152.376  ± 40907.431  ops/s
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
