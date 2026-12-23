# Protos Development Environment

A ready-to-use Dev Container for experimenting with the Protos programming language.

This repository is for **using Protos**, not for developing the Protos language implementation.

## What is included

The development environment provides:

- Protos `0.4.317` from the published self-contained Native Linux x86_64 release
- The official Protos VS Code extension `0.2.6`
- GraalVM Community Edition `25.6.5.1` with JDK `25.0.5.1`, provided by the container base image
- A ready-to-use VS Code development environment
- A curated set of Protos examples

The selected Protos Native artifact does not require an external Java/GraalVM
runtime or Maven after installation.

The bundled versions are recorded in `versions.json`.

Protos v0.4.317 is an experimental GitHub prerelease. Its Native distribution
targets Linux x86_64 with glibc 2.39 or newer. The published Native artifact
was built with GraalVM `25.6.5.1`; the container's separate JDK is not
required to execute it.

## Getting started

Clone this repository and open it in Visual Studio Code:

```text
git clone https://github.com/protoslang/protos-devcontainer.git
cd protos-devcontainer
code .
```

Then reopen the folder in the Dev Container.

### Docker or Podman

The Dev Container is configured for rootless Podman. Docker rejects its
`--userns=keep-id` argument, so the container does not start there. To use
Docker, change `runArgs` in `.devcontainer/devcontainer.json` before reopening
the folder in the container:

```jsonc
// Docker:
"runArgs": ["--userns=host"],
// Podman rootless:
// "runArgs": ["--userns=keep-id:uid=1000,gid=1000"],
```

On Linux, if your user ID is not `1000` (check with `id -u`), also set
`"updateRemoteUserUID": true` so that the container user can write to the
workspace.

### Check the installation

Once the container is ready:

```sh
protos --version
```

You should see:

```text
Protos 0.4.317
```

You can then create, edit, and run Protos programs directly inside the container.

For example:

```protos
print("Hello from Protos")
```

Save it as `hello.protos` and run:

```sh
protos hello.protos
```

You can also execute expressions directly:

```sh
protos -e 'print("Hello from Protos")'
```

## Examples

The `examples/` directory contains a curated selection of Protos examples
for this development environment.

The selection covers:

- algorithms
- basics
- closures
- collections
- concurrency
- control flow
- objects
- paths
- hello world

These files are a convenience snapshot for this development environment.
The canonical Protos examples remain maintained in the main Protos repository.

## VS Code integration

The official Protos VS Code extension `guillermomolina.protos@0.2.6` is
installed automatically when the Dev Container is created.

It provides Protos language integration for VS Code, including syntax
highlighting, Run Current File, the Protos language server, and real debugger
integration through the external Protos runtime installed in the container.

## Version policy

The exact Protos runtime version and VS Code extension version are recorded
in `versions.json`.

The Protos runtime is downloaded as the exact published Native release asset and
verified using its recorded SHA-256 checksum before installation.

The VS Code extension is installed from the official Visual Studio Code
Marketplace with the exact version recorded in `versions.json` and pinned in
`.devcontainer/devcontainer.json`.

The container does not use an unpinned `latest` runtime or extension during
environment construction.

## Repository purpose

This repository exists to make experimenting with Protos as easy as possible:

```text
clone
  ↓
open in VS Code
  ↓
reopen in Dev Container
  ↓
write Protos
  ↓
run Protos
```

There is no need to build the Protos implementation, install Maven, or configure the Protos development toolchain.

## Developing Protos programs

This environment is intended for applications and experiments written in Protos.

The Protos compiler/runtime implementation itself is developed in the main Protos repository:

https://github.com/protoslang/protos

The VS Code extension is developed separately:

https://github.com/protoslang/protos-vscode-extension
