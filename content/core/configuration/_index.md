---
title: "Configuration"
date: 2023-04-03T20:23:10+07:00
draft: false
weight: 3
---

#### Per-tenant configuration
If you are trying to develop a multi-tenant application, you may need to access the tenant configuration.
So we provide *ITenantConfiguration* interface to access tenant configuration and a default JSON configuration source
that will read configuration from *{directory of the file path}/tenants/{TenantIdentifier}/{FileName}*.

```csharp {linenos=false,linenostart=1}
    public interface ITenantConfiguration : IConfiguration
    {
    }
```

The *ITenantConfiguration* is inherited from *IConfiguration*. So after registering the service on application startup
you can inject it and use like *IConfiguration*.

```csharp {linenos=false,hl_lines=[2,6],linenostart=1}
    ...
    using Juice.Extensions.Configuration;
    ...
    // register service and configuration source to access 
    // {WorkingDirectory}/tenants/{TenantIdentifier}/appsettings.Development.json
    services.AddTenantConfiguration().AddTenantJsonFile("appsettings.Development.json");
```

NOTE: It requires *ITenantAccessor*, see [multi-tenant]({{< ref "core/multitenant/_index.md" >}})

You can also register your own *IConfigurationSource* to use a custom configuration source like DB, gRPC...

The library can be accessed via Nuget:
- [Juice.Extensions.Configuration](https://www.nuget.org/packages/Juice.Extensions.Configuration)

