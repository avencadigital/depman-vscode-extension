# Changelog

## 4.0.0 (unreleased)

### Highlights

Since 3.3.0:

- **More ecosystems**: Composer, Cargo, Go and Docker, plus opt-in NuGet and GitHub Actions.
- **Dependency health**: lockfile versions, deprecation and yanked release notices, opt-in OSV vulnerability checks and Review Changelog.
- **New sidebar overview**: collapsible **Packages**, **Security** and **Maintenance** cards.
- **Safer defaults**: no GitHub token is sent, the API endpoint is validated, and Safe Update skips breaking 0.x releases.

### Features

- **Deprecation notices**: See maintainer notices and suggested replacements for npm and pub.dev packages, even when up to date. Locked npm releases can have a separate notice.
- **Composer**: Analyzes direct `require` and `require-dev` packages in `composer.json` through Packagist. Simple pins, caret and tilde constraints can be updated; updates keep the precision of the constraint, so `~1.2` becomes `~2.1` rather than `~2.1.0`. Complex constraints and rewrites that would change nothing need manual review, and an update is skipped if the constraint or section changed since it was analyzed. The extension does not run Composer or edit `composer.lock`.
- **Cargo**: Analyzes crates.io dependencies in `Cargo.toml`, including dev, build, target-specific and `[workspace.dependencies]` declarations.
  - Git, path, inherited, private-registry and overridden dependencies stay local. Packages and hover show why each was skipped. Only simple bare, `^`, `~` and `=` requirements can be updated inline.
  - `Cargo.lock` gives locked and within-range versions for unambiguous direct crates.io dependencies. It is never edited.
  - Yanked releases are not offered as updates. If crates.io confirms that a locked version was yanked, Maintenance, Problems and the hover show a warning even when the requirement is up to date.
- **npm, pnpm and Yarn lockfiles**: Locked versions of direct dependencies are read from `package-lock.json`, `pnpm-lock.yaml` (formats 6 and 9) or `yarn.lock` (Classic and Berry), using the nearest unambiguous lockfile inside the workspace folder. Lockfiles are never edited.
  - When a package is both a peer and a dev or runtime dependency, the peer range does not replace the installed declaration.
  - "Latest within range" skips deprecated releases. If the locked release is deprecated and no newer non-deprecated release satisfies the range, none is recommended.
  - pnpm patched dependencies and Yarn patch resolutions are reported as unknown.
  - A Yarn workspace member uses the root `yarn.lock` only when the root `workspaces` globs include it.
  - A lockfile change during an analysis triggers a fresh read before the result is returned. Changes to a parent `package.json` also trigger reanalysis.
- **Go and Docker**: Analyzes `go.mod` modules on known public hosts (set `GOPRIVATE` for private repositories) and official Docker Hub images in `Dockerfile` and Compose files.
  - Go updates stay within the same major version, and `// indirect` requirements are never edited automatically. Docker updates keep the tag prefix, precision and variant suffix.
- **NuGet and GitHub Actions**: Analyzes public NuGet packages in `.csproj` files and public Actions in `.github/workflows/*.yml` / `*.yaml` steps. Both are off by default; enable `depman.analyzeNuGet` and `depman.analyzeGitHubActions` in User settings.
  - **NuGet minimum vs exact**: A bare version such as `1.2.3` is a minimum in NuGet. Newer releases satisfy it, so it shows as up to date, with the latest release listed, and no update is offered. An exact pin such as `[1.2.3]` shows as outdated when a newer release exists and can be updated, keeping the brackets.
  - Updates keep the number of version parts, and the Action's `v` prefix. NuGet prereleases need manual review.
- **Known vulnerabilities (OSV)**: Opt in with `depman.checkVulnerabilities` (User settings, off by default) to check locked npm and crates.io versions for known advisories. Findings and suggested fixes appear in the Security card, Problems panel and hover. No fix is applied.
  - A response without usable security data, such as from an older API, shows as unknown.
  - Partial results, including unread OSV result pages, are marked as incomplete and never shown as clean.
  - CVSS vectors are scored locally and shown next to the score.
- **Review Changelog**: Run **Dep-Man: Review Changelog** on an analyzed npm, pip, pub or Cargo dependency to read release notes after the starting version through the compatible or latest target. Without a locked version, you enter the starting release. No dependency is changed.

### Improvements

