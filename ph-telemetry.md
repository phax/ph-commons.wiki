Vendor-neutral telemetry abstraction (tracing and metrics) with pluggable OpenTelemetry and Java Flight Recorder bindings.

**This module is no longer part of ph-commons.** It was contained in ph-commons from v12.2.6 to v12.3.0 and has been a separate project since then: https://github.com/phax/ph-telemetry

Highlights:
* `Telemetry` - static facade for tracing, e.g. `Telemetry.withSpanVoid ("outbound.send", ETelemetrySpanKind.PRODUCER, aSpan -> ...)`
* `TelemetryMetrics` - static facade for counters, up-down counters, histograms and observable gauges
* Backends are plugged in via `ServiceLoader` (`ITelemetryTracerSPI`, `ITelemetryMeterSPI`). If none is registered, everything is a cheap no-op, so libraries can emit telemetry unconditionally without depending on OpenTelemetry
* Ready-made bindings for OpenTelemetry (`ph-telemetry-otel`) and Java Flight Recorder (`ph-telemetry-jfr`)

## Migration

Only the Maven coordinates changed - the package `com.helger.telemetry` and the API stayed the same. Replace the old dependency

```xml
<dependency>
  <groupId>com.helger.commons</groupId>
  <artifactId>ph-telemetry</artifactId>
</dependency>
```

with

```xml
<dependency>
  <groupId>com.helger.telemetry</groupId>
  <artifactId>ph-telemetry</artifactId>
  <version>x.y.z</version>
</dependency>
```

where `x.y.z` is the latest version of the ph-telemetry project. See its README for the usage of the bindings and the BOM.
