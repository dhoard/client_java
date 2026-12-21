# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-21T09:57:48Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 696.59M | ± 10641.47K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 216.60M | ± 2469.22K | ops/s |
| prometheusLabelValuesInc | 198.33M | ± 3818.07K | ops/s |
| prometheusLabelValuesIncSingleThread | 92.51M | ± 963.26K | ops/s |
| prometheusInc | 67.87K | ± 1.26K | ops/s |
| prometheusNoLabelsInc | 63.85K | ± 555.61 | ops/s |
| codahaleIncNoLabels | 58.02K | ± 1.02K | ops/s |
| prometheusAdd | 55.17K | ± 329.77 | ops/s |
| openTelemetryBoundInc | 51.85K | ± 514.81 | ops/s |
| openTelemetryBoundAdd | 46.73K | ± 232.91 | ops/s |
| openTelemetryIncNoLabels | 35.05K | ± 1.14K | ops/s |
| openTelemetryInc | 34.43K | ± 543.18 | ops/s |
| openTelemetryAdd | 28.23K | ± 1.41K | ops/s |
| simpleclientInc | 10.87K | ± 98.62 | ops/s |
| simpleclientNoLabelsInc | 10.54K | ± 285.24 | ops/s |
| simpleclientAdd | 10.25K | ± 244.27 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 14.76K | ± 106.51 | ops/s |
| prometheusClassic | 9.93K | ± 153.51 | ops/s |
| openTelemetryClassic | 6.89K | ± 1.84K | ops/s |
| simpleclient | 6.78K | ± 85.49 | ops/s |
| prometheusNative | 4.98K | ± 84.16 | ops/s |
| prometheusClassicSingleThread | 4.40K | ± 67.84 | ops/s |
| openTelemetryBoundClassic | 4.21K | ± 336.92 | ops/s |
| openTelemetryBoundExponential | 1.12K | ± 13.46 | ops/s |
| openTelemetryExponential | 1.03K | ± 13.64 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 35.07K | ± 972.04 | ops/s |
| openMetricsWriteToNull | 34.38K | ± 444.11 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 848.93K | ± 24.73K | ops/s |
| prometheusWriteToByteArray | 776.71K | ± 72.50K | ops/s |
| openMetricsWriteToByteArray | 751.51K | ± 42.80K | ops/s |
| openMetricsWriteToNull | 713.68K | ± 41.01K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.016 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.033 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.020 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.018 | — | — |
| CounterBenchmark.openTelemetryInc | 0.027 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.027 | — | — |
| CounterBenchmark.prometheusAdd | 0.067 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.054 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.058 | — | — |
| CounterBenchmark.simpleclientAdd | 0.092 | — | — |
| CounterBenchmark.simpleclientInc | 0.087 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.090 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.227 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.846 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.145 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.917 | — | — |
| HistogramBenchmark.prometheusClassic | 0.374 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.534 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.630 | — | — |
| HistogramBenchmark.prometheusNative | 417712.758 | — | — |
| HistogramBenchmark.simpleclient | 0.140 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.102 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.101 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18485.334 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18466.667 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      58015.189   ± 1017.246  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      28229.683   ± 1406.734  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      46726.080    ± 232.905  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      51851.862    ± 514.813  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      34428.649    ± 543.178  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      35054.712   ± 1138.958  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      55169.156    ± 329.769  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  696585638.200 ± 10641470.579  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  216598121.547 ± 2469217.373  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      67873.392   ± 1259.814  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  198329882.219 ± 3818073.431  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   92512166.913 ± 963259.602  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      63849.028    ± 555.609  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15      10254.781    ± 244.275  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      10866.194     ± 98.616  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      10536.700    ± 285.244  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       4214.812    ± 336.917  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1118.433     ± 13.458  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       6891.781   ± 1844.057  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15       1030.752     ± 13.636  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       9925.644    ± 153.512  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      14762.130    ± 106.506  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4400.589     ± 67.839  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       4982.496     ± 84.155  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       6782.574     ± 85.491  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34380.010    ± 444.110  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      35070.040    ± 972.043  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     751510.550  ± 42804.866  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     713679.960  ± 41006.039  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     776710.737  ± 72501.167  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     848929.219  ± 24728.358  ops/s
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
