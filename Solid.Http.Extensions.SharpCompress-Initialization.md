## Initialization
Solid.Http.Extensions.Zip is designed to work with Solid.Http and Solid.Http.Core.

### With Solid.Http.Core
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddSolidHttpCore()
            .AddSharpCompress();
    }
}
```
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddSolidHttpCore()
            .AddSharpCompress(
                new SharpCompressOptions(
                    options: new ReaderOptions
                    {
                        LookForHeader = false
                    },
                    mimeTypes: new List<string>()
                    {
                        "application/octet-stream"
                    },
                    useDefaultMimeTypes: false,
                    tarArchivesAreGziped: false
                )
            );
    }
}
```

### With Solid.Http
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddSolidHttp()
            .AddSharpCompress();
    }
}
```
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddSolidHttp()
            .AddSharpCompress(
                new SharpCompressOptions(
                    options: new ReaderOptions
                    {
                        LookForHeader = false
                    },
                    mimeTypes: new List<string>()
                    {
                        "application/octet-stream"
                    },
                    useDefaultMimeTypes: false,
                    tarArchivesAreGziped: false
                )
            );
    }
}
```