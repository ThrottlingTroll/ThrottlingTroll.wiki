# Installing from NuGet

ThrottlingTroll works with ASP.NET Core, Azure Functions, Azure Functions with [ASP.NET Core Integration](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide?tabs=windows#aspnet-core-integration) and, in fact, can be used in any .NET project.

Depending on the platform your project is using, you need to install the correct ThrottlingTroll's NuGet package:

|   | ASP.NET Core | Azure Functions | Azure Functions with ASP.NET Core Integration | Generic .NET |
| - | - | - | - | - |
| Package: | [ThrottlingTroll](https://www.nuget.org/packages/ThrottlingTroll)  | [ThrottlingTroll.AzureFunctions](https://www.nuget.org/packages/ThrottlingTroll.AzureFunctions)  | [ThrottlingTroll.AzureFunctionsAspNet](https://www.nuget.org/packages/ThrottlingTroll.AzureFunctionsAspNet)  | [ThrottlingTroll](https://www.nuget.org/packages/ThrottlingTroll)  |
| Sources: | [ThrottlingTroll.AspNet](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AspNet)  | [ThrottlingTroll.AzureFunctions](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AzureFunctions)  | [ThrottlingTroll.AzureFunctionsAspNet](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AzureFunctionsAspNet)  | [ThrottlingTroll.Core](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.Core)  |
| Samples: | [ThrottlingTrollSampleWeb](https://github.com/ThrottlingTroll/ThrottlingTroll-AspDotNetCore-Samples/tree/main/ThrottlingTrollSampleWeb)  | [ThrottlingTrollSampleFunction](https://github.com/ThrottlingTroll/ThrottlingTroll-AzureFunctions-Samples/tree/main/ThrottlingTrollSampleFunction) [ThrottlingTrollSampleInProcFunction](https://github.com/ThrottlingTroll/ThrottlingTroll-AzureFunctions-Samples/tree/main/ThrottlingTrollSampleInProcFunction) [ThrottlingTrollSampleDotNet6InProcDurableFunction](https://github.com/ThrottlingTroll/ThrottlingTroll-AzureFunctions-Samples/tree/main/ThrottlingTrollSampleDotNet6InProcDurableFunction) | [ThrottlingTrollSampleAspNetFunction](https://github.com/ThrottlingTroll/ThrottlingTroll-AzureFunctions-Samples/tree/main/ThrottlingTrollSampleAspNetFunction)  | (no dedicated sample project yet) |

To see whether your Functions project uses [ASP.NET Core Integration](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide?tabs=windows#aspnet-core-integration), check your startup code. ASP.Net Core Integration projects usually contain `.ConfigureFunctionsWebApplication()` setup method there.

Note that *egress* rate limiting functionality (self-limiting HttpClient) can actually be used in *any* .NET project, and for that you just need to install this [ThrottlingTroll](https://www.nuget.org/packages/ThrottlingTroll) package.

# [Ingress] How to initialize and configure

You will need to call one or another form of **.UseThrottlingTroll()** method at your service's startup. Which version of it to call depends on which way of configuring rules/limits/settings you prefer. Four different ways are supported:

  * [Declaratively, aka using ThrottlingTrollAttribute](105.-%5BIngress%5D-How-to-configure-declaratively-(with-attributes)). Aims for best readability.
  * [Statically, aka via `appsettings.json/host.json`](110.-%5BIngress%5D-How-to-configure-statically-(via-config-files)). Simplest.
  * [Programmatically, at startup](120.-%5BIngress%5D-How-to-configure-programmatically). Allows to have any kind of complicated initialization logic.
  * [Reactively](130.-%5BIngress%5D-How-to-configure-reactively). You provide a routine, that fetches limits from wherever, and an **IntervalToReloadConfigInSeconds** for that routine to be called periodically by ThrottlingTroll. Allows to reconfigure rules and limits on-the-fly, *without restarting your service*.

You can combine all four approaches in the same solution - ThrottlingTroll will just make up an aggregate of all rules and settings configured in one way or another. E.g. it might be useful to define some global limits statically or declaratively, and then fine-tune them on-the-go via a [GetConfigFunc](130.-%5BIngress%5D-How-to-configure-reactively).

The current effective set of rules and settings is always available to your code via `this.HttpContext.GetThrottlingTrollConfig()` or `request.FunctionContext.GetThrottlingTrollConfig()` extension methods.

# [Egress] How to initialize and configure

ThrottlingTroll allows you to configure and use a self-limiting HttpClient (the one that automatically returns an error response *without making the actual HTTP call*, once a configured limit is exceeded). You can initialize those HttpClient instances in three different ways:

  * [Statically, aka via `appsettings.json/host.json`](210.-%5BEgress%5D-How-to-configure-statically-(via-config-files)). Simplest.
  * [Programmatically](220.-%5BEgress%5D-How-to-configure-programmatically). Allows to have any kind of complicated initialization logic.
  * [Reactively](230.-%5BEgress%5D-How-to-configure-reactively). You provide a routine, that fetches limits from wherever, and an **IntervalToReloadConfigInSeconds** for that routine to be called periodically by ThrottlingTroll. Allows to reconfigure rules and limits on-the-fly, *without restarting your service*.

# [Generic, aka usable in any .NET project] How to initialize and configure

Just create an instance of [ThrottlingTroll](https://github.com/ThrottlingTroll/ThrottlingTroll/blob/main/ThrottlingTroll.Core/ThrottlingTroll.cs) class and provide rules and limits as ctor's parameters.
 
Alternatively, use `.AddThrottlingTroll()` extension method to add an instance of [IThrottlingTroll](https://github.com/ThrottlingTroll/ThrottlingTroll/blob/main/ThrottlingTroll.Core/IThrottlingTroll.cs) to your DI container. This option will also automatically pick rules and limits from your app config.

Then use `IThrottlingTroll.WithThrottlingTroll()` methods to limit your payloads.

# [Supported Rate Limiting algorithms](410.-Rate-Limiting-Algorithms)

* [FixedWindow](410.-Rate-Limiting-Algorithms#-fixedwindow).
* [SlidingWindow](410.-Rate-Limiting-Algorithms#-slidingwindow).
* [Semaphore](410.-Rate-Limiting-Algorithms#-semaphore) aka Concurrency Limiter.
* [CircuitBreaker](410.-Rate-Limiting-Algorithms#-circuitbreaker).

Note that if `Algorithm` value is not specified in config settings, the default [FixedWindow](410.-Rate-Limiting-Algorithms#-fixedwindow) will be used.

# [Supported Counter Stores](510.-Counter-Stores)

By default, counters are stored in [MemoryCacheCounterStore](510.-Counter-Stores#-default-memorycachecounterstore) (in local memory).

Other out-of-the-box Counter Stores are:

* [ThrottlingTroll.CounterStores.Redis](510.-Counter-Stores#-throttlingtrollcounterstoresredis)
* [ThrottlingTroll.CounterStores.DistributedCache](510.-Counter-Stores#-throttlingtrollcounterstoresdistributedcache)
* [ThrottlingTroll.CounterStores.AzureTable](510.-Counter-Stores#-throttlingtrollcounterstoresazuretable)
* [ThrottlingTroll.CounterStores.EfCore](510.-Counter-Stores#-throttlingtrollcounterstoresefcore)

You can use one of them, or you can create and use your own custom implementation of [ICounterStore](https://github.com/ThrottlingTroll/ThrottlingTroll/blob/main/ThrottlingTroll.Core/CounterStores/ICounterStore.cs) interface.

To configure a Counter Store to be used:

### EITHER put an instance of it into your DI container:
```
builder.Services.AddSingleton<ICounterStore>(
    provider => new MyCounterStore(...)
);
```

### OR provide it via **UseThrottlingTroll()** method:
```
app.UseThrottlingTroll(options =>
{
    options.CounterStore = new MyCounterStore(...);
});
```

NOTE, that [ICounterStore](https://github.com/ThrottlingTroll/ThrottlingTroll/blob/main/ThrottlingTroll.Core/CounterStores/ICounterStore.cs) implementations are supposed to be thread-safe.


# Logging

By default, ThrottlingTroll will try to get and use an **ILogger** instance from your DI container.

Instead you can provide your custom logging routine, e.g.:
```
app.UseThrottlingTroll(options =>
{
    options.Log = (level, msg) => 
    {
        Console.WriteLine($"Severity: {level}. Message: {msg}");
    };
});
```

# Exception handling

The way internal ThrottlingTroll's exceptions are handled is controlled by **RateLimitMethod.ShouldThrowOnFailures** setting.

For most [rate limiting algorithms](410.-Rate-Limiting-Algorithms) the default value for that setting is **false**, but for [Semaphore rate limiter](410.-Rate-Limiting-Algorithms#-semaphore) the default value is **true**. You can always configure this value explicitly:

```
app.UseThrottlingTroll(options =>
{
    // ...

    options.Config = new ThrottlingTrollConfig
    {
        Rules = new[]
        {
            new ThrottlingTrollRule
            {
                LimitMethod = new FixedWindowRateLimitMethod
                {
                    PermitLimit = 1,
                    IntervalInSeconds = 2,
                    ShouldThrowOnFailures = true
                }
            }
        }
    };

    // ...
});
```

When **ShouldThrowOnFailures** is set to **false**, ThrottlingTroll will log its internal exceptions and *allow the request to be further processed*.
This means that, if e.g. you are using [Redis counter store](510.-Counter-Stores#-throttlingtrollcounterstoresredis) and your Redis instance is malfunctioning, the rate limiting *will not be applied*.

When **ShouldThrowOnFailures** is set to **true**, ThrottlingTroll will log and rethrow its internal exceptions. This means that, if e.g. you are using [Redis counter store](510.-Counter-Stores#-throttlingtrollcounterstoresredis) and your Redis instance is malfunctioning, *your service will be broken*.


# Telemetry

Since [version 7.3](https://github.com/ThrottlingTroll/ThrottlingTroll/releases/tag/v7.3) ThrottlingTroll is instrumented with [OpenTelemetry](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-with-otel). Here is how to subscribe to ThrottlingTroll's metric and trace sources:

  ```
  var otel = builder.Services.AddOpenTelemetry();
    
  otel.WithMetrics(metrics =>
  {
      //...
    
      metrics.AddMeter("ThrottlingTroll");
  });
    
  otel.WithTracing(tracing =>
  {
      //...
    
      tracing.AddSource("ThrottlingTroll");
  });
  ```

, then configure an exporter to your favourite observability tool - and you should see ThrottlingTroll's metrics and traces there.

Here is a sample trace (as it appears in Azure Monitor):

![image](https://github.com/user-attachments/assets/eb2c5bad-fbe9-41c0-938e-d5bcc3c4acf4)


List of metrics (counters) emitted by ThrottlingTroll's meter:

* `throttlingtroll.ingress.rules_matched` - counts how many rate limiting rules were matched by incoming requests.
* `throttlingtroll.ingress.requests_throttled` - counts how many incoming requests were throttled (hit the limit).
* `throttlingtroll.egress.rules_matched` - counts how many rate limiting rules were matched by outgoing requests.
* `throttlingtroll.egress.requests_throttled` - counts how many outgoing requests were throttled (hit the limit).
* `throttlingtroll.internal_failures` - counts how many internal failures ThrottlingTroll experienced.
* `throttlingtroll.get_config_func_successes` - counts how many times ThrottlingTrollOptions.GetConfigFunc was successfully called.
* `throttlingtroll.get_config_func_failures` - counts how many times ThrottlingTrollOptions.GetConfigFunc failed.