- **Sidebar accordion cards**: The overview is organized into three cards, each with a count. They start collapsed and remember which ones you opened.
  - **Packages**: package files and their dependencies, including skipped entries where the format lists them.
  - **Security**: affected dependencies and failed vulnerability checks. The card appears only when a check has a result to report, so it is absent while checks are off.
  - **Maintenance**: deprecation notices and yanked locked releases.

### Fixes

- **GitHub token no longer sent**: Dep-Man does not attach a GitHub token to API requests, and the command to configure one is gone. A token saved by an earlier version stays in SecretStorage until you remove it with **Dep-Man: Remove Unused GitHub Token**, which asks for confirmation.
- **User-only API endpoint**: `depman.apiEndpoint` is read from User settings only. Workspace and folder values are ignored.
- **API endpoint validation**: Remote endpoints must use HTTPS, plain HTTP is limited to loopback addresses, and URLs with credentials are refused. An invalid value blocks analysis and Review Changelog until it is fixed or the default is restored.
- **No redirects**: Analysis and Review Changelog requests do not follow HTTP redirects.
- **Python constraints in `pyproject.toml` and `environment.yml`**: The full constraint of each dependency, including entries in the `pip:` block, is sent for analysis. Updates only edit a single numeric `==` pin of a package declared once in the file, to a newer numeric version. Ranges and exclusions are never rewritten, and an update planned from an outdated analysis is skipped. Poetry tables, native Conda packages, quoted `pip:` items and parenthesized constraints are not analyzed.
- **Safe Update below 1.0.0 (npm, Composer, pub, Cargo and Go)**: A new minor version within 0.x, or any new version within 0.0.x, is treated as breaking and left out of Safe Update. This rule does not apply to Python, NuGet, Docker or GitHub Actions.
- **`pubspec.yaml` names and ranges**: Direct dependencies are read by indentation, so packages named like nested keys (for example `path`) are analyzed. Compound ranges such as `>=1.0.0 <2.0.0` are never rewritten.

### Limits

- **Docker tags**: At most 300 tags per image are checked, so a newer tag can be missed.
- **GitHub Actions tags**: A repository with more than 300 tags is not checked and shows an error, instead of a result based on a partial list.
- **GitHub Actions references**: Commit SHAs, branches, conditional steps or jobs, and Actions used more than once in a workflow need manual review.
- **Not analyzed**: Local Actions, Docker actions and reusable workflow jobs are outside coverage.
- **NuGet references**: Conditional, overridden or repeated references, version ranges, and projects that depend on other MSBuild context (such as central package management) need manual review.
- **NuGet configuration**: A `NuGet.config` or `Directory.Build` / `Directory.Packages` props or targets file in the project folder or any parent blocks analysis of that project.
- **Go and Docker**: Skipped entries are not listed.
- **Coverage**: OSV checks cover locked npm and crates.io versions only. Review Changelog covers npm, pip, pub and Cargo.
- **OSV load**: The API limits OSV requests per server process, so checks can fail or be incomplete under load.
- **Changelogs**: Notes come from GitHub Releases and `CHANGELOG.md` and may be missing or shortened. The panel says when coverage is incomplete.

### Privacy

What is sent to the configured Dep-Man API depends on the file:

| File | Sent |
| --- | --- |
| `package.json`, `pubspec.yaml` / `pubspec.yml`, `requirements.txt` | The whole file, including any URLs and comments in it |
| `pyproject.toml`, `environment.yml` / `environment.yaml` | A rebuilt list of requirements, without environment markers |
| `composer.json` | Names and constraints from `require` and `require-dev` |
| `Cargo.toml` | A rebuilt manifest with crate names, aliases, requirements, sections and targets, without your package name, features, paths or URLs |
| `go.mod`, Dockerfile, Compose | Rebuilt `require`, `exclude` or `FROM` lines, plus a placeholder Go module name. A `replace` of a newer Go version is sent as an `exclude`, without its destination |
| `.csproj`, workflows (only when enabled) | `PackageReference` ID/version pairs or `uses: name@tag` lines, under a generic file name |
| Lockfiles | Reduced data for direct dependencies only |

