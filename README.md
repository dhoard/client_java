# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-30T12:41:28Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 559.03M | ± 10005.01K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.64M | ± 555.13K | ops/s |
| prometheusLabelValuesInc | 116.24M | ± 2066.10K | ops/s |
| prometheusLabelValuesIncSingleThread | 57.54M | ± 1674.42K | ops/s |
| prometheusInc | 65.28K | ± 1.04K | ops/s |
| prometheusNoLabelsInc | 56.30K | ± 1.27K | ops/s |
| prometheusAdd | 50.93K | ± 810.10 | ops/s |
| codahaleIncNoLabels | 43.89K | ± 6.74K | ops/s |
| openTelemetryBoundInc | 37.71K | ± 619.25 | ops/s |
| openTelemetryBoundAdd | 32.09K | ± 463.14 | ops/s |
| openTelemetryInc | 22.84K | ± 306.97 | ops/s |
| openTelemetryIncNoLabels | 21.75K | ± 304.94 | ops/s |
| openTelemetryAdd | 19.40K | ± 334.55 | ops/s |
| simpleclientInc | 6.52K | ± 160.49 | ops/s |
| simpleclientNoLabelsInc | 6.34K | ± 96.68 | ops/s |
| simpleclientAdd | 6.30K | ± 305.85 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 12.01K | ± 162.30 | ops/s |
| openTelemetryClassic | 5.74K | ± 96.26 | ops/s |
| prometheusClassic | 5.08K | ± 902.38 | ops/s |
| prometheusClassicSingleThread | 4.52K | ± 24.46 | ops/s |
| simpleclient | 4.40K | ± 76.69 | ops/s |
| openTelemetryBoundClassic | 4.26K | ± 1.88K | ops/s |
| prometheusNative | 2.51K | ± 174.79 | ops/s |
| openTelemetryBoundExponential | 1.05K | ± 84.96 | ops/s |
| openTelemetryExponential | 957.01 | ± 18.89 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 31.27K | ± 1.03K | ops/s |
| openMetricsWriteToNull | 30.00K | ± 1.44K | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 518.50K | ± 3.66K | ops/s |
| prometheusWriteToByteArray | 510.02K | ± 1.99K | ops/s |
| openMetricsWriteToNull | 507.25K | ± 7.19K | ops/s |
| openMetricsWriteToByteArray | 495.42K | ± 3.57K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.022 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.048 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.029 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.041 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.043 | — | — |
| CounterBenchmark.prometheusAdd | 0.072 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.056 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.065 | — | — |
| CounterBenchmark.simpleclientAdd | 0.149 | — | — |
| CounterBenchmark.simpleclientInc | 0.143 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.147 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.250 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.891 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.165 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.981 | — | — |
| HistogramBenchmark.prometheusClassic | 0.743 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.680 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.644 | — | — |
| HistogramBenchmark.prometheusNative | 417713.486 | — | — |
| HistogramBenchmark.simpleclient | 0.215 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.118 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.113 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18466.668 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18477.335 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      43889.173   ± 6743.089  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19398.949    ± 334.549  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      32089.679    ± 463.138  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37710.550    ± 619.252  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      22843.500    ± 306.971  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      21746.704    ± 304.935  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      50930.045    ± 810.101  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  559028875.975 ± 10005005.143  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334637735.511 ± 555133.123  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      65282.243   ± 1040.702  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  116240697.904 ± 2066104.828  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   57535488.764 ± 1674423.066  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56304.310   ± 1266.864  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6300.682    ± 305.854  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6523.120    ± 160.492  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6336.562     ± 96.683  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       4258.209   ± 1882.740  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1054.929     ± 84.963  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       5743.341     ± 96.263  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        957.014     ± 18.894  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5079.445    ± 902.384  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      12005.242    ± 162.301  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4520.790     ± 24.463  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2512.777    ± 174.786  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4399.651     ± 76.686  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      29996.759   ± 1441.739  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      31270.184   ± 1026.593  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     495424.065   ± 3566.808  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     507247.638   ± 7190.340  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     510016.868   ± 1986.513  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     518502.493   ± 3664.768  ops/s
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
