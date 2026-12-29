# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-29T10:52:08Z
- **Commit:** [`afb3852`](https://github.com/dhoard/client_java/commit/afb3852b8cc784fd25f6c20f43fc64c6745c4881)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** Intel(R) Xeon(R) 6973P-C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 347.53M | ± 7730.90K | ops/s |
| prometheusLabelValuesInc | 168.82M | ± 1073.58K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 127.59M | ± 3016.57K | ops/s |
| prometheusLabelValuesIncSingleThread | 63.73M | ± 372.65K | ops/s |
| prometheusNoLabelsInc | 35.67K | ± 532.90 | ops/s |
| openTelemetryBoundInc | 34.50K | ± 786.64 | ops/s |
| prometheusInc | 34.24K | ± 358.44 | ops/s |
| prometheusAdd | 34.15K | ± 362.98 | ops/s |
| codahaleIncNoLabels | 34.14K | ± 1.33K | ops/s |
| openTelemetryBoundAdd | 33.84K | ± 1.01K | ops/s |
| openTelemetryIncNoLabels | 29.49K | ± 515.79 | ops/s |
| openTelemetryInc | 29.15K | ± 456.06 | ops/s |
| openTelemetryAdd | 25.08K | ± 430.06 | ops/s |
| simpleclientInc | 8.74K | ± 266.77 | ops/s |
| simpleclientNoLabelsInc | 8.65K | ± 268.83 | ops/s |
| simpleclientAdd | 8.64K | ± 319.69 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 8.91K | ± 171.19 | ops/s |
| simpleclient | 5.76K | ± 110.63 | ops/s |
| prometheusClassicSingleThread | 4.41K | ± 80.60 | ops/s |
| prometheusClassic | 3.13K | ± 783.73 | ops/s |
| openTelemetryClassic | 3.05K | ± 622.89 | ops/s |
| prometheusNative | 2.30K | ± 161.25 | ops/s |
| openTelemetryBoundClassic | 1.48K | ± 75.42 | ops/s |
| openTelemetryBoundExponential | 596.64 | ± 7.36 | ops/s |
| openTelemetryExponential | 544.22 | ± 33.75 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 25.63K | ± 694.59 | ops/s |
| openMetricsWriteToNull | 25.08K | ± 947.06 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToByteArray | 347.04K | ± 2.13K | ops/s |
| prometheusWriteToNull | 344.75K | ± 2.91K | ops/s |
| openMetricsWriteToNull | 327.74K | ± 2.96K | ops/s |
| openMetricsWriteToByteArray | 323.61K | ± 3.42K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.028 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.037 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.028 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.027 | — | — |
| CounterBenchmark.openTelemetryInc | 0.032 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.032 | — | — |
| CounterBenchmark.prometheusAdd | 0.111 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.110 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.105 | — | — |
| CounterBenchmark.simpleclientAdd | 0.109 | — | — |
| CounterBenchmark.simpleclientInc | 0.108 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.109 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.637 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 1.583 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.322 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.739 | — | — |
| HistogramBenchmark.prometheusClassic | 1.257 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.913 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.632 | — | — |
| HistogramBenchmark.prometheusNative | 335793.647 | — | — |
| HistogramBenchmark.simpleclient | 0.164 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.141 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.138 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18466.669 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18504.002 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      34137.639   ± 1329.733  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      25083.972    ± 430.057  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      33842.202   ± 1012.757  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      34499.053    ± 786.641  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      29150.949    ± 456.059  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      29489.590    ± 515.787  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34153.545    ± 362.976  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  347530350.590 ± 7730903.262  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  127589030.748 ± 3016567.756  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      34243.013    ± 358.439  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  168819739.938 ± 1073575.386  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   63734009.097 ± 372652.138  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      35666.228    ± 532.899  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       8639.612    ± 319.686  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       8738.804    ± 266.775  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       8653.615    ± 268.834  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       1483.655     ± 75.424  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        596.642      ± 7.358  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       3045.314    ± 622.887  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        544.219     ± 33.755  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3125.419    ± 783.727  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       8909.671    ± 171.189  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4411.189     ± 80.604  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2295.971    ± 161.250  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5764.116    ± 110.627  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      25082.841    ± 947.056  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      25631.185    ± 694.589  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     323613.674   ± 3417.436  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     327739.089   ± 2956.533  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     347041.616   ± 2133.352  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     344749.481   ± 2910.417  ops/s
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
