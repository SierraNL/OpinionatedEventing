# AGENTS.md — OpinionatedEventing

A suite of opinionated .NET 10/11 libraries for event-driven and command-driven messaging, targeting Azure Service Bus and RabbitMQ. The design philosophy is explicit, safe defaults over flexibility.

Full requirements are in [REQUIREMENTS.md](REQUIREMENTS.md). GitHub issues map one-to-one to library packages.

Consumer-facing documentation and agent guidance (guides, API cheat sheet, `llms.txt`, Copilot/Claude templates) live on the website, the single source of truth: <https://opinionated-eventing.com/> (repo `SierraNL/opinionated-eventing-website`). This repository does not contain a `docs/` folder — update the website instead of duplicating content here. If you are an agent *using* the library (not contributing to it), start at <https://opinionated-eventing.com/llms.txt>.

## Repository layout

```
src/
  OpinionatedEventing.Abstractions/    # Pure contracts — IEvent, ICommand, IPublisher, IOutboxStore, AggregateRoot, handler interfaces; no infra deps
  OpinionatedEventing/                 # Runtime hosting — MessageHandlerRunner, MessagingContext, DI extensions, diagnostics, options
  OpinionatedEventing.Outbox/          # Background dispatcher + IOutboxStore contract
  OpinionatedEventing.EntityFramework/ # EF Core outbox store + domain event interceptor + saga state
  OpinionatedEventing.Sagas/           # Orchestration + choreography engine
  OpinionatedEventing.AzureServiceBus/ # ASB transport + connectivity health check
  OpinionatedEventing.RabbitMQ/        # RabbitMQ transport + connectivity health check
  OpinionatedEventing.Aspire.RabbitMQ/       # Aspire AppHost extension — RabbitMQ container (AppHost only)
  OpinionatedEventing.Aspire.AzureServiceBus/ # Aspire AppHost extension — ASB emulator (AppHost only)
  OpinionatedEventing.Testing/         # Test helpers — not for production use
tests/
  *.Tests/   # xUnit unit / integration tests (no containers unless Category=Integration)
  *.Specs/   # Reqnroll BDD specs
```

## Non-negotiable design rules

1. **No direct broker publish.** All messages go through `IPublisher` → `IOutboxStore` → `OutboxDispatcherWorker` → transport. Never call the broker SDK directly from application or library code.

2. **Strict ICommand / IEvent separation.** `PublishEventAsync<T>` only accepts `T : IEvent`. `SendCommandAsync<T>` only accepts `T : ICommand`. Do not blur this line.

3. **Aggregates raise events, never commands.** `AggregateRoot.RaiseDomainEvent(IEvent)` only. The EF Core interceptor harvests and routes them — aggregates must not receive `IPublisher` as a dependency.

4. **EF Core interceptor is the only harvest point.** Domain events on aggregates are written to the outbox inside `SavingChangesAsync`. Do not add alternative publish paths.

5. **`System.Text.Json` only.** No `Newtonsoft.Json` anywhere.

6. **`ILogger<T>` only for logging.** No Serilog, NLog, or other concrete logging libraries as dependencies.

7. **No OTel package dependencies in libraries.** Use `System.Diagnostics.ActivitySource` and `System.Diagnostics.Metrics`. Consumers bring their own OTel SDK.

