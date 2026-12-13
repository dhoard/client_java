# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-13T17:05:55Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 339.11M | ± 4357.42K | ops/s |
| prometheusLabelValuesInc | 174.54M | ± 484.52K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 123.68M | ± 178.35K | ops/s |
| prometheusLabelValuesIncSingleThread | 83.51M | ± 259.60K | ops/s |
| prometheusAdd | 34.16K | ± 497.87 | ops/s |
| openTelemetryBoundInc | 33.63K | ± 932.03 | ops/s |
| prometheusInc | 33.18K | ± 319.77 | ops/s |
| codahaleIncNoLabels | 33.14K | ± 1.55K | ops/s |
| openTelemetryBoundAdd | 33.04K | ± 329.52 | ops/s |
| prometheusNoLabelsInc | 32.77K | ± 1.36K | ops/s |
| openTelemetryIncNoLabels | 29.97K | ± 50.82 | ops/s |
| openTelemetryInc | 29.30K | ± 251.12 | ops/s |
| openTelemetryAdd | 25.50K | ± 152.36 | ops/s |
| simpleclientAdd | 7.55K | ± 83.19 | ops/s |
| simpleclientInc | 7.55K | ± 97.07 | ops/s |
| simpleclientNoLabelsInc | 7.55K | ± 34.62 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 8.51K | ± 13.69 | ops/s |
| simpleclient | 5.28K | ± 21.19 | ops/s |
| prometheusClassicSingleThread | 4.25K | ± 16.00 | ops/s |
| prometheusClassic | 3.75K | ± 530.69 | ops/s |
| openTelemetryClassic | 2.83K | ± 794.66 | ops/s |
| openTelemetryBoundClassic | 2.38K | ± 1.08K | ops/s |
| prometheusNative | 1.81K | ± 116.60 | ops/s |
| openTelemetryBoundExponential | 393.99 | ± 26.00 | ops/s |
| openTelemetryExponential | 367.68 | ± 31.15 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 25.72K | ± 71.10 | ops/s |
| prometheusWriteToNull | 25.67K | ± 63.31 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 444.71K | ± 2.82K | ops/s |
| prometheusWriteToByteArray | 442.84K | ± 3.85K | ops/s |
| openMetricsWriteToNull | 412.55K | ± 3.04K | ops/s |
| openMetricsWriteToByteArray | 408.81K | ± 1.96K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.028 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.037 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.029 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.028 | — | — |
| CounterBenchmark.openTelemetryInc | 0.032 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.031 | — | — |
| CounterBenchmark.prometheusAdd | 0.111 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.114 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.114 | — | — |
| CounterBenchmark.simpleclientAdd | 0.124 | — | — |
| CounterBenchmark.simpleclientInc | 0.124 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.125 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.456 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 2.406 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.357 | — | — |
| HistogramBenchmark.openTelemetryExponential | 2.569 | — | — |
| HistogramBenchmark.prometheusClassic | 1.003 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.957 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.659 | — | — |
| HistogramBenchmark.prometheusNative | 417714.053 | — | — |
| HistogramBenchmark.simpleclient | 0.180 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.137 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.137 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18466.668 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18466.668 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      33136.177   ± 1545.526  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      25502.223    ± 152.360  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      33044.865    ± 329.522  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      33625.030    ± 932.025  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      29303.640    ± 251.124  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      29965.254     ± 50.818  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34161.870    ± 497.869  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  339109253.896 ± 4357419.400  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  123678946.396 ± 178349.751  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33184.075    ± 319.774  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  174539047.496 ± 484518.462  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   83505958.648 ± 259600.295  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32768.217   ± 1363.207  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7550.395     ± 83.185  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7547.125     ± 97.071  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7545.704     ± 34.620  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2380.893   ± 1076.097  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        393.992     ± 26.003  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       2826.989    ± 794.655  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        367.677     ± 31.146  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3746.597    ± 530.691  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       8508.993     ± 13.688  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4248.416     ± 15.999  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1810.826    ± 116.603  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5278.347     ± 21.187  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      25723.399     ± 71.099  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      25665.221     ± 63.306  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     408805.135   ± 1963.473  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     412550.908   ± 3039.002  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     442835.479   ± 3845.986  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     444708.158   ± 2816.203  ops/s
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
