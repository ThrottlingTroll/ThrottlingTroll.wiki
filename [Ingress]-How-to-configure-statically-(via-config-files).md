### 1. Add a `ThrottlingTrollIngress` section with rules and limits to your `appsettings.json` (or `host.json`, if it is Azure Functions):

```
{
  ...

  "ThrottlingTrollIngress": {

    "Rules": [
        ... here go rate limiting rules and limits...
    ],

    "WhiteList": [
        ... here go whitelisted URIs...
    ]
  }

  ...
}
```

NOTE: in Azure Functions you will also need to explicitly load configuration values from `host.json` file with a code like this:
```
builder.ConfigureAppConfiguration(configBuilder => {
    configBuilder.AddJsonFile("host.json", optional: false, reloadOnChange: true);
});
```

### 2. At your service's startup call `.UseThrottlingTroll()` either without parameters or without providing `options.Config` value:
```
// Either like this:
app.UseThrottlingTroll();

// Or like this:
app.UseThrottlingTroll(options => 
{
  // Configure other parameters here, but do not provide a value for options.Config
});

```
