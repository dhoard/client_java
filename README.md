# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-05T11:52:32Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 693.03M | ± 20027.76K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 370.54M | ± 326.83K | ops/s |
| prometheusLabelValuesInc | 138.60M | ± 3387.63K | ops/s |
| prometheusLabelValuesIncSingleThread | 68.28M | ± 327.05K | ops/s |
| prometheusInc | 76.84K | ± 639.45 | ops/s |
| prometheusNoLabelsInc | 65.87K | ± 572.07 | ops/s |
| prometheusAdd | 62.93K | ± 994.73 | ops/s |
| codahaleIncNoLabels | 55.58K | ± 1.52K | ops/s |
| openTelemetryBoundInc | 44.53K | ± 174.88 | ops/s |
| openTelemetryBoundAdd | 38.41K | ± 52.70 | ops/s |
| openTelemetryInc | 27.38K | ± 418.42 | ops/s |
| openTelemetryIncNoLabels | 27.36K | ± 625.00 | ops/s |
| openTelemetryAdd | 24.38K | ± 317.51 | ops/s |
| simpleclientInc | 7.93K | ± 13.85 | ops/s |
| simpleclientNoLabelsInc | 7.55K | ± 35.51 | ops/s |
| simpleclientAdd | 7.47K | ± 265.42 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 17.30K | ± 367.41 | ops/s |
| prometheusClassic | 10.48K | ± 1.77K | ops/s |
| prometheusClassicSingleThread | 7.19K | ± 17.63 | ops/s |
| openTelemetryClassic | 6.38K | ± 1.13K | ops/s |
| simpleclient | 5.74K | ± 54.91 | ops/s |
| openTelemetryBoundClassic | 5.17K | ± 2.68K | ops/s |
| prometheusNative | 3.47K | ± 240.83 | ops/s |
| openTelemetryBoundExponential | 1.00K | ± 57.12 | ops/s |
| openTelemetryExponential | 887.01 | ± 26.20 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 40.58K | ± 353.02 | ops/s |
| openMetricsWriteToNull | 40.24K | ± 449.40 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToByteArray | 769.32K | ± 11.63K | ops/s |
| prometheusWriteToNull | 766.94K | ± 23.46K | ops/s |
| openMetricsWriteToNull | 723.42K | ± 14.82K | ops/s |
| openMetricsWriteToByteArray | 715.89K | ± 5.18K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.017 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.038 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.024 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.021 | — | — |
| CounterBenchmark.openTelemetryInc | 0.034 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.034 | — | — |
| CounterBenchmark.prometheusAdd | 0.059 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.048 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.056 | — | — |
| CounterBenchmark.simpleclientAdd | 0.126 | — | — |
| CounterBenchmark.simpleclientInc | 0.119 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.125 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.215 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.946 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.152 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.065 | — | — |
| HistogramBenchmark.prometheusClassic | 0.360 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.466 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.406 | — | — |
| HistogramBenchmark.prometheusNative | 335793.082 | — | — |
| HistogramBenchmark.simpleclient | 0.164 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.088 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.087 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18488.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18504.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      55577.748   ± 1517.409  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      24379.988    ± 317.512  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      38408.834     ± 52.696  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      44525.415    ± 174.881  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      27383.161    ± 418.418  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      27357.734    ± 625.001  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62925.443    ± 994.731  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  693032616.989 ± 20027755.342  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  370543295.764 ± 326827.445  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      76840.357    ± 639.451  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  138602061.448 ± 3387627.237  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   68284432.937 ± 327050.555  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      65867.990    ± 572.071  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7469.327    ± 265.419  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7930.380     ± 13.846  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7553.754     ± 35.514  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       5167.752   ± 2676.554  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1001.015     ± 57.119  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       6379.891   ± 1133.156  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        887.014     ± 26.197  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15      10483.804   ± 1771.328  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      17302.814    ± 367.409  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       7191.917     ± 17.626  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3465.836    ± 240.825  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5735.074     ± 54.910  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      40238.202    ± 449.397  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      40581.127    ± 353.016  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     715886.523   ± 5183.193  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     723417.656  ± 14818.506  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     769324.875  ± 11634.365  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     766936.834  ± 23456.563  ops/s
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
