# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-04T04:34:43Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 669.94M | ± 46235.35K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 216.43M | ± 4117.77K | ops/s |
| prometheusLabelValuesInc | 199.67M | ± 2669.55K | ops/s |
| prometheusLabelValuesIncSingleThread | 94.76M | ± 1555.71K | ops/s |
| prometheusNoLabelsInc | 67.08K | ± 1.36K | ops/s |
| prometheusInc | 66.28K | ± 646.44 | ops/s |
| codahaleIncNoLabels | 62.59K | ± 5.23K | ops/s |
| prometheusAdd | 55.91K | ± 483.79 | ops/s |
| openTelemetryBoundInc | 55.14K | ± 210.86 | ops/s |
| openTelemetryBoundAdd | 46.95K | ± 788.17 | ops/s |
| openTelemetryInc | 36.09K | ± 561.18 | ops/s |
| openTelemetryIncNoLabels | 35.35K | ± 917.24 | ops/s |
| openTelemetryAdd | 27.65K | ± 993.70 | ops/s |
| simpleclientInc | 11.18K | ± 152.03 | ops/s |
| simpleclientNoLabelsInc | 10.87K | ± 440.93 | ops/s |
| simpleclientAdd | 10.69K | ± 536.10 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 15.59K | ± 44.71 | ops/s |
| prometheusClassic | 10.73K | ± 171.17 | ops/s |
| openTelemetryClassic | 7.99K | ± 1.48K | ops/s |
| simpleclient | 6.92K | ± 147.20 | ops/s |
| prometheusNative | 4.64K | ± 548.77 | ops/s |
| prometheusClassicSingleThread | 4.48K | ± 48.74 | ops/s |
| openTelemetryBoundClassic | 4.35K | ± 519.41 | ops/s |
| openTelemetryBoundExponential | 1.29K | ± 48.16 | ops/s |
| openTelemetryExponential | 1.06K | ± 44.49 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 35.33K | ± 617.41 | ops/s |
| openMetricsWriteToNull | 35.25K | ± 1.83K | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 788.29K | ± 21.80K | ops/s |
| openMetricsWriteToNull | 740.68K | ± 62.43K | ops/s |
| prometheusWriteToByteArray | 734.57K | ± 39.26K | ops/s |
| openMetricsWriteToByteArray | 712.15K | ± 31.78K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.015 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.034 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.020 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.017 | — | — |
| CounterBenchmark.openTelemetryInc | 0.026 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.027 | — | — |
| CounterBenchmark.prometheusAdd | 0.066 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.056 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.055 | — | — |
| CounterBenchmark.simpleclientAdd | 0.088 | — | — |
| CounterBenchmark.simpleclientInc | 0.084 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.087 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.219 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.738 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.125 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.894 | — | — |
| HistogramBenchmark.prometheusClassic | 0.346 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.516 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.629 | — | — |
| HistogramBenchmark.prometheusNative | 335792.824 | — | — |
| HistogramBenchmark.simpleclient | 0.137 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.100 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.100 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18496.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18485.334 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      62585.602   ± 5225.307  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      27647.222    ± 993.703  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      46949.849    ± 788.166  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      55137.821    ± 210.864  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      36092.094    ± 561.183  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      35349.052    ± 917.239  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      55908.120    ± 483.787  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  669941760.747 ± 46235347.506  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  216429231.483 ± 4117767.278  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66281.103    ± 646.435  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  199670174.804 ± 2669554.221  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   94762124.199 ± 1555706.499  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      67082.455   ± 1356.549  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15      10691.564    ± 536.097  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      11184.898    ± 152.027  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      10871.984    ± 440.930  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       4350.120    ± 519.408  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1286.219     ± 48.156  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       7993.965   ± 1477.142  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15       1058.725     ± 44.492  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15      10729.721    ± 171.174  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      15593.170     ± 44.713  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4480.271     ± 48.735  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       4639.912    ± 548.770  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       6917.401    ± 147.198  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      35245.819   ± 1833.240  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      35326.947    ± 617.410  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     712147.093  ± 31776.584  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     740679.509  ± 62429.254  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     734569.493  ± 39262.027  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     788290.240  ± 21803.105  ops/s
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
