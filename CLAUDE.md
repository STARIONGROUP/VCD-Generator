# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

VCD Generator (`vcdg`, published on nuget.org as a dotnet tool) produces a Verification Control Document: a report recording which NUnit tests verify which requirements. Inputs are a requirements spreadsheet (.xlsx) and NUnit XML result files (`*.Result.xml`, as written by `NunitXml.TestLogger`). Targets .NET 10.

## Commands

```
dotnet restore VCD-Generator.sln
dotnet build VCD-Generator.sln
dotnet test VCD-Generator.sln
dotnet test VCD-Generator.sln --filter "FullyQualifiedName~MatchMakerTestFixture"        # one fixture
dotnet test VCD-Generator.sln --filter "FullyQualifiedName~MatchMakerTestFixture.<Test>"  # one test
```

Run the tool locally the way CI does (from the repo root, after a build):

```
dotnet run --project VCD-Generator -- -rf VCD-Generator.Tests/Data/Requirements-01.xlsx --requirements-sheet-name requirements --requirements-id-column Identifier --requirements-text-column "Requirement Text" --source-directory . --output-report vcd-report.xlsx
```

CI also publishes a single-file Windows binary; keep this command in sync with `.github/workflows/release.yml`:

```
dotnet publish VCD-Generator/VCD-Generator.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o standalone
```

NuGet package versions are managed centrally in `Directory.Packages.props`: add or update a version there with `<PackageVersion>`, and reference the package from a project with a `<PackageReference>` that has no `Version` attribute.

`Directory.Build.props` enables NuGetAudit for all packages (transitive included) and turns high/critical vulnerabilities (NU1903/NU1904) into restore errors. Fix one by updating the package, or by overriding the vulnerable transitive package with a `PackageReference` in the project that brings it in (see SECURITY.md).

## Architecture

A single root command, wired up in `Program.cs`:

- `Commands/GenerateCommand.cs` is a System.CommandLine `RootCommand` that defines the options; its nested `Handler` holds the parsed values and runs the pipeline. `Program.Main` builds a Generic Host per invocation (Serilog configured from `appsettings.json`, logs go to `./logs/`), registers the services as singletons, resolves the `Handler`, and calls `GenerateCommand.BindTo(handler, parseResult)` to copy option values onto it. A new option therefore needs a property on `GenerateCommand`, a property on `Handler`, and a line in `BindTo`.
- The pipeline in `Handler.InvokeAsync` is: `IRequirementsReader` (ClosedXML; sheet and id/text columns chosen by header name, defaulting to the first sheet / first used column) → `ITestResultReader` (recursively finds `*.Result.xml`, reads each `test-case`'s `name`, `fullname`, `result` and its `Description` and `REQUIREMENT-ID` properties) → `IMatchMaker` (adds each test case to every requirement whose identifier appears in the test case's `RequirementId` list, mutating `Requirement.TestCases`) → `IReportGenerator`.
- The link between a test and a requirement is an NUnit property: `[Test, Property("REQUIREMENT-ID", "REQ-01")]`. The tool's own tests use this convention, and CI runs `vcdg` over this repository's own results.
- `ReportGenerator` supports `ReportKind.SpreadSheet` and `ReportKind.Html`, but the CLI always requests the spreadsheet. `--add-status-column` appends a colour-coded STATUS column derived by `ReportGenerator.DeriveStatus`.
- Services take an optional `ILoggerFactory` and fall back to `NullLogger`, so tests construct them directly without DI.
- Expected input errors are signalled with `SheetNotFoundException` / `InvalidRequirementsFormatException` and turned into a red message and exit code -1 by the handler.

Test data (`VCD-Generator.Tests/Data/`: two requirements workbooks and a sample result XML) is copied to the test output directory; tests reference it from there.

## Conventions

From `.github/CONTRIBUTING.md`:

- 4-space indentation; no `_` prefix on members; always use `this.` for instance members.
- `using` directives go inside the namespace.
- Curly braces on every block, even single-line ones; no `#region`.
- `var` unless the type is not obvious; C# type aliases (`int`, `string`).
- Every source file starts with the Starion Group Apache-2.0 copyright header (copy it from an existing file); public members have XML doc comments.

Work happens on branches off `development`; PRs target `development`. Releases are made by the manual Nuget-Release workflow (`release.yml`) from `development`, using `<Version>` in `VCD-Generator/VCD-Generator.csproj` (update `<PackageReleaseNotes>` alongside it); run it with `dry_run` to check a release without publishing.
