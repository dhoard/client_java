# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-15T22:54:28Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 638.44M | ± 28747.95K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 203.96M | ± 1612.07K | ops/s |
| prometheusLabelValuesInc | 186.90M | ± 4637.10K | ops/s |
| prometheusLabelValuesIncSingleThread | 88.41M | ± 1624.89K | ops/s |
| prometheusInc | 63.92K | ± 538.88 | ops/s |
| prometheusNoLabelsInc | 58.43K | ± 3.20K | ops/s |
| codahaleIncNoLabels | 55.18K | ± 1.67K | ops/s |
| prometheusAdd | 52.51K | ± 1.96K | ops/s |
| openTelemetryBoundInc | 48.05K | ± 669.69 | ops/s |
| openTelemetryBoundAdd | 43.80K | ± 772.77 | ops/s |
| openTelemetryIncNoLabels | 33.25K | ± 586.31 | ops/s |
| openTelemetryInc | 27.92K | ± 624.42 | ops/s |
| openTelemetryAdd | 26.74K | ± 1.00K | ops/s |
| simpleclientNoLabelsInc | 10.37K | ± 168.48 | ops/s |
| simpleclientInc | 10.16K | ± 183.56 | ops/s |
| simpleclientAdd | 9.77K | ± 237.52 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 13.80K | ± 543.92 | ops/s |
| prometheusClassic | 8.74K | ± 744.22 | ops/s |
| simpleclient | 6.14K | ± 180.40 | ops/s |
| openTelemetryClassic | 5.67K | ± 1.22K | ops/s |
| openTelemetryBoundClassic | 5.37K | ± 2.50K | ops/s |
| prometheusClassicSingleThread | 4.08K | ± 84.02 | ops/s |
| prometheusNative | 4.05K | ± 115.32 | ops/s |
| openTelemetryBoundExponential | 1.05K | ± 47.69 | ops/s |
| openTelemetryExponential | 923.37 | ± 36.83 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 33.68K | ± 317.64 | ops/s |
| openMetricsWriteToNull | 32.89K | ± 501.13 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 810.65K | ± 12.32K | ops/s |
| prometheusWriteToByteArray | 803.34K | ± 8.73K | ops/s |
| openMetricsWriteToNull | 704.59K | ± 56.92K | ops/s |
| openMetricsWriteToByteArray | 679.96K | ± 20.99K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.017 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.035 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.022 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.020 | — | — |
| CounterBenchmark.openTelemetryInc | 0.034 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.028 | — | — |
| CounterBenchmark.prometheusAdd | 0.070 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.058 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.063 | — | — |
| CounterBenchmark.simpleclientAdd | 0.097 | — | — |
| CounterBenchmark.simpleclientInc | 0.093 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.091 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.206 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.896 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.174 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.033 | — | — |
| HistogramBenchmark.prometheusClassic | 0.427 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.583 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.675 | — | — |
| HistogramBenchmark.prometheusNative | 253872.925 | — | — |
| HistogramBenchmark.simpleclient | 0.154 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.107 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.105 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.001 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18448.001 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18496.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      55183.617   ± 1674.828  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      26742.571   ± 1001.741  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      43804.368    ± 772.773  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      48054.475    ± 669.693  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      27924.281    ± 624.419  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      33250.257    ± 586.309  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      52508.356   ± 1963.384  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  638442641.650 ± 28747945.500  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  203957891.829 ± 1612068.468  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      63924.039    ± 538.883  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  186898878.934 ± 4637096.768  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   88409399.009 ± 1624889.950  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      58428.174   ± 3195.913  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       9769.828    ± 237.516  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      10161.288    ± 183.560  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      10373.934    ± 168.479  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       5372.871   ± 2504.418  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1054.172     ± 47.694  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       5671.769   ± 1220.310  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        923.373     ± 36.835  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       8743.620    ± 744.216  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      13802.709    ± 543.922  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4081.807     ± 84.016  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       4047.021    ± 115.321  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       6139.868    ± 180.396  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      32889.019    ± 501.127  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      33675.415    ± 317.637  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     679955.519  ± 20989.423  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     704588.067  ± 56921.300  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     803341.174   ± 8733.532  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     810651.974  ± 12317.847  ops/s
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
