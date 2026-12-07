# LogDateEnricher.cs

> **Source:** `src/api/Gabriel.API/Configuration/LogDateEnricher.cs`

## Contents

- [LogDateEnricher](#logdateenricher)
- [LogDateEnricherExtensions](#logdateenricherextensions)

---

## LogDateEnricher
> **File:** `src/api/Gabriel.API/Configuration/LogDateEnricher.cs`  
> **Kind:** class

```csharp
public sealed class LogDateEnricher : ILogEventEnricher
```


LogDateEnricher implements `ILogEventEnricher` and, for each log event, formats `logEvent.Timestamp.LocalDateTime` as `MM-dd-yyyy` using `CultureInfo.InvariantCulture` and attaches the value as a `LogDate` property via `propertyFactory.CreateProperty` and `logEvent.AddOrUpdateProperty`. This enables date-based routing through the `Serilog.Sinks.Map` sink, letting you direct events to per-date files even when the standard `Serilog.File` rolling patterns can't express arbitrary filenames.

### Remarks
LogDateEnricher provides a small, deterministic piece of per-event metadata used by the map-based routing strategy. By enriching with `LogDate` before sinks run, it decouples filename decisions from sink configuration and enables straightforward, date-based file organization. It hinges on the per-event mutation pattern of `ILogEvent` via `ILogEventPropertyFactory` to ensure the enriched property is available downstream.

### Notes
- Be aware that this enricher uses `AddOrUpdateProperty`; if another component also sets a `LogDate` property on the same event, the last-wins behavior means the value may be overwritten depending on enrichment order.

---

## LogDateEnricherExtensions
> **File:** `src/api/Gabriel.API/Configuration/LogDateEnricher.cs`  
> **Kind:** class

```csharp
public static class LogDateEnricherExtensions
```


Provides a strongly-typed extension named `WithLogDate` on `LoggerEnrichmentConfiguration` that wires the `LogDateEnricher` into Serilog's enrichment pipeline, surface as `Enrich.WithLogDate()` so it can be referenced by name from `appsettings.Serilog.Enrich`. This enables configuring the log-date enrichment by name rather than directly referencing the `LogDateEnricher` type in code.

### Remarks

This extension serves as a stable, discoverable entry point for enabling the `LogDateEnricher` via configuration. It forwards to the underlying `LoggerEnrichmentConfiguration.With<LogDateEnricher>()` call, preserving a clean separation between configuration surface and enrichment implementation. The pattern provides a public, name-based surface that remains resilient to changes in the concrete enricher type.


---