# AGENTS.md

Guidance for agents working in this repository.

## What this repo is

Dockerfiles for the non-"server" development images used with
[deephaven-core](https://github.com/deephaven/deephaven-core). There is no
application code and no unit-test suite; the build is a buildx bake definition.

| Path | Image |
| --- | --- |
| `proto/` | `protoc-base` |
| `cpp-client/` | `cpp-client-base` (`build-dependencies.sh` runs inside the image build) |
| `cpp-clients-multi/` | `cpp-clients-multi-base` |
| `flatbuffers/` | `flatbuffers-base` (forked, MIT; see `flatbuffers/LICENSE`) |
| `docker-bake.hcl` | All targets, groups (`default`, `release`) and variables |
| `.github/workflows/build-ci.yml` | CI: `docker/bake-action` through `docker/setup-buildx-action` |

`build.sh` is a thin wrapper around `docker buildx bake "$@"`.

## Use devenv

Prefer [devenv](https://devenv.sh) for the development environment and for
trying out changes. It pins the docker CLI and buildx plugin, the same client
CI drives, so bake's HCL semantics match.

```sh
devenv shell                 # enter the environment
devenv test                  # builds the default bake group for real (needs an engine), prints the release group
devenv shell -- docker buildx bake --print default   # one-off command without an interactive shell
```

- Config lives in `devenv.nix`, `devenv.yaml` and `devenv.lock`. Change tool
  versions there, not by installing things globally. Commit `devenv.lock` when
  inputs change (`devenv update`).
- The environment provides the **client only**. A Docker or Podman engine must
  already be running; the shell finds a reachable one and, for Podman, creates
  a `deephaven-base-images` buildx builder. If no engine is reachable the shell
  warns and builds will fail, but `bake --print` and `devenv test` still work.
  Do not try to install or start an engine from the dev shell.
- `devenv test` really builds the `default` group, so it needs a running
  engine and is slow. The `release` group only gets `bake --print`, because its
  targets use the CI-only GitHub Actions cache (`type=gha`). devenv labels the
  step `(no command)`; the script still runs, and its output is shown.
- The shell unsets `SOURCE_DATE_EPOCH` so images are not stamped 1980.

## Verifying changes

1. Run `devenv test` when an engine is available. It builds the whole
   `default` group and checks that the `release` group resolves.
2. For quicker iteration, or with no engine, inspect resolved config with
   `docker buildx bake --print <group-or-target>`, or build just the affected
   target, e.g. `docker buildx bake protoc-base`.
3. Builds are large and slow (the C++ images especially). Build only the
   target you changed, and say so in your summary if you could not run a build.

Do not push images or run `release` builds; releases are done from CI.

## Conventions

- Keep `docker-bake.hcl` the single place for targets, tags and build args.
  Adding an image means a new directory, a `<name>-base` target, a matching
  `<name>-base-release` target, and entries in both groups.
- Keep CI in step: CI builds via bake, so do not encode build logic in the
  workflow that is missing from `docker-bake.hcl`.
- Update `README.md` when adding or changing images or the dev workflow.
- GitHub Action versions are bumped by Dependabot; avoid unrelated churn in
  `.github/workflows/`.
- Commit messages: short imperative summary (e.g. `fix: ...` is used for fixes).
