## Initialization
Solid.Http.Extensions.Zip is designed to work with Solid.Http and Solid.Http.Core.

### SharpCompressOptions
  * `ReaderOptions`
    This is the `SharpCompress.Readers.ReaderOptions` and will be used when the archives are constructed
  * `MimeTypes`
    The mimetypes that are associated with the extension. If the mimetypes are encountered, the extension will try to create the requested Archive. There are some default mimetypes that are provided by default. These are ```csharp
"application/zip",
"application/x-rar-compressed",
"application/x-tar",
"application/x-7z-compressed"
```
and will be installed by default, you can how ever chose not to have the installed provide your own with the `mimeType` list. The `useDefaultMimeTypes` flag in the `SharpCompressOptions` changes this behavior. If `useDefaultMimeTypes` is set to `true` and the `mimeTypes` list is provided, these mimetypes are additional mimetypes to the default ones. 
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