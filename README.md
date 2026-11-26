# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-26T12:06:02Z
- **Commit:** [`3ea508f`](https://github.com/dhoard/client_java/commit/3ea508f61ddaa1f8b43266e3bf378d7f60e14f25)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 525.04M | ± 9509.75K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 287.17M | ± 410.74K | ops/s |
| prometheusLabelValuesInc | 109.65M | ± 873.68K | ops/s |
| prometheusLabelValuesIncSingleThread | 52.96M | ± 106.04K | ops/s |
| prometheusInc | 57.96K | ± 2.29K | ops/s |
| prometheusNoLabelsInc | 50.71K | ± 202.17 | ops/s |
| prometheusAdd | 48.39K | ± 959.84 | ops/s |
| codahaleIncNoLabels | 43.90K | ± 211.17 | ops/s |
| openTelemetryBoundInc | 35.04K | ± 370.46 | ops/s |
| openTelemetryBoundAdd | 30.08K | ± 413.46 | ops/s |
| openTelemetryInc | 21.39K | ± 163.95 | ops/s |
| openTelemetryIncNoLabels | 20.71K | ± 90.55 | ops/s |
| openTelemetryAdd | 17.86K | ± 1.23K | ops/s |
| simpleclientInc | 5.99K | ± 56.31 | ops/s |
| simpleclientNoLabelsInc | 5.92K | ± 175.06 | ops/s |
| simpleclientAdd | 5.78K | ± 307.00 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 13.53K | ± 131.78 | ops/s |
| prometheusClassic | 6.25K | ± 1.10K | ops/s |
| prometheusClassicSingleThread | 5.59K | ± 8.82 | ops/s |
| openTelemetryClassic | 4.82K | ± 924.56 | ops/s |
| simpleclient | 4.59K | ± 104.44 | ops/s |
| openTelemetryBoundClassic | 2.94K | ± 410.28 | ops/s |
| prometheusNative | 2.81K | ± 255.19 | ops/s |
| openTelemetryBoundExponential | 723.84 | ± 28.96 | ops/s |
| openTelemetryExponential | 669.87 | ± 27.67 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 31.88K | ± 233.39 | ops/s |
| openMetricsWriteToNull | 31.48K | ± 266.07 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 656.79K | ± 18.38K | ops/s |
| prometheusWriteToByteArray | 634.55K | ± 9.81K | ops/s |
| openMetricsWriteToNull | 615.40K | ± 4.52K | ops/s |
| openMetricsWriteToByteArray | 604.23K | ± 11.50K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.021 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.053 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.031 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.027 | — | — |
| CounterBenchmark.openTelemetryInc | 0.044 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.045 | — | — |
| CounterBenchmark.prometheusAdd | 0.076 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.064 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.073 | — | — |
| CounterBenchmark.simpleclientAdd | 0.163 | — | — |
| CounterBenchmark.simpleclientInc | 0.156 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.158 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.324 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 1.302 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.202 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.406 | — | — |
| HistogramBenchmark.prometheusClassic | 0.609 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.598 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.522 | — | — |
| HistogramBenchmark.prometheusNative | 417696.552 | — | — |
| HistogramBenchmark.simpleclient | 0.204 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.112 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.111 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18466.668 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18496.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      43901.110    ± 211.173  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      17859.903   ± 1228.944  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      30078.851    ± 413.462  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      35039.990    ± 370.456  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      21390.577    ± 163.953  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      20708.878     ± 90.553  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      48392.739    ± 959.836  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  525044504.506 ± 9509746.583  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  287174469.315 ± 410735.762  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      57959.291   ± 2285.800  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  109651337.815 ± 873679.981  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   52959527.655 ± 106038.542  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      50711.862    ± 202.175  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       5780.007    ± 307.002  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       5989.999     ± 56.315  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       5920.862    ± 175.062  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2942.378    ± 410.282  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        723.844     ± 28.962  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4820.928    ± 924.564  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        669.872     ± 27.671  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6250.004   ± 1098.012  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      13527.390    ± 131.776  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       5593.477      ± 8.817  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2808.286    ± 255.189  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4593.221    ± 104.445  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      31478.756    ± 266.073  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      31882.799    ± 233.386  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     604230.682  ± 11498.836  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     615404.494   ± 4518.299  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     634546.166   ± 9814.510  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     656785.741  ± 18381.369  ops/s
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
