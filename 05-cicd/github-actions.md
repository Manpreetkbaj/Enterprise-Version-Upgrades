# CI/CD Upgrade Changes

Java:

```yaml
- uses: actions/setup-java@v4
  with:
    distribution: temurin
    java-version: 21
```

.NET:

```yaml
- uses: actions/setup-dotnet@v4
  with:
    dotnet-version: 8.0.x
```

Node:

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20
```

Run old and new pipelines in parallel during migration where feasible.
