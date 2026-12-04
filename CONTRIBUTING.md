# Contributing to XDRHelper

This is the working guide for developing, testing, and releasing XDRHelper.
It covers the day-to-day loop (branch, test, commit) and the release loop
(bump, tag, publish).

## Prerequisites

| Tool | Version | Used for |
| --- | --- | --- |
| PowerShell | 7.4+ | The module itself (`PowerShellVersion = '7.4'` in the manifest) |
| InvokeBuild | 5.0.0+ | Build and test tasks (`src/XDRHelper.build.ps1`) |
| Pester | 6.x | Unit and integration tests |
| PSScriptAnalyzer | 1.21.0+ | Linting (`src/PSScriptAnalyzerSettings.psd1`) |
| platyPS | exactly 0.12.0 | Generating markdown help in `docs/` |
| commitizen (`cz`) | current | Commit linting, version bumps, `CHANGELOG.md` |
| GitHub CLI (`gh`) | optional | Watching CI and release runs |

One-time setup:

```powershell
Install-Module InvokeBuild      -MinimumVersion 5.0.0  -Scope CurrentUser
Install-Module Pester           -MinimumVersion 6.2.0  -MaximumVersion 6.99.99 -Scope CurrentUser -SkipPublisherCheck
Install-Module PSScriptAnalyzer -MinimumVersion 1.21.0 -Scope CurrentUser
Install-Module platyPS          -RequiredVersion 0.12.0 -Scope CurrentUser
```

```sh
pipx install commitizen      # or: pip install --user commitizen
```

`actions_bootstrap.ps1` installs the same modules for CI. You *can* run it
locally, but it also marks PSGallery as a trusted repository for your user,
so the commands above are the gentler option. If you change a version range,
change it in `actions_bootstrap.ps1` and in the `Enter-Build` block of
`src/XDRHelper.build.ps1` together.

## Branches

- **`main`**: released code only. Every release tag (`vX.Y.Z`) is cut from `main`.
- **Working branches** (for example `devices`): all development happens here.
  Name a branch after the area of the API it covers.

### Working from more than one computer

Pull before you start and push before you stop:

```sh
git switch devices
git pull                      # start of a session
# ...work...
git push                      # end of a session
```

Avoid rewriting history (rebase, amend, squash) on a branch that is already
pushed. If you have to, push with `git push --force-with-lease`, and on the
other computer run `git fetch && git reset --hard origin/<branch>` **before**
making new commits there. Otherwise the same commits end up in history twice,
and so do their changelog entries.

## Day-to-day workflow

### 1. Write the test first

The `UnitTest` build task creates an empty Pester file in the right folder
with the module import boilerplate already in place. The function's source
file has to exist first, so start with a stub:

```powershell
# 1. Stub the function: src/XDRHelper/Public/Get-XdrThing.ps1
# 2. Scaffold its test file:
Invoke-Build -File ./src/XDRHelper.build.ps1 -Task UnitTest -FunctionName Get-XdrThing -FunctionType Public
#    -> src/Tests/Unit/Public/Get-XdrThing.Tests.ps1
```

In VS Code, the same task is **Tasks: Run Task → New-UnitTest**.

Unit tests must not call the real API. Mock `Invoke-XdrApiRequest` or
`Send-XdrHttpRequest` inside `InModuleScope`.

### 2. Export new public functions

The development `.psm1` dot-sources everything under `Public/` and `Private/`,
but only names listed in `FunctionsToExport` in `src/XDRHelper/XDRHelper.psd1`
are exported. Add new public functions there by hand.
`ExportedFunctions.Tests.ps1` fails if the list and the `Public/` folder
don't agree.

### 3. Run tests in a clean session

Always run tests in `pwsh -NoProfile`. Profile modules and variables can hide
problems or cause failures that nobody else will reproduce, and CI runs
without a profile.

