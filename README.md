# base-images

This repository is responsible for producing non-"server" images for use with [deephaven-core](https://github.com/deephaven/deephaven-core). The server-specific `-base` image building process has moved to [deephaven-server-docker](https://github.com/deephaven/deephaven-server-docker).

## Development images

### protoc-base

Based on `node:18-bullseye`, installs support for JS, python, and java protoc generation.

Produced (only) for platform amd64.

### cpp-client-base

Based on `ubuntu:22.04`, installs libraries needed to build the Deephaven C++ client.

Produced (only) for platform amd64.

### r-client-base

Based on `cpp-client-base:latest`, installs R and the packages needed to build the Deephaven R client.

Produced (only) for platform amd64.

### flatbuffers-base

Forked from https://github.com/neomantra/docker-flatbuffers/blob/master/Dockerfile (MIT Licensed).  Installs flatbuffers compiler (flatc) for generating Python and Java flat buffer builders.  flatcc is not included.

Produced (only) for platform amd64.

## Build

For a default, local-only build on your system's platform, run:

```sh
docker buildx bake
```

Release builds should typically be done from CI.

To see the context for the build, you can run:

```sh
docker buildx bake --print default
```

or 

```sh
docker buildx bake --print release
```

## Development environment

A [devenv](https://devenv.sh) environment pins the build client: the docker CLI with its buildx
(and compose) plugin, the same frontend CI uses.

```sh
devenv shell
docker buildx bake
```

It does not provide a container engine; Docker or Podman must already be installed and running.
On entry the shell uses whatever engine the docker CLI can already reach, and otherwise looks
for a live Podman API socket (`$CONTAINER_HOST`, then the rootless and rootful defaults) and sets
`DOCKER_HOST` to it. With Podman it also creates a buildx builder named `deephaven-base-images`
(the `docker-container` driver, which Podman's API needs) that loads results into Podman's
image store. Set `BUILDX_BUILDER` beforehand to use a different builder.

`devenv test` builds the `default` bake group for real, so it needs a running engine, and checks that the
`release` group resolves with the pinned buildx (`bake --print`; its targets use the CI-only GitHub Actions
cache, so they cannot be built locally).
