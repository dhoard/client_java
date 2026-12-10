# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-10T18:01:51Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1021-aws

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 338.06M | ± 2697.94K | ops/s |
| prometheusLabelValuesInc | 174.17M | ± 742.29K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 123.43M | ± 353.60K | ops/s |
| prometheusLabelValuesIncSingleThread | 82.30M | ± 1387.82K | ops/s |
| prometheusAdd | 33.99K | ± 102.14 | ops/s |
| openTelemetryBoundInc | 33.64K | ± 796.09 | ops/s |
| prometheusInc | 32.96K | ± 158.85 | ops/s |
| openTelemetryBoundAdd | 32.83K | ± 158.28 | ops/s |
| codahaleIncNoLabels | 32.77K | ± 1.67K | ops/s |
| prometheusNoLabelsInc | 32.49K | ± 964.81 | ops/s |
| openTelemetryIncNoLabels | 29.22K | ± 626.38 | ops/s |
| openTelemetryInc | 28.95K | ± 864.68 | ops/s |
| openTelemetryAdd | 24.50K | ± 906.87 | ops/s |
| simpleclientAdd | 7.61K | ± 94.76 | ops/s |
| simpleclientNoLabelsInc | 7.51K | ± 20.93 | ops/s |
| simpleclientInc | 7.51K | ± 64.20 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 8.38K | ± 76.19 | ops/s |
| simpleclient | 5.23K | ± 48.51 | ops/s |
| prometheusClassicSingleThread | 4.22K | ± 25.47 | ops/s |
| prometheusClassic | 3.63K | ± 1.17K | ops/s |
| openTelemetryClassic | 2.54K | ± 482.58 | ops/s |
| prometheusNative | 2.15K | ± 140.88 | ops/s |
| openTelemetryBoundClassic | 1.46K | ± 297.62 | ops/s |
| openTelemetryExponential | 383.77 | ± 18.22 | ops/s |
| openTelemetryBoundExponential | 375.92 | ± 32.32 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 25.75K | ± 89.29 | ops/s |
| prometheusWriteToNull | 25.71K | ± 83.08 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 455.21K | ± 4.05K | ops/s |
| prometheusWriteToByteArray | 449.29K | ± 4.89K | ops/s |
| openMetricsWriteToNull | 421.68K | ± 3.07K | ops/s |
| openMetricsWriteToByteArray | 418.10K | ± 4.43K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.029 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.038 | — | — |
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
| CounterBenchmark.prometheusNoLabelsInc | 0.116 | — | — |
| CounterBenchmark.simpleclientAdd | 0.124 | — | — |
| CounterBenchmark.simpleclientInc | 0.125 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.125 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.669 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 2.533 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.382 | — | — |
| HistogramBenchmark.openTelemetryExponential | 2.462 | — | — |
| HistogramBenchmark.prometheusClassic | 1.107 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.984 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.664 | — | — |
| HistogramBenchmark.prometheusNative | 417713.754 | — | — |
| HistogramBenchmark.simpleclient | 0.181 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.137 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.137 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18485.335 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18448.002 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      32766.661   ± 1671.746  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      24502.103    ± 906.874  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      32827.610    ± 158.278  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      33635.241    ± 796.087  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      28948.372    ± 864.684  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      29220.703    ± 626.377  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33986.750    ± 102.139  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  338058894.657 ± 2697939.439  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  123428312.955 ± 353597.875  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      32955.879    ± 158.845  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  174167900.294 ± 742294.328  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   82295299.802 ± 1387822.127  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32493.066    ± 964.811  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7613.474     ± 94.763  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7510.234     ± 64.202  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7511.298     ± 20.929  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       1463.571    ± 297.616  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        375.917     ± 32.323  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       2538.711    ± 482.584  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        383.769     ± 18.221  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3626.339   ± 1167.708  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       8382.792     ± 76.186  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4219.942     ± 25.469  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2146.151    ± 140.877  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5229.963     ± 48.515  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      25745.794     ± 89.292  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      25713.091     ± 83.084  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     418096.198   ± 4426.041  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     421679.662   ± 3068.828  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     449292.419   ± 4886.323  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     455209.746   ± 4052.217  ops/s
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
