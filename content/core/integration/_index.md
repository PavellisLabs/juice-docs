---
title: "Integration service"
date: 2023-04-03T20:24:09+07:00
draft: false
weight: 9
---
> **ℹ v9 update**
> This feature has been updated in Juice v9.
> See [Messaging]({{< ref "core/messaging/_index.md" >}}) for the current API.
> The original v8.5.0 content is preserved [here]({{< ref "v8.5.0" >}}).

### Staging integration events
Integration events are staged through **IOutboxService<TContext>** and saved in the same transaction as your domain changes
by the **TransactionBehavior<TRequest, TResponse, TContext>** (package `Juice.MediatR.Behaviors`), which is abstract:
you subclass it for your request and DbContext.

```csharp {linenos=false,linenostart=1}
    internal class TimerTransactionBehavior<T, R> : TransactionBehavior<T, R, TimerDbContext>
        where T : IRequest<R>
    {
        public TimerTransactionBehavior(
            TimerDbContext dbContext,
            IOutboxService<TimerDbContext> outboxService,
            IMediator mediator,
            ILogger<TimerTransactionBehavior<T, R>> logger,
            IPostCommitActions? postCommitActions = null)
            : base(dbContext, outboxService, mediator, logger, postCommitActions)
        {
        }
    }
```

A handler only calls `outboxService.AddEventAsync(evt)`. The behavior saves the changes, writes the outbox events and commits them
in one transaction, then the delivery worker publishes them. Your DbContext must implement
[IUnitOfWork]({{< ref "core/entityframework#iunitofwork" >}}).

See [Outbox Setup]({{< ref "core/messaging/outbox/_index.md" >}}) for the full setup. `Juice.Integrations`, `IIntegrationEventService`
and `Juice.Integrations.MediatR.Behaviors` no longer exist; the [v8.5.0 archive]({{< ref "core/integration/v8.5.0/_index.md" >}}) documents them.
