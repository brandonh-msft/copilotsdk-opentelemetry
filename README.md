# CopilotSdk.OpenTelemetry subrepo

Self-contained source, tests, and package metadata for `CopilotSdk.OpenTelemetry`.

## Build and test

```powershell
dotnet test .\CopilotSdk.OpenTelemetry.slnx --configuration Release
```

## Pack

```powershell
dotnet pack .\src\CopilotSdk.OpenTelemetry\CopilotSdk.OpenTelemetry.csproj --configuration Release -p:PackageVersion=0.1.0 -o .\artifacts
```

The package README is maintained at [`src/CopilotSdk.OpenTelemetry/README.md`](src/CopilotSdk.OpenTelemetry/README.md).
