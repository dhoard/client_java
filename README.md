# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-08T14:27:45Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 338.55M | ± 4221.85K | ops/s |
| prometheusLabelValuesInc | 173.46M | ± 1597.96K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 124.19M | ± 97.89K | ops/s |
| prometheusLabelValuesIncSingleThread | 83.16M | ± 171.66K | ops/s |
| prometheusAdd | 34.21K | ± 238.10 | ops/s |
| openTelemetryBoundInc | 34.01K | ± 504.26 | ops/s |
| codahaleIncNoLabels | 33.36K | ± 2.35K | ops/s |
| prometheusInc | 33.24K | ± 304.58 | ops/s |
| openTelemetryBoundAdd | 33.11K | ± 284.97 | ops/s |
| prometheusNoLabelsInc | 31.93K | ± 177.08 | ops/s |
| openTelemetryInc | 29.45K | ± 315.03 | ops/s |
| openTelemetryIncNoLabels | 29.39K | ± 607.48 | ops/s |
| openTelemetryAdd | 25.26K | ± 498.75 | ops/s |
| simpleclientInc | 7.64K | ± 57.99 | ops/s |
| simpleclientAdd | 7.59K | ± 70.73 | ops/s |
| simpleclientNoLabelsInc | 7.54K | ± 82.64 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 8.46K | ± 20.06 | ops/s |
| simpleclient | 5.25K | ± 19.22 | ops/s |
| prometheusClassic | 4.25K | ± 1.54K | ops/s |
| prometheusClassicSingleThread | 4.24K | ± 20.62 | ops/s |
| openTelemetryBoundClassic | 2.72K | ± 875.66 | ops/s |
| openTelemetryClassic | 2.54K | ± 371.96 | ops/s |
| prometheusNative | 2.10K | ± 341.26 | ops/s |
| openTelemetryBoundExponential | 384.59 | ± 10.91 | ops/s |
| openTelemetryExponential | 383.95 | ± 10.86 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 25.84K | ± 47.02 | ops/s |
| prometheusWriteToNull | 25.83K | ± 35.13 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 478.74K | ± 4.20K | ops/s |
| prometheusWriteToByteArray | 467.21K | ± 13.48K | ops/s |
| openMetricsWriteToByteArray | 435.99K | ± 11.24K | ops/s |
| openMetricsWriteToNull | 431.25K | ± 10.51K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.028 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.037 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.028 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.028 | — | — |
| CounterBenchmark.openTelemetryInc | 0.032 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.032 | — | — |
| CounterBenchmark.prometheusAdd | 0.109 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.113 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.118 | — | — |
| CounterBenchmark.simpleclientAdd | 0.124 | — | — |
| CounterBenchmark.simpleclientInc | 0.123 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.124 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.377 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 2.454 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.377 | — | — |
| HistogramBenchmark.openTelemetryExponential | 2.450 | — | — |
| HistogramBenchmark.prometheusClassic | 0.982 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.967 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.660 | — | — |
| HistogramBenchmark.prometheusNative | 417713.834 | — | — |
| HistogramBenchmark.simpleclient | 0.180 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.136 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.136 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18448.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18458.668 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      33357.295   ± 2349.277  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      25256.071    ± 498.748  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      33109.936    ± 284.974  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      34014.567    ± 504.259  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      29451.627    ± 315.027  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      29386.355    ± 607.478  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34211.031    ± 238.096  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  338547015.379 ± 4221854.980  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  124191705.874  ± 97892.720  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33237.833    ± 304.580  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  173460423.180 ± 1597961.711  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   83162862.391 ± 171659.118  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      31928.541    ± 177.081  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7594.814     ± 70.734  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7644.896     ± 57.989  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7544.274     ± 82.642  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2719.513    ± 875.662  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        384.594     ± 10.913  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       2543.433    ± 371.962  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        383.952     ± 10.860  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       4252.673   ± 1539.759  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       8459.350     ± 20.062  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4242.751     ± 20.618  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2096.728    ± 341.259  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5253.462     ± 19.225  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      25838.955     ± 47.020  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      25830.739     ± 35.130  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     435992.719  ± 11236.880  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     431250.921  ± 10514.665  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     467213.657  ± 13478.059  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     478744.595   ± 4199.230  ops/s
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
