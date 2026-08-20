# .NET Framework -> Modern .NET

Migration concerns:
- unsupported APIs
- Windows-only libraries
- config files
- IIS dependencies
- old ASP.NET patterns
- WCF
- NuGet packages
- authentication libraries

Recommended:
1. identify platform-specific dependencies
2. isolate adapters
3. add tests
4. move shared libraries first
5. modernize hosting
6. containerize if appropriate
