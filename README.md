# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-22T10:55:02Z
- **Commit:** [`3ea508f`](https://github.com/dhoard/client_java/commit/3ea508f61ddaa1f8b43266e3bf378d7f60e14f25)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 678.34M | ± 17944.60K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 370.31M | ± 748.09K | ops/s |
| prometheusLabelValuesInc | 141.11M | ± 972.68K | ops/s |
| prometheusLabelValuesIncSingleThread | 68.34M | ± 202.63K | ops/s |
| prometheusInc | 74.32K | ± 2.59K | ops/s |
| prometheusNoLabelsInc | 66.90K | ± 671.38 | ops/s |
| prometheusAdd | 62.88K | ± 806.79 | ops/s |
| codahaleIncNoLabels | 56.98K | ± 143.75 | ops/s |
| openTelemetryBoundInc | 44.97K | ± 489.59 | ops/s |
| openTelemetryBoundAdd | 39.35K | ± 144.41 | ops/s |
| openTelemetryIncNoLabels | 27.82K | ± 752.53 | ops/s |
| openTelemetryInc | 27.69K | ± 160.23 | ops/s |
| openTelemetryAdd | 24.33K | ± 424.60 | ops/s |
| simpleclientInc | 7.91K | ± 20.49 | ops/s |
| simpleclientNoLabelsInc | 7.61K | ± 169.23 | ops/s |
| simpleclientAdd | 7.55K | ± 116.17 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 17.50K | ± 68.77 | ops/s |
| prometheusClassic | 8.02K | ± 2.06K | ops/s |
| prometheusClassicSingleThread | 7.20K | ± 19.24 | ops/s |
| openTelemetryClassic | 6.67K | ± 1.11K | ops/s |
| simpleclient | 5.58K | ± 64.91 | ops/s |
| openTelemetryBoundClassic | 5.36K | ± 1.71K | ops/s |
| prometheusNative | 3.40K | ± 163.70 | ops/s |
| openTelemetryBoundExponential | 913.89 | ± 22.39 | ops/s |
| openTelemetryExponential | 840.61 | ± 52.52 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 40.76K | ± 222.06 | ops/s |
| openMetricsWriteToNull | 40.37K | ± 247.55 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 774.18K | ± 12.41K | ops/s |
| prometheusWriteToByteArray | 771.39K | ± 17.48K | ops/s |
| openMetricsWriteToNull | 723.31K | ± 11.97K | ops/s |
| openMetricsWriteToByteArray | 714.59K | ± 14.33K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.017 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.039 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.024 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.021 | — | — |
| CounterBenchmark.openTelemetryInc | 0.034 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.034 | — | — |
| CounterBenchmark.prometheusAdd | 0.059 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.050 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.055 | — | — |
| CounterBenchmark.simpleclientAdd | 0.124 | — | — |
| CounterBenchmark.simpleclientInc | 0.119 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.124 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.188 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 1.034 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.145 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.123 | — | — |
| HistogramBenchmark.prometheusClassic | 0.496 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.467 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.406 | — | — |
| HistogramBenchmark.prometheusNative | 417696.078 | — | — |
| HistogramBenchmark.simpleclient | 0.169 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.087 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.086 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18448.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18504.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      56981.987    ± 143.754  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      24330.020    ± 424.598  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      39347.633    ± 144.408  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      44969.530    ± 489.591  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      27686.992    ± 160.229  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      27821.200    ± 752.527  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62875.516    ± 806.786  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  678335852.480 ± 17944595.535  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  370313285.481 ± 748089.327  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      74322.897   ± 2585.131  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  141112054.386 ± 972682.040  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   68335804.949 ± 202632.747  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66901.227    ± 671.378  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7547.154    ± 116.166  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7912.292     ± 20.494  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7613.351    ± 169.229  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       5364.716   ± 1708.776  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        913.885     ± 22.393  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       6665.883   ± 1109.570  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        840.610     ± 52.521  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       8018.786   ± 2056.706  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      17500.209     ± 68.771  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       7199.072     ± 19.243  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3399.799    ± 163.703  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5579.627     ± 64.915  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      40373.614    ± 247.553  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      40762.059    ± 222.060  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     714594.978  ± 14334.366  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     723311.353  ± 11973.801  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     771394.568  ± 17484.236  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     774184.112  ± 12410.791  ops/s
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
