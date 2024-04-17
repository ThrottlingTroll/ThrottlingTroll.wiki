## Installing from NuGet

ThrottlingTroll works with ASP.NET Core, Azure Functions (.NET Isolated) and Azure Functions with ASP.NET Core Integration.

Depending on the platform your project is using, you need to install the correct ThrottlingTroll's NuGet package:

|   | ASP.NET Core                              | Azure Functions                                        | Azure Functions with ASP.NET Core Integration |
| - | -                                         | -                                                      | -                                             |
| Package: | [ThrottlingTroll](https://www.nuget.org/packages/ThrottlingTroll)  | [ThrottlingTroll.AzureFunctions](https://www.nuget.org/packages/ThrottlingTroll.AzureFunctions)  | [ThrottlingTroll.AzureFunctionsAspNet](https://www.nuget.org/packages/ThrottlingTroll.AzureFunctionsAspNet)  |
| Sources: | [ThrottlingTroll.AspNet](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AspNet)  | [ThrottlingTroll.AzureFunctions](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AzureFunctions)  | [ThrottlingTroll.AzureFunctionsAspNet](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AzureFunctionsAspNet)  |
| Samples: | [ThrottlingTrollSampleWeb](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/samples/ThrottlingTrollSampleWeb)  | [ThrottlingTrollSampleFunction](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/samples/ThrottlingTrollSampleFunction) [ThrottlingTrollSampleDotNet6InProcDurableFunction](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/samples/ThrottlingTrollSampleDotNet6InProcDurableFunction) | [ThrottlingTrollSampleAspNetFunction](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/samples/ThrottlingTrollSampleAspNetFunction)  |


Note that *egress* rate limiting functionality (self-limiting HttpClient) can actually be used in *any* .NET project, and for that you just need to install this [ThrottlingTroll](https://www.nuget.org/packages/ThrottlingTroll) package.

## [Ingress] How to initialize and configure

You will need to call one or another form of **.UseThrottlingTroll()** method at your service's startup. Which version of it to call depends on which way of configuring rules/limits/settings you prefer. Three different ways are supported:

  * [Statically, aka via `appsettings.json/host.json`](110.-%5BIngress%5D-How-to-configure-statically-(via-config-files)). Simplest.
  * [Programmatically, at startup](120.-%5BIngress%5D-How-to-configure-programmatically). Allows to have any kind of complicated initialization logic.
  * [Reactively](130.-%5BIngress%5D-How-to-configure-reactively). You provide a routine, that fetches limits from wherever, and an **IntervalToReloadConfigInSeconds** for that routine to be called periodically by ThrottlingTroll. Allows to reconfigure rules and limits on-the-fly, *without restarting your service*.

## [Egress] How to initialize and configure

ThrottlingTroll allows you to configure and use a self-limiting HttpClient (the one that automatically returns an error response *without making the actual HTTP call*, once a configured limit is exceeded). You can initialize those HttpClient instances in three different ways:

  * [Statically, aka via `appsettings.json/host.json`](210.-%5BEgress%5D-How-to-configure-statically-(via-config-files)). Simplest.
  * [Programmatically](220.-%5BEgress%5D-How-to-configure-programmatically). Allows to have any kind of complicated initialization logic.
  * [Reactively](230.-%5BEgress%5D-How-to-configure-reactively). You provide a routine, that fetches limits from wherever, and an **IntervalToReloadConfigInSeconds** for that routine to be called periodically by ThrottlingTroll. Allows to reconfigure rules and limits on-the-fly, *without restarting your service*.

## Supported Rate Limiting algorithms

[Are documented here](410.-Rate-Limiting-Algorithms).