```sh
# Lint + unit tests (fast loop)
pwsh -NoProfile -Command "Invoke-Build -File ./src/XDRHelper.build.ps1 -Task TestLocal"

# One test file
pwsh -NoProfile -Command "Invoke-Pester ./src/Tests/Unit/Public/Get-XdrDevice.Tests.ps1 -Output Detailed"

# Full build, same as CI: lint, format check, tests, help, build, integration tests, archive
pwsh -NoProfile -Command "Invoke-Build -File ./src/XDRHelper.build.ps1"
```

The build fails when any test fails or when code coverage drops below the
threshold (`$script:coverageThreshold` in the build file, currently 30%).

| Task | What it does |
| --- | --- |
| `.` (default) | Clean → ValidateRequirements → ImportModuleManifest → FormattingCheck → Analyze → Test → help → Build → IntegrationTest → Archive |
| `TestLocal` | Clean → ImportModuleManifest → Analyze → Test |
| `BuildNoIntegration` | The default build without integration tests |
| `HelpLocal` | Regenerates markdown help only |
| `DevCC` | Writes a coverage file for the Coverage Gutters extension in VS Code |
| `UnitTest` | Scaffolds a test file (see step 1) |

Every task is also available in VS Code under **Tasks: Run Task**.

> **Note:** the full build regenerates the cmdlet pages in `docs/` from
> comment-based help. If they change, commit them separately as `docs: ...`.

### 4. Commit using Conventional Commits

Commit messages drive the version number and the changelog, so every commit
should follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <short summary in the imperative>

<optional body: what changed and why>

<optional footer: BREAKING CHANGE: ..., Refs #12>
```

**Scope** is the function name when the change touches a single function
(`feat(Get-XdrDevice): ...`), or an area such as `auth`, `api`, or `build`
when it touches more than one.

| Type | Use for | Version bump | In CHANGELOG |
| --- | --- | --- | --- |
| `feat` | New cmdlet, parameter, or behaviour | minor | Yes |
| `fix` | Bug fix | patch | Yes |
| `refactor` | Code change with no behaviour change | patch | Yes |
| `perf` | Performance improvement | patch | Yes |
| `docs` | README, help, `docs/` | none | No |
| `test` | Adding or fixing tests only | none | No |
| `build` | Build script, manifest, CI, tooling | none | No |
| `chore` | Anything else (formatting, housekeeping) | none | No |

**Breaking changes** (a renamed or removed cmdlet or parameter, or a changed
output shape) get a `!` after the type and a footer:

```text
feat(Get-XdrDevice)!: return XdrDevice objects instead of raw API JSON

BREAKING CHANGE: properties are now PascalCase; scripts that read .computerDnsName must use .ComputerDnsName.
```

While the module is still at `0.x` (`major_version_zero = true` in
`.cz.toml`), a breaking change bumps the **minor** version, not the major.

`cz commit` writes the message for you interactively. If you prefer plain
`git commit`, check the branch before merging:

```sh
cz check --rev-range main..HEAD
```

Commits that don't follow the format (`WIP`, `fixed stuff`) are skipped by
`cz bump`: they won't break anything, but they won't count toward the version
or appear in the changelog. If a `WIP` commit carries a real change, reword it
before merging (and see the note above about pushed branches).

### 5. Push and let CI run

Pushing any branch, or opening a pull request, runs
`.github/workflows/wf_Windows_Core.yml`, which is the full build on
`windows-latest`. Commits that only touch `*.md` or `docs/` don't trigger it.

```sh
gh run watch        # optional: follow the run from the terminal
```

## Releasing

Releases are cut locally with commitizen. GitHub Actions only builds,
verifies, and publishes the result.

### 1. Merge the working branch into `main`

```sh
git switch main
git pull
git merge --no-ff devices
```

Make sure the full build passes on `main` before you bump.

### 2. Bump the version

```sh
cz bump --dry-run     # shows the next version and the changelog section; changes nothing
cz bump               # does it
```

`cz bump` does all of this in one step:

1. Works out the next version from the commits since the last tag.
2. Updates `version` in `.cz.toml` and `ModuleVersion` in `src/XDRHelper/XDRHelper.psd1`.
3. Adds a `## vX.Y.Z (date)` section to `CHANGELOG.md`.
4. Commits all of that as `bump: version A → B` and tags it `vX.Y.Z`.

