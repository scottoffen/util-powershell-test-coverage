# Combined .NET Test Coverage

A small, cross-platform PowerShell script that runs the tests across every solution in a repository and merges the results into one code coverage report. It works for any layout, whether you have a single solution with one test project or several solutions with many, and always produces a single report covering everything that ran.

The repository ships three files that work together:

- `test-coverage.ps1`: the script you run.
- `src/coverlet.runsettings`: coverage collection settings.
- `src/.config/dotnet-tools.json`: pins ReportGenerator as a local tool so nobody needs a global install.

## How it works

Running the script performs these steps in order:

1. Discovers every solution under `src/*.sln`.
2. Builds each solution.
3. Runs `dotnet test` against each solution with coverage collection enabled, writing results into a `TestResults/` folder.
4. Collects every `coverage.cobertura.xml` produced by every test project.
5. Merges them into one report using ReportGenerator, written to `coverage/`.
6. Opens the HTML report in your browser (skipped with `-NoOpen`).

If any tests fail, the report is still generated rather than skipped.

## Repository layout

| Path | What it is | Provided by |
| --- | --- | --- |
| `test-coverage.ps1` | The script you run, at the repository root | This repo |
| `src/coverlet.runsettings` | Coverage collection settings | This repo |
| `src/.config/dotnet-tools.json` | Pins ReportGenerator as a local tool | This repo |
| `src/*.sln` | Your solutions, discovered automatically | You |
| `src/**` | Your projects and test projects | You |
| `coverage/` | The merged HTML report and text summary | Generated |
| `TestResults/` | Raw coverage data from the test run | Generated |

The script runs from the repository root and discovers solutions under `src/`. You can point it at a specific solution with `-Solution` (see Usage); the other locations are fixed unless you edit the script.

## Prerequisites

- PowerShell 7 or later (`pwsh`). The script uses the `$IsWindows`, `$IsMacOS`, and `$IsLinux` automatic variables, which do not exist in Windows PowerShell 5.1.
- A .NET SDK capable of building and testing your projects.
- Each test project must reference `coverlet.collector` and `Microsoft.NET.Test.Sdk`. The collector is what produces coverage when the script passes `--collect:"XPlat Code Coverage"`. Without it, no coverage files are written and the script stops with a clear error.

Use a recent `coverlet.collector` (6.0.2 or newer is a safe floor). Older versions have known bugs where `[ExcludeFromCodeCoverage]` is not honored reliably.

Add the packages to each test project:

```xml
<ItemGroup>
  <PackageReference Include="Microsoft.NET.Test.Sdk" Version="..." />
  <PackageReference Include="coverlet.collector" Version="...">
    <PrivateAssets>all</PrivateAssets>
    <IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
  </PackageReference>
</ItemGroup>
```

## Setup

1. Copy the three files into your repository, preserving the paths shown in Repository layout.
2. Add `coverlet.collector` and `Microsoft.NET.Test.Sdk` to every test project (see Prerequisites).
3. Keep the generated files out of source control. Add these entries to your `.gitignore`:
   ```gitignore
   # Coverage report (written to the repo root by test-coverage.ps1)
   /coverage/

   # Test results. The script consolidates these at the repo root, but
   # dotnet test also writes a TestResults folder next to each test project
   # when it is run directly. This unanchored entry ignores both.
   [Tt]est[Rr]esult*/
   ```
   `/coverage/` is anchored to the repository root, so it only matches the report folder the script produces. `TestResults/` has no leading slash, so it matches a folder of that name at any depth, which catches both the consolidated folder and any per-project ones.

## Usage

Run it from the repository root. If you are already in a PowerShell session, run it directly:

```
./test-coverage.ps1
```

From any other shell (bash, zsh, cmd, or a freshly opened terminal), prefix it with `pwsh` so it runs under PowerShell:

```
pwsh ./test-coverage.ps1
```

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `-Solution` | string[] | autodiscovered | One or more solution paths to use instead of discovering `src/*.sln`. |
| `-NoOpen` | switch | off | Do not open the HTML report when finished. Use this in CI, or any time you only want the files on disk. |

Examples:

```
# Discover every src/*.sln, run all tests, open the report
./test-coverage.ps1

# Same, but do not launch a browser (suitable for CI)
./test-coverage.ps1 -NoOpen

# Run a specific solution only
./test-coverage.ps1 -Solution src/MyApp.sln
```

### Output

The merged report is written to `coverage/` at the repository root. Open `coverage/index.html` for the full HTML report, or read `coverage/Summary.txt` for a plain-text summary. Both `coverage/` and the intermediate `TestResults/` folder are wiped and recreated on every run, so treat them as disposable and keep them out of source control (see Setup).

### Exit code

The script exits with `0` when everything passes. If tests fail, it still generates the report, then exits with the test runner's exit code. This lets you wire it into a pipeline and have the job fail on test failures while still publishing coverage.

## Configuration

### Coverage settings (`src/coverlet.runsettings`)

This file configures the coverage collector. A representative version:

