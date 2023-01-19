Custom middlewares that are common on most applications.
### **Error handler middleware**
Middleware responsable for handling application exceptions.
#### **Description**
Every error response using this middleware is a *ErrorResponseViewModel* object, as shows bellow:
```json
/* ErrorResponseViewModel */
{
  "message": "string",
  "errors": {
    "additionalProp1": [
      "string"
    ],
    "additionalProp2": [
      "string"
    ],
    "additionalProp3": [
      "string"
    ]
  },
  "correlationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

The exceptions returns differents HTTP status code:

- If the exception is a *BusinessException*, the status code will be 400.
- If the exception is a *NotFoundException*, the status code will be 404.
- If the exception is a *InfrastructureException* or a *Exception*, the status code will be 500.

#### **Individual use**
To use only this feature, you need to use this method:
```csharp
public static IApplicationBuilder ConfigureApp(this IApplicationBuilder app)
{
    app.UseMiddleware<DevKitErrorHandlerMiddleware>();

    //Some code...
}
```
### **Logging middleware**
Middleware responsable for application exceptions.
#### **Description**
This middleware is responsable for tracking every API request and saving logs of it, if is authorized or anonymous. It saves the route, body and user.

#### **Individual use**
To use only this feature, you need to use this method:
```csharp
public static IApplicationBuilder ConfigureApp(this IApplicationBuilder app)
{
    app.UseMiddleware<DevKitLoggerMiddleware>();

    //Some code...
}
```

### **Correlation id middleware**
Middleware responsable for application exceptions.
#### **Description**
The correlation id is important for microservices and error tracking. The id is captured by the HTTP header named *x-correlation-id*, this middleware captures it and, if is not filled, it creates a new correlation id.

The middleware can be used at the API controller using the RequestExtensions, like showns bellow:
```csharp
[HttpGet]
public Task<IActionResult> Get(CancellationToken cancellationToken)
{
    var correlationId = Request.GetCorrelationId();

    //Some code...
}
```
#### **Individual use**
To use only this feature, you need to use this method:
```csharp
public static IApplicationBuilder ConfigureApp(this IApplicationBuilder app)
{
    app.UseMiddleware<DevKitCorrelationIdMiddleware>();

    //Some code...
}
```