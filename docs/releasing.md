# Releasing

cap-dotnet is a security boundary, so how it is released is part of what it promises. A
consumer should be able to tell that a package came from this repository, built by its CI
from a known commit, and to rebuild that commit and get the same assemblies back. This page
covers what is published, how versions are numbered, how a release is cut, and how to check a
package you have downloaded.

## What is published

| Package | Contents |
|---|---|
| `Cap.Std` | `Cap.Std.dll`, `Cap.Primitives.dll`, the analyzer under `analyzers/dotnet/cs`, and `buildTransitive/Cap.Std.targets`, which makes a compiler too old to load the analyzer (`CS9057`) an error |
| `Cap.Fs.Ext` | `Cap.Fs.Ext.dll`; depends on `Cap.Std` |
| `Cap.Net` | `Cap.Net.dll`; depends on `Cap.Std` |
| `Cap.Time` | `Cap.Time.dll`; depends on `Cap.Std` |
| `Cap.Rand` | `Cap.Rand.dll`; depends on `Cap.Std` |
| `Cap.Directories` | `Cap.Directories.dll`; depends on `Cap.Std` |
| `Cap.Std.Testing` | `Cap.Std.Testing.dll`, and `buildTransitive/Cap.Std.Testing.targets`, which warns a project that is not a test project; depends on exactly the `Cap.Std` of the same version |
| `Cap.IO.Abstractions` | `Cap.IO.Abstractions.dll`; depends on `Cap.Std`, `Cap.Fs.Ext`, and on `TestableIO.System.IO.Abstractions` and `Testably.Abstractions.FileSystem.Interface` at a minimum version each |

[`build/ci/pack.sh`](../build/ci/pack.sh) names these eight packages. It fails if that list
differs from the projects under `src/` that MSBuild considers packable, so a new project is
either added to a release on purpose or marked `IsPackable=false`.

There is no `Cap.Primitives` package. The assembly holds the few public types every package
shares, such as `AmbientAuthority`, `CapPath` and `SymlinkPolicy`, together with the
resolution code behind them. It ships inside `Cap.Std`, so nobody takes a dependency on it as
a separate thing with its own version. The analyzer is not a package of its own either. Every
other package depends on `Cap.Std` with all of its assets, so the analyzer reaches a project
that installs only `Cap.Time`, say, as well as one that installs `Cap.Std` directly.

`Cap.Std.Testing` is the one package whose dependency on `Cap.Std` is an exact version rather
than a minimum. It implements a contract inside `Cap.Std` that is not public and can change in
any release, so it is correct only beside the `Cap.Std` it was built with, and NuGet refuses a
combination of the two that would compile and then fail at run time. NuGet has no supported
way to pin a project reference, so `Cap.Std.Testing.csproj` does it with a target that hooks
NuGet's private pack targets, and `pack.sh` fails if the packed dependency is not exact.

`Cap.IO.Abstractions` is the one package with a third-party runtime dependency. It implements
the System.IO.Abstractions interfaces, whose maintainers add members in minor releases. Each
dependency is a minimum (`[22.3.0,)`, or the bare `22.3.0` that NuGet reads the same way and
Dependabot writes), so the package installs beside newer
versions. A newer version with a member the adapter lacks makes `DirFileSystem` fail to load
with `TypeLoadException`, and needs a release of this package that implements the member;
the `io-abstractions-latest` CI job builds against the newest versions to find one first. The build refuses a reference to either dependency from any other shipped project,
so the rest of the packages keep depending on .NET alone.

Each package carries `LICENSE` (MIT), `NOTICE` and a readme, whose links go to the docs at
the release's tag rather than at `main`. Each assembly embeds its PDB,
with SourceLink pointing at the commit it was built from, so a debugger can step into the
source without a symbol server.

## Versioning

Versions follow [SemVer 2.0](https://semver.org/). Until 1.0 every release is `0.y.z`:

- `y` goes up for a change to the public API that breaks source or binary compatibility, and
  for a new feature;
- `z` goes up for a fix.

**A fix to a containment bug ships in a patch release, even when it changes behaviour.** If a
path used to reach outside the sandbox and now throws `SandboxEscapeException`, then code that
depended on the old behaviour was depending on an escape. That change will not wait for the
next minor version, and it will not be held back to preserve compatibility. The advisory for
the fix says what changed, and so does the release's entry in
[CHANGELOG.md](../CHANGELOG.md).

The project stays at 0.x until both of these are true:

- the escape corpus has stayed the same across a whole release, with no case added because of
  an escape found after release, and no case weakened;
- the public API has had a review from someone outside the project.

The release workflow refuses a tag outside `v0.y.z`, so moving to 1.0 means changing that
check on purpose. It can't happen by a typo.

Pre-1.0, only the latest release is supported ([SECURITY.md](../SECURITY.md#supported-versions)).

## Cutting a release

1. Open an issue from the **Release checklist** template and work through it. It asks for the
   escape corpus, the nightly stress and fuzz runs, the NativeAOT jobs and the benchmarks to
   be green, for the threat model to be reviewed against what the release changes, and for the
   advisory process to have been tried out with a dry run.
2. Tag the commit on `main` and push the tag (a pre-release such as `v0.2.0-rc.1` may be
   tagged on a branch):

   ```bash
   git tag -s v0.2.0 -m "cap-dotnet 0.2.0"
   git push origin v0.2.0
   ```

3. The [release workflow](../.github/workflows/release.yml) first checks the tagged commit,
   and stops before packing if any check fails:
   - unless the version has a pre-release suffix, [CHANGELOG.md](../CHANGELOG.md) must have
     a non-empty section headed `## [<version>]`, which becomes the release's notes;
   - unless the version has a pre-release suffix, the commit must be on `main`;
   - the `CI` workflow must have succeeded on that exact commit, in a `push` or
     `workflow_dispatch` run. A `pull_request` run does not count, because it tests the pull
     request merged into `main` rather than the commit itself. If the push run was cancelled
     by a later push, or the commit is on a branch, run CI by hand with the tag as the ref
     (*Actions → CI → Run workflow*). If CI is still running, the check fails; re-run the
     release once CI is green.

   The release does not run the tests again. It then packs the eight packages and checks
   their contents. It builds them a second time from another directory and confirms every
   assembly is identical. It attests their provenance, and installs them into fresh projects
   on Linux, Windows and macOS.
4. Publishing waits for approval on the `release` environment. Once approved, the workflow
   pushes the packages to nuget.org and creates a GitHub release with the same `.nupkg` files
   attached and the version's CHANGELOG section as its notes. A version with a pre-release
   suffix, such as `v0.2.0-rc.1`, becomes a pre-release on GitHub and on nuget.org, with notes
   GitHub generates from the pull requests merged since the last release.

   A release that stops partway through pushing can be re-run, and the packages nuget.org
   already has are skipped. Before pushing anything,
   [`build/ci/check-published.sh`](../build/ci/check-published.sh) downloads each version
   nuget.org already holds and compares it, file by file, with the package this run built.
   It ignores only the signature nuget.org adds and the zip's packaging metadata. If any
   file differs, the release fails without pushing, because a version on nuget.org cannot be
   replaced. To recover, unlist that version and release a new one.

CI runs steps 3 and 4 up to publishing on every change: the same pack script, the same checks,
and the same installs. So a release shouldn't fail in any way a pull request didn't, and the
check in step 3 makes sure the tests a pull request runs have also passed on the tagged commit.

### One-time setup

These live outside the repository and have to be in place before the first release:

- **nuget.org trusted publishing.** On nuget.org, add a trusted publishing policy for this
  repository with the workflow file `release.yml` and the environment `release`. Set the
  repository secret `NUGET_USER` to the nuget.org account name (the profile name, not the
  email) that owns the packages. There is no API key to store.
- **The `release` environment.** Create it under *Settings → Environments*, require a
  reviewer, and allow deployments only from tags matching `v*`.
- **Private vulnerability reporting.** Turn it on under *Settings → Code security*;
  [SECURITY.md](../SECURITY.md) sends reporters there.

## Verifying a package

Every release carries a [build provenance attestation](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations)
signed through Sigstore. It records the repository, the workflow and the commit that produced
each file. The attestation covers each `.nupkg` as built, and each assembly inside one. You
need the [GitHub CLI](https://cli.github.com/).

**A package from the GitHub release** can be checked whole:

```bash
gh release download v0.2.0 --repo sjp/cap-dotnet --pattern 'Cap.Std.*.nupkg'
gh attestation verify Cap.Std.0.2.0.nupkg --repo sjp/cap-dotnet
```

**A package from nuget.org** is checked through its assemblies. nuget.org adds its own
repository signature to every package it accepts, which changes the `.nupkg` file but not the
assemblies in it:

```bash
gh attestation verify ~/.nuget/packages/cap.std/0.2.0/lib/net11.0/Cap.Std.dll --repo sjp/cap-dotnet
gh attestation verify ~/.nuget/packages/cap.std/0.2.0/lib/net11.0/Cap.Primitives.dll --repo sjp/cap-dotnet
gh attestation verify ~/.nuget/packages/cap.std/0.2.0/analyzers/dotnet/cs/Cap.Analyzers.dll --repo sjp/cap-dotnet
```

`dotnet nuget verify --all Cap.Std.0.2.0.nupkg` checks nuget.org's repository signature on the
same file. That signature shows the package came through nuget.org. The attestation shows
where it was built.

### Rebuilding from source

The assemblies are reproducible. Check out the tag and pack with `CI=true`, which maps source
paths to a fixed root so the directory you build in doesn't reach the output:

```bash
git checkout v0.2.0
CI=true build/ci/pack.sh ./rebuilt 0.2.0
```

Each assembly under `./rebuilt` should be byte-for-byte identical to the published one,
provided the .NET SDK is the version `global.json` names. CI checks this on every change with
[`build/ci/check-reproducible.sh`](../build/ci/check-reproducible.sh), which builds twice from
two directories and compares the results.

## Licence

cap-dotnet is MIT-licensed. It ports cap-std's design, but no code or test data was copied
from it. [`NOTICE`](../NOTICE) records this, and says what to do if material is ever borrowed
from upstream.
