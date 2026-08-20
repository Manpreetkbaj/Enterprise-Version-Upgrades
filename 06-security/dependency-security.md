# Security During Version Upgrades

Version upgrades are a good time to remove vulnerable dependencies.

Check:
- CVEs
- TLS defaults
- authentication library versions
- crypto providers
- deprecated protocols
- secret handling
- container vulnerabilities

Do not accept a runtime upgrade while leaving old vulnerable libraries untouched.
