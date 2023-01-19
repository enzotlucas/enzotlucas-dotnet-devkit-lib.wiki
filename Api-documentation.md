API documentation (Swagger) custom generator feature.

### **Mandatory step**
Before start, you have to add this line to your API project csproj configuration, to use this feature:
```xml
<!-- API.csproj -->
<PropertyGroup>
	<GenerateDocumentationFile>True</GenerateDocumentationFile>
</PropertyGroup>
```

### **Description**

This feature makes your comments in the controller shows on the swagger, example:
```csharp
/// <summary>
/// get all restaurants with no filters 
/// </summary>
/// <param name="page">page number</param>
/// <param name="rows">number of restaurants per page</param>
/// <param name="cancellationToken"></param>
/// <returns>list of restaurants</returns>
[HttpGet]
[ProducesResponseType(StatusCodes.Status200OK, Type = typeof(RestaurantViewModel[]))]
[ProducesResponseType(StatusCodes.Status400BadRequest, Type = typeof(ErrorResponseViewModel))]
public async Task<IActionResult> Get(int page, int rows, CancellationToken cancellationToken)
{
    var query = new GetRestaurantsQuery(page, rows, Request.GetCorrelationId());

    var response = await _mediator.Send(query, cancellationToken);

    return Ok(response);
}
```
The messages are displayed like this:
<img src="https://github.com/enzotlucas/enzotlucas-dotnet-devkit-lib/blob/main/imgs/swagger.png?raw=true" alt="swagger">    

### **Individual use**
To use only this feature, you need to use these methods:
```csharp
public static WebApplicationBuilder ConfigureServices(this WebApplicationBuilder builder)
{
    builder.Services.AddDevKitSwaggerConfiguration();

    //Some code...
}

public static IApplicationBuilder ConfigureApp(this IApplicationBuilder app)
{
    app.UseDevKitSwaggerConfiguration();

    //Some code...
}
```