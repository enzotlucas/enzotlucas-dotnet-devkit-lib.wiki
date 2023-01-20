Custom logging feature with different providers.

## Mandatory step
To use different logging providers, you have to use:
```csharp
public static WebApplicationBuilder ConfigureServices(this WebApplicationBuilder builder)
{
    builder.Services.AddDevKit(LoggerProvider.Console); //Custom logging manager

    //Some code...
}
```
If you only want to use the console logging manager, you can use the default dependency injection method:
```csharp
public static WebApplicationBuilder ConfigureServices(this WebApplicationBuilder builder)
{
    builder.Services.AddDevKit(); //Console logging manager

    //Some code...
}
```

## Description
With this feature, you can implement the interface *ILoggerManager* in your code, you don't need to use anything else:
```csharp
//Some code...
private readonly ILoggerManager _logger;

public CreateUserCommandHandler(ILoggerManager logger)
{
    //Some code...
    _logger = logger;
}

public Task<bool> Handle(CreateUserCommand request, CancellationToken cancellationToken)
{
    try
    {
        //Saving normal log
        //Constructor:
        //LogLevel logLevel, string message, Guid? correlationId = null, object body = null
        _logger.Log(LogLevel.Information, "Creating user.", request.CorrelationId, request.UserViewModel);
        //Or
        //Using Log model:
        var log = new Log(LogLevel.Information, "Creating user.", request.CorrelationId, request.UserViewModel);
        _logger.Log(log);

        //Some code...
    }
    catch(Exception ex)
    {
        //Saving error log
        //Constructor:
        //LogLevel logLevel, Exception ex, Guid? correlationId = null, object body = null
        _logger.Log(LogLevel.Warning, ex, request.CorrelationId, request.User);
        //Or
        //Constructor:
        //LogLevel logLevel, string message, Exception ex, Guid? correlationId = null, object body = null
        _logger.Log(LogLevel.Error, "Custom error message", ex, reqeust.CorrelationId, request.UserViewModel);
        //Or
        //Using Log model
        var log0 = new Log(LogLevel.wARNING, ex, request.CorrelationId, request.User);
        var log1 = new Log(LogLevel.Error, "Custom error message", ex, reqeust.CorrelationId, request.UserViewModel);
        _logger.Log(log0);
        _logger.Log(log1);
    }    
}
```

## Individual use
To use only this feature, you need to use this method:
```csharp
public static WebApplicationBuilder ConfigureServices(this WebApplicationBuilder builder)
{
    builder.Services.AddDevKitLoggingManagment(LoggerProvider.Console);

    //Some code...
}
```