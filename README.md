# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-14T18:26:36Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 659.48M | ± 22015.45K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 369.04M | ± 904.75K | ops/s |
| prometheusLabelValuesInc | 131.94M | ± 3761.08K | ops/s |
| prometheusLabelValuesIncSingleThread | 64.58M | ± 1090.14K | ops/s |
| prometheusInc | 74.57K | ± 2.15K | ops/s |
| prometheusNoLabelsInc | 62.52K | ± 2.00K | ops/s |
| prometheusAdd | 58.83K | ± 2.02K | ops/s |
| codahaleIncNoLabels | 50.75K | ± 2.09K | ops/s |
| openTelemetryBoundInc | 43.23K | ± 1.24K | ops/s |
| openTelemetryBoundAdd | 37.62K | ± 973.24 | ops/s |
| openTelemetryIncNoLabels | 25.40K | ± 1.14K | ops/s |
| openTelemetryInc | 25.22K | ± 1.19K | ops/s |
| openTelemetryAdd | 23.16K | ± 724.79 | ops/s |
| simpleclientInc | 7.46K | ± 138.67 | ops/s |
| simpleclientAdd | 7.19K | ± 463.43 | ops/s |
| simpleclientNoLabelsInc | 7.07K | ± 234.85 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 16.96K | ± 398.21 | ops/s |
| prometheusClassic | 8.15K | ± 1.82K | ops/s |
| prometheusClassicSingleThread | 7.13K | ± 101.45 | ops/s |
| openTelemetryClassic | 6.71K | ± 693.04 | ops/s |
| simpleclient | 5.61K | ± 144.30 | ops/s |
| openTelemetryBoundClassic | 5.22K | ± 276.52 | ops/s |
| prometheusNative | 3.58K | ± 223.92 | ops/s |
| openTelemetryBoundExponential | 929.94 | ± 71.45 | ops/s |
| openTelemetryExponential | 841.91 | ± 57.06 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 40.14K | ± 280.00 | ops/s |
| prometheusWriteToNull | 39.17K | ± 1.17K | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 758.76K | ± 7.83K | ops/s |
| prometheusWriteToByteArray | 734.35K | ± 33.95K | ops/s |
| openMetricsWriteToNull | 689.04K | ± 30.94K | ops/s |
| openMetricsWriteToByteArray | 668.88K | ± 11.93K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.019 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.041 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.025 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.022 | — | — |
| CounterBenchmark.openTelemetryInc | 0.037 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.037 | — | — |
| CounterBenchmark.prometheusAdd | 0.063 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.050 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.059 | — | — |
| CounterBenchmark.simpleclientAdd | 0.132 | — | — |
| CounterBenchmark.simpleclientInc | 0.126 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.133 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.183 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 1.017 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.142 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.125 | — | — |
| HistogramBenchmark.prometheusClassic | 0.475 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.479 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.410 | — | — |
| HistogramBenchmark.prometheusNative | 335793.045 | — | — |
| HistogramBenchmark.simpleclient | 0.168 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.088 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.090 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18466.668 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18504.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      50748.337   ± 2087.731  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      23159.150    ± 724.785  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      37621.761    ± 973.244  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      43230.970   ± 1242.849  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      25218.694   ± 1189.207  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      25396.111   ± 1137.414  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      58825.549   ± 2022.076  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  659483379.044 ± 22015446.539  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  369044687.273 ± 904753.781  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      74572.007   ± 2152.226  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  131942260.191 ± 3761081.286  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   64584342.175 ± 1090140.826  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      62521.993   ± 2000.144  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7186.136    ± 463.429  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7460.350    ± 138.666  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7070.179    ± 234.852  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       5223.570    ± 276.523  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        929.943     ± 71.446  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       6712.137    ± 693.041  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        841.912     ± 57.061  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       8148.826   ± 1815.131  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      16962.696    ± 398.208  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       7129.462    ± 101.454  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3584.803    ± 223.920  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5608.253    ± 144.296  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      40141.418    ± 279.999  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      39165.967   ± 1167.550  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     668882.532  ± 11934.449  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     689044.546  ± 30936.885  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     734350.489  ± 33948.983  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     758763.483   ± 7834.523  ops/s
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
