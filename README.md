# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-01T20:10:39Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 694.84M | ± 16977.13K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 369.22M | ± 1565.36K | ops/s |
| prometheusLabelValuesInc | 139.24M | ± 3036.81K | ops/s |
| prometheusLabelValuesIncSingleThread | 67.59M | ± 2280.83K | ops/s |
| prometheusInc | 76.31K | ± 610.19 | ops/s |
| prometheusNoLabelsInc | 65.96K | ± 714.44 | ops/s |
| prometheusAdd | 62.46K | ± 1.07K | ops/s |
| codahaleIncNoLabels | 55.45K | ± 1.84K | ops/s |
| openTelemetryBoundInc | 44.70K | ± 119.79 | ops/s |
| openTelemetryBoundAdd | 38.27K | ± 204.55 | ops/s |
| openTelemetryInc | 27.67K | ± 167.85 | ops/s |
| openTelemetryIncNoLabels | 26.88K | ± 316.86 | ops/s |
| openTelemetryAdd | 24.62K | ± 398.82 | ops/s |
| simpleclientInc | 7.92K | ± 15.29 | ops/s |
| simpleclientNoLabelsInc | 7.55K | ± 21.02 | ops/s |
| simpleclientAdd | 7.33K | ± 296.60 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 17.51K | ± 55.35 | ops/s |
| prometheusClassicSingleThread | 7.19K | ± 24.61 | ops/s |
| openTelemetryClassic | 6.91K | ± 1.27K | ops/s |
| prometheusClassic | 6.12K | ± 1.78K | ops/s |
| simpleclient | 5.86K | ± 58.88 | ops/s |
| openTelemetryBoundClassic | 5.66K | ± 2.22K | ops/s |
| prometheusNative | 3.36K | ± 287.39 | ops/s |
| openTelemetryBoundExponential | 957.46 | ± 34.44 | ops/s |
| openTelemetryExponential | 878.01 | ± 41.61 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 40.41K | ± 550.46 | ops/s |
| openMetricsWriteToNull | 40.09K | ± 676.85 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 763.57K | ± 8.43K | ops/s |
| prometheusWriteToByteArray | 737.24K | ± 8.13K | ops/s |
| openMetricsWriteToNull | 734.01K | ± 5.64K | ops/s |
| openMetricsWriteToByteArray | 696.44K | ± 14.43K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.017 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.038 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.025 | — | — |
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
| CounterBenchmark.simpleclientAdd | 0.128 | — | — |
| CounterBenchmark.simpleclientInc | 0.119 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.125 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.189 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.989 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.141 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.079 | — | — |
| HistogramBenchmark.prometheusClassic | 0.655 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.465 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.406 | — | — |
| HistogramBenchmark.prometheusNative | 417713.122 | — | — |
| HistogramBenchmark.simpleclient | 0.161 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.088 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.087 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18485.334 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18504.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      55448.878   ± 1838.212  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      24616.143    ± 398.823  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      38271.895    ± 204.552  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      44702.360    ± 119.789  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      27671.186    ± 167.851  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      26881.858    ± 316.861  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62462.996   ± 1065.077  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  694844423.075 ± 16977126.698  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  369224956.339 ± 1565362.084  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      76307.668    ± 610.190  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  139240459.538 ± 3036805.274  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   67587141.364 ± 2280834.735  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      65962.053    ± 714.440  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7327.861    ± 296.596  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7918.403     ± 15.294  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7551.012     ± 21.025  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       5664.663   ± 2215.089  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        957.464     ± 34.439  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       6913.770   ± 1266.322  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        878.014     ± 41.605  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6121.741   ± 1782.547  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      17511.094     ± 55.346  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       7191.418     ± 24.611  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3359.161    ± 287.393  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5858.317     ± 58.882  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      40088.421    ± 676.846  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      40413.824    ± 550.463  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     696439.987  ± 14434.065  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     734014.363   ± 5638.747  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     737243.401   ± 8131.856  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     763570.804   ± 8431.730  ops/s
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
