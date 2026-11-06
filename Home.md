TenantGuard checks that a multi-tenant EF Core app's query filters isolate every tenant: at build with Roslyn analyzers, at startup with model rules, on `SaveChanges` with a write guard, and in tests with an isolation probe. It works on Finbuckle, any tenancy package and hand-rolled query filters.

The documentation lives in the repository's [`docs/`](https://github.com/jimmykurian/tenantguard/tree/main/docs) folder and is published at **<https://tenantguard.is-cool.dev/>**, so it's reviewed and versioned with the code. This wiki points to it rather than copying it.

## Start here

| | |
| --- | --- |
| [Why TenantGuard](https://tenantguard.is-cool.dev/guides/why/) | The leaks query filters leave open, and which layer catches each |
| [Hand-rolled filters](https://tenantguard.is-cool.dev/guides/hand-rolled/) | Add TenantGuard to an app with its own `HasQueryFilter` calls |
| [Finbuckle](https://tenantguard.is-cool.dev/guides/finbuckle/) | Add TenantGuard to a Finbuckle.MultiTenant app |
| [Testing with the probe](https://tenantguard.is-cool.dev/guides/testing/) | Prove isolation for every entity in a test |
| [Migrating an existing app](https://tenantguard.is-cool.dev/guides/migrating/) | Start in a running app and work through the findings |
| [Rules](https://tenantguard.is-cool.dev/reference/rules/) | TGM001 to TGM010: what each catches and how to fix it |
| [Analyzers](https://tenantguard.is-cool.dev/reference/analyzers/) | TG001 to TG004, the compile-time checks |
| [Reference](https://tenantguard.is-cool.dev/reference/) | The write guard, the probe, the validate tool, options, exceptions and logging |
| [FAQ](https://github.com/jimmykurian/tenantguard#faq) | Common questions, and what TenantGuard doesn't check yet |

## Project

- [Roadmap](https://github.com/users/jimmykurian/projects/2): what's planned next, by milestone
- [Discussions](https://github.com/jimmykurian/tenantguard/discussions): questions, ideas and show and tell
- [Issues](https://github.com/jimmykurian/tenantguard/issues): bugs and wrong findings
- [Releases](https://github.com/jimmykurian/tenantguard/releases) and the [changelog](https://github.com/jimmykurian/tenantguard/blob/main/CHANGELOG.md)
- [Contributing](https://github.com/jimmykurian/tenantguard/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/jimmykurian/tenantguard/blob/main/SECURITY.md): report a vulnerability privately, never in an issue or a discussion
