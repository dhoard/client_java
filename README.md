# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-06T11:32:31Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 691.85M | ± 19362.28K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 370.41M | ± 285.84K | ops/s |
| prometheusLabelValuesInc | 140.08M | ± 2118.20K | ops/s |
| prometheusLabelValuesIncSingleThread | 68.51M | ± 642.49K | ops/s |
| prometheusInc | 76.86K | ± 629.84 | ops/s |
| prometheusNoLabelsInc | 66.39K | ± 1.29K | ops/s |
| prometheusAdd | 62.18K | ± 184.62 | ops/s |
| codahaleIncNoLabels | 57.83K | ± 891.63 | ops/s |
| openTelemetryBoundInc | 44.97K | ± 536.51 | ops/s |
| openTelemetryBoundAdd | 38.73K | ± 576.47 | ops/s |
| openTelemetryInc | 27.45K | ± 58.26 | ops/s |
| openTelemetryIncNoLabels | 27.20K | ± 793.57 | ops/s |
| openTelemetryAdd | 24.05K | ± 59.66 | ops/s |
| simpleclientInc | 7.85K | ± 127.53 | ops/s |
| simpleclientAdd | 7.61K | ± 224.37 | ops/s |
| simpleclientNoLabelsInc | 7.56K | ± 36.81 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 17.46K | ± 53.51 | ops/s |
| prometheusClassic | 7.83K | ± 2.27K | ops/s |
| prometheusClassicSingleThread | 7.18K | ± 19.00 | ops/s |
| openTelemetryClassic | 6.80K | ± 1.13K | ops/s |
| simpleclient | 5.75K | ± 86.46 | ops/s |
| openTelemetryBoundClassic | 5.18K | ± 323.31 | ops/s |
| prometheusNative | 3.59K | ± 361.87 | ops/s |
| openTelemetryBoundExponential | 953.76 | ± 65.05 | ops/s |
| openTelemetryExponential | 882.77 | ± 29.69 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 40.39K | ± 297.09 | ops/s |
| openMetricsWriteToNull | 40.25K | ± 315.35 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 748.89K | ± 24.59K | ops/s |
| prometheusWriteToByteArray | 731.03K | ± 9.92K | ops/s |
| openMetricsWriteToNull | 710.58K | ± 6.84K | ops/s |
| openMetricsWriteToByteArray | 696.68K | ± 12.58K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.016 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.039 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.024 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.021 | — | — |
| CounterBenchmark.openTelemetryInc | 0.034 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.035 | — | — |
| CounterBenchmark.prometheusAdd | 0.059 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.048 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.056 | — | — |
| CounterBenchmark.simpleclientAdd | 0.124 | — | — |
| CounterBenchmark.simpleclientInc | 0.121 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.124 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.183 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.993 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.141 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.068 | — | — |
| HistogramBenchmark.prometheusClassic | 0.514 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.459 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.407 | — | — |
| HistogramBenchmark.prometheusNative | 417713.046 | — | — |
| HistogramBenchmark.simpleclient | 0.164 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.088 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.087 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18485.334 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18496.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      57825.487    ± 891.625  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      24054.732     ± 59.656  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      38734.401    ± 576.470  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      44970.809    ± 536.506  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      27448.042     ± 58.262  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      27199.039    ± 793.568  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62181.665    ± 184.624  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  691846612.130 ± 19362281.213  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  370413184.708 ± 285841.087  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      76861.982    ± 629.836  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  140082795.368 ± 2118195.908  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   68505961.987 ± 642490.324  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66388.701   ± 1292.657  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7608.177    ± 224.370  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7852.912    ± 127.532  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7564.741     ± 36.812  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       5183.590    ± 323.305  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        953.757     ± 65.055  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       6803.662   ± 1127.453  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        882.766     ± 29.686  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7833.830   ± 2274.639  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      17461.579     ± 53.515  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       7178.904     ± 19.000  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3591.857    ± 361.873  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5745.310     ± 86.455  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      40250.297    ± 315.347  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      40392.809    ± 297.090  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     696683.746  ± 12579.408  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     710584.927   ± 6844.254  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     731025.488   ± 9923.828  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     748887.206  ± 24588.557  ops/s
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
