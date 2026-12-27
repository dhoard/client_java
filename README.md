# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-27T09:53:11Z
- **Commit:** [`1431ebb`](https://github.com/dhoard/client_java/commit/1431ebb64aa19e868efa76eba60925f9d392d81a)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1021-aws

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 339.55M | ± 4507.04K | ops/s |
| prometheusLabelValuesInc | 172.89M | ± 1028.92K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 123.89M | ± 219.39K | ops/s |
| prometheusLabelValuesIncSingleThread | 83.47M | ± 229.64K | ops/s |
| prometheusAdd | 34.16K | ± 468.49 | ops/s |
| codahaleIncNoLabels | 33.91K | ± 2.13K | ops/s |
| openTelemetryBoundInc | 33.66K | ± 643.39 | ops/s |
| prometheusInc | 32.93K | ± 106.24 | ops/s |
| openTelemetryBoundAdd | 32.83K | ± 129.25 | ops/s |
| prometheusNoLabelsInc | 32.41K | ± 967.75 | ops/s |
| openTelemetryInc | 29.01K | ± 380.51 | ops/s |
| openTelemetryIncNoLabels | 28.98K | ± 595.65 | ops/s |
| openTelemetryAdd | 24.27K | ± 334.22 | ops/s |
| simpleclientInc | 7.59K | ± 38.89 | ops/s |
| simpleclientNoLabelsInc | 7.55K | ± 19.70 | ops/s |
| simpleclientAdd | 7.52K | ± 37.33 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 8.48K | ± 36.76 | ops/s |
| simpleclient | 5.31K | ± 27.70 | ops/s |
| prometheusClassic | 4.90K | ± 2.38K | ops/s |
| prometheusClassicSingleThread | 4.25K | ± 13.79 | ops/s |
| openTelemetryClassic | 3.03K | ± 727.64 | ops/s |
| openTelemetryBoundClassic | 2.90K | ± 1.33K | ops/s |
| prometheusNative | 2.43K | ± 341.13 | ops/s |
| openTelemetryExponential | 396.01 | ± 39.46 | ops/s |
| openTelemetryBoundExponential | 378.02 | ± 10.76 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 25.88K | ± 69.04 | ops/s |
| openMetricsWriteToNull | 25.88K | ± 46.23 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToByteArray | 455.77K | ± 1.78K | ops/s |
| prometheusWriteToNull | 453.58K | ± 1.35K | ops/s |
| openMetricsWriteToNull | 428.97K | ± 8.67K | ops/s |
| openMetricsWriteToByteArray | 418.75K | ± 3.54K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.028 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.039 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.029 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.028 | — | — |
| CounterBenchmark.openTelemetryInc | 0.032 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.032 | — | — |
| CounterBenchmark.prometheusAdd | 0.110 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.114 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.117 | — | — |
| CounterBenchmark.simpleclientAdd | 0.125 | — | — |
| CounterBenchmark.simpleclientInc | 0.125 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.125 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.379 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 2.489 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.327 | — | — |
| HistogramBenchmark.openTelemetryExponential | 2.396 | — | — |
| HistogramBenchmark.prometheusClassic | 0.900 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.961 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.667 | — | — |
| HistogramBenchmark.prometheusNative | 335793.583 | — | — |
| HistogramBenchmark.simpleclient | 0.178 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.136 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.136 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18448.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18458.668 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      33905.711   ± 2129.368  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      24268.653    ± 334.217  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      32831.185    ± 129.245  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      33657.000    ± 643.388  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      29013.751    ± 380.511  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      28983.304    ± 595.654  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34158.030    ± 468.495  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  339552991.604 ± 4507043.360  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  123887625.547 ± 219391.465  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      32925.155    ± 106.241  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  172888658.591 ± 1028921.796  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   83467965.748 ± 229643.909  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32411.647    ± 967.755  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7517.322     ± 37.328  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7589.436     ± 38.890  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7551.099     ± 19.697  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2903.593   ± 1332.716  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        378.020     ± 10.764  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       3033.986    ± 727.638  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        396.008     ± 39.460  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       4899.356   ± 2384.457  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       8482.859     ± 36.756  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4249.986     ± 13.793  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2430.008    ± 341.128  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5305.151     ± 27.704  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      25880.725     ± 46.233  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      25882.434     ± 69.043  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     418751.644   ± 3543.730  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     428967.187   ± 8670.709  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     455772.072   ± 1780.140  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     453582.029   ± 1352.274  ops/s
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
