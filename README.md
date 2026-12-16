# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-16T14:54:56Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 551.31M | ± 11980.19K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.68M | ± 410.43K | ops/s |
| prometheusLabelValuesInc | 114.30M | ± 2158.01K | ops/s |
| prometheusLabelValuesIncSingleThread | 58.26M | ± 693.19K | ops/s |
| prometheusInc | 65.70K | ± 1.22K | ops/s |
| prometheusNoLabelsInc | 56.65K | ± 1.04K | ops/s |
| prometheusAdd | 51.24K | ± 757.82 | ops/s |
| codahaleIncNoLabels | 47.27K | ± 665.28 | ops/s |
| openTelemetryBoundInc | 38.02K | ± 786.76 | ops/s |
| openTelemetryBoundAdd | 31.53K | ± 641.23 | ops/s |
| openTelemetryInc | 23.03K | ± 467.72 | ops/s |
| openTelemetryIncNoLabels | 21.77K | ± 290.29 | ops/s |
| openTelemetryAdd | 19.31K | ± 294.83 | ops/s |
| simpleclientInc | 6.58K | ± 111.99 | ops/s |
| simpleclientNoLabelsInc | 6.40K | ± 155.56 | ops/s |
| simpleclientAdd | 6.20K | ± 223.67 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 12.01K | ± 162.16 | ops/s |
| prometheusClassic | 5.52K | ± 743.25 | ops/s |
| openTelemetryClassic | 4.54K | ± 1.01K | ops/s |
| prometheusClassicSingleThread | 4.52K | ± 20.96 | ops/s |
| simpleclient | 4.45K | ± 59.93 | ops/s |
| openTelemetryBoundClassic | 3.09K | ± 962.53 | ops/s |
| prometheusNative | 2.62K | ± 247.41 | ops/s |
| openTelemetryBoundExponential | 1.05K | ± 92.94 | ops/s |
| openTelemetryExponential | 999.42 | ± 55.27 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| openMetricsWriteToNull | 31.35K | ± 432.87 | ops/s |
| prometheusWriteToNull | 30.24K | ± 699.66 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 469.10K | ± 8.36K | ops/s |
| prometheusWriteToByteArray | 463.92K | ± 5.94K | ops/s |
| openMetricsWriteToNull | 460.88K | ± 6.34K | ops/s |
| openMetricsWriteToByteArray | 445.90K | ± 6.54K | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.020 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.049 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.030 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.025 | — | — |
| CounterBenchmark.openTelemetryInc | 0.041 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.043 | — | — |
| CounterBenchmark.prometheusAdd | 0.072 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.056 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.065 | — | — |
| CounterBenchmark.simpleclientAdd | 0.151 | — | — |
| CounterBenchmark.simpleclientInc | 0.142 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.147 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.330 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.902 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.214 | — | — |
| HistogramBenchmark.openTelemetryExponential | 0.946 | — | — |
| HistogramBenchmark.prometheusClassic | 0.679 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.683 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.646 | — | — |
| HistogramBenchmark.prometheusNative | 417713.424 | — | — |
| HistogramBenchmark.simpleclient | 0.213 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.112 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.116 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18504.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18496.001 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      47271.073    ± 665.282  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19309.634    ± 294.833  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31532.583    ± 641.226  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      38024.821    ± 786.763  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      23034.849    ± 467.719  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      21769.360    ± 290.288  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51243.142    ± 757.819  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  551305797.345 ± 11980187.573  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334676554.152 ± 410425.945  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      65704.201   ± 1223.656  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  114297609.685 ± 2158012.736  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   58255690.629 ± 693188.710  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56645.373   ± 1042.043  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6203.406    ± 223.668  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6575.389    ± 111.994  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6403.522    ± 155.562  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       3085.682    ± 962.535  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1048.896     ± 92.938  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       4537.659   ± 1006.237  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        999.418     ± 55.267  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5522.701    ± 743.247  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      12014.759    ± 162.159  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4520.385     ± 20.964  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2615.738    ± 247.406  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4450.168     ± 59.926  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      31348.239    ± 432.869  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30244.359    ± 699.663  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     445900.233   ± 6538.370  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     460882.782   ± 6338.476  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     463922.434   ± 5944.325  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     469097.961   ± 8355.393  ops/s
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
