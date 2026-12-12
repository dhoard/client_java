# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-12T18:08:07Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** Intel(R) Xeon(R) 6973P-C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 356.94M | ± 9657.31K | ops/s |
| prometheusLabelValuesInc | 167.62M | ± 2958.50K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 130.02M | ± 2674.40K | ops/s |
| prometheusLabelValuesIncSingleThread | 63.84M | ± 707.72K | ops/s |
| prometheusAdd | 35.64K | ± 604.07 | ops/s |
| openTelemetryBoundInc | 35.46K | ± 519.79 | ops/s |
| prometheusInc | 34.84K | ± 753.07 | ops/s |
| codahaleIncNoLabels | 34.78K | ± 1.41K | ops/s |
| openTelemetryBoundAdd | 34.64K | ± 611.53 | ops/s |
| prometheusNoLabelsInc | 33.60K | ± 824.20 | ops/s |
| openTelemetryInc | 30.89K | ± 580.73 | ops/s |
| openTelemetryIncNoLabels | 30.67K | ± 1.38K | ops/s |
| openTelemetryAdd | 26.56K | ± 558.92 | ops/s |
| simpleclientInc | 8.94K | ± 167.72 | ops/s |
| simpleclientNoLabelsInc | 8.84K | ± 173.21 | ops/s |
| simpleclientAdd | 8.68K | ± 292.60 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 8.86K | ± 251.68 | ops/s |
| simpleclient | 5.96K | ± 139.79 | ops/s |
| prometheusClassicSingleThread | 4.49K | ± 74.35 | ops/s |
| prometheusClassic | 3.87K | ± 1.54K | ops/s |
| openTelemetryClassic | 3.41K | ± 2.42K | ops/s |
| openTelemetryBoundClassic | 2.39K | ± 267.78 | ops/s |
| prometheusNative | 2.09K | ± 276.82 | ops/s |
| openTelemetryBoundExponential | 605.45 | ± 42.66 | ops/s |
| openTelemetryExponential | 589.48 | ± 12.04 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 26.02K | ± 1.43K | ops/s |
| openMetricsWriteToNull | 25.96K | ± 970.79 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 347.77K | ± 2.83K | ops/s |
| prometheusWriteToByteArray | 347.14K | ± 4.71K | ops/s |
| openMetricsWriteToNull | 328.17K | ± 4.06K | ops/s |
| openMetricsWriteToByteArray | 326.07K | ± 4.09K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.027 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.035 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.027 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.027 | — | — |
| CounterBenchmark.openTelemetryInc | 0.030 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.031 | — | — |
| CounterBenchmark.prometheusAdd | 0.105 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.108 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.112 | — | — |
| CounterBenchmark.simpleclientAdd | 0.108 | — | — |
| CounterBenchmark.simpleclientInc | 0.106 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.106 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.400 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 1.561 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.356 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.597 | — | — |
| HistogramBenchmark.prometheusClassic | 1.130 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.918 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.638 | — | — |
| HistogramBenchmark.prometheusNative | 417713.823 | — | — |
| HistogramBenchmark.simpleclient | 0.158 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.136 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.136 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18504.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18485.335 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      34779.080   ± 1409.551  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      26559.184    ± 558.924  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      34640.946    ± 611.528  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      35459.285    ± 519.788  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      30891.198    ± 580.733  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      30667.044   ± 1381.167  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      35636.415    ± 604.069  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  356942231.568 ± 9657307.999  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  130021993.296 ± 2674403.550  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      34841.315    ± 753.070  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  167619154.197 ± 2958500.229  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   63840490.159 ± 707719.069  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      33595.272    ± 824.204  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       8680.770    ± 292.600  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       8937.652    ± 167.720  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       8842.465    ± 173.211  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2387.799    ± 267.781  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        605.453     ± 42.656  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       3412.328   ± 2419.077  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        589.478     ± 12.040  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3868.463   ± 1537.942  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       8856.082    ± 251.677  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4490.151     ± 74.355  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2085.753    ± 276.822  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5962.593    ± 139.791  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      25955.735    ± 970.795  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      26017.779   ± 1434.074  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     326065.194   ± 4092.067  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     328171.732   ± 4059.260  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     347135.624   ± 4710.835  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     347769.754   ± 2831.466  ops/s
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
