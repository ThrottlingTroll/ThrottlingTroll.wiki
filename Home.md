## Installing from NuGet

ThrottlingTroll works with ASP.NET Core, Azure Functions (.NET Isolated) and Azure Functions with ASP.NET Core Integration.

Depending on the platform your project is using, you need to install the correct ThrottlingTroll's NuGet package:

|   | ASP.NET Core                              | Azure Functions                                        | Azure Functions with ASP.NET Core Integration |
| - | -                                         | -                                                      | -                                             |
| Package: | [ThrottlingTroll](https://www.nuget.org/packages/ThrottlingTroll)  | [ThrottlingTroll.AzureFunctions](https://www.nuget.org/packages/ThrottlingTroll.AzureFunctions)  | [ThrottlingTroll.AzureFunctionsAspNet](https://www.nuget.org/packages/ThrottlingTroll.AzureFunctionsAspNet)  |
| Sources: | [ThrottlingTroll.AspNet](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AspNet)  | [ThrottlingTroll.AzureFunctions](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AzureFunctions)  | [ThrottlingTroll.AzureFunctionsAspNet](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AzureFunctionsAspNet)  |


Then you need to initialize ThrottlingTroll at your project's startup. This is done by calling one or another form of **.UseThrottlingTroll()** method.

## How to initialize and configure

Three different ways of configuring rules/limits/settings are supported:

  * [Statically, aka via `appsettings.json/host.json`](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AspNet#to-configure-via-appsettingsjson). Simplest.
  * [Programmatically, at startup](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AspNet#to-configure-programmatically). Allows to have any kind of complicated initialization logic.
  * [Reactively](https://github.com/ThrottlingTroll/ThrottlingTroll/tree/main/ThrottlingTroll.AspNet#to-configure-dynamically). You provide a routine, that fetches limits from wherever, and an **IntervalToReloadConfigInSeconds** for that routine to be called periodically by ThrottlingTroll. Allows to reconfigure rules and limits on-the-fly, *without restarting your service*.

