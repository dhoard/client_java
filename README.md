# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-30T10:43:44Z
- **Commit:** [`afb3852`](https://github.com/dhoard/client_java/commit/afb3852b8cc784fd25f6c20f43fc64c6745c4881)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 679.19M | ± 13077.40K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 370.15M | ± 563.37K | ops/s |
| prometheusLabelValuesInc | 140.03M | ± 2375.57K | ops/s |
| prometheusLabelValuesIncSingleThread | 67.60M | ± 686.42K | ops/s |
| prometheusInc | 77.05K | ± 242.00 | ops/s |
| prometheusNoLabelsInc | 69.11K | ± 1.20K | ops/s |
| prometheusAdd | 61.16K | ± 1.80K | ops/s |
| codahaleIncNoLabels | 56.58K | ± 103.84 | ops/s |
| openTelemetryBoundInc | 45.26K | ± 500.77 | ops/s |
| openTelemetryBoundAdd | 38.53K | ± 729.79 | ops/s |
| openTelemetryIncNoLabels | 27.93K | ± 113.01 | ops/s |
| openTelemetryInc | 27.41K | ± 134.82 | ops/s |
| openTelemetryAdd | 23.61K | ± 79.40 | ops/s |
| simpleclientInc | 7.70K | ± 30.31 | ops/s |
| simpleclientNoLabelsInc | 7.54K | ± 37.35 | ops/s |
| simpleclientAdd | 7.53K | ± 346.97 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 17.45K | ± 41.99 | ops/s |
| prometheusClassic | 9.73K | ± 131.98 | ops/s |
| prometheusClassicSingleThread | 7.17K | ± 347.80 | ops/s |
| openTelemetryClassic | 6.29K | ± 1.08K | ops/s |
| simpleclient | 5.83K | ± 107.42 | ops/s |
| openTelemetryBoundClassic | 5.38K | ± 453.95 | ops/s |
| prometheusNative | 3.34K | ± 96.25 | ops/s |
| openTelemetryBoundExponential | 950.55 | ± 47.16 | ops/s |
| openTelemetryExponential | 914.72 | ± 29.52 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 40.83K | ± 386.22 | ops/s |
| openMetricsWriteToNull | 40.32K | ± 264.57 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 782.91K | ± 17.42K | ops/s |
| prometheusWriteToByteArray | 748.98K | ± 9.44K | ops/s |
| openMetricsWriteToNull | 711.66K | ± 24.43K | ops/s |
| openMetricsWriteToByteArray | 709.60K | ± 10.72K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.017 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.040 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.024 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.021 | — | — |
| CounterBenchmark.openTelemetryInc | 0.034 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.034 | — | — |
| CounterBenchmark.prometheusAdd | 0.061 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.048 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.053 | — | — |
| CounterBenchmark.simpleclientAdd | 0.125 | — | — |
| CounterBenchmark.simpleclientInc | 0.122 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.125 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.175 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 1.002 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.153 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.035 | — | — |
| HistogramBenchmark.prometheusClassic | 0.381 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.466 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.408 | — | — |
| HistogramBenchmark.prometheusNative | 417713.117 | — | — |
| HistogramBenchmark.simpleclient | 0.161 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.087 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.086 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18504.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18466.668 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      56582.291    ± 103.842  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      23610.637     ± 79.404  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      38527.539    ± 729.791  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      45262.706    ± 500.770  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      27413.450    ± 134.816  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      27933.010    ± 113.010  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      61164.992   ± 1802.591  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  679187928.148 ± 13077396.014  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  370153993.353 ± 563372.170  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      77048.539    ± 242.004  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  140031470.597 ± 2375568.537  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   67597213.412 ± 686424.253  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      69114.991   ± 1197.607  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7531.157    ± 346.969  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7699.622     ± 30.307  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7535.909     ± 37.346  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       5382.286    ± 453.955  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        950.553     ± 47.158  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       6292.068   ± 1084.675  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        914.715     ± 29.521  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       9734.394    ± 131.983  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      17449.737     ± 41.991  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       7167.617    ± 347.799  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3340.806     ± 96.249  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5826.196    ± 107.423  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      40321.708    ± 264.569  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      40829.357    ± 386.223  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     709600.256  ± 10723.341  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     711658.740  ± 24426.465  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     748981.937   ± 9441.984  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     782910.948  ± 17418.776  ops/s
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
