# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-07T12:36:48Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 546.40M | ± 7471.32K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.50M | ± 619.47K | ops/s |
| prometheusLabelValuesInc | 115.53M | ± 1765.34K | ops/s |
| prometheusLabelValuesIncSingleThread | 58.29M | ± 304.91K | ops/s |
| prometheusInc | 66.57K | ± 1.11K | ops/s |
| prometheusNoLabelsInc | 55.67K | ± 1.05K | ops/s |
| prometheusAdd | 49.61K | ± 2.57K | ops/s |
| codahaleIncNoLabels | 47.96K | ± 1.66K | ops/s |
| openTelemetryBoundInc | 37.91K | ± 675.18 | ops/s |
| openTelemetryBoundAdd | 31.66K | ± 542.24 | ops/s |
| openTelemetryIncNoLabels | 23.32K | ± 1.17K | ops/s |
| openTelemetryInc | 22.84K | ± 426.38 | ops/s |
| openTelemetryAdd | 19.45K | ± 348.05 | ops/s |
| simpleclientInc | 6.59K | ± 98.60 | ops/s |
| simpleclientNoLabelsInc | 6.44K | ± 144.90 | ops/s |
| simpleclientAdd | 6.35K | ± 204.24 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 11.98K | ± 191.63 | ops/s |
| prometheusClassic | 6.05K | ± 1.83K | ops/s |
| openTelemetryClassic | 5.00K | ± 1.04K | ops/s |
| openTelemetryBoundClassic | 4.55K | ± 2.17K | ops/s |
| prometheusClassicSingleThread | 4.53K | ± 17.65 | ops/s |
| simpleclient | 4.47K | ± 84.67 | ops/s |
| prometheusNative | 3.03K | ± 213.79 | ops/s |
| openTelemetryBoundExponential | 1.08K | ± 61.66 | ops/s |
| openTelemetryExponential | 958.20 | ± 60.84 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 30.78K | ± 677.49 | ops/s |
| openMetricsWriteToNull | 30.18K | ± 1.27K | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 497.36K | ± 7.60K | ops/s |
| prometheusWriteToByteArray | 491.78K | ± 3.39K | ops/s |
| openMetricsWriteToNull | 486.15K | ± 6.19K | ops/s |
| openMetricsWriteToByteArray | 474.74K | ± 7.82K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.020 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.048 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.030 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.041 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.040 | — | — |
| CounterBenchmark.prometheusAdd | 0.075 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.055 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.066 | — | — |
| CounterBenchmark.simpleclientAdd | 0.148 | — | — |
| CounterBenchmark.simpleclientInc | 0.142 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.145 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.239 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.866 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.197 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.982 | — | — |
| HistogramBenchmark.prometheusClassic | 0.661 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.677 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.645 | — | — |
| HistogramBenchmark.prometheusNative | 335654.038 | — | — |
| HistogramBenchmark.simpleclient | 0.209 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.117 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.115 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18477.335 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18477.335 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      47962.967   ± 1656.534  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19445.106    ± 348.053  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31658.971    ± 542.241  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37907.772    ± 675.180  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      22837.881    ± 426.383  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      23319.206   ± 1167.576  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      49607.900   ± 2568.718  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  546397562.812 ± 7471324.482  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334498743.060 ± 619471.223  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66569.747   ± 1110.292  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  115531432.472 ± 1765336.166  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   58291487.600 ± 304910.376  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      55668.373   ± 1054.077  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6350.195    ± 204.238  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6594.730     ± 98.598  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6439.870    ± 144.903  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       4546.666   ± 2174.925  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1083.229     ± 61.663  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4999.732   ± 1040.583  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        958.196     ± 60.844  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6046.675   ± 1831.737  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      11982.340    ± 191.631  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4525.755     ± 17.653  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3030.255    ± 213.787  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4466.591     ± 84.672  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      30183.506   ± 1270.740  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30784.548    ± 677.486  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     474740.182   ± 7823.154  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     486154.692   ± 6185.243  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     491784.420   ± 3386.311  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     497355.505   ± 7600.121  ops/s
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
