Welcome to the mycelium-fabric wiki!

## Scope and ownership

**Central Package Management (CPM)** makes a shared file own NuGet dependency versions.

Root `Directory.Packages.props` owns versions for:

- `Mycelium.Fabric.ConcurrentServer`
- `Mycelium.Fabric.ConcurrentServer.Tests`

`Mycelium.Fabric.Mcp` and `Mycelium.Fabric.Mcp.Tests` retain versions in their project files and remain outside this CPM scope. The server migration does not complete repository-wide adoption.

Each direct dependency has one central `PackageVersion`. Its consuming project retains a `PackageReference` without `Version` or `VersionOverride`. A central version entry does not add a dependency to a project. The server's own product `Version` is independent of dependency versions.

`CentralPackageTransitivePinningEnabled=false`: indirect dependencies—packages required by other packages—follow ordinary NuGet dependency constraints. Do not add direct references or enable transitive pinning to force lower indirect versions.

## Version policy

The server and tests maintain compatible, supported dependencies. Assess updates against required APIs, .NET compatibility, indirect dependency requirements, support status and security advisories. Centralizing versions does not require upgrading packages.

A **dependency floor** is a deliberately maintained minimum package version. **There are no deliberately floored Fabric packages.** The comment in `Directory.Packages.props` records this empty list.

Library floors selected for other target frameworks do not automatically apply to Fabric's .NET 10 application and tests.

Routine compatible updates preserve target frameworks, SDK choices, public behavior, project boundaries and verification requirements.

A deliberate floor requires explicit architectural approval supported by its consumer, required APIs, framework compatibility, indirect dependency constraints and security evidence. Approved floors are mirrored only in outdated-check exclusions; they never suppress deprecation or vulnerability checks.

## Updating dependencies

1. Review release notes, compatibility, dependency requirements and security advisories.
2. For the two CPM projects, change the dependency version in `Directory.Packages.props`. An authorized new dependency also needs a `PackageReference` in each consuming project and one central version. Preserve reference conditions and package settings; do not use version overrides to conceal differences.
3. Restore packages, build and run the existing server tests. Shared configuration changes also require solution builds and tests, including existing MCP tests as regression checks.
4. Review the resulting package versions and dependency reports.

Compare fresh restores using the same .NET SDK and settings. **Restore** resolves and downloads required packages. .NET 10 can omit packages whose code the runtime already provides; this is called **package pruning**. Older cached restore information can therefore contain extra packages without indicating a CPM regression.

## Package settings

The project files own `PrivateAssets`, `IncludeAssets` and any `ExcludeAssets` on their `PackageReference` items:

- `PrivateAssets` controls what flows to consuming projects.
- `IncludeAssets` and `ExcludeAssets` control which package contents are used locally.

These settings belong on `PackageReference`, not `PackageVersion`.

Both `coverlet.collector` and `coverlet.msbuild` retain:

- `PrivateAssets=all`
- `IncludeAssets=runtime; build; native; contentfiles; analyzers; buildtransitive`
- No explicit `ExcludeAssets`

The test project remains `IsPackable=false`. No shared `Directory.Build.targets` is needed for these settings.

## Dependency checks

After restoring the solution, run these commands from the repository root:

```powershell
dotnet list Mycelium.Fabric.sln package --outdated --include-transitive --no-restore
dotnet list Mycelium.Fabric.sln package --deprecated --include-transitive --no-restore
dotnet list Mycelium.Fabric.sln package --vulnerable --include-transitive --no-restore
```

`--include-transitive` includes indirect dependencies. `--no-restore` uses the existing restore results.

The [dependency workflow](https://github.com/mycelium-cmbse/mycelium-fabric/blob/development/.github/workflows/nuget-reference-check.yml) distinguishes full reports from summaries used to synchronize a GitHub issue:

- **Outdated** means a newer version is available. Both the full report and issue summary include indirect dependencies, with existing exclusions for `Microsoft.NETCore.Platforms` and `Microsoft.NETCore.Targets`. These exclusions are separate from deliberate Fabric floors.
- **Deprecated** means the package maintainer has marked a package as deprecated. **Vulnerable** means a known security issue is reported. Both checks include indirect dependencies and do not use the outdated exclusions.
- Full reports include test projects. All three issue summaries exclude `*.Tests` project sections. Findings confined to tests remain visible in reports without themselves triggering an issue.
- Issue synchronization runs outside pull-request events. Local report commands do not create or modify GitHub issues.

An outdated result alone does not select an upgrade. Review deprecation and security findings even when an intentional version policy affects outdated results.

See Microsoft's [Central Package Management documentation](https://learn.microsoft.com/en-us/nuget/consume-packages/central-package-management) for NuGet behavior.