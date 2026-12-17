# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-17T09:50:07Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 551.76M | ± 10925.22K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.63M | ± 392.91K | ops/s |
| prometheusLabelValuesInc | 116.22M | ± 1860.63K | ops/s |
| prometheusLabelValuesIncSingleThread | 58.43M | ± 182.58K | ops/s |
| prometheusInc | 65.34K | ± 1.09K | ops/s |
| prometheusNoLabelsInc | 54.69K | ± 1.71K | ops/s |
| prometheusAdd | 51.14K | ± 856.74 | ops/s |
| codahaleIncNoLabels | 48.16K | ± 2.83K | ops/s |
| openTelemetryBoundInc | 37.55K | ± 648.43 | ops/s |
| openTelemetryBoundAdd | 31.75K | ± 619.66 | ops/s |
| openTelemetryIncNoLabels | 24.05K | ± 384.89 | ops/s |
| openTelemetryInc | 22.91K | ± 415.20 | ops/s |
| openTelemetryAdd | 19.02K | ± 659.27 | ops/s |
| simpleclientInc | 6.68K | ± 109.24 | ops/s |
| simpleclientNoLabelsInc | 6.36K | ± 90.92 | ops/s |
| simpleclientAdd | 6.07K | ± 336.74 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 11.99K | ± 195.10 | ops/s |
| prometheusClassic | 5.52K | ± 1.29K | ops/s |
| openTelemetryClassic | 5.24K | ± 1.41K | ops/s |
| prometheusClassicSingleThread | 4.52K | ± 18.06 | ops/s |
| simpleclient | 4.48K | ± 71.59 | ops/s |
| openTelemetryBoundClassic | 3.03K | ± 818.93 | ops/s |
| prometheusNative | 2.91K | ± 178.50 | ops/s |
| openTelemetryBoundExponential | 1.01K | ± 48.34 | ops/s |
| openTelemetryExponential | 958.71 | ± 47.86 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 30.58K | ± 426.57 | ops/s |
| openMetricsWriteToNull | 30.44K | ± 836.85 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 495.44K | ± 2.56K | ops/s |
| prometheusWriteToByteArray | 494.49K | ± 3.89K | ops/s |
| openMetricsWriteToNull | 487.34K | ± 2.19K | ops/s |
| openMetricsWriteToByteArray | 485.91K | ± 7.69K | ops/s |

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
| CounterBenchmark.openTelemetryIncNoLabels | 0.039 | — | — |
| CounterBenchmark.prometheusAdd | 0.072 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.057 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.068 | — | — |
| CounterBenchmark.simpleclientAdd | 0.155 | — | — |
| CounterBenchmark.simpleclientInc | 0.140 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.147 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.329 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.935 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.192 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.981 | — | — |
| HistogramBenchmark.prometheusClassic | 0.703 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.680 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.644 | — | — |
| HistogramBenchmark.prometheusNative | 335793.278 | — | — |
| HistogramBenchmark.simpleclient | 0.210 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.116 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.115 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18504.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18485.335 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      48155.911   ± 2826.112  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19023.205    ± 659.268  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31751.455    ± 619.664  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37547.417    ± 648.434  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      22914.982    ± 415.197  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      24048.530    ± 384.890  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51140.160    ± 856.736  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  551764577.462 ± 10925222.996  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334634261.813 ± 392907.313  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      65336.673   ± 1094.679  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  116222448.737 ± 1860630.640  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   58432395.269 ± 182577.390  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      54688.336   ± 1709.932  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6070.389    ± 336.739  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6675.870    ± 109.241  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6359.917     ± 90.918  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       3034.584    ± 818.932  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1006.792     ± 48.338  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       5239.240   ± 1414.352  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        958.707     ± 47.859  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5519.930   ± 1288.666  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      11988.437    ± 195.098  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4524.870     ± 18.065  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2912.760    ± 178.501  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4479.539     ± 71.587  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      30437.100    ± 836.850  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30578.754    ± 426.570  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     485911.840   ± 7690.431  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     487341.881   ± 2189.640  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     494488.243   ± 3894.263  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     495436.620   ± 2564.264  ops/s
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
