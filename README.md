# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-27T12:12:03Z
- **Commit:** [`3ea508f`](https://github.com/dhoard/client_java/commit/3ea508f61ddaa1f8b43266e3bf378d7f60e14f25)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 549.60M | ± 13056.68K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.65M | ± 311.62K | ops/s |
| prometheusLabelValuesInc | 114.71M | ± 1647.71K | ops/s |
| prometheusLabelValuesIncSingleThread | 57.91M | ± 1318.11K | ops/s |
| prometheusInc | 65.66K | ± 1.25K | ops/s |
| prometheusNoLabelsInc | 55.98K | ± 859.65 | ops/s |
| prometheusAdd | 51.10K | ± 924.07 | ops/s |
| codahaleIncNoLabels | 48.40K | ± 1.46K | ops/s |
| openTelemetryBoundInc | 37.55K | ± 697.90 | ops/s |
| openTelemetryBoundAdd | 30.72K | ± 1.43K | ops/s |
| openTelemetryIncNoLabels | 23.25K | ± 1.18K | ops/s |
| openTelemetryInc | 22.88K | ± 381.40 | ops/s |
| openTelemetryAdd | 19.07K | ± 405.92 | ops/s |
| simpleclientInc | 6.56K | ± 131.51 | ops/s |
| simpleclientNoLabelsInc | 6.38K | ± 163.45 | ops/s |
| simpleclientAdd | 6.22K | ± 198.42 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 11.98K | ± 159.06 | ops/s |
| prometheusClassic | 7.11K | ± 975.18 | ops/s |
| prometheusClassicSingleThread | 4.47K | ± 98.93 | ops/s |
| simpleclient | 4.43K | ± 87.48 | ops/s |
| openTelemetryClassic | 3.96K | ± 157.48 | ops/s |
| openTelemetryBoundClassic | 3.05K | ± 382.72 | ops/s |
| prometheusNative | 2.70K | ± 315.30 | ops/s |
| openTelemetryExponential | 988.20 | ± 32.43 | ops/s |
| openTelemetryBoundExponential | 946.44 | ± 21.43 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 30.88K | ± 973.14 | ops/s |
| openMetricsWriteToNull | 29.44K | ± 1.01K | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToByteArray | 484.98K | ± 13.14K | ops/s |
| prometheusWriteToNull | 483.53K | ± 6.56K | ops/s |
| openMetricsWriteToNull | 477.77K | ± 8.34K | ops/s |
| openMetricsWriteToByteArray | 477.12K | ± 12.71K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.019 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.049 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.031 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.041 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.041 | — | — |
| CounterBenchmark.prometheusAdd | 0.072 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.056 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.066 | — | — |
| CounterBenchmark.simpleclientAdd | 0.151 | — | — |
| CounterBenchmark.simpleclientInc | 0.143 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.147 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.316 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.996 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.240 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.951 | — | — |
| HistogramBenchmark.prometheusClassic | 0.526 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.684 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.652 | — | — |
| HistogramBenchmark.prometheusNative | 253873.390 | — | — |
| HistogramBenchmark.simpleclient | 0.213 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.120 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.114 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18466.668 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18477.335 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      48396.350   ± 1457.488  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19068.499    ± 405.916  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      30715.640   ± 1432.689  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37545.026    ± 697.900  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      22878.993    ± 381.395  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      23250.069   ± 1176.351  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51098.409    ± 924.074  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  549600387.262 ± 13056676.208  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334653390.550 ± 311616.142  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      65663.018   ± 1254.031  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  114711237.410 ± 1647711.747  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   57909294.376 ± 1318109.570  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      55982.724    ± 859.646  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6221.828    ± 198.418  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6558.651    ± 131.508  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6375.568    ± 163.451  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       3045.253    ± 382.716  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        946.438     ± 21.427  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       3955.280    ± 157.484  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        988.197     ± 32.426  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7108.777    ± 975.180  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      11978.800    ± 159.060  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4473.451     ± 98.931  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2700.376    ± 315.296  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4427.652     ± 87.483  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      29444.833   ± 1009.195  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30878.350    ± 973.142  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     477118.373  ± 12710.928  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     477768.870   ± 8341.587  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     484979.332  ± 13143.450  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     483531.127   ± 6561.417  ops/s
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
