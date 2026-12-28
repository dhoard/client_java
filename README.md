# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-28T10:54:55Z
- **Commit:** [`1431ebb`](https://github.com/dhoard/client_java/commit/1431ebb64aa19e868efa76eba60925f9d392d81a)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** INTEL(R) XEON(R) PLATINUM 8573C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1024-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 255.95M | ± 7649.93K | ops/s |
| prometheusLabelValuesInc | 124.14M | ± 1148.56K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 94.37M | ± 190.19K | ops/s |
| prometheusLabelValuesIncSingleThread | 61.25M | ± 176.22K | ops/s |
| codahaleIncNoLabels | 26.93K | ± 84.41 | ops/s |
| prometheusNoLabelsInc | 26.22K | ± 245.13 | ops/s |
| prometheusInc | 26.08K | ± 265.58 | ops/s |
| prometheusAdd | 25.59K | ± 121.69 | ops/s |
| openTelemetryBoundInc | 25.44K | ± 374.27 | ops/s |
| openTelemetryBoundAdd | 22.41K | ± 1.05K | ops/s |
| openTelemetryIncNoLabels | 20.84K | ± 148.62 | ops/s |
| openTelemetryInc | 20.64K | ± 183.13 | ops/s |
| openTelemetryAdd | 16.95K | ± 48.91 | ops/s |
| simpleclientInc | 6.50K | ± 87.18 | ops/s |
| simpleclientNoLabelsInc | 6.43K | ± 84.74 | ops/s |
| simpleclientAdd | 6.40K | ± 115.94 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 6.63K | ± 47.52 | ops/s |
| simpleclient | 4.19K | ± 48.03 | ops/s |
| prometheusClassic | 3.82K | ± 355.02 | ops/s |
| openTelemetryBoundClassic | 3.18K | ± 1.37K | ops/s |
| prometheusClassicSingleThread | 2.87K | ± 64.97 | ops/s |
| openTelemetryClassic | 2.72K | ± 516.44 | ops/s |
| prometheusNative | 2.21K | ± 173.07 | ops/s |
| openTelemetryBoundExponential | 767.44 | ± 91.90 | ops/s |
| openTelemetryExponential | 539.64 | ± 25.97 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 19.03K | ± 51.47 | ops/s |
| openMetricsWriteToNull | 19.02K | ± 75.28 | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 320.53K | ± 1.57K | ops/s |
| prometheusWriteToByteArray | 320.07K | ± 2.75K | ops/s |
| openMetricsWriteToByteArray | 294.05K | ± 1.66K | ops/s |
| openMetricsWriteToNull | 293.66K | ± 612.01 | ops/s |

## Allocation per operation

JMH GC profiler `gc.alloc.rate.norm`, in bytes per benchmark operation (lower is better).
Delta is PR minus base, shown only for matching benchmark configurations. Values are descriptive, not statistical regression verdicts; — means unavailable or not comparable. Each benchmark defines its own operation.

| Benchmark | PR B/op | Base B/op | Delta B/op |
|:----------|--------:|----------:|-----------:|
| CounterBenchmark.codahaleIncNoLabels | 0.035 | — | — |
| CounterBenchmark.openTelemetryAdd | 0.055 | — | — |
| CounterBenchmark.openTelemetryBoundAdd | 0.042 | — | — |
| CounterBenchmark.openTelemetryBoundInc | 0.037 | — | — |
| CounterBenchmark.openTelemetryInc | 0.045 | — | — |
| CounterBenchmark.openTelemetryIncNoLabels | 0.045 | — | — |
| CounterBenchmark.prometheusAdd | 0.144 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.142 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.141 | — | — |
| CounterBenchmark.simpleclientAdd | 0.146 | — | — |
| CounterBenchmark.simpleclientInc | 0.144 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.146 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.333 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 1.241 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.359 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.744 | — | — |
| HistogramBenchmark.prometheusClassic | 0.976 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 1.235 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.961 | — | — |
| HistogramBenchmark.prometheusNative | 287519.238 | — | — |
| HistogramBenchmark.simpleclient | 0.226 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.186 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.185 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18458.669 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18496.002 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      26928.826     ± 84.411  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      16947.306     ± 48.914  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      22411.783   ± 1049.845  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      25444.023    ± 374.270  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      20636.257    ± 183.127  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      20839.266    ± 148.619  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      25585.888    ± 121.692  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  255954516.133 ± 7649930.617  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15   94371376.252 ± 190187.359  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      26075.716    ± 265.576  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  124142524.260 ± 1148560.969  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   61253900.626 ± 176217.116  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      26220.845    ± 245.134  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6398.164    ± 115.944  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6501.079     ± 87.183  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6429.750     ± 84.737  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       3176.927   ± 1370.004  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15        767.443     ± 91.904  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       2721.486    ± 516.437  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        539.640     ± 25.965  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3817.852    ± 355.025  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15       6633.035     ± 47.523  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       2873.710     ± 64.966  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2209.727    ± 173.073  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4188.436     ± 48.028  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      19015.564     ± 75.285  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      19032.479     ± 51.471  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     294052.984   ± 1661.708  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     293662.957    ± 612.014  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     320067.346   ± 2745.270  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     320526.796   ± 1574.399  ops/s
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
