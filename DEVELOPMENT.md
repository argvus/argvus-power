# Development

## Project layout

```text
packaging/arch/remote/       release PKGBUILD
packaging/arch/local/   working-tree PKGBUILD
packaging/arch/common/  shared packaging functions
src/                    installed package payload
tools/sh/               build and validation scripts
build/                  ignored build outputs
```

## Local checks

```sh
make validate
make lint
make build
```

The local builder creates the source archive and computes its checksum in a
temporary PKGBUILD. Repository PKGBUILDs intentionally keep `sha256sums=()`;
release CI updates the checksum before building the tagged source archive.

## Release

Set the release tag to the unchanged `pkgver` in `packaging/arch/remote/PKGBUILD`.
The release workflow builds and signs the package for the ARGVUS repository.

## Keep Awake consistency

The persistent request is `/power/keep_awake`. Session startup prefers that
value, with `data/power/.keep-awake` and then `data/.keep-awake` as compatibility
inputs when the preference is absent. The two marker files are updated by a
successful operation. The older marker is retained for old readers.

All packaged control surfaces use `keep-awake.sh`. Mutations hold an advisory
lock, save the request and projected marker, then start or stop Hypridle and
verify its observed state. A failed or interrupted mutation may leave a saved
request and a pending record. Retry with explicit `on` or `off` to complete it.
`status` reports the request and `status-json` also reports the observed unit
and application state. Unit inactivity only supports the requested enabled
state when the unit is loaded. The query does not attest to other idle or
suspension policies.

Run the isolated tests with `python3 -B tests/test_keep_awake.py`.

## GitLab CI

`.gitlab-ci.yml` includes `ci/gitlab/arch-package.yml` from the GitLab project `orbitbits/packaging` (branch `main`). It sets only the inputs that differ from the defaults, such as `pkgbuild_dir` and `validate_command`.

- Merge request: `validate` runs `validate_command` as an unprivileged user, and `spellcheck` runs cspell on the changed files.
- Push to the default branch: the same two jobs are manual, to save GitLab compute minutes.
- Tag `v*`: `package` runs `make validate`, builds the Arch package, writes `SHA256SUMS` and keeps the artifact for one day. `release` creates the GitLab release. `publish` asks `orbitbits/packaging` to publish the package.

If the PKGBUILD names ARGVUS sources as GitHub archives, `package` creates them from the GitLab clones with `git archive`, so the PKGBUILD does not change. No secret is needed: `publish` uses `CI_JOB_TOKEN`.

GitLab and GitHub are independent. Push a tag to each platform to release there. Each platform builds its own copy, so the files of one version can differ. Configure only one of the two repositories as a package source.
