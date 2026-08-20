# Compatibility Matrix

Track compatibility explicitly.

| Layer | Current | Target | Risk | Notes |
|---|---|---|---|---|
| Java | 17 | 21 | Medium | JVM/runtime validation |
| Spring Boot | 2.7 | 3.x | High | Jakarta namespace |
| Gradle | 7 | 8 | Medium | plugin compatibility |
| PostgreSQL Driver | old | current | Medium | TLS/type changes |
| React | 17 | 18/19 | Medium | rendering behavior |
| Node | 16 | 20+ | Medium | build tool compatibility |
| .NET | 6 | 8 | Medium | package/runtime checks |

The matrix should be reviewed before coding starts.
