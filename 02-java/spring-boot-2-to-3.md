# Spring Boot 2 -> 3

Major impact areas:
- Java baseline
- Jakarta namespace
- Spring Security changes
- Hibernate changes
- observability defaults
- dependency versions

Example:

```java
// Before
import javax.validation.Valid;

// After
import jakarta.validation.Valid;
```

Also:

```java
// Before
import javax.persistence.Entity;

// After
import jakarta.persistence.Entity;
```

Test serialization, JPA mappings and security flows carefully.
