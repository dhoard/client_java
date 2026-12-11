# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-11T19:13:34Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 338.16M | ± 2703.20K | ops/s |
| prometheusLabelValuesInc | 174.86M | ± 2042.24K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 124.36M | ± 100.63K | ops/s |
| prometheusLabelValuesIncSingleThread | 84.39M | ± 295.42K | ops/s |
| codahaleIncNoLabels | 34.50K | ± 653.83 | ops/s |
| prometheusAdd | 34.00K | ± 81.95 | ops/s |
| openTelemetryBoundInc | 33.51K | ± 714.20 | ops/s |
| prometheusInc | 33.41K | ± 448.04 | ops/s |
| prometheusNoLabelsInc | 33.30K | ± 810.89 | ops/s |
| openTelemetryBoundAdd | 32.93K | ± 586.88 | ops/s |
| openTelemetryInc | 29.21K | ± 494.31 | ops/s |
| openTelemetryIncNoLabels | 28.70K | ± 1.19K | ops/s |
| openTelemetryAdd | 25.53K | ± 136.17 | ops/s |
| simpleclientInc | 7.60K | ± 30.57 | ops/s |
| simpleclientNoLabelsInc | 7.57K | ± 13.06 | ops/s |
| simpleclientAdd | 7.54K | ± 38.46 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 8.49K | ± 34.18 | ops/s |
| simpleclient | 5.24K | ± 37.61 | ops/s |
| prometheusClassic | 4.93K | ± 2.45K | ops/s |
| prometheusClassicSingleThread | 4.23K | ± 26.46 | ops/s |
| openTelemetryClassic | 4.21K | ± 2.58K | ops/s |
| openTelemetryBoundClassic | 2.55K | ± 1.14K | ops/s |
| prometheusNative | 1.98K | ± 360.59 | ops/s |
| openTelemetryExponential | 391.28 | ± 27.87 | ops/s |
| openTelemetryBoundExponential | 368.28 | ± 11.73 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 25.79K | ± 49.27 | ops/s |
| prometheusWriteToNull | 25.78K | ± 78.37 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 457.76K | ± 4.34K | ops/s |
| prometheusWriteToByteArray | 454.64K | ± 7.13K | ops/s |
| openMetricsWriteToNull | 420.92K | ± 2.83K | ops/s |
| openMetricsWriteToByteArray | 417.26K | ± 2.22K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.027 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.037 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.029 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.028 | — | — |
| CounterBenchmark.openTelemetryInc | 0.032 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.033 | — | — |
| CounterBenchmark.prometheusAdd | 0.111 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.112 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.112 | — | — |
| CounterBenchmark.simpleclientAdd | 0.124 | — | — |
| CounterBenchmark.simpleclientInc | 0.124 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.124 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.432 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 2.565 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.272 | — | — |
| HistogramBenchmark.openTelemetryExponential | 2.427 | — | — |
| HistogramBenchmark.prometheusClassic | 1.019 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.951 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.666 | — | — |
| HistogramBenchmark.prometheusNative | 253873.933 | — | — |
| HistogramBenchmark.simpleclient | 0.183 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.137 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.137 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18485.335 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18485.335 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      34499.735    ± 653.826  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      25527.553    ± 136.167  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      32932.627    ± 586.877  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      33509.421    ± 714.197  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      29206.258    ± 494.312  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      28695.313   ± 1190.640  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33997.049     ± 81.948  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  338155847.085 ± 2703204.617  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  124363895.898 ± 100627.249  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33409.579    ± 448.043  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  174861535.440 ± 2042240.266  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   84390772.595 ± 295422.722  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      33295.221    ± 810.894  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7538.288     ± 38.462  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7598.370     ± 30.570  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7573.677     ± 13.056  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2553.415   ± 1139.893  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        368.284     ± 11.733  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4206.238   ± 2582.834  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        391.285     ± 27.873  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       4930.534   ± 2452.940  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       8492.480     ± 34.185  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4230.234     ± 26.456  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1978.825    ± 360.588  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5244.041     ± 37.611  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      25793.872     ± 49.270  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      25781.578     ± 78.367  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     417263.677   ± 2220.398  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     420922.591   ± 2828.433  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     454636.121   ± 7128.904  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     457764.734   ± 4339.382  ops/s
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
