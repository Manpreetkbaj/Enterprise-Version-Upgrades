# ASP.NET Core Upgrade

Modern hosting:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();

app.Run();
```

Review:
- middleware order
- auth/authz
- endpoint routing
- CORS
- dependency injection
- health checks
