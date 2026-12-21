# Installation

This is a high level description of how to build LiveHD.

## Requirements

LiveHD builds on Linux and macOS. The current macOS build targets macOS 26
or newer, as selected by the repository's `.bazelrc`; the checked-in CI workflow
also uses macOS 26.

The following programs are assumed to be present when building LiveHD:

- A C++23 capable gcc or clang on `PATH` (GCC 16+ or Clang 20+ recommended)
- [Bazelisk](https://github.com/bazelbuild/bazelisk), used as the `bazel`
  command; it also selects the Bazel version in `.bazelversion`
- python3

If the system compiler of your machine is too old, you do not need to replace
it: install a newer gcc or clang anywhere, put its `bin` directory on `PATH`,
and install Bazelisk. See [Compiler selection](#compiler-selection).

Bazel fetches pinned libraries and build tools through Bzlmod (`MODULE.bazel`).
Use those declarations as the dependency reference; installing unrelated system
versions does not update the versions used by the build.

It is also assumed that bash is used to compile LiveHD.

If you're unsure if your copy of gcc or clang is new enough, you can check the version by typing

```sh
g++ --version
```

or

```sh
clang++ --version
```

## Steps

**Download LiveHD source**

```sh
git clone https://github.com/masc-ucsc/livehd
cd livehd
```

**Install Bazelisk**

[Bazelisk](https://github.com/bazelbuild/bazelisk) is a wrapper around bazel
that allows you to use a specific version. Besides the methods below, there are
prebuilt binaries in its
[releases page](https://github.com/bazelbuild/bazelisk/releases).

If you do not have system permissions, you can install a local bazelisk

```sh
npm install  @bazel/bazelisk
alias bazel=$(pwd)/node_modules/\@bazel/bazelisk/bazelisk.js
```

You can also install it directly if you have administrative permissions:

macos:
```sh
brew install bazelisk
```

Linux:
```sh
npm install -g @bazel/bazelisk
```

```sh
go install github.com/bazelbuild/bazelisk@latest
export PATH=$PATH:$(go env GOPATH)/bin
```

Arch linux:
```sh
pacaur -S bazelisk  # or yay or paru installers
```

**Build LiveHD**

LiveHD has several build options, detailed below. All should result in a working executable, but may differ in speed or output.

The user-facing binary is the `lhd` command line driver, created in
`livehd/bazel-bin/lhd/lhd`.

```sh
bazel build        //lhd:lhd # fast build, no debug symbols, slow execution (default)
bazel build -c opt //lhd:lhd # fastest execution speed, no debug symbols, no assertions
bazel build -c dbg //lhd:lhd # moderate execution speed, debug symbols
```

To build every target in LiveHD (helpful for checking if changes cause
compilation failures):

```sh
bazel build //...
```

## Compiler selection

The first `bazel` command in a checkout picks the newest gcc or clang on `PATH`
that passes a `-std=c++23` check, with or without a version suffix (`gcc`,
`gcc-16`, `clang-20`, ...). macOS prefers clang, and `$CC`, when set, wins. The
choice is recorded in `.bazelrc.toolchain`, a per-machine file that is not
tracked. The selection is done by the repository's `tools/bazel`, which
Bazelisk runs.

"Newest" compares version numbers, even between gcc and clang (clang 18 beats
gcc 16), so name the compiler yourself if the wrong one is picked.

On a machine with an old system compiler, put the newer one on `PATH` before the
first build. For example, for a compiler installed under `/opt/gcc-16`:

```sh
export PATH=/opt/gcc-16/bin:$PATH
bazel build -c opt //lhd:lhd
```

To inspect or change the selection:

```sh
tools/configure_toolchain.py --list           # what is on PATH, and whether it works
tools/configure_toolchain.py gcc-16           # a name on PATH
tools/configure_toolchain.py /opt/gcc-16      # an install prefix, bin directory or compiler
tools/configure_toolchain.py                  # back to the automatic choice
```

Run it again after installing a newer compiler or changing `PATH`. Once
`.bazelrc.toolchain` exists, setting `CC` or `CXX` on the `bazel` command line
no longer changes the compiler.

A C++ library outside the system directories (as with a compiler in its own
prefix) is linked with an rpath to it, so the built binaries and tests find it.
The check runs without `LD_LIBRARY_PATH`, as Bazel's build actions do.

## Potential issues

Start with the first compiler or dependency error in the build log. Check the
compiler selection (`tools/configure_toolchain.py --list`), `.bazelversion` and
`.bazelrc` before clearing caches. `bazel clean --expunge` is a last resort for
stale build state; it forces an expensive rebuild. Available memory limits
useful build parallelism, especially when compiling Slang, LLVM and the solver
dependencies.

## Validation

```sh
bazel test -c opt //...
```

The ordinary suite is self-contained. Optional comparisons with external
simulators require those tools and an explicit `LHD_EXTERNAL_SIM=1`; see the
repository's `AGENTS.md` for the invocation and requirements.

## Next Steps

To start using LiveHD, check out [Usage](02-usage.md). If you're interested in working on LiveHD, refer to [Creating a pass](11-pass.md).
