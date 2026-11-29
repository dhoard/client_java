# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-29T11:31:47Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 560.08M | ± 7973.35K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.56M | ± 604.87K | ops/s |
| prometheusLabelValuesInc | 116.02M | ± 2203.08K | ops/s |
| prometheusLabelValuesIncSingleThread | 55.33M | ± 4913.74K | ops/s |
| prometheusInc | 64.80K | ± 1.82K | ops/s |
| prometheusNoLabelsInc | 56.24K | ± 989.26 | ops/s |
| prometheusAdd | 50.52K | ± 770.94 | ops/s |
| codahaleIncNoLabels | 43.17K | ± 7.00K | ops/s |
| openTelemetryBoundInc | 37.69K | ± 553.07 | ops/s |
| openTelemetryBoundAdd | 32.03K | ± 622.43 | ops/s |
| openTelemetryInc | 23.14K | ± 421.60 | ops/s |
| openTelemetryIncNoLabels | 21.82K | ± 307.09 | ops/s |
| openTelemetryAdd | 19.32K | ± 274.52 | ops/s |
| simpleclientInc | 6.59K | ± 131.76 | ops/s |
| simpleclientNoLabelsInc | 6.34K | ± 107.27 | ops/s |
| simpleclientAdd | 6.05K | ± 291.24 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 12.01K | ± 153.50 | ops/s |
| prometheusClassic | 6.93K | ± 753.13 | ops/s |
| openTelemetryClassic | 4.59K | ± 658.22 | ops/s |
| prometheusClassicSingleThread | 4.52K | ± 16.37 | ops/s |
| simpleclient | 4.39K | ± 77.28 | ops/s |
| openTelemetryBoundClassic | 3.75K | ± 1.73K | ops/s |
| prometheusNative | 2.66K | ± 274.75 | ops/s |
| openTelemetryBoundExponential | 1.04K | ± 116.10 | ops/s |
| openTelemetryExponential | 977.80 | ± 30.67 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 30.71K | ± 682.54 | ops/s |
| openMetricsWriteToNull | 30.34K | ± 1.17K | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 507.19K | ± 3.32K | ops/s |
| prometheusWriteToByteArray | 506.49K | ± 11.72K | ops/s |
| prometheusWriteToNull | 500.81K | ± 10.70K | ops/s |
| openMetricsWriteToByteArray | 498.71K | ± 7.18K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.022 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.049 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.029 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.040 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.043 | — | — |
| CounterBenchmark.prometheusAdd | 0.073 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.057 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.065 | — | — |
| CounterBenchmark.simpleclientAdd | 0.155 | — | — |
| CounterBenchmark.simpleclientInc | 0.142 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.148 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.292 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.913 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.210 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.960 | — | — |
| HistogramBenchmark.prometheusClassic | 0.536 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.679 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.644 | — | — |
| HistogramBenchmark.prometheusNative | 417713.401 | — | — |
| HistogramBenchmark.simpleclient | 0.217 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.116 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.115 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18466.668 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18485.335 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      43173.808   ± 6995.297  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19318.655    ± 274.516  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      32029.357    ± 622.433  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37692.432    ± 553.069  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      23144.272    ± 421.603  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      21821.880    ± 307.095  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      50520.372    ± 770.937  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  560079591.662 ± 7973347.422  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334564879.053 ± 604866.873  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      64803.411   ± 1818.245  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  116016869.908 ± 2203080.068  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   55329568.340 ± 4913741.471  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56238.937    ± 989.261  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6051.299    ± 291.243  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6590.464    ± 131.755  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6338.070    ± 107.270  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       3751.326   ± 1725.903  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1038.958    ± 116.102  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4585.156    ± 658.219  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        977.802     ± 30.667  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6928.302    ± 753.127  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      12009.631    ± 153.502  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4524.576     ± 16.369  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2664.960    ± 274.748  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4393.058     ± 77.284  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      30340.599   ± 1165.185  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30705.012    ± 682.543  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     498713.511   ± 7182.895  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     507186.864   ± 3321.652  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     506486.996  ± 11722.426  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     500812.454  ± 10699.617  ops/s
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
