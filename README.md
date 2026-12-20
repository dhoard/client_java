# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-20T09:13:54Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** Intel(R) Xeon(R) 6973P-C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 306.74M | ± 3683.22K | ops/s |
| prometheusLabelValuesInc | 149.70M | ± 1531.06K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 114.06M | ± 112.59K | ops/s |
| prometheusLabelValuesIncSingleThread | 57.93M | ± 510.74K | ops/s |
| prometheusAdd | 31.10K | ± 222.73 | ops/s |
| prometheusInc | 30.78K | ± 687.72 | ops/s |
| prometheusNoLabelsInc | 30.76K | ± 1.14K | ops/s |
| openTelemetryBoundInc | 30.58K | ± 239.75 | ops/s |
| openTelemetryBoundAdd | 30.30K | ± 407.87 | ops/s |
| codahaleIncNoLabels | 30.30K | ± 1.81K | ops/s |
| openTelemetryIncNoLabels | 27.17K | ± 216.31 | ops/s |
| openTelemetryInc | 26.48K | ± 158.64 | ops/s |
| openTelemetryAdd | 23.06K | ± 358.20 | ops/s |
| simpleclientNoLabelsInc | 7.79K | ± 60.54 | ops/s |
| simpleclientInc | 7.74K | ± 22.15 | ops/s |
| simpleclientAdd | 7.67K | ± 159.25 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 7.76K | ± 22.53 | ops/s |
| simpleclient | 5.18K | ± 68.96 | ops/s |
| prometheusClassicSingleThread | 3.91K | ± 38.96 | ops/s |
| prometheusClassic | 3.25K | ± 1.28K | ops/s |
| openTelemetryBoundClassic | 2.78K | ± 2.17K | ops/s |
| openTelemetryClassic | 2.54K | ± 550.66 | ops/s |
| prometheusNative | 1.98K | ± 189.35 | ops/s |
| openTelemetryBoundExponential | 575.74 | ± 17.09 | ops/s |
| openTelemetryExponential | 524.93 | ± 28.97 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 23.09K | ± 68.29 | ops/s |
| prometheusWriteToNull | 23.03K | ± 191.81 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToByteArray | 325.95K | ± 2.43K | ops/s |
| prometheusWriteToNull | 325.11K | ± 1.87K | ops/s |
| openMetricsWriteToNull | 309.43K | ± 2.81K | ops/s |
| openMetricsWriteToByteArray | 303.65K | ± 2.17K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.031 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.041 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.031 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.031 | — | — |
| CounterBenchmark.openTelemetryInc | 0.035 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.035 | — | — |
| CounterBenchmark.prometheusAdd | 0.120 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.122 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.122 | — | — |
| CounterBenchmark.simpleclientAdd | 0.123 | — | — |
| CounterBenchmark.simpleclientInc | 0.121 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.121 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.434 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 1.636 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.389 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.796 | — | — |
| HistogramBenchmark.prometheusClassic | 1.249 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 1.058 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.742 | — | — |
| HistogramBenchmark.prometheusNative | 417713.913 | — | — |
| HistogramBenchmark.simpleclient | 0.183 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.153 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.153 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18496.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18485.335 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      30298.113   ± 1813.683  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      23063.717    ± 358.196  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      30304.707    ± 407.865  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      30583.054    ± 239.748  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      26484.019    ± 158.644  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      27169.723    ± 216.312  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      31096.455    ± 222.735  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  306741888.520 ± 3683217.072  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  114062004.155 ± 112592.353  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      30783.068    ± 687.718  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  149698090.035 ± 1531062.131  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   57933767.605 ± 510741.031  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      30763.608   ± 1139.405  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7671.616    ± 159.249  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7739.022     ± 22.151  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7790.886     ± 60.537  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2781.622   ± 2165.230  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        575.736     ± 17.091  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       2535.711    ± 550.656  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        524.928     ± 28.968  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3250.979   ± 1279.643  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       7762.989     ± 22.527  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       3913.173     ± 38.956  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1980.211    ± 189.352  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5179.434     ± 68.957  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      23088.019     ± 68.287  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      23025.774    ± 191.815  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     303646.282   ± 2174.006  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     309428.206   ± 2814.738  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     325949.019   ± 2434.782  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     325114.184   ± 1866.460  ops/s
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
