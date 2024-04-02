### At your service's startup call `.UseThrottlingTroll(options)` 
And provide throttling rules and whitelisted URLs via `options.Config` property:
```
app.UseThrottlingTroll(options =>
{
    options.Config = new ThrottlingTrollConfig
    {
        Rules = new[]
        {
            new ThrottlingTrollRule
            {
                UriPattern = "/api/values",
                LimitMethod = new SlidingWindowRateLimitMethod
                {
                    PermitLimit = 5,
                    IntervalInSeconds = 10,
                    NumOfBuckets = 5
                }
            },

            // add more rules here...
        },

        WhiteList = new[] 
        {
            new RequestFilter
            {
                UriPattern = "/api/healthcheck"
            },

            // add more whitelisted URLs here...
        }

    };
});
```