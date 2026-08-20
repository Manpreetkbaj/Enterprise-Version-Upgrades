# Rollout & Rollback

Preferred:
- feature flags
- canary
- blue/green
- progressive traffic shift

Rollback must be tested before deployment.

Watch:
- error rate
- latency
- CPU/memory
- GC
- DB pool usage
- Kafka lag
- frontend JS errors
- authentication failures