8. **Central package versioning.** Never add a `Version` attribute to `<PackageReference>` in a `.csproj`. All versions live in `Directory.Packages.props`. Never use `VersionOverride` either: `Microsoft.Extensions.*` and EF Core have a conditional `net10.0` (10.0.x) and `net11.0` (11.0.x) entry per package there. CI enforces this.

   **Library dependency versions are floors.** The versions in `Directory.Packages.props` for `Microsoft.Extensions.*`, EF Core and other packages the shipped libraries depend on are the *minimum* version consumers are forced to; raising one forces every consumer up. Do not bump them for routine patch/minor releases. Bump only when the library needs a fix or API from the newer version (e.g. a security fix), as a deliberate manual change that moves the whole set of related packages together (all `Microsoft.EntityFrameworkCore*`, all `Microsoft.Extensions.*`) to avoid `NU1605` downgrade errors. Dependabot is configured to ignore patch/minor updates for these; test-only and sample-only packages may float.

   **Security pins for transitive dependencies.** To force a patched version of a vulnerable *transitive* package, add a `PackageVersion` entry (per-TFM `Condition` where the 10.0.x / 11.0.x lines differ) in the "Security pins" group of `Directory.Packages.props`, plus a direct `<PackageReference Include="..." PrivateAssets="All" />` (with a comment citing the advisory) in each affected project. Do not enable `CentralPackageTransitivePinningEnabled`; the repo uses explicit per-project references instead.

9. **No mocking frameworks in tests.** Use `InMemoryOutboxStore`, `FakePublisher`, `FakeMessagingContext` from `OpinionatedEventing.Testing`, or hand-written fakes.

10. **Integration tests must be tagged.** `[Trait("Category", "Integration")]` on any test that needs Docker / Testcontainers. This lets CI skip them on fast runs.

## Code style

- `#nullable enable` everywhere — no `null!` suppressions without a comment explaining why
- `TreatWarningsAsErrors=true`
- `async Task` + `CancellationToken` on every async public method
- No shared mutable static state — all state must be DI-scoped
- XML `<summary>` doc comments on all `public` and `protected` members in `src/` projects
- Target frameworks: `net10.0;net11.0` (set in `Directory.Build.props` — do not override per project)
- C# naming and formatting rules are enforced via [`.editorconfig`](.editorconfig): file-scoped namespaces, Allman braces, `_camelCase` private fields, `s_camelCase` private static fields, explicit types preferred over `var`
- Use `using var` (or `await using var`) for every `IDisposable` / `IAsyncDisposable` — including inside test methods; never call `.Dispose()` manually at end of scope
- Prefer `.Where(predicate)` over `foreach` + `if (!condition) continue`; prefer `.Select(transform)` over `foreach` + `var x = transform(item)` when the body only uses `x`
- Use `dict.TryGetValue(key, out var v)` instead of `dict.ContainsKey(key)` followed by `dict[key]`
- `catch (Exception)` is acceptable **only** in: top-level background-service loops (to prevent host crash), best-effort cleanup calls (stop/pause/resume with `LogWarning`), health checks (must not throw), and reflection-based discovery with a "skip silently" comment. Everywhere else, catch a specific exception type.

## Running locally

```bash
dotnet restore
dotnet build
dotnet test -- --filter-trait "Category!=Integration"   # fast, no Docker needed
dotnet test -- --filter-trait "Category=Integration"    # requires Docker (Testcontainers)
```

> **Note:** Use `-- --filter-trait` (MTP syntax), not `--filter`. The CI pipeline uses the same syntax.

### dotnet CLI notes

- **`dotnet test` requires `--project`**, not a bare path: `dotnet test --project tests/Foo/Foo.csproj`
- **`dotnet build`/`test` with a path** does not need `--project`: `dotnet build tests/Foo/Foo.csproj`
- **`cref` attributes in XML docs** must use the fully qualified type name when the type lives in a different namespace within the same project (e.g. `<see cref="OpinionatedEventing.Outbox.IOutboxStore"/>`)

### Shell scripting

On Windows, use `pwsh` (PowerShell) for scripting tasks — never Python. Example: `pwsh -Command "..."`.

## Planning

For any non-trivial implementation task, **present a plan and get explicit confirmation before writing code**. A task is non-trivial if it touches more than one file, introduces a new abstraction, or has architectural trade-offs worth discussing. Keep the plan concise: what will change, why, and any notable trade-offs. Only proceed once the user approves.

## Issue tracking & branching

The GitHub repository is **`SierraNL/OpinionatedEventing`**.

When implementing an issue, always fetch and reset to `origin/main` before creating a branch named `issue/<number>-<short-description>`, then open a PR targeting `main`.
