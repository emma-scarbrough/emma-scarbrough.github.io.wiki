There are a couple of things that are handy to remember about Function Apps, as a starting point. I had developed Function Apps exclusively as custom Logic App components, to handle more cumbersome data transforms. They could be described as 'hacks' to get things done much faster in C#.

Secondly, a Function App sends and receives data as HTTP payloads, and it could therefore be considered a single-purpose .NET API. It follows that we should be able to run and test any function in isolation, with a mock request payload.

Until recently, Function Apps were based on an 'in-process' model, with the functions and the function host both running in a single process. Since the function host component is provided my Microsoft, Function Apps needed to use whichever assembly versions were deployed on Azure. Some developers, then, could hypothetically find the dependencies they were compiling Function Apps with, in Visual Studio, don't exist on Azure.

In the 'isolated worker' model, the function and function host run as separate processes - *func.exe* and *dotnet.exe*. The first is the Azure Functions Host, and the second would be the compiled Function App. Both have separate CLRs and dependency loading. They exchange their system calls using HTTP.


## Project Structure
The Function App project structure is just as we'd expect in a typical .NET project.
- C# project file (.csproj), for obvious reasons
- Program.cs
- Other .cs files for the Azure functions themselves
- host.json file that defines shared configurations for the Azure functions
- local.settings.json, for environment variables when running the functions locally

The Program.cs file will look something like this:
```cs
var builder = FunctionsApplication.CreateBuilder(args);
builder.ConfigureFunctionsWebApplication();

if (!string.IsNullOrEmpty(Environment.GetEnvironmentVariable("APPLICATIONINSIGHTS_CONNECTION_STRING")))
{
    builder.Services.AddOpenTelemetry()
        .UseFunctionsWorkerDefaults();
        //.UseAzureMonitorExporter();
}

// Added this to get around the Kestrel request size limit
builder.Services.Configure<KestrelServerOptions>(options =>
{
    options.Limits.MaxRequestBodySize = int.MaxValue;
});

builder.Build().Run();
```

Unfortunately we do need [[builder.Services](http://builder.services/)](http://builder.Services).AddOpenTelemetry, but commenting out '*.useAzureMonitorExporter*' often fixes issues with it running locally.

The *local.settings.json* file would need to have:
```cs
{
    "IsEncrypted": false,
    "Values": {
        "AzureWebJobsStorage": "UseDevelopmentStorage=true",
        "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated"
    }
}
```


## Basic Function App Project
The Function App project will have a *Program.cs* file, and at least one other *.cs* file for the functions themselves, instead of everything being in just a single *run.csx*.

When opening or creating a new project in Visual Studio, we want the Azure Functions template. This should be based on the '.NET 10.0 Isolated (Long Term Support)' framework.

The project will run, with a template HTTP trigger function added, and we can use Bruno or Postman to send a POST request to [http://localhost:7141/api/Function.](http://localhost:7141/api/Function.) The function should send 'Welcome to Azure Functions!' as the response.

The code in one of our older Function Apps looked something like this:
```cs
public static async Task<IActionResult> Run(HttpRequest req, ILogger log)
{
    [...]
    return new OkObjectResult(new FileContentResult(fileBytes, "application/pdf"))
    {
        StatusCode = (int)HttpStatusCode.OK
    };
}


```

Implemented in the new Function App project, it looks something like this:

```cs
[Function("MyFunction")]
public async Task<IActionResult> Run(
[HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequest req)
{
  [...]
  return new OkObjectResult(new FileContentResult(fileBytes, "application/pdf"))
  {
    StatusCode = (int)HttpStatusCode.OK
  };
}
```

Logging comes from instantiating ILogger. Most of that's already set up in the .NET Framework template.
```cs
private readonly ILogger<MyFunction> _logger;

public MyFunction(ILogger<MyFunction> logger)
{
  _logger = logger;
}
```

The method attribute ([Function("MyFunction")]) is essentially the endpoint the Logic App callls the Function App with. An HTTP request for testing this locally would look something like:
```
POST http://localhost:7021/api/MyFunction
```

Since this started looking more like a conventional .NET API project, I spent time extracting a lot of the original code to data model and helper classes, implementing SRP the best I could, and using ReSharper for the more awkward refactoring.

I wasn't too bothered with dependency injection and interface, because the Function App isn't touching a database and is only ever getting used in one context.

When the Function App runs locally, we should see this console message:

```
Azure Functions Core Tools
[...]
[...] Azure Functions .NET Worker (PID: 5300) initialized in debug mode. Waiting for debugger to attach...
[...] Worker process started and initialized.
Functions:
        MyFunction: [GET,POST] http://localhost:7021/api/MyFunction
        MyOtherFunction: [GET,POST] http://localhost:7021/api/MyOtherFunction
```

To test this, I pulled the JSON from the Azure Logic App's run history, and sent that as a request payload to the endpoints, using Bruno.

At this point, it's best to make sure the Visual Studio is back up, or in a repo somewhere, as 'isolated worker' Function App code isn't accessible in the Azure Portal.


## Links

- [[Understanding the Isolated Worker Model - DEV Community](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/%5Bhttps://dev.to/martin_oehlert/understanding-the-isolated-worker-model-5gd4)]([https://dev.to/martin_oehlert/understanding-the-isolated-worker-model-5gd4)]([https://dev.to/martin_oehlert/understanding-the-isolated-worker-model-5gd4\](https://dev.to/martin_oehlert/understanding-the-isolated-worker-model-5gd4%5C)))

- [[Down the Rabbit Hole of Using SelectPdf on Microsoft Azure - [scarbrough.co.uk](http://scarbrough.co.uk)](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/%5Bhttps://scarbrough.co.uk/post/development/selectpdf-azure/)]([https://scarbrough.co.uk/post/development/selectpdf-azure/)]([https://scarbrough.co.uk/post/development/selectpdf-azure/\](https://scarbrough.co.uk/post/development/selectpdf-azure/%5C)))

- [[Guide for running C# Azure Functions in an isolated worker process | Microsoft Learn](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/%5Bhttps://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide?tabs=ihostapplicationbuilder%2Cconfig%2Cwindows)]([https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide?tabs=ihostapplicationbuilder%2Cconfig%2Cwindows)]([https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide?tabs=ihostapplicationbuilder%2Cconfig%2Cwindows\](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide?tabs=ihostapplicationbuilder%2Cconfig%2Cwindows%5C)))

- [[Migrate C# Apps from In-process to Isolated Worker Model | Microsoft Learn](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/%5Bhttps://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model?tabs=net8)]([https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model?tabs=net8)]([https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model?tabs=net8\](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model?tabs=net8%5C)))

- [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal?tabs=core-tools&pivots=flex-consumption-plan](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal?tabs=core-tools&pivots=flex-consumption-plan)