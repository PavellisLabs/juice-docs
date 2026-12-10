---
title: "Event bus"
date: 2023-04-03T20:23:59+07:00
draft: false
weight: 8
version: latest
---
> **ℹ v9 update**
> This feature has been updated in Juice v9.
> See [Messaging]({{< ref "core/messaging/_index.md" >}}) for the current API.
> The original v8.5.0 content is preserved [here]({{< ref "core/eventbus/v8.5.0/_index.md" >}}).

{{< versions doc=core_eventbus >}}
To publish messages to a broker such as RabbitMQ or NATS we defined an **IEventBus** interface.
Please follow up [Implementing event-based communication between microservices](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/multi-container-microservice-net-applications/integration-event-based-microservice-communications) for details.

```csharp {linenos=false,linenostart=1}
namespace Juice.EventBus
{
    public interface IEventBus
    {
        ValueTask PublishAsync<T>(
            T @event, string? domain = default,
            CancellationToken ct = default)
            where T : IMessage;

        ValueTask PublishAsync<T>(
           T @event, string publisherKey, PublishContext context,
           CancellationToken ct = default)
           where T : IMessage;
    }
}
```

`IEventBus` only publishes. Subscribing to events, the RabbitMQ connection, producers, consumers and topology, and the transactional outbox
that replaced the integration event log are configured through [Messaging]({{< ref "core/messaging/_index.md" >}}).
The `RegisterRabbitMQEventBus` extension, `IIntegrationEventLogService` and the `Juice.EventBus.IntegrationEventLog.EF*` packages no longer exist;
see the [v8.5.0 archive]({{< ref "core/eventbus/v8.5.0/_index.md" >}}) for them.

The library can be accessed via Nuget:
- [Juice.EventBus](https://www.nuget.org/packages/Juice.EventBus)
- [Juice.EventBus.RabbitMQ](https://www.nuget.org/packages/Juice.EventBus.RabbitMQ)
