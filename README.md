# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2027-01-01T10:56:47Z
- **Commit:** [`afb3852`](https://github.com/dhoard/client_java/commit/afb3852b8cc784fd25f6c20f43fc64c6745c4881)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 546.24M | ± 12491.28K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.41M | ± 560.12K | ops/s |
| prometheusLabelValuesInc | 117.67M | ± 2053.47K | ops/s |
| prometheusLabelValuesIncSingleThread | 58.04M | ± 1346.39K | ops/s |
| prometheusInc | 64.53K | ± 1.68K | ops/s |
| prometheusNoLabelsInc | 56.23K | ± 4.33K | ops/s |
| prometheusAdd | 51.20K | ± 676.87 | ops/s |
| codahaleIncNoLabels | 48.32K | ± 1.38K | ops/s |
| openTelemetryBoundInc | 37.95K | ± 688.54 | ops/s |
| openTelemetryBoundAdd | 31.56K | ± 446.85 | ops/s |
| openTelemetryInc | 22.66K | ± 293.97 | ops/s |
| openTelemetryIncNoLabels | 22.65K | ± 724.38 | ops/s |
| openTelemetryAdd | 18.64K | ± 388.94 | ops/s |
| simpleclientInc | 6.57K | ± 112.84 | ops/s |
| simpleclientNoLabelsInc | 6.32K | ± 103.70 | ops/s |
| simpleclientAdd | 6.32K | ± 189.77 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 11.94K | ± 156.27 | ops/s |
| prometheusClassic | 7.60K | ± 952.01 | ops/s |
| openTelemetryBoundClassic | 6.62K | ± 1.13K | ops/s |
| openTelemetryClassic | 4.59K | ± 838.69 | ops/s |
| prometheusClassicSingleThread | 4.47K | ± 69.21 | ops/s |
| simpleclient | 4.43K | ± 63.84 | ops/s |
| prometheusNative | 2.85K | ± 246.57 | ops/s |
| openTelemetryBoundExponential | 1.09K | ± 24.59 | ops/s |
| openTelemetryExponential | 960.89 | ± 14.08 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 30.75K | ± 678.82 | ops/s |
| prometheusWriteToNull | 30.60K | ± 740.66 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 516.81K | ± 6.50K | ops/s |
| prometheusWriteToByteArray | 511.74K | ± 4.92K | ops/s |
| openMetricsWriteToNull | 498.87K | ± 7.43K | ops/s |
| openMetricsWriteToByteArray | 494.47K | ± 3.42K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.019 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.050 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.030 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.041 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.041 | — | — |
| CounterBenchmark.prometheusAdd | 0.072 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.057 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.066 | — | — |
| CounterBenchmark.simpleclientAdd | 0.148 | — | — |
| CounterBenchmark.simpleclientInc | 0.142 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.148 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.146 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.859 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.210 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.979 | — | — |
| HistogramBenchmark.prometheusClassic | 0.492 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.680 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.653 | — | — |
| HistogramBenchmark.prometheusNative | 417713.303 | — | — |
| HistogramBenchmark.simpleclient | 0.213 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.115 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.115 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18485.335 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18485.335 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      48317.063   ± 1378.328  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      18642.503    ± 388.942  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31564.804    ± 446.854  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37952.823    ± 688.537  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      22656.385    ± 293.969  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      22653.024    ± 724.384  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51203.273    ± 676.874  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  546237530.554 ± 12491280.064  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334408163.502 ± 560117.837  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      64532.747   ± 1678.549  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  117666192.160 ± 2053468.932  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   58039408.945 ± 1346394.164  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56232.558   ± 4325.133  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6315.370    ± 189.773  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6573.142    ± 112.838  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6321.239    ± 103.700  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       6624.188   ± 1125.623  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1092.219     ± 24.587  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4587.399    ± 838.693  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        960.889     ± 14.076  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7595.849    ± 952.011  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      11940.704    ± 156.270  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4465.749     ± 69.209  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2852.804    ± 246.571  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4430.785     ± 63.842  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      30748.474    ± 678.818  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30599.406    ± 740.661  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     494471.240   ± 3415.141  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     498874.873   ± 7432.469  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     511736.697   ± 4921.222  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     516809.551   ± 6504.047  ops/s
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