```xml
<?xml version="1.0" encoding="utf-8"?>
<RunSettings>
  <DataCollectionRunSettings>
    <DataCollectors>
      <DataCollector friendlyName="XPlat Code Coverage">
        <Configuration>
          <!-- Format is intentionally left at the default (cobertura).
               The script searches for coverage.cobertura.xml, so changing
               this will break report collection. -->

          <!-- ExcludeFromCodeCoverageAttribute is honored by default on recent
               collectors, but it is listed here as a safety net for consumers
               on older versions. The others exclude generated code. -->
          <ExcludeByAttribute>ExcludeFromCodeCoverageAttribute,GeneratedCodeAttribute,CompilerGeneratedAttribute</ExcludeByAttribute>

          <!-- Exclude code that cannot take an attribute, such as EF Core migrations. -->
          <ExcludeByFile>**/Migrations/*.cs</ExcludeByFile>

          <!-- Skip trivial auto-implemented property getters and setters. -->
          <SkipAutoProps>true</SkipAutoProps>
        </Configuration>
      </DataCollector>
    </DataCollectors>
  </DataCollectionRunSettings>
</RunSettings>
```

Notes:

- Do not set `Format` to anything other than cobertura unless you also update the filename the script searches for. The two are linked.
- `ExcludeByFile` uses glob patterns. Adjust `**/Migrations/*.cs` to match where your generated code lives, or remove it if you have none.
- The collector already excludes its own assemblies and the common test framework assemblies. Any filters you add are appended to those defaults rather than replacing them, so you do not need to re-add them.

### Build options (`test-coverage.ps1`)

The build step runs a plain `dotnet build` on each discovered solution. If your projects need specific MSBuild properties at build time, add them to that `dotnet build` call.

### ReportGenerator

The script builds the report with ReportGenerator, which it locates in this order:

1. The local tool manifest at `src/.config/dotnet-tools.json`, if present. The script restores and runs it automatically, so there is nothing to install by hand. This is the default and the reproducible choice, since the version is pinned in the repo.
2. A globally installed `reportgenerator` on your PATH, used only when the manifest is absent.

If it finds neither, the script stops and tells you how to install one.

To use the global option, delete the manifest and install the tool:

```
dotnet tool install --global dotnet-reportgenerator-globaltool
```

If you keep the manifest instead, update its pinned version with:

```
dotnet tool update dotnet-reportgenerator-globaltool --tool-manifest ./src/.config/dotnet-tools.json
```

Keep the exact version pin rather than a floating range; that pin is the whole point of the manifest.

One caveat when you keep the manifest and distribute this widely: if it contains `"rollForward": false`, the tool only runs on a .NET runtime whose major version matches one that ReportGenerator's package targets, so a machine that has only a newer runtime can hit a "runtime not found" error. To let it run on whatever modern .NET a consumer has, remove the `rollForward` line or set it to `true`.

To change what the report contains, edit the ReportGenerator arguments in `test-coverage.ps1`. They default to an inline HTML report plus a text summary.

## Using it in CI

The script is built for local use, but `-NoOpen` makes it safe in a pipeline. A minimal GitHub Actions job that publishes the report as a downloadable artifact:

```yaml
name: Coverage
on:
  push:
    branches: [ main ]

jobs:
  coverage:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-dotnet@v5
        with:
          dotnet-version: '9.0.x'   # match your target

      - name: Run tests and generate coverage
        shell: pwsh
        run: ./test-coverage.ps1 -NoOpen

      - name: Upload coverage report
        if: always()          # upload even when tests fail
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
```

The `if: always()` matters. Because the script exits non-zero when tests fail, the upload step would otherwise be skipped on exactly the runs where you most want the report.

To show the headline numbers directly on the run page without downloading anything, append the text summary to the job summary:

````yaml
      - name: Coverage summary
        if: always()
        shell: pwsh
        run: |
          "## Coverage summary" | Add-Content $env:GITHUB_STEP_SUMMARY
          '```' | Add-Content $env:GITHUB_STEP_SUMMARY
          Get-Content coverage/Summary.txt | Add-Content $env:GITHUB_STEP_SUMMARY
          '```' | Add-Content $env:GITHUB_STEP_SUMMARY
````

If you want a clickable, hosted report instead of a download, you can publish `coverage/` to GitHub Pages. Be careful if the repository already uses Pages for something else, such as project documentation: a repository has a single Pages site and source, so a standalone coverage deployment can replace whatever is published there. See GitHub's documentation before setting this up: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## A snippet for your project's README

To point your own users at the script, drop this into the consuming project's README. The block is fenced with four backticks so the inner code block survives the copy; paste it as-is.

````markdown
## Test Coverage

You can generate and open a test coverage report by running the following command in the project root:

```bash
pwsh ./test-coverage.ps1
```

> [!NOTE]
> This is a [PowerShell](https://learn.microsoft.com/en-us/powershell/) script. You must have PowerShell installed to run this command.
````

## Troubleshooting

**"No coverage files found under ..."**
The usual cause is a test project that does not reference `coverlet.collector`. Add it to every test project. It can also mean the test run failed to start, for example because of a build error in a test project.

**`[ExcludeFromCodeCoverage]` is not excluding code.**
Your `coverlet.collector` is most likely too old. Upgrade it in your test projects. The explicit `ExcludeByAttribute` entry in the runsettings is a partial workaround, but upgrading is the real fix.

**"You must install ... runtime" when the report step runs.**
This is a .NET runtime roll-forward issue with the local tool. See the `rollForward` note under Configuration.

**The report did not open.**
On an unrecognized platform the script prints a warning and leaves the file at `coverage/index.html` for you to open manually. If you passed `-NoOpen`, this is expected.

**"ReportGenerator not found."**
The script could find neither `src/.config/dotnet-tools.json` nor a global install. Either restore the manifest in the repository, or install the tool globally with `dotnet tool install --global dotnet-reportgenerator-globaltool`. See ReportGenerator under Configuration.

**`pwsh: command not found`.**
Install PowerShell 7 or later. Windows PowerShell 5.1 is not sufficient.