# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-19T09:05:54Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 550.22M | ± 11320.76K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.72M | ± 263.68K | ops/s |
| prometheusLabelValuesInc | 115.81M | ± 2093.49K | ops/s |
| prometheusLabelValuesIncSingleThread | 58.43M | ± 186.08K | ops/s |
| prometheusInc | 65.71K | ± 1.14K | ops/s |
| prometheusNoLabelsInc | 56.56K | ± 1.06K | ops/s |
| prometheusAdd | 51.11K | ± 920.28 | ops/s |
| codahaleIncNoLabels | 45.31K | ± 2.28K | ops/s |
| openTelemetryBoundInc | 37.37K | ± 618.63 | ops/s |
| openTelemetryBoundAdd | 31.51K | ± 815.74 | ops/s |
| openTelemetryIncNoLabels | 23.27K | ± 1.33K | ops/s |
| openTelemetryInc | 22.89K | ± 356.82 | ops/s |
| openTelemetryAdd | 19.34K | ± 417.32 | ops/s |
| simpleclientInc | 6.48K | ± 176.26 | ops/s |
| simpleclientNoLabelsInc | 6.39K | ± 183.18 | ops/s |
| simpleclientAdd | 6.36K | ± 152.06 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 11.87K | ± 281.25 | ops/s |
| prometheusClassic | 7.19K | ± 1.46K | ops/s |
| openTelemetryBoundClassic | 4.61K | ± 958.37 | ops/s |
| prometheusClassicSingleThread | 4.53K | ± 17.87 | ops/s |
| openTelemetryClassic | 4.48K | ± 1.09K | ops/s |
| simpleclient | 4.44K | ± 68.96 | ops/s |
| prometheusNative | 2.89K | ± 344.76 | ops/s |
| openTelemetryBoundExponential | 1.09K | ± 53.54 | ops/s |
| openTelemetryExponential | 1.01K | ± 65.78 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 30.67K | ± 956.03 | ops/s |
| openMetricsWriteToNull | 29.92K | ± 467.64 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 523.98K | ± 2.65K | ops/s |
| prometheusWriteToByteArray | 513.32K | ± 3.63K | ops/s |
| openMetricsWriteToNull | 506.19K | ± 11.98K | ops/s |
| openMetricsWriteToByteArray | 500.81K | ± 8.59K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.021 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.048 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.030 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.041 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.040 | — | — |
| CounterBenchmark.prometheusAdd | 0.072 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.056 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.065 | — | — |
| CounterBenchmark.simpleclientAdd | 0.147 | — | — |
| CounterBenchmark.simpleclientInc | 0.144 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.147 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.209 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.857 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.222 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.934 | — | — |
| HistogramBenchmark.prometheusClassic | 0.529 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.687 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.644 | — | — |
| HistogramBenchmark.prometheusNative | 253873.302 | — | — |
| HistogramBenchmark.simpleclient | 0.211 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.118 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.115 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18496.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18466.668 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      45305.195   ± 2277.494  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19335.059    ± 417.320  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31514.033    ± 815.741  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37365.011    ± 618.630  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      22894.817    ± 356.819  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      23273.176   ± 1332.121  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51111.408    ± 920.280  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  550224330.185 ± 11320763.162  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334720799.126 ± 263678.338  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      65706.252   ± 1139.448  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  115812366.627 ± 2093491.398  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   58433675.304 ± 186078.056  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56560.232   ± 1055.412  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6363.931    ± 152.064  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6478.673    ± 176.261  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6394.837    ± 183.181  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       4605.860    ± 958.368  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1094.159     ± 53.545  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4475.134   ± 1085.339  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15       1008.803     ± 65.784  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7192.310   ± 1458.836  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      11867.321    ± 281.246  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4530.070     ± 17.870  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2885.273    ± 344.756  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4438.529     ± 68.958  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      29917.298    ± 467.643  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30672.006    ± 956.030  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     500805.253   ± 8588.580  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     506185.877  ± 11978.253  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     513319.394   ± 3633.059  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     523977.065   ± 2649.340  ops/s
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
