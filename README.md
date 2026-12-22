# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-22T10:04:07Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 665.44M | ± 8747.77K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 214.43M | ± 2978.61K | ops/s |
| prometheusLabelValuesInc | 199.81M | ± 2745.63K | ops/s |
| prometheusLabelValuesIncSingleThread | 91.92M | ± 1065.84K | ops/s |
| prometheusInc | 66.69K | ± 836.00 | ops/s |
| prometheusNoLabelsInc | 62.93K | ± 707.04 | ops/s |
| codahaleIncNoLabels | 59.56K | ± 690.56 | ops/s |
| prometheusAdd | 56.94K | ± 3.00K | ops/s |
| openTelemetryBoundInc | 51.91K | ± 402.75 | ops/s |
| openTelemetryBoundAdd | 45.59K | ± 523.12 | ops/s |
| openTelemetryIncNoLabels | 34.05K | ± 634.07 | ops/s |
| openTelemetryInc | 32.93K | ± 1.48K | ops/s |
| openTelemetryAdd | 27.53K | ± 851.14 | ops/s |
| simpleclientInc | 10.62K | ± 197.76 | ops/s |
| simpleclientNoLabelsInc | 10.45K | ± 149.49 | ops/s |
| simpleclientAdd | 10.10K | ± 245.86 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 14.69K | ± 100.86 | ops/s |
| prometheusClassic | 7.36K | ± 2.70K | ops/s |
| simpleclient | 6.69K | ± 163.01 | ops/s |
| openTelemetryClassic | 6.65K | ± 1.37K | ops/s |
| prometheusNative | 4.55K | ± 265.44 | ops/s |
| prometheusClassicSingleThread | 4.28K | ± 47.84 | ops/s |
| openTelemetryBoundClassic | 3.81K | ± 245.16 | ops/s |
| openTelemetryBoundExponential | 1.06K | ± 20.14 | ops/s |
| openTelemetryExponential | 990.90 | ± 46.39 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 34.20K | ± 646.68 | ops/s |
| openMetricsWriteToNull | 34.16K | ± 467.82 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToByteArray | 780.95K | ± 50.00K | ops/s |
| openMetricsWriteToNull | 742.22K | ± 46.99K | ops/s |
| prometheusWriteToNull | 738.15K | ± 12.40K | ops/s |
| openMetricsWriteToByteArray | 681.78K | ± 19.24K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.016 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.034 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.021 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.018 | — | — |
| CounterBenchmark.openTelemetryInc | 0.029 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.028 | — | — |
| CounterBenchmark.prometheusAdd | 0.065 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.055 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.058 | — | — |
| CounterBenchmark.simpleclientAdd | 0.094 | — | — |
| CounterBenchmark.simpleclientInc | 0.089 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.090 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.252 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.893 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.147 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.956 | — | — |
| HistogramBenchmark.prometheusClassic | 0.546 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.551 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.654 | — | — |
| HistogramBenchmark.prometheusNative | 417712.860 | — | — |
| HistogramBenchmark.simpleclient | 0.142 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.103 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.103 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18485.334 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18504.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      59556.751    ± 690.557  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      27528.512    ± 851.144  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      45586.458    ± 523.118  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      51906.923    ± 402.751  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      32925.117   ± 1482.398  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      34046.871    ± 634.072  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      56938.566   ± 2996.784  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  665444405.177 ± 8747765.723  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  214434029.822 ± 2978609.843  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66693.915    ± 835.999  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  199814206.710 ± 2745632.826  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   91915403.089 ± 1065840.032  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      62932.839    ± 707.041  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15      10095.225    ± 245.864  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      10623.765    ± 197.764  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      10447.568    ± 149.494  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       3811.941    ± 245.157  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1058.405     ± 20.138  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       6652.339   ± 1368.050  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        990.903     ± 46.395  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7359.884   ± 2701.128  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      14689.715    ± 100.861  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4282.832     ± 47.844  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       4550.219    ± 265.444  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       6693.796    ± 163.014  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34157.179    ± 467.819  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34201.421    ± 646.680  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     681783.504  ± 19238.074  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     742217.770  ± 46989.690  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     780948.869  ± 50003.747  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     738150.768  ± 12400.004  ops/s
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
