# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-25T12:34:53Z
- **Commit:** [`3ea508f`](https://github.com/dhoard/client_java/commit/3ea508f61ddaa1f8b43266e3bf378d7f60e14f25)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 557.29M | ± 10051.83K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.42M | ± 576.43K | ops/s |
| prometheusLabelValuesInc | 112.90M | ± 3273.39K | ops/s |
| prometheusLabelValuesIncSingleThread | 58.70M | ± 528.75K | ops/s |
| prometheusInc | 61.55K | ± 1.98K | ops/s |
| prometheusNoLabelsInc | 56.28K | ± 978.75 | ops/s |
| prometheusAdd | 50.70K | ± 878.38 | ops/s |
| codahaleIncNoLabels | 47.90K | ± 1.11K | ops/s |
| openTelemetryBoundInc | 37.68K | ± 842.21 | ops/s |
| openTelemetryBoundAdd | 31.35K | ± 1.03K | ops/s |
| openTelemetryIncNoLabels | 23.23K | ± 1.17K | ops/s |
| openTelemetryInc | 23.03K | ± 488.04 | ops/s |
| openTelemetryAdd | 19.22K | ± 351.07 | ops/s |
| simpleclientInc | 6.57K | ± 125.08 | ops/s |
| simpleclientNoLabelsInc | 6.32K | ± 112.02 | ops/s |
| simpleclientAdd | 6.20K | ± 228.75 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 11.94K | ± 233.52 | ops/s |
| prometheusClassic | 6.70K | ± 224.02 | ops/s |
| prometheusClassicSingleThread | 4.51K | ± 16.83 | ops/s |
| openTelemetryClassic | 4.45K | ± 965.87 | ops/s |
| simpleclient | 4.42K | ± 106.27 | ops/s |
| openTelemetryBoundClassic | 3.54K | ± 1.17K | ops/s |
| prometheusNative | 2.76K | ± 174.58 | ops/s |
| openTelemetryBoundExponential | 1.08K | ± 24.43 | ops/s |
| openTelemetryExponential | 992.57 | ± 77.86 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 30.84K | ± 1.53K | ops/s |
| openMetricsWriteToNull | 29.35K | ± 947.59 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 510.50K | ± 2.78K | ops/s |
| prometheusWriteToByteArray | 503.49K | ± 9.23K | ops/s |
| openMetricsWriteToNull | 497.75K | ± 4.01K | ops/s |
| openMetricsWriteToByteArray | 486.98K | ± 3.14K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.020 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.049 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.030 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.041 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.040 | — | — |
| CounterBenchmark.prometheusAdd | 0.073 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.060 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.065 | — | — |
| CounterBenchmark.simpleclientAdd | 0.151 | — | — |
| CounterBenchmark.simpleclientInc | 0.142 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.148 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.296 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.869 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.217 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.948 | — | — |
| HistogramBenchmark.prometheusClassic | 0.550 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.682 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.647 | — | — |
| HistogramBenchmark.prometheusNative | 417713.342 | — | — |
| HistogramBenchmark.simpleclient | 0.214 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.120 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.115 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18496.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18504.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      47895.058   ± 1106.259  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19221.533    ± 351.068  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31350.619   ± 1028.217  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37682.690    ± 842.207  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      23028.381    ± 488.041  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      23234.183   ± 1170.414  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      50698.073    ± 878.375  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  557289287.984 ± 10051827.929  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334418715.276 ± 576428.498  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      61549.596   ± 1979.684  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  112898963.572 ± 3273391.803  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   58699584.070 ± 528753.105  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56280.681    ± 978.749  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6202.997    ± 228.752  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6567.537    ± 125.079  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6323.036    ± 112.022  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       3537.065   ± 1174.296  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1078.396     ± 24.429  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4446.554    ± 965.872  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        992.567     ± 77.858  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6699.260    ± 224.024  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      11943.835    ± 233.517  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4510.695     ± 16.832  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2762.269    ± 174.583  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4424.654    ± 106.270  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      29347.537    ± 947.590  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30842.263   ± 1531.161  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     486983.359   ± 3142.960  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     497748.876   ± 4014.256  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     503493.579   ± 9229.957  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     510499.165   ± 2782.982  ops/s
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
