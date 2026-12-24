# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-24T09:56:52Z
- **Commit:** [`1431ebb`](https://github.com/dhoard/client_java/commit/1431ebb64aa19e868efa76eba60925f9d392d81a)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 557.63M | ± 9790.93K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 329.69M | ± 11194.60K | ops/s |
| prometheusLabelValuesInc | 114.04M | ± 3209.02K | ops/s |
| prometheusLabelValuesIncSingleThread | 56.45M | ± 3089.38K | ops/s |
| prometheusInc | 64.12K | ± 1.80K | ops/s |
| prometheusNoLabelsInc | 54.25K | ± 2.35K | ops/s |
| prometheusAdd | 50.18K | ± 1.34K | ops/s |
| codahaleIncNoLabels | 49.81K | ± 993.28 | ops/s |
| openTelemetryBoundInc | 37.58K | ± 875.05 | ops/s |
| openTelemetryBoundAdd | 31.42K | ± 803.15 | ops/s |
| openTelemetryInc | 22.47K | ± 437.45 | ops/s |
| openTelemetryIncNoLabels | 21.50K | ± 448.60 | ops/s |
| openTelemetryAdd | 18.39K | ± 478.25 | ops/s |
| simpleclientInc | 6.63K | ± 133.33 | ops/s |
| simpleclientNoLabelsInc | 6.35K | ± 110.06 | ops/s |
| simpleclientAdd | 6.30K | ± 193.11 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 11.96K | ± 240.07 | ops/s |
| prometheusClassic | 7.49K | ± 1.09K | ops/s |
| openTelemetryClassic | 5.01K | ± 922.25 | ops/s |
| prometheusClassicSingleThread | 4.51K | ± 30.32 | ops/s |
| simpleclient | 4.42K | ± 107.81 | ops/s |
| openTelemetryBoundClassic | 3.67K | ± 494.39 | ops/s |
| prometheusNative | 2.72K | ± 238.78 | ops/s |
| openTelemetryBoundExponential | 1.11K | ± 17.81 | ops/s |
| openTelemetryExponential | 989.07 | ± 95.91 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 29.91K | ± 999.59 | ops/s |
| prometheusWriteToNull | 29.82K | ± 216.90 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 525.84K | ± 3.90K | ops/s |
| prometheusWriteToByteArray | 515.22K | ± 3.00K | ops/s |
| openMetricsWriteToByteArray | 502.40K | ± 6.52K | ops/s |
| openMetricsWriteToNull | 502.17K | ± 2.05K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.019 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.051 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.030 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.042 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.044 | — | — |
| CounterBenchmark.prometheusAdd | 0.073 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.057 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.068 | — | — |
| CounterBenchmark.simpleclientAdd | 0.148 | — | — |
| CounterBenchmark.simpleclientInc | 0.141 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.148 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.261 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.845 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.195 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.954 | — | — |
| HistogramBenchmark.prometheusClassic | 0.498 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.679 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.645 | — | — |
| HistogramBenchmark.prometheusNative | 417713.368 | — | — |
| HistogramBenchmark.simpleclient | 0.213 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.118 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.118 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18485.335 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18458.668 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      49805.718    ± 993.278  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      18392.596    ± 478.252  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31416.712    ± 803.150  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37578.603    ± 875.046  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      22473.689    ± 437.447  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      21503.716    ± 448.598  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      50182.920   ± 1336.080  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  557626831.936 ± 9790931.445  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  329686218.898 ± 11194602.762  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      64117.320   ± 1795.308  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  114043694.710 ± 3209022.174  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   56448796.805 ± 3089382.482  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      54250.142   ± 2345.055  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6301.690    ± 193.112  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6627.668    ± 133.334  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6350.252    ± 110.061  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       3665.173    ± 494.386  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1109.242     ± 17.812  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       5010.198    ± 922.252  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        989.070     ± 95.906  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7485.659   ± 1089.139  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      11957.412    ± 240.066  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4512.507     ± 30.318  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2716.821    ± 238.775  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4420.799    ± 107.811  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      29911.815    ± 999.591  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      29820.968    ± 216.901  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     502397.446   ± 6520.123  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     502167.579   ± 2049.392  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     515222.837   ± 2996.129  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     525838.114   ± 3904.695  ops/s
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
