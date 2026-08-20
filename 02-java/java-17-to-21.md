# Java 17 -> 21

Typical work:
- update JDK
- update CI image
- update container base image
- review JVM flags
- re-run static analysis
- verify reflection/module issues
- test GC/performance
- upgrade build plugins

Example Docker change:

```dockerfile
# Before
FROM eclipse-temurin:17-jre

# After
FROM eclipse-temurin:21-jre
```

Check:
- deprecated JVM flags
- bytecode tooling
- code coverage agents
- APM agents
- annotation processors
