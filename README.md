# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-23T11:53:29Z
- **Commit:** [`3ea508f`](https://github.com/dhoard/client_java/commit/3ea508f61ddaa1f8b43266e3bf378d7f60e14f25)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 553.03M | ± 9968.89K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.39M | ± 638.17K | ops/s |
| prometheusLabelValuesInc | 114.78M | ± 2812.10K | ops/s |
| prometheusLabelValuesIncSingleThread | 58.79M | ± 144.19K | ops/s |
| prometheusInc | 66.04K | ± 1.46K | ops/s |
| prometheusNoLabelsInc | 55.81K | ± 1.12K | ops/s |
| prometheusAdd | 50.86K | ± 921.12 | ops/s |
| codahaleIncNoLabels | 47.74K | ± 1.70K | ops/s |
| openTelemetryBoundInc | 37.44K | ± 646.51 | ops/s |
| openTelemetryBoundAdd | 32.05K | ± 527.44 | ops/s |
| openTelemetryInc | 23.21K | ± 271.11 | ops/s |
| openTelemetryIncNoLabels | 22.52K | ± 1.28K | ops/s |
| openTelemetryAdd | 19.28K | ± 320.89 | ops/s |
| simpleclientInc | 6.60K | ± 126.19 | ops/s |
| simpleclientNoLabelsInc | 6.37K | ± 98.22 | ops/s |
| simpleclientAdd | 6.14K | ± 242.59 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 12.00K | ± 197.29 | ops/s |
| prometheusClassic | 6.69K | ± 412.79 | ops/s |
| openTelemetryClassic | 4.55K | ± 1.24K | ops/s |
| prometheusClassicSingleThread | 4.52K | ± 18.38 | ops/s |
| simpleclient | 4.45K | ± 69.76 | ops/s |
| openTelemetryBoundClassic | 3.07K | ± 709.98 | ops/s |
| prometheusNative | 2.87K | ± 246.65 | ops/s |
| openTelemetryBoundExponential | 1.02K | ± 29.87 | ops/s |
| openTelemetryExponential | 952.19 | ± 50.77 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 31.34K | ± 925.22 | ops/s |
| prometheusWriteToNull | 30.97K | ± 771.13 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 502.89K | ± 6.53K | ops/s |
| prometheusWriteToByteArray | 491.92K | ± 7.56K | ops/s |
| openMetricsWriteToNull | 491.67K | ± 5.64K | ops/s |
| openMetricsWriteToByteArray | 484.17K | ± 8.85K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.020 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.049 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.029 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.040 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.042 | — | — |
| CounterBenchmark.prometheusAdd | 0.072 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.056 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.066 | — | — |
| CounterBenchmark.simpleclientAdd | 0.153 | — | — |
| CounterBenchmark.simpleclientInc | 0.142 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.148 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.323 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.922 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.217 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.987 | — | — |
| HistogramBenchmark.prometheusClassic | 0.554 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.680 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.646 | — | — |
| HistogramBenchmark.prometheusNative | 417656.150 | — | — |
| HistogramBenchmark.simpleclient | 0.212 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.113 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.114 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18485.335 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18466.668 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      47744.411   ± 1696.503  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19284.279    ± 320.890  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      32052.750    ± 527.442  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37435.823    ± 646.506  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      23212.531    ± 271.108  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      22515.220   ± 1277.435  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      50860.671    ± 921.119  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  553031037.696 ± 9968886.227  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334390176.060 ± 638172.790  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66038.977   ± 1463.580  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  114783601.200 ± 2812098.087  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   58786658.540 ± 144190.722  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      55808.318   ± 1117.127  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6143.667    ± 242.595  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6601.163    ± 126.194  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6368.686     ± 98.217  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       3068.089    ± 709.981  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1020.859     ± 29.870  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4548.997   ± 1237.032  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        952.188     ± 50.769  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6694.152    ± 412.790  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      12001.376    ± 197.292  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4519.831     ± 18.385  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2869.399    ± 246.645  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4454.446     ± 69.756  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      31339.860    ± 925.222  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30972.535    ± 771.133  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     484174.449   ± 8852.423  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     491665.147   ± 5637.505  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     491923.188   ± 7564.436  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     502893.505   ± 6526.460  ops/s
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
