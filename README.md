# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-03T01:26:17Z
- **Commit:** [`2272f18`](https://github.com/dhoard/client_java/commit/2272f18aeb1dbf446e488cf4803766e7dca74122)
- **JDK:** 25.0.5 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 1/4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results for PR head

### CounterBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusCachedLabelValuesInc | 551.99M | ± 11926.94K | ops/s |
| prometheusCachedLabelValuesIncSingleThread | 334.84M | ± 333.27K | ops/s |
| prometheusLabelValuesInc | 114.80M | ± 2603.27K | ops/s |
| prometheusLabelValuesIncSingleThread | 58.84M | ± 500.43K | ops/s |
| prometheusInc | 64.76K | ± 1.77K | ops/s |
| prometheusNoLabelsInc | 55.53K | ± 1.13K | ops/s |
| prometheusAdd | 50.54K | ± 1.24K | ops/s |
| codahaleIncNoLabels | 46.34K | ± 964.80 | ops/s |
| openTelemetryBoundInc | 37.67K | ± 590.04 | ops/s |
| openTelemetryBoundAdd | 31.46K | ± 644.40 | ops/s |
| openTelemetryInc | 23.20K | ± 417.76 | ops/s |
| openTelemetryIncNoLabels | 22.53K | ± 1.20K | ops/s |
| openTelemetryAdd | 19.39K | ± 288.19 | ops/s |
| simpleclientInc | 6.46K | ± 156.32 | ops/s |
| simpleclientNoLabelsInc | 6.34K | ± 110.39 | ops/s |
| simpleclientAdd | 6.12K | ± 263.63 | ops/s |

### HistogramBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusClassicPerThread | 12.02K | ± 162.85 | ops/s |
| prometheusClassic | 7.38K | ± 1.18K | ops/s |
| openTelemetryClassic | 5.77K | ± 281.83 | ops/s |
| prometheusClassicSingleThread | 4.52K | ± 17.62 | ops/s |
| simpleclient | 4.35K | ± 193.22 | ops/s |
| openTelemetryBoundClassic | 2.72K | ± 259.37 | ops/s |
| prometheusNative | 2.69K | ± 295.27 | ops/s |
| openTelemetryBoundExponential | 1.02K | ± 85.85 | ops/s |
| openTelemetryExponential | 913.94 | ± 64.76 | ops/s |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 30.72K | ± 745.58 | ops/s |
| openMetricsWriteToNull | 29.44K | ± 1.92K | ops/s |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units |
|:----------|------:|------:|:------|
| prometheusWriteToNull | 475.82K | ± 10.02K | ops/s |
| prometheusWriteToByteArray | 470.30K | ± 6.02K | ops/s |
| openMetricsWriteToByteArray | 466.25K | ± 5.31K | ops/s |
| openMetricsWriteToNull | 459.20K | ± 7.53K | ops/s |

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
| CounterBenchmark.openTelemetryIncNoLabels | 0.042 | — | — |
| CounterBenchmark.prometheusAdd | 0.073 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesInc | 0.000 | — | — |
| CounterBenchmark.prometheusCachedLabelValuesIncSingleThread | 0.000 | — | — |
| CounterBenchmark.prometheusInc | 0.057 | — | — |
| CounterBenchmark.prometheusLabelValuesInc | 48.000 | — | — |
| CounterBenchmark.prometheusLabelValuesIncSingleThread | 48.000 | — | — |
| CounterBenchmark.prometheusNoLabelsInc | 0.066 | — | — |
| CounterBenchmark.simpleclientAdd | 0.153 | — | — |
| CounterBenchmark.simpleclientInc | 0.145 | — | — |
| CounterBenchmark.simpleclientNoLabelsInc | 0.148 | — | — |
| HistogramBenchmark.openTelemetryBoundClassic | 0.353 | — | — |
| HistogramBenchmark.openTelemetryBoundExponential | 0.932 | — | — |
| HistogramBenchmark.openTelemetryClassic | 0.164 | — | — |
| HistogramBenchmark.openTelemetryExponential | 1.034 | — | — |
| HistogramBenchmark.prometheusClassic | 0.509 | — | — |
| HistogramBenchmark.prometheusClassicPerThread | 0.685 | — | — |
| HistogramBenchmark.prometheusClassicSingleThread | 0.645 | — | — |
| HistogramBenchmark.prometheusNative | 417713.390 | — | — |
| HistogramBenchmark.simpleclient | 0.217 | — | — |
| HistogramTextFormatBenchmark.openMetricsWriteToNull | 43648.120 | — | — |
| HistogramTextFormatBenchmark.prometheusWriteToNull | 43648.115 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToByteArray | 18424.002 | — | — |
| TextFormatUtilBenchmark.openMetricsWriteToNull | 18424.002 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToByteArray | 18466.668 | — | — |
| TextFormatUtilBenchmark.prometheusWriteToNull | 18485.335 | — | — |

### Raw Results

```text
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      46339.743    ± 964.798  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15      19392.813    ± 288.191  ops/s
CounterBenchmark.openTelemetryBoundAdd              thrpt   15      31461.903    ± 644.397  ops/s
CounterBenchmark.openTelemetryBoundInc              thrpt   15      37671.207    ± 590.039  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15      23195.014    ± 417.762  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15      22533.221   ± 1197.987  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      50543.657   ± 1235.345  ops/s
CounterBenchmark.prometheusCachedLabelValuesInc     thrpt   15  551988585.199 ± 11926935.257  ops/s
CounterBenchmark.prometheusCachedLabelValuesIncSingleThread  thrpt   15  334843981.499 ± 333270.584  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      64760.028   ± 1767.162  ops/s
CounterBenchmark.prometheusLabelValuesInc           thrpt   15  114795515.500 ± 2603267.951  ops/s
CounterBenchmark.prometheusLabelValuesIncSingleThread  thrpt   15   58837849.168 ± 500428.768  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      55530.648   ± 1125.606  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6116.879    ± 263.632  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6463.386    ± 156.321  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6336.266    ± 110.388  ops/s
HistogramBenchmark.openTelemetryBoundClassic        thrpt   15       2716.190    ± 259.375  ops/s
HistogramBenchmark.openTelemetryBoundExponential    thrpt   15       1016.985     ± 85.853  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       5765.981    ± 281.834  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        913.941     ± 64.758  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7379.877   ± 1184.115  ops/s
HistogramBenchmark.prometheusClassicPerThread       thrpt   15      12017.386    ± 162.847  ops/s
HistogramBenchmark.prometheusClassicSingleThread    thrpt   15       4518.054     ± 17.617  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2693.212    ± 295.271  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4354.472    ± 193.220  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      29436.845   ± 1920.348  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      30722.537    ± 745.584  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     466245.527   ± 5314.081  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     459204.423   ± 7534.713  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     470298.705   ± 6024.671  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     475815.124  ± 10018.159  ops/s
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
