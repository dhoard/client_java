# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-28T11:30:19Z
- **Commit:** [`3ea508f`](https://github.com/dhoard/client_java/commit/3ea508f61ddaa1f8b43266e3bf378d7f60e14f25)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 553.21M | ± 11506.79K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.88M | ± 295.04K | ops/s |
| prometheusLabelValuesInc | 114.71M | ± 1517.37K | ops/s |
| prometheusLabelValuesIncSingleThread | 59.01M | ± 512.41K | ops/s |
| prometheusInc | 65.37K | ± 2.04K | ops/s |
| prometheusNoLabelsInc | 56.52K | ± 973.87 | ops/s |
| prometheusAdd | 51.01K | ± 844.23 | ops/s |
| codahaleIncNoLabels | 48.13K | ± 853.32 | ops/s |
| openTelemetryBoundInc | 37.68K | ± 680.39 | ops/s |
| openTelemetryBoundAdd | 31.55K | ± 677.58 | ops/s |
| openTelemetryIncNoLabels | 22.56K | ± 1.22K | ops/s |
| openTelemetryInc | 21.74K | ± 1.97K | ops/s |
| openTelemetryAdd | 19.48K | ± 297.50 | ops/s |
| simpleclientInc | 6.61K | ± 91.97 | ops/s |
| simpleclientAdd | 6.39K | ± 130.18 | ops/s |
| simpleclientNoLabelsInc | 6.34K | ± 107.62 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 11.97K | ± 189.07 | ops/s |
| prometheusClassic | 5.21K | ± 1.84K | ops/s |
| openTelemetryClassic | 5.07K | ± 640.05 | ops/s |
| prometheusClassicSingleThread | 4.53K | ± 22.22 | ops/s |
| simpleclient | 4.47K | ± 86.78 | ops/s |
| openTelemetryBoundClassic | 2.58K | ± 292.30 | ops/s |
| prometheusNative | 2.54K | ± 80.61 | ops/s |
| openTelemetryBoundExponential | 1.11K | ± 33.30 | ops/s |
| openTelemetryExponential | 994.24 | ± 36.66 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 31.02K | ± 385.13 | ops/s |
| prometheusWriteToNull | 30.86K | ± 799.42 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 513.26K | ± 3.57K | ops/s |
| prometheusWriteToByteArray | 506.88K | ± 5.23K | ops/s |
| openMetricsWriteToNull | 500.01K | ± 10.08K | ops/s |
| openMetricsWriteToByteArray | 495.17K | ± 6.48K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.019 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.048 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.030 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.043 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.042 | — | — |
| CounterBenchmark.prometheusAdd | 0.072 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.056 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.065 | — | — |
| CounterBenchmark.simpleclientAdd | 0.146 | — | — |
| CounterBenchmark.simpleclientInc | 0.141 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.147 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.370 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.850 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.190 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.945 | — | — |
| HistogramBenchmark.prometheusClassic | 0.775 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.688 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.644 | — | — |
| HistogramBenchmark.prometheusNative | 335793.467 | — | — |
| HistogramBenchmark.simpleclient | 0.211 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.114 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.114 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18485.335 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18504.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      48128.649    ± 853.325  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19478.866    ± 297.498  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31547.101    ± 677.575  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37683.314    ± 680.388  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      21744.810   ± 1972.979  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      22561.199   ± 1224.327  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51005.930    ± 844.232  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  553213996.498 ± 11506787.286  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334884204.352 ± 295036.106  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      65370.603   ± 2043.048  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  114713965.913 ± 1517370.079  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   59014060.881 ± 512414.799  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56523.971    ± 973.871  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6385.811    ± 130.184  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6607.437     ± 91.974  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6337.508    ± 107.623  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2578.988    ± 292.300  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1106.211     ± 33.304  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       5074.503    ± 640.046  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        994.245     ± 36.665  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5211.756   ± 1844.866  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      11973.054    ± 189.067  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4528.348     ± 22.224  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2544.908     ± 80.615  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4470.051     ± 86.781  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      31017.406    ± 385.132  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30855.084    ± 799.423  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     495170.671   ± 6476.081  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     500007.958  ± 10084.225  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     506879.194   ± 5231.449  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     513257.842   ± 3572.539  ops/s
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
