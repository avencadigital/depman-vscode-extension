# Dep-Man — Dependency Manager & Vulnerability Scanner

> This guide covers the 4.0.0 release candidate. Marketplace downloads still provide 3.3.0.

Find outdated dependencies, compare versions, and edit manifests directly in Visual Studio Code. Analyze a single file or scan a workspace, and opt in to OSV advisory checks for locked npm and Cargo dependencies.

Requires **Visual Studio Code 1.100.0 or later**. Install from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=AvencaDigital.dep-man-vscode) or [Open VSX](https://open-vsx.org/extension/AvencaDigital/dep-man-vscode).

**Before opening a project:** Automatic analysis sends some manifests in full. [Review what is sent and how to switch to manual analysis](#privacy-and-network-requests).

## Analyze and update

1. Open a supported manifest for automatic analysis, or open **Dep-Man** in the Activity Bar and select **Analyze** to scan the workspace.
2. Review versions and available updates in CodeLens and editor hovers. The Problems panel surfaces issues such as outdated dependencies, deprecations and entries that need manual review.
3. Apply an individual update from CodeLens or use **Dep-Man: Safe Update** to apply eligible minor and patch updates. **Dep-Man: Full Update** also includes eligible major updates. Both commands offer variants that ask for confirmation.

Dep-Man edits manifest declarations. Run your package manager to install the changes and regenerate lockfiles. Safe Update skips breaking pre-1.0 bumps for npm, Composer, pub.dev, Cargo and Go. Go edits always stay within the same major version, including in Full Update.

Use **Dep-Man: Analyze Dependencies** for the active file or **Dep-Man: Analyze Workspace** for the entire workspace. The default shortcuts for analyzing the active manifest and running Full Update are **Ctrl+Alt+A** and **Ctrl+Alt+U** (**Cmd+Alt+A** and **Cmd+Alt+U** on macOS).

### Sidebar

**Overview** shows dependency counts, update status, analysis errors, and controls to analyze, refresh, or clear the cache. Open an accordion to see details.

| Accordion | What it shows |
| --- | --- |
| **Packages** | Analyzed manifests, declared and latest versions, package counts and entries that require manual review where supported. |
| **Security** | Known advisories, available fixes and check coverage for eligible dependencies when vulnerability checks are enabled. |
| **Maintenance** | npm and pub.dev deprecation notices, including deprecated locked npm versions, and yanked locked Cargo releases. |

| Package versions | Advisory details |
| --- | --- |
| ![Packages showing declared and latest versions](https://raw.githubusercontent.com/avencadigital/depman-vscode-extension/main/packages-4.png) | ![Security showing expanded OSV findings](https://raw.githubusercontent.com/avencadigital/depman-vscode-extension/main/security-4.png) |

Expand a dependency in **Security** to inspect advisory IDs, severity and affected versions without leaving the sidebar. The **Settings** tab controls automatic analysis, editor indicators, vulnerability checks and folder exclusions.

### Lockfiles, advisories and changelogs

- Dep-Man reads direct dependency versions from `package-lock.json`, `pnpm-lock.yaml` (formats 6 and 9), `yarn.lock` (Classic and Berry), or `Cargo.lock`. It looks in the manifest's folder and then up to the workspace root, using an unambiguous lockfile for the project. Unresolved, patched or ambiguous references can leave the locked version unknown. Editor hovers can show the locked version and the latest eligible version within the declared range when available.
- Enable `depman.checkVulnerabilities` in **User Settings** to send eligible locked npm and crates.io versions through the API to [OSV](https://osv.dev). The Security accordion, Problems panel and hovers show known advisories and verified fix candidates when available. Unknown checks are hidden from the Security card. Incomplete checks are never considered clean. Security fixes always require a user action.
- Run **Dep-Man: Review Changelog** after analyzing an npm, PyPI, pub.dev or crates.io dependency. Pick a target release and enter a starting release if the locked version is unavailable. Notes come from GitHub Releases and changelog files, are limited to 40 entries, and may show incomplete coverage.

## Supported manifests

| Ecosystem | Files | Coverage |
| --- | --- | --- |
| JavaScript and TypeScript | `package.json` | npm registry, including npm, pnpm and Yarn projects. |
| PHP | `composer.json` | Packagist dependencies in `require` and `require-dev`. Simple pins, caret and tilde requirements can be updated. |
| Python | `requirements.txt`, `pyproject.toml` | PyPI. For `pyproject.toml`, reads PEP 621 dependencies, optional dependencies and dependency groups. |
| Conda | `environment.yml`, `environment.yaml` | PyPI packages in the `pip:` subsection. |
| Dart and Flutter | `pubspec.yaml`, `pubspec.yml` | pub.dev dependencies and dev dependencies with version declarations. |
| Rust | `Cargo.toml` | crates.io dependencies, including dev, build, target-specific and workspace declarations. |
| Go | `go.mod` | Eligible `require` entries on known public module hosts. |
| Docker | `Dockerfile`, `compose.yml`, `compose.yaml`, `docker-compose.yml`, `docker-compose.yaml` | Official Docker Hub images in `FROM` instructions and Compose `image` entries. |
| .NET | `*.csproj` | Opt-in analysis of eligible `PackageReference` entries via NuGet.org. |
| GitHub Actions | `.github/workflows/*.yml`, `.github/workflows/*.yaml` | Opt-in analysis of eligible workflow step references with numeric version tags. |

### Format limits

- **Python and Conda.** The full supported constraint is evaluated. Updates require a single, unambiguous numeric `==` pin. Poetry tables, native Conda packages and custom sources in `pyproject.toml` are outside coverage.
- **Cargo.** Edits cover simple bare, caret, tilde or exact requirements. Git, path, inherited workspace, private-registry and locally overridden entries stay local and can show a reason in Packages or on hover.
- **Go.** Configure `GOPRIVATE` or `GONOPROXY` for private modules, even when they use a known public host. The extension honors these variables from the environment or Go environment file. It can analyze `// indirect` entries and edits only eligible direct requirements to stable versions. Replacements, exclusions and duplicate entries can prevent analysis or updates. Run `go mod tidy` to refresh `go.sum`.
- **Docker.** Numeric tag updates preserve the prefix, number of version components and variant suffix, such as `-alpine`. Floating tags, digests, variables, namespaced images and alternate registries fall outside update coverage. Compose services with `build` or `extends` and files with top-level `include` are skipped. Up to 300 tags are checked per image.
- **NuGet.** A bare version such as `1.2.3` is a minimum requirement. Brackets such as `[1.2.3]` specify an exact version. Only eligible exact pins are updated, preserving brackets and version precision. Ranges, conditions, properties and Central Package Management need manual review. A `NuGet.config` or recognized shared MSBuild configuration in the project directory or any parent blocks analysis. User- and machine-level feed settings are outside that check.
- **GitHub Actions.** Updates preserve tag precision and the `v` prefix. A major-only tag like `v4` advances to a major-only tag like `v5`. SHAs, branches, conditional steps or jobs, and duplicate references need manual review. Local actions, Docker actions and reusable workflow jobs are outside coverage. If GitHub indicates more than three pages of 100 tags, the lookup fails instead of reporting a partial result as current.

## Settings and migration

| Setting | Default | Effect |
| --- | --- | --- |
| `depman.autoAnalyzeOnOpen`, `depman.autoAnalyzeOnSave` | On | Analyze supported files as you work. |
| `depman.showCodeLens`, `depman.showDiagnostics`, `depman.showInlineWarnings` | On | Control CodeLens, Problems and editor squiggles. |
| `depman.checkVulnerabilities` | Off | Enable OSV checks for locked npm and crates.io dependencies. |
| `depman.analyzeNuGet`, `depman.analyzeGitHubActions` | Off | Enable NuGet or GitHub Actions analysis. Only enable a format if its package or repository identifiers can be shared. |
| `depman.excludeFolders` | Common dependency, build and cache folders | Configure exclusion globs for analysis. |
| `depman.apiEndpoint` | `https://api.depman.cloud/api/analyze-packages` | Choose the API that receives analysis requests. |

The API endpoint and the three opt-in switches use **User Settings**. If you previously configured a custom endpoint at workspace or folder level, move it to User Settings. Remote endpoints require HTTPS and URLs without credentials. Plain HTTP is allowed on loopback addresses. An invalid endpoint blocks analysis and changelog requests until corrected or cleared to restore the default. Retired default endpoints are cleared automatically. Set the final URL directly because redirects are blocked.

If you saved a GitHub token in an earlier version, use **Dep-Man: Remove Unused GitHub Token** to delete it from VS Code's SecretStorage.

## Privacy and network requests

Analysis runs through the configured Dep-Man API. Automatic analysis on open and save is enabled by default. For manual analysis, turn off both automatic settings and run **Dep-Man: Analyze Dependencies** on a file you have reviewed.

- The extension sends the full contents of analyzed `package.json`, `requirements.txt` and `pubspec.yaml` / `pubspec.yml` files with their filenames. Review these files for private registry URLs, credentials in package index or dependency URLs, and other sensitive values before analysis.
- Other formats are rebuilt locally from selected dependency declarations. This includes Composer package names and constraints, PyPI requirements from `pyproject.toml` or Conda YAML, Cargo crate names, aliases, requirements and section or target names, eligible Go requirements and relevant version exclusions, and official Docker image names and tags.
- NuGet projects and GitHub Actions workflows are sent only after opt-in. The API receives eligible NuGet package IDs and declared versions or action repository identifiers, subpaths and tags under generic filenames. These identifiers can belong to private packages or repositories.
- Lockfile data is reduced locally to direct dependency evidence before sending. The optional advisory check sends package names, locked versions and candidate fix versions from the API to OSV.
- Review Changelog sends the dependency name, registry and starting and target versions to the configured API's changelog endpoint. The extension sends no usage telemetry and does not attach a GitHub token. Analysis and changelog requests do not follow redirects.

[Website](https://depman.cloud) · [Project on GitHub](https://github.com/avencadigital/depman-vscode-extension) · [Issues](https://github.com/avencadigital/depman-vscode-extension/issues) · [Open-source API](https://github.com/avencadigital/depman-api)
