# Spring Security Modernization

Older style may use `WebSecurityConfigurerAdapter`.

Modern style:

```java
@Bean
SecurityFilterChain security(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/actuator/health").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(oauth -> oauth.jwt())
        .build();
}
```

Re-test:
- role mapping
- scopes
- CORS
- CSRF
- JWT issuer/audience validation