- With `depman.checkVulnerabilities` enabled, npm and crates.io package names, locked versions and candidate fix versions are also sent to [OSV.dev](https://osv.dev) by the API.
- Review Changelog sends the package name, registry and version pair, only when you run it.

### Migration and compatibility

- **VS Code**: The minimum version is unchanged (1.100.0).
- **New files are analyzed automatically**: `composer.json`, `Cargo.toml`, `go.mod`, Dockerfiles and Compose files are on by default and have no per-format toggle. Use `depman.excludeFolders` to leave folders out. NuGet and GitHub Actions stay off until you enable them.
- **API version**: api.depman.cloud supports every format above. A custom endpoint needs Composer, Cargo, Go and Docker support, and Release 9 support for NuGet and GitHub Actions.
- **Custom endpoint in workspace or folder settings**: Move it to User settings. Otherwise requests go to your User value or the default endpoint.
- **Custom endpoint with plain HTTP on a remote host or with credentials**: Change it before running analysis.
- **Custom endpoint behind a redirect**: Set the final URL.
- **Safe Update**: Some 0.x updates it applied before are now left for Full Update or a single-package update.

### Maintenance

- **Tooling and dependencies**: Added Biome and oxlint checks, and new runtime dependencies for parsing manifests, lockfiles and CVSS vectors.

---

## 3.3.0

### Features

- **Manual review for pip constraints**: Full Update and Safe Update only rewrite unambiguous exact pins in `requirements.txt`. Ranges, exclusions, wildcards, hashes, URLs, and repeated names show “Manual review required.”

### Improvements

- **Supported package files**: Scans, watchers, and editor hints use exact, case-sensitive filenames. Messages list all five formats: `package.json`, `requirements.txt`, `pyproject.toml`, `environment.yml` / `environment.yaml`, and `pubspec.yaml` / `pubspec.yml`.
- **Consistent folder exclusions**: Workspace scans, file watchers, editor-triggered analysis, and Quick Add suggestions all use the same rules.
- **Faster refocus analysis**: Refocusing a package file schedules analysis after 500 ms. The two-second cooldown has been removed.
- **One save per batch update**: Full Update and Safe Update apply all eligible changes to a package file in one edit and one save.
- **Retired install commands**: Removed the commands for copying or running generated install commands.

### Fixes

- **Version constraints and comments**: Updates preserve range operators. Dart updates match the exact version on the analyzed line and preserve inline comments.
- **Duplicate npm declarations**: When a package appears in both `dependencies` and `devDependencies`, only the analyzed occurrence is updated.
- **Update validation**: Target versions containing whitespace, quotes, backslashes, or control characters are rejected. Unsupported files and files outside the workspace are refused before analysis. Analysis errors are reported as failures, and edits that would change nothing are flagged for manual review.
- **Analysis statuses**: Update labels and totals agree across views. Unclassified version changes are labeled “Version change could not be classified.” Failed files show “Analysis failed” in the status bar, sidebar, and analysis panel.
- **Changes on disk**: Creating or changing package files outside the editor now respects `autoAnalyzeOnSave`.
- **Workspace and cache cleanup**: Removing a workspace folder clears its diagnostics, CodeLens, status bar counts, and sidebar entries. Clear Cache and API endpoint changes close the analysis panel.
- **Scan progress**: The sidebar spinner stays visible until the workspace scan finishes.
- Choosing **Restore Default** for the API endpoint now lets analysis continue without reloading the window.
- **Analysis panel links**: Package links open only HTTP or HTTPS URLs.
- **Analysis panel Update button**: Updates only the exact outdated package line shown in the panel.
- **Sidebar actions**: The sidebar ignores malformed or unexpected messages and accepts only its own help and footer links, analyzed files, its five settings toggles, and valid exclusion entries.

### Maintenance

- **Webview script protection**: Webview scripts use stronger, randomly generated security tokens (nonces).
- **Dependency updates**: Updated `vitest`, `axios`, `semver`, `vsce`, `fast-check`, `minimatch`, and `@types/node`.

---

## 3.2.3

### Improvements

- **Lighter file watching**: A single watcher now covers all supported manifests, and the workspace-wide watcher only listens for deletions, so installs and builds no longer flood the extension with events.
- **Faster workspace scans**: Package files are found with one search per folder instead of one per format.
- **Smaller API cache keys**: Cached responses are keyed by a content hash only.

### Fixes

- **Pending re-analysis after folder deletion**: Deleting a folder now cancels queued analyses for manifests inside it, so they no longer reappear as error entries.
- **CodeLens on the wrong line in package.json**: Badges no longer attach to a `"dependencies"` entry in `keywords` (or any other array value); sections and packages are now matched as JSON keys only.

### Maintenance

- **Internal cleanup**: Consolidated duplicated helpers across the parser, analysis service, providers, and update commands.
- **Dependency updates**: Updated `minimatch` to v11.

---

## 3.2.2

### Fixes

- **Stale manifests after external deletions**: Deleting a folder from the terminal (`rm -rf`, `git worktree remove`) now removes its manifests from the panel without reloading the window.
- **Refresh drops missing files**: Re-analyzing the workspace now discards cached results for files that no longer exist or are now excluded.

### Documentation

- **README accuracy**: Privacy section now states that package file contents are sent to the API and that custom endpoints may use HTTP; command table lists all palette commands; removed the retired marketplace version badges.

### Maintenance

- **Dependency updates**: Updated `axios`, `vitest`, and `@types/node`.

---

## 3.2.1

### Changed

- **Updated shortcut links**: The Help tab (Chrome Extension and Buy Me a Coffee), the sidebar footer, and the README now use the new short links.

### Maintenance

- **Dependency updates**: Updated development dependencies to their latest versions.

---

## 3.2.0

### Features

- **Project folders dropdown**: Exclude workspace directories directly from the Settings tab with a single click.
- **Simplified folder exclusions**: Enter plain folder names or paths without manual glob syntax (`**/.../**`).
- **Quick save on Enter**: Press `Enter` to immediately save excluded folders or API endpoint changes.

### Fixes & Improvements

- **Prevent false-positive updates**: Installed packages equal to or ahead of the registry (e.g. pre-releases or local builds) are no longer flagged as outdated.
- **Expanded default exclusions**: Automatically excludes common monorepo caches (`.pnpm-store`, `.turbo`, `.nx`), virtual environments (`.venv`, `venv`), build outputs (`.output`, `out`), `vendor`, and test coverage directories.
- **UI polish**: Improved card layouts, badges, light/dark theme contrast, and focus retention in the sidebar view.

---

## 3.1.2

### UI & Styling

- **Webview Polish**: Improved typography, spacing, card layouts, and badge indicators in the main webview and settings interface.

---

## 3.1.1

### Fixes

- **Duplicate notifications**: Saving/restoring the API endpoint or configuring/removing the GitHub token no longer shows two near-identical toast notifications for the same action. The background watchers that react to configuration/secret changes now only apply the change silently (switch endpoint, clear cache, rewire the token); the single confirmation toast comes from the action itself (Settings tab or command).
- **API endpoint input not refreshing**: The Settings tab now re-renders after a successful API endpoint save, so the input reliably reflects the saved value instead of relying on stale webview state.

---

## 3.1.0

### Features

- **uv projects**: Added analysis and editor support for `pyproject.toml`, including PEP 621 project dependencies, optional dependency groups, and `dependency-groups`.
- **Conda environments**: Added support for `environment.yml` and `environment.yaml` files. Dependencies in their `pip:` subsection are analyzed as PyPI packages.

### Changed

- **New domain**: Dep-Man is available at **[depman.cloud](https://depman.cloud)**, and the analysis API now lives at `https://api.depman.cloud`. The old domain is retired.
- **Automatic endpoint migration**: If your `depman.apiEndpoint` setting still holds one of the previous default endpoints, it is reset on activation so the new default applies. Custom endpoints you configured yourself are never modified.

### Improvements

- **UI/UX improvements** in the Settings tab, including the ability to restore the API endpoint to its default.

### Notes

- The Dep-Man API is open-source: [github.com/avencadigital/depman-api](https://github.com/avencadigital/depman-api).
- uv alternative sources (Git, local paths, and `tool.uv.sources`) and native Conda channel packages are intentionally not analyzed.

---

## 3.0.2

### Fixes

- **Chrome Extension link**: The "Dep-Man: Chrome Extension" button in the Help tab now points to a stable redirect (`https://dub.sh/depman-chrome`) instead of directly to the Chrome Web Store URL, working around a Windows-specific issue where links to `chromewebstore.google.com` could get intercepted and fail to open in the browser

---

## 3.0.1

### Fixes

- **README images**: Fixed a broken domain in the README that caused all screenshots and icons to fail to load on the Marketplace and Open VSX listings

---

## 3.0.0

### Features

- **Chrome extension promo**: The Help tab now has a dedicated "Get the Chrome Extension" button, linking to the companion Dep-Man Chrome Extension on the Chrome Web Store

### Fixes

- **Update button in the analysis panel**: Clicking "Update" in the detailed analysis view now correctly applies the new version instead of failing with an "Invalid version format" error
- **Auto-analyze on save**: The "Analyze on Save" setting is now respected — previously, saving a file always re-analyzed it even when this was turned off
- **Version validation**: Fixed valid versions being rejected during updates, including two-segment PyPI versions (e.g. `24.1`) and semver build metadata (e.g. `1.0.0+build`)
- **Rate limit handling**: Requests that hit a `429` rate limit are now retried automatically instead of failing immediately
- **Troubleshooting prompts**: Authentication, rate-limit, and network error messages (with actionable "Configure Token" / "Retry" buttons) now actually appear when something goes wrong, instead of only showing a generic error
- **Stale results after deleting a file**: The Problems panel, status bar, and sidebar no longer keep showing a package file after it's been deleted from the workspace
- **Dependencies listed in both `dependencies` and `devDependencies`**: These no longer collapse into a single, possibly incorrect result
- **`requirements.txt` updates**: Updating a package with a version range (e.g. `pkg>=1.0,<2.0`) no longer silently drops the upper bound
- **Terminal command feedback**: "Run in Terminal" now reports real success or failure based on the command's actual exit code, instead of always assuming success after a few seconds
- **`pubspec.yml`**: Now fully supported everywhere `pubspec.yaml` is (previously only partially recognized)

### Improvements

- **Security**: Both analysis panels now enforce a strict Content-Security-Policy
- **Faster startup**: Reduced duplicate analysis of the same file when VS Code starts up in larger workspaces
- **Status bar**: Clicking it now opens the Dep-Man sidebar directly

### Patches

- Updated dependencies to their latest versions (including a major TypeScript upgrade to 7.x)

---

## 2.7.0

### Features

- **Improved Python analysis**: More accurate results for `requirements.txt` files with complex version specifiers
- **Smarter folder exclusion**: Just type a folder name (e.g., `example`) and it's automatically converted to the correct glob pattern — no need to remember the `**/…/**` syntax

### Improvements

- **Faster settings changes**: Switching the API endpoint or GitHub token now takes effect immediately without stale cached results
- **Better error messages**: Clearer, more specific messages when something goes wrong with the API connection

### Patches

- Updated internal dependencies for improved stability and security

---

## 2.6.1

### Improvements

- **Open Terminal prompt**: After any successful update (single, Full Update, or Safe Update), a notification now appears with an "Open Terminal" action — allowing you to immediately open an integrated terminal and run your package installer

### Fixes

- **Safe Update filter**: Restricted safe batch updates to only **MINOR** and **PATCH** changes; dependencies with unknown/error change type are no longer updated by `Safe Update`

---

## 2.6.0

### Features

- **Batch Update CodeLens**: A summary banner now appears at the top of every supported package file (`package.json`, `requirements.txt`, `pubspec.yaml`) showing the total number of outdated dependencies broken down by type (MAJOR, MINOR, PATCH)
- **Update All**: New one-click action to update all outdated dependencies at once, including major versions — a confirmation prompt is shown before proceeding
- **Update Safe**: New one-click action to update only minor and patch versions, automatically skipping major releases to avoid breaking changes

---

## 2.5.5

### Improvements

- **Performance**: Improved cache behavior for faster repeated analyses
- **Better file exclusion**: Exclusion patterns now support glob syntax, making file filtering more accurate and flexible
- **Clearer status indicators**: Severity icons in CodeLens and the Problems panel have been simplified for easier reading at a glance
- **Help links**: Quick access links to documentation and resources are now available directly in the sidebar


### Fixes

- Fixed parsing issues with dependencies that have null or empty versions
- Improved detection of dependencies with non-standard formatting
- Fixed edge cases in dependency detection across all supported ecosystems

### Patches

- Updated internal dependencies for improved stability and security

---

## 2.5.0 - Initial Release

First public release of Dep-Man on the VS Code Marketplace.

### Features

- Multi-ecosystem dependency analysis: npm (`package.json`), pip (`requirements.txt`), and pub (`pubspec.yaml`)
- CodeLens indicators showing dependency status inline
- Hover tooltips with version details and update info
- Diagnostics integration with the Problems panel
- Inline warning decorations for outdated dependencies
- One-click dependency updates via CodeLens actions
- Bulk update all dependencies at once
- Workspace-wide analysis across multiple package files
- Sidebar webview with analysis overview and statistics
- Configurable folder exclusion patterns
- GitHub token support for enhanced API rate limits
- Auto-analyze on file save and open
- Keyboard shortcuts for quick analysis and updates
