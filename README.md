# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-09T15:47:52Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 554.41M | ± 13343.47K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.71M | ± 362.19K | ops/s |
| prometheusLabelValuesInc | 117.22M | ± 1703.96K | ops/s |
| prometheusLabelValuesIncSingleThread | 58.37M | ± 431.45K | ops/s |
| prometheusInc | 65.99K | ± 1.33K | ops/s |
| prometheusNoLabelsInc | 54.84K | ± 2.09K | ops/s |
| prometheusAdd | 51.35K | ± 877.90 | ops/s |
| codahaleIncNoLabels | 48.29K | ± 1.58K | ops/s |
| openTelemetryBoundInc | 37.67K | ± 657.41 | ops/s |
| openTelemetryBoundAdd | 31.35K | ± 815.82 | ops/s |
| openTelemetryInc | 23.04K | ± 434.14 | ops/s |
| openTelemetryIncNoLabels | 20.32K | ± 4.23K | ops/s |
| openTelemetryAdd | 19.23K | ± 281.41 | ops/s |
| simpleclientInc | 6.59K | ± 91.05 | ops/s |
| simpleclientAdd | 6.39K | ± 208.57 | ops/s |
| simpleclientNoLabelsInc | 6.32K | ± 96.06 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 11.96K | ± 190.66 | ops/s |
| prometheusClassic | 6.93K | ± 1.75K | ops/s |
| prometheusClassicSingleThread | 4.53K | ± 17.87 | ops/s |
| simpleclient | 4.40K | ± 71.97 | ops/s |
| openTelemetryClassic | 4.36K | ± 420.25 | ops/s |
| openTelemetryBoundClassic | 3.86K | ± 718.77 | ops/s |
| prometheusNative | 2.49K | ± 294.90 | ops/s |
| openTelemetryBoundExponential | 1.04K | ± 57.43 | ops/s |
| openTelemetryExponential | 978.39 | ± 41.35 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 30.99K | ± 526.60 | ops/s |
| prometheusWriteToNull | 29.96K | ± 501.96 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 500.29K | ± 14.47K | ops/s |
| prometheusWriteToByteArray | 488.24K | ± 17.94K | ops/s |
| openMetricsWriteToNull | 484.66K | ± 21.11K | ops/s |
| openMetricsWriteToByteArray | 474.28K | ± 26.44K | ops/s |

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
| CounterBenchmark.openTelemetryIncNoLabels | 0.048 | — | — |
| CounterBenchmark.prometheusAdd | 0.072 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.056 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.067 | — | — |
| CounterBenchmark.simpleclientAdd | 0.146 | — | — |
| CounterBenchmark.simpleclientInc | 0.142 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.149 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.249 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.907 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.216 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.961 | — | — |
| HistogramBenchmark.prometheusClassic | 0.564 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.681 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.644 | — | — |
| HistogramBenchmark.prometheusNative | 417713.496 | — | — |
| HistogramBenchmark.simpleclient | 0.215 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.114 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.118 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18496.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18504.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      48294.603   ± 1580.620  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19232.721    ± 281.413  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31351.070    ± 815.822  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37666.323    ± 657.415  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      23041.230    ± 434.143  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      20323.554   ± 4230.856  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51350.890    ± 877.904  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  554407363.199 ± 13343465.895  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334707348.310 ± 362194.819  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      65993.947   ± 1334.869  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  117220177.686 ± 1703955.657  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   58365369.423 ± 431448.388  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      54841.591   ± 2088.807  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6386.149    ± 208.567  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6589.905     ± 91.047  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6319.284     ± 96.057  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       3863.116    ± 718.774  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1039.992     ± 57.426  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4364.879    ± 420.254  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        978.390     ± 41.350  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6932.896   ± 1750.219  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      11961.972    ± 190.661  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4526.894     ± 17.866  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2489.939    ± 294.899  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4398.044     ± 71.969  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      30994.152    ± 526.601  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      29959.087    ± 501.958  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     474276.097  ± 26441.312  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     484658.241  ± 21107.726  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     488242.653  ± 17940.486  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     500286.236  ± 14472.364  ops/s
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