To force a specific increment, use `cz bump --increment PATCH|MINOR|MAJOR`.
If it reports `NO_COMMITS_TO_BUMP`, there is no `feat`/`fix`/`refactor`/`perf`
commit since the last tag, so there is nothing to release.

**Never edit `ModuleVersion` or the `.cz.toml` version by hand.** The release
workflow refuses a tag that doesn't match the manifest.

**If `cz bump` fails partway**, it may already have changed `.cz.toml`, the
manifest, and `CHANGELOG.md` without committing or tagging. Throw those
changes away before you retry. Don't commit them, and above all don't commit
them under another message:

```sh
git status          # see what the failed bump touched
git restore .       # discard it, then fix the cause and run cz bump again
```

Running `cz bump` again on top of a half-finished bump adds a second
changelog section for the same version.

### 3. Push the commit and the tag

```sh
git push --follow-tags
```

The tag starts `.github/workflows/release.yml`, which:

1. Checks that the tag matches `ModuleVersion` in the manifest.
2. Runs the full build and tests on the tagged commit.
3. Copies this version's section of `CHANGELOG.md` into the release notes.
4. Creates the GitHub release and attaches the zip from `src/Archive`.

### 4. Bring the bump back into the working branch

Otherwise the working branch keeps the old version and the next merge
conflicts on `.cz.toml`, the manifest, and the changelog.

```sh
git switch devices
git merge main        # fast-forwards if nothing new is on devices
git push
```

### 5. Publish to the PowerShell Gallery (manual)

Publish the **built** module from `src/Artifacts`, not the `src/XDRHelper`
source folder. The source version dot-sources separate files, and the built
one is a single `.psm1` with external help. Publishing expects the folder name
to match the module name, so stage a copy:

```powershell
# from the repo root, on the tagged commit, after a clean full build
pwsh -NoProfile -Command "Invoke-Build -File ./src/XDRHelper.build.ps1"

$stage = Join-Path ([IO.Path]::GetTempPath()) 'XDRHelper'
Remove-Item $stage -Recurse -Force -ErrorAction SilentlyContinue
Copy-Item ./src/Artifacts $stage -Recurse
Test-ModuleManifest (Join-Path $stage 'XDRHelper.psd1')

Publish-PSResource -Path $stage -Repository PSGallery -ApiKey $env:PSGALLERY_API_KEY
```

Keep the API key out of the repo and out of shell history; load it from a
secret store or environment variable.

### Undoing a bump before it is pushed

```sh
git tag -d vX.Y.Z
git reset --hard HEAD~1
```

After the tag is pushed, don't move or reuse it. Fix forward with a new
`fix:` commit and a new patch release.

### Editing CHANGELOG.md by hand

You can fix a typo or remove a duplicate entry in an older section directly.
`changelog_incremental = true` in `.cz.toml` means `cz bump` only adds new
sections at the top, so your edit stays. Don't run
`cz changelog --incremental false`: it rebuilds the whole file from commit
messages and would undo the edit.

## Known limitations

- **Prereleases aren't supported yet.** `cz bump --prerelease` would write a
  version such as `0.2.0-a0` into `ModuleVersion`, which PowerShell rejects.
  The manifest takes prerelease labels in `PrivateData.PSData.Prerelease`, so
  that field would need its own handling before prereleases work.
- **CI runs on Windows only** (`windows-latest`, pwsh). Local runs on macOS
  and Linux work, but path or casing problems that only show up on one OS
  won't be caught by CI.
