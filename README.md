# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-23T09:56:32Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 679.45M | ± 11260.60K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 370.16M | ± 411.65K | ops/s |
| prometheusLabelValuesInc | 137.15M | ± 2528.10K | ops/s |
| prometheusLabelValuesIncSingleThread | 68.60M | ± 589.39K | ops/s |
| prometheusInc | 76.70K | ± 682.20 | ops/s |
| prometheusNoLabelsInc | 66.10K | ± 1.13K | ops/s |
| prometheusAdd | 62.62K | ± 1.19K | ops/s |
| codahaleIncNoLabels | 55.85K | ± 1.30K | ops/s |
| openTelemetryBoundInc | 44.92K | ± 467.81 | ops/s |
| openTelemetryBoundAdd | 39.17K | ± 285.67 | ops/s |
| openTelemetryInc | 27.46K | ± 232.96 | ops/s |
| openTelemetryIncNoLabels | 25.96K | ± 1.50K | ops/s |
| openTelemetryAdd | 24.29K | ± 435.12 | ops/s |
| simpleclientInc | 7.88K | ± 96.39 | ops/s |
| simpleclientAdd | 7.53K | ± 339.53 | ops/s |
| simpleclientNoLabelsInc | 7.50K | ± 88.11 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 17.46K | ± 45.51 | ops/s |
| prometheusClassic | 8.73K | ± 536.95 | ops/s |
| prometheusClassicSingleThread | 7.21K | ± 14.82 | ops/s |
| simpleclient | 5.76K | ± 89.44 | ops/s |
| openTelemetryClassic | 5.15K | ± 456.71 | ops/s |
| openTelemetryBoundClassic | 4.13K | ± 630.38 | ops/s |
| prometheusNative | 3.40K | ± 130.55 | ops/s |
| openTelemetryBoundExponential | 892.42 | ± 32.32 | ops/s |
| openTelemetryExponential | 879.51 | ± 64.16 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 40.84K | ± 306.94 | ops/s |
| openMetricsWriteToNull | 40.37K | ± 174.91 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 761.35K | ± 17.42K | ops/s |
| prometheusWriteToByteArray | 752.67K | ± 20.64K | ops/s |
| openMetricsWriteToNull | 712.48K | ± 22.33K | ops/s |
| openMetricsWriteToByteArray | 711.13K | ± 6.47K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.017 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.039 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.024 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.021 | — | — |
| CounterBenchmark.openTelemetryInc | 0.034 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.036 | — | — |
| CounterBenchmark.prometheusAdd | 0.059 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.048 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.056 | — | — |
| CounterBenchmark.simpleclientAdd | 0.125 | — | — |
| CounterBenchmark.simpleclientInc | 0.119 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.125 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.234 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 1.059 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.184 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.080 | — | — |
| HistogramBenchmark.prometheusClassic | 0.426 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.462 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.405 | — | — |
| HistogramBenchmark.prometheusNative | 417713.096 | — | — |
| HistogramBenchmark.simpleclient | 0.164 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.087 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.086 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18496.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18485.334 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      55845.970   ± 1296.464  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      24285.865    ± 435.119  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      39171.674    ± 285.668  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      44916.698    ± 467.807  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      27456.552    ± 232.955  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      25962.816   ± 1503.483  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62615.430   ± 1193.887  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  679450451.571 ± 11260596.134  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  370159233.302 ± 411645.650  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      76704.913    ± 682.205  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  137149209.112 ± 2528103.275  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   68595127.028 ± 589394.395  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66097.780   ± 1125.006  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7528.171    ± 339.525  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7876.405     ± 96.389  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7503.837     ± 88.109  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       4129.870    ± 630.382  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        892.419     ± 32.321  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       5146.441    ± 456.707  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        879.508     ± 64.163  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       8732.262    ± 536.954  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      17461.845     ± 45.512  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       7205.812     ± 14.819  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3397.911    ± 130.550  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5756.690     ± 89.438  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      40373.031    ± 174.911  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      40843.307    ± 306.939  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     711130.301   ± 6469.532  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     712481.813  ± 22334.098  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     752673.257  ± 20644.672  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     761353.822  ± 17415.226  ops/s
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
