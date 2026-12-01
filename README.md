# StatusReporter

A status reporter for .NET Web Applications and APIs. Exposes application version, build time, startup time, and uptime through a JSON endpoint or an injectable service.

Supports .NET 8, .NET 9, .NET 10, and .NET 11.

## Installation

Add the [StatusReporter NuGet package](https://www.nuget.org/packages/StatusReporter) to your ASP.NET Core application:

```shell
dotnet add package StatusReporter
```

## Quick Start

Register the reporter and map its endpoint in `Program.cs`:

```csharp
using StatusReporter;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddStatusReporter();

var app = builder.Build();

app.MapStatus();

app.Run();
```

`GET /status` returns HTTP `200 OK` with an `application/json` response. With the default options, the response contains:

```json
{
  "versionId": "86e2464d-3656-49b2-a078-5cbe4854392a",
  "version": "11.0.0",
  "builtOn": "2026-11-10T12:35:24+00:00",
  "startedOn": "2026-11-10T12:40:40+00:00",
  "current": "2026-11-10T16:00:48+00:00",
  "uptime": "03:20:08"
}
```

The values describe your application, including its entry assembly's version, rather than the StatusReporter package. The endpoint reports application information; it does not check databases, external services, or application readiness.

## Configuration

Pass an options callback to `AddStatusReporter`:

```csharp
builder.Services.AddStatusReporter(options =>
{
    options.TimeZone = TimeZoneInfo.Local;
    options.IncludeSystemInformation = true;
});
```

| Option | Default | Behavior |
| --- | --- | --- |
| `TimeZone` | `TimeZoneInfo.Utc` | Time zone used for `BuiltOn`, `StartedOn`, and `Current`. Must not be `null`. |
| `IncludeSystemInformation` | `false` | Includes assembly, framework, hostname, runtime identifier, operating system, and environment fields in the mapped endpoint's response. |

To use a specific time zone, assign a `TimeZoneInfo` available on the host:

```csharp
builder.Services.AddStatusReporter(options =>
{
    options.TimeZone = TimeZoneInfo.FindSystemTimeZoneById("America/Toronto");
});
```

Time zone conversion affects the reported dates and their UTC offsets. It does not change the uptime duration.

### System Information

With `IncludeSystemInformation = true`, the endpoint also returns the system fields shown below. This example uses the default UTC time zone:

```json
{
  "assembly": "Api",
  "versionId": "86e2464d-3656-49b2-a078-5cbe4854392a",
  "version": "11.0.0",
  "builtOn": "2026-11-10T12:35:24+00:00",
  "startedOn": "2026-11-10T12:40:40+00:00",
  "current": "2026-11-10T16:00:48+00:00",
  "uptime": "03:20:08",
  "targetFramework": ".NETCoreApp,Version=v11.0",
  "framework": ".NET 11.0.0",
  "hostname": "3f74cbf2ee2",
  "runtimeIdentifier": "linux-x64",
  "operatingSystem": "Debian GNU/Linux 12 (bookworm)",
  "environment": "Development"
}
```

These fields expose infrastructure details. When disabled, they are omitted from the JSON entirely. Version and timing fields remain visible. `MapStatus` does not add an authorization requirement itself; apply your application's authorization policy when access should be restricted.

## Endpoint Routing and Authorization

Pass a route pattern to change the default `/status` path:

```csharp
app.MapStatus("/internal/status");
```

`MapStatus` returns a `RouteHandlerBuilder`, so endpoint conventions can be chained. For an application with authentication, authorization, and an `Operations` policy already configured:

```csharp
app.MapStatus("/internal/status")
    .RequireAuthorization("Operations");
```

Route groups are also supported:

```csharp
var internalEndpoints = app.MapGroup("/internal");
internalEndpoints.MapStatus(); // GET /internal/status
```

The endpoint has the name `GetStatus`, the tag `Status`, and the summary `Gets the current status of the application.` If mapping multiple status endpoints, give each a unique name with `.WithName(...)`.

## Response Fields

JSON property names use camel case. Dates use `yyyy-MM-dd'T'HH:mm:sszzz`, including the configured time zone's UTC offset and no fractional seconds.

| JSON field | Included by default | Meaning |
| --- | --- | --- |
| `assembly` | No | Entry assembly name. |
| `versionId` | Yes | Entry assembly's module version ID (MVID), formatted as a GUID. Identifies the compiled module. |
| `version` | Yes | Entry assembly's informational version without the `+` build metadata suffix. Falls back to its three-component assembly version when no informational version is present. |
| `builtOn` | Yes | Build timestamp determined as described below. |
| `startedOn` | Yes | Time the reporter was initialized by `AddStatusReporter`. |
| `current` | Yes | Time the status snapshot was requested. |
| `uptime` | Yes | Elapsed time since reporter initialization: `hh:mm:ss`, or `d.hh:mm:ss` when at least one day has elapsed. |
| `targetFramework` | No | Entry assembly's target framework, such as `.NETCoreApp,Version=v11.0`. |
| `framework` | No | Running .NET framework description, such as `.NET 11.0.0`. |
| `hostname` | No | Machine or container hostname. |
| `runtimeIdentifier` | No | Current runtime identifier, such as `win-x64` or `linux-x64`. |
| `operatingSystem` | No | Operating system description. |
| `environment` | No | Hosting environment name, or `Unknown` when `IHostEnvironment` is unavailable. |

Uptime begins during service registration, rather than on the first request, and resets when the application restarts. It is not the machine's uptime. For example, one day, two hours, three minutes, and four seconds is returned as `1.02:03:04`.

## Build Timestamp

StatusReporter determines `BuiltOn` from the entry assembly in this order:

1. A parseable `AssemblyMetadataAttribute` with the key `BuildTimestamp`.
2. The assembly file's last write time in UTC, if its file is available.
3. `DateTimeOffset.MinValue` when neither source is available.

For an explicit timestamp, add the following to your application's project file:

```xml
<ItemGroup>
  <AssemblyMetadata Include="BuildTimestamp"
                    Value="$(BuildTimestamp)"
                    Condition="'$(BuildTimestamp)' != ''" />
</ItemGroup>
```

Supply the timestamp from your build pipeline, for example:

```shell
dotnet publish --configuration Release -p:BuildTimestamp=2026-11-10T12:35:24Z
```

Use an ISO 8601 timestamp with `Z` or an explicit UTC offset. This is especially useful for single-file deployments, where the entry assembly's file location is unavailable, and when file timestamps may change during deployment. The resulting `BuiltOn` value is converted to the configured time zone.

## Programmatic Usage

`AddStatusReporter` registers `IStatusReporter` as a singleton. Inject it wherever the application needs a typed status snapshot, without requiring `MapStatus`:

```csharp
using StatusReporter;

public sealed class StatusMonitor(IStatusReporter statusReporter)
{
    public ApplicationStatus ReadStatus()
    {
        return statusReporter.GetStatus();
    }
}
```

`ApplicationStatus` contains all fields listed above, using PascalCase property names. `VersionId` is a `Guid`, `BuiltOn`, `StartedOn`, and `Current` are `DateTimeOffset` values, and `Uptime` is a `TimeSpan`. The remaining properties are strings.

`IncludeSystemInformation` controls only the mapped HTTP response. `GetStatus()` always returns the complete `ApplicationStatus`, including system information; apply your own filtering when exposing it elsewhere.

## Trimming and Native AOT

StatusReporter supports trimming and Native AOT on .NET 8, 9, 10, and 11. The library declares `IsAotCompatible`, maps its endpoint with an explicit request delegate, and uses source-generated JSON serialization.

Enable Native AOT publishing in your application with `<PublishAot>true</PublishAot>`. `MapStatus` retains its `RouteHandlerBuilder` return type, so endpoint conventions such as authorization can still be chained.

For a meaningful `BuiltOn` value in native or single-file deployments, provide a parseable `AssemblyMetadataAttribute` named `BuildTimestamp` on your entry assembly. Without it, `BuiltOn` falls back to `DateTimeOffset.MinValue` when the assembly file is unavailable.

## Playground

The repository includes an ASP.NET Core example in `tools/StatusReporter.Playground`. It targets .NET 11 and configures the local time zone:

```shell
dotnet run --project tools/StatusReporter.Playground
```

Request `/status` at the address printed when the application starts.
