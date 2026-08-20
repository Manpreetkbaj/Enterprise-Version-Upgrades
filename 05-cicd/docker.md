# Docker Runtime Upgrade

Upgrade:
- Java base image
- .NET runtime/sdk image
- Node build image
- OS distribution

Example:

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0
```

Scan images after upgrade and verify:
- CA certificates
- timezone data
- libc/native dependencies
