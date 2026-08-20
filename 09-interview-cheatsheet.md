# Version Upgrade Interview Cheat Sheet

## Key principle

Treat version upgrades as production modernization programs, not dependency-file edits.

## Explain your approach

1. inventory
2. compatibility matrix
3. risk segmentation
4. reference migration
5. automate
6. test in layers
7. canary
8. observe
9. rollback
10. clean deprecated code afterward

## Common risks

- hidden breaking changes
- transitive dependencies
- security libraries
- serialization
- DB behavior
- frontend rendering
- CI runners
- container images
- observability agents
