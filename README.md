# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-18T09:24:00Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 734.86M | ± 1428.44K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 223.64M | ± 1125.12K | ops/s |
| prometheusLabelValuesInc | 210.53M | ± 4367.51K | ops/s |
| prometheusLabelValuesIncSingleThread | 98.78M | ± 661.91K | ops/s |
| prometheusInc | 68.38K | ± 2.40K | ops/s |
| prometheusNoLabelsInc | 67.32K | ± 129.31 | ops/s |
| codahaleIncNoLabels | 64.89K | ± 3.07K | ops/s |
| prometheusAdd | 58.24K | ± 105.27 | ops/s |
| openTelemetryBoundInc | 55.20K | ± 256.87 | ops/s |
| openTelemetryBoundAdd | 49.53K | ± 164.26 | ops/s |
| openTelemetryIncNoLabels | 36.66K | ± 174.54 | ops/s |
| openTelemetryInc | 34.80K | ± 2.50K | ops/s |
| openTelemetryAdd | 30.57K | ± 2.49K | ops/s |
| simpleclientInc | 11.28K | ± 259.25 | ops/s |
| simpleclientNoLabelsInc | 11.23K | ± 155.67 | ops/s |
| simpleclientAdd | 10.61K | ± 129.56 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 15.57K | ± 33.60 | ops/s |
| prometheusClassic | 12.17K | ± 1.73K | ops/s |
| openTelemetryClassic | 9.40K | ± 371.74 | ops/s |
| simpleclient | 7.17K | ± 133.20 | ops/s |
| prometheusNative | 4.89K | ± 358.99 | ops/s |
| prometheusClassicSingleThread | 4.55K | ± 33.86 | ops/s |
| openTelemetryBoundClassic | 4.35K | ± 725.03 | ops/s |
| openTelemetryBoundExponential | 1.24K | ± 55.41 | ops/s |
| openTelemetryExponential | 1.18K | ± 77.51 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 36.41K | ± 756.52 | ops/s |
| openMetricsWriteToNull | 36.23K | ± 423.61 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 858.89K | ± 17.47K | ops/s |
| prometheusWriteToByteArray | 814.74K | ± 43.90K | ops/s |
| openMetricsWriteToByteArray | 747.54K | ± 34.46K | ops/s |
| openMetricsWriteToNull | 740.66K | ± 21.04K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.015 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.031 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.019 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.017 | — | — |
| CounterBenchmark.openTelemetryInc | 0.027 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.026 | — | — |
| CounterBenchmark.prometheusAdd | 0.063 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.054 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.055 | — | — |
| CounterBenchmark.simpleclientAdd | 0.088 | — | — |
| CounterBenchmark.simpleclientInc | 0.083 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.083 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.220 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.757 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.100 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.802 | — | — |
| HistogramBenchmark.prometheusClassic | 0.309 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.525 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.616 | — | — |
| HistogramBenchmark.prometheusNative | 417712.811 | — | — |
| HistogramBenchmark.simpleclient | 0.132 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.097 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.097 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18485.334 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18477.334 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      64890.267   ± 3072.806  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      30569.627   ± 2485.603  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      49533.490    ± 164.256  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      55202.041    ± 256.866  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      34798.789   ± 2498.572  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      36659.438    ± 174.538  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      58242.298    ± 105.266  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  734861305.081 ± 1428442.349  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  223635928.806 ± 1125123.088  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      68375.958   ± 2403.537  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  210533054.532 ± 4367505.468  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   98784452.084 ± 661912.449  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      67316.537    ± 129.315  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15      10605.947    ± 129.565  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      11275.062    ± 259.255  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      11226.397    ± 155.673  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       4351.620    ± 725.027  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1243.289     ± 55.410  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       9401.722    ± 371.735  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15       1175.089     ± 77.512  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15      12171.155   ± 1726.394  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      15567.405     ± 33.601  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4549.103     ± 33.864  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       4890.085    ± 358.985  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       7168.205    ± 133.197  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      36227.361    ± 423.612  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      36411.489    ± 756.519  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     747538.191  ± 34458.274  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     740661.651  ± 21035.021  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     814741.989  ± 43895.912  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     858891.064  ± 17473.292  ops/s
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
