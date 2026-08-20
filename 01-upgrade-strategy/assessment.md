# Upgrade Assessment

Before changing versions, inventory:

- runtime versions
- frameworks
- build tools
- direct dependencies
- transitive dependencies
- container base images
- CI/CD runners
- test frameworks
- database drivers
- security libraries
- third-party integrations

## Risk categories

Low:
patch/minor dependency with strong test coverage.

Medium:
framework upgrade with some API changes.

High:
runtime + framework + persistence + frontend major upgrade together.

Prefer smaller migration steps over a giant-bang upgrade.
