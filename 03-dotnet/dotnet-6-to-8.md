# .NET 6 -> .NET 8+

Update:

```xml
<TargetFramework>net8.0</TargetFramework>
```

Then:
- update SDK
- update packages
- run analyzers
- test trimming/AOT only if needed
- validate JSON behavior
- validate EF Core provider compatibility
