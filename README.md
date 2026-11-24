# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-24T13:41:26Z
- **Commit:** [`3ea508f`](https://github.com/dhoard/client_java/commit/3ea508f61ddaa1f8b43266e3bf378d7f60e14f25)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1016-aws

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 336.90M | ± 3147.55K | ops/s |
| prometheusLabelValuesInc | 172.99M | ± 703.70K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 123.44M | ± 271.31K | ops/s |
| prometheusLabelValuesIncSingleThread | 83.27M | ± 527.19K | ops/s |
| codahaleIncNoLabels | 35.65K | ± 511.10 | ops/s |
| prometheusAdd | 33.98K | ± 209.04 | ops/s |
| openTelemetryBoundInc | 33.79K | ± 472.62 | ops/s |
| prometheusNoLabelsInc | 33.40K | ± 1.10K | ops/s |
| prometheusInc | 33.11K | ± 291.77 | ops/s |
| openTelemetryBoundAdd | 32.62K | ± 839.02 | ops/s |
| openTelemetryIncNoLabels | 29.35K | ± 263.74 | ops/s |
| openTelemetryInc | 28.83K | ± 546.06 | ops/s |
| openTelemetryAdd | 25.36K | ± 142.35 | ops/s |
| simpleclientInc | 7.56K | ± 69.00 | ops/s |
| simpleclientNoLabelsInc | 7.55K | ± 35.70 | ops/s |
| simpleclientAdd | 7.51K | ± 40.42 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 8.50K | ± 47.26 | ops/s |
| simpleclient | 5.24K | ± 41.32 | ops/s |
| prometheusClassicSingleThread | 4.23K | ± 11.16 | ops/s |
| prometheusClassic | 3.82K | ± 462.95 | ops/s |
| openTelemetryClassic | 2.90K | ± 670.68 | ops/s |
| openTelemetryBoundClassic | 2.27K | ± 1.92K | ops/s |
| prometheusNative | 1.88K | ± 202.38 | ops/s |
| openTelemetryBoundExponential | 404.51 | ± 44.04 | ops/s |
| openTelemetryExponential | 373.12 | ± 25.18 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 25.84K | ± 46.35 | ops/s |
| openMetricsWriteToNull | 25.79K | ± 115.82 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 446.05K | ± 3.88K | ops/s |
| prometheusWriteToByteArray | 443.30K | ± 4.98K | ops/s |
| openMetricsWriteToNull | 425.72K | ± 8.98K | ops/s |
| openMetricsWriteToByteArray | 417.50K | ± 6.81K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.026 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.037 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.029 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.028 | — | — |
| CounterBenchmark.openTelemetryInc | 0.033 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.032 | — | — |
| CounterBenchmark.prometheusAdd | 0.112 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.115 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.112 | — | — |
| CounterBenchmark.simpleclientAdd | 0.125 | — | — |
| CounterBenchmark.simpleclientInc | 0.125 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.124 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.536 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 2.357 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.337 | — | — |
| HistogramBenchmark.openTelemetryExponential | 2.555 | — | — |
| HistogramBenchmark.prometheusClassic | 0.985 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.967 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.654 | — | — |
| HistogramBenchmark.prometheusNative | 417713.992 | — | — |
| HistogramBenchmark.simpleclient | 0.181 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.137 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.136 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18477.335 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18466.668 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      35652.390    ± 511.101  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      25358.357    ± 142.345  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      32622.456    ± 839.023  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      33785.299    ± 472.617  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      28825.849    ± 546.059  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      29353.723    ± 263.745  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33979.213    ± 209.040  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  336902492.337 ± 3147550.423  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  123437447.154 ± 271308.156  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33108.403    ± 291.768  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  172990665.380 ± 703703.594  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   83266709.439 ± 527191.888  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      33397.466   ± 1104.567  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7513.448     ± 40.419  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7564.432     ± 68.997  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7550.534     ± 35.702  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2271.016   ± 1916.485  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        404.513     ± 44.038  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       2904.835    ± 670.677  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        373.115     ± 25.177  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3816.346    ± 462.953  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       8495.129     ± 47.258  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4230.107     ± 11.162  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1876.027    ± 202.378  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5242.805     ± 41.321  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      25787.437    ± 115.816  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      25835.230     ± 46.347  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     417498.458   ± 6811.126  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     425720.989   ± 8977.343  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     443300.923   ± 4979.214  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     446049.064   ± 3881.927  ops/s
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
