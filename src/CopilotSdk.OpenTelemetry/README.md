# CopilotSdk.OpenTelemetry

OpenTelemetry GenAI tracing for the [GitHub Copilot SDK](https://www.nuget.org/packages/GitHub.Copilot.SDK).
It gives Copilot SDK-created agents a durable conversation trace, per-turn chat spans,
tool/sub-agent spans, and GenAI token-usage telemetry.

## Why

Out of the box, every `CopilotSession.SendAndWaitAsync(...)` call can look like an isolated
trace. A multi-turn conversation between a user and an agent ends up scattered across unrelated
telemetry, which makes it hard to view the whole conversation, attribute latency, or follow tool
and sub-agent handoffs end-to-end.

This library fixes that by:

1. Opening a live `conversation` root span the first time it sees a conversation id.
2. Persisting that root span's `ActivityContext` (W3C trace id + span id) through a pluggable
   `IConversationTraceContextStore`.
3. On every turn, opening a `chat` span parented to the live or persisted conversation root so
   all turns reuse one `trace_id`.
4. Translating the GitHub Copilot SDK `SessionEvent` stream into OTel GenAI child spans such as
   `invoke_agent` and `execute_tool`.
5. Recording GenAI token usage through `gen_ai.client.token.usage`.

The result is one trace per conversation: `conversation -> chat -> invoke_agent -> execute_tool`.
Reset the conversation by removing the stored context and the next message starts a fresh trace.

## Install

```powershell
dotnet add package CopilotSdk.OpenTelemetry
```

Targets `net10.0`.

## Quick start

### 1. Register services

```csharp
using CopilotSdk.OpenTelemetry;
using Microsoft.Extensions.DependencyInjection.Extensions;

services.AddCopilotSdkOpenTelemetry(options =>
{
    // Defaults to false. Enable only when prompt/completion content is safe to export.
    options.RecordSensitiveData = false;
});

// Optional: replace the process-local store with durable persistence.
services.Replace(ServiceDescriptor.Singleton<IConversationTraceContextStore, MyDurableStore>());
```

`AddCopilotSdkOpenTelemetry()` registers:

- `IConversationTraceContextStore` with the default `InMemoryConversationTraceContextStore`
- `IConversationTracer`
- `TelemetrySessionSubscriber` as an `ISessionEventSubscriber`
- `CopilotSdkOpenTelemetryOptions`

### 2. Register tracing and metrics with OpenTelemetry

```csharp
using CopilotSdk.OpenTelemetry;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddCopilotSdkOpenTelemetry()
        .AddOtlpExporter())
    .WithMetrics(metrics => metrics
        .AddCopilotSdkOpenTelemetry()
        .AddOtlpExporter());
```

You can also register sources manually:

```csharp
tracing.AddSource(CopilotSdkOpenTelemetry.ActivitySourceName);
metrics.AddMeter(CopilotSdkOpenTelemetry.MeterName);
```

### 3. Wrap each agent turn

```csharp
using CopilotSdk.OpenTelemetry;
using GitHub.Copilot.SDK;

public sealed class MyChatHandler(IConversationTracer tracer, CopilotClient copilot)
{
    public async Task RespondAsync(string conversationId, string userMessage, CancellationToken cancellationToken)
    {
        await using IConversationScope conversation =
            await tracer.CreateOrResumeConversationAsync(conversationId, rootTags: null, cancellationToken);

        await using IConversationTurnScope turn = tracer.BeginTurn(conversationId);

        await using CopilotSession session = await copilot.CreateSessionAsync(cancellationToken);
        await session.SendAndWaitAsync(userMessage, cancellationToken);
    }
}
```

### 4. Wire session event subscribers from your prompt harness

The library includes `TelemetrySessionSubscriber`, but the GitHub Copilot SDK exposes the live
`CopilotSession` only to the code that creates it. If your prompt harness uses dependency
injection, invoke registered subscribers immediately after creating a session and dispose them
when the prompt finishes:

```csharp
using CopilotSdk.OpenTelemetry;
using GitHub.Copilot.SDK;

public sealed class MyPromptHarness(
    CopilotClient copilot,
    IEnumerable<ISessionEventSubscriber> subscribers)
{
    public async Task SendAsync(string prompt, CancellationToken cancellationToken)
    {
        await using CopilotSession session = await copilot.CreateSessionAsync(cancellationToken);
        List<IDisposable> subscriptions = subscribers
            .Select(subscriber => subscriber.Subscribe(session))
            .ToList();

        try
        {
            await session.SendAndWaitAsync(prompt, cancellationToken);
        }
        finally
        {
            foreach (IDisposable subscription in subscriptions)
            {
                subscription.Dispose();
            }
        }
    }
}
```

If you cannot change the prompt harness, you can still use `IConversationTracer` for
conversation-root and per-turn trace continuity. Tool and sub-agent spans require access to the
live `CopilotSession` event stream.

## Span model

| Span name | Kind | Parent | Key attributes |
| --- | --- | --- | --- |
| `conversation` | Internal | none or persisted conversation context | `gen_ai.provider.name`, `gen_ai.operation.name=conversation`, `gen_ai.conversation.id` |
| `chat` | Client | `conversation` | `gen_ai.provider.name`, `gen_ai.operation.name=chat`, `gen_ai.conversation.id` |
| `invoke_agent {name}` | Internal | active turn | `gen_ai.operation.name=invoke_agent`, `gen_ai.agent.name`, `gen_ai.agent.id` |
| `execute_tool {name}` | Internal | active agent, otherwise active turn | `gen_ai.operation.name=execute_tool`, `gen_ai.tool.name`, `gen_ai.tool.call.id`, `mcp.server.name` when available |

`AssistantUsageEvent` data tags the active activity with response-model and token-usage
attributes and records `gen_ai.client.token.usage` measurements tagged by token type.
`SessionErrorEvent` marks the active span as `Error` and records the error type.

## Public API surface

- `CopilotSdkOpenTelemetry` - constants for the activity source, meter, GenAI attributes, and operation names.
- `CopilotSdkOpenTelemetryOptions` - controls optional sensitive prompt/completion content capture.
- `ConversationTraceContext` - persisted W3C trace context for a conversation root.
- `IConversationTraceContextStore` - `TryGetAsync`, `SetAsync`, and `RemoveAsync` persistence abstraction.
- `InMemoryConversationTraceContextStore` - process-local default store.
- `IConversationTracer` - creates/resumes conversation spans and starts per-turn `chat` spans.
- `ISessionEventSubscriber` - harness hook for attaching telemetry to a live `CopilotSession`.
- `TelemetrySessionSubscriber` - SDK session-event translator for tool, sub-agent, usage, message, and error telemetry.
- `IServiceCollection.AddCopilotSdkOpenTelemetry()` - service registration.
- `TracerProviderBuilder.AddCopilotSdkOpenTelemetry()` and `MeterProviderBuilder.AddCopilotSdkOpenTelemetry()` - OpenTelemetry source/meter registration.

## Persistence

The default store is process-local. For Functions, App Service, Kubernetes, or any multi-instance
deployment, implement `IConversationTraceContextStore` against durable storage such as Azure
Tables, Cosmos DB, or Redis. Register the durable store after `AddCopilotSdkOpenTelemetry()` if
you want it to replace the default.

## License

MIT
