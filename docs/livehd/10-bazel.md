
# Bazel build

Bazel builds and tests LiveHD from declared dependencies. Use Bazelisk with
the checked-in `.bazelversion`; external dependencies are pinned through
Bzlmod in `MODULE.bazel`. This chapter covers common development commands.

Build targets are referred to using the syntax `//<relative path to BUILD file>:<executable>`, where
`//` is the path of the root livehd directory.

To build the `lhd` driver and supporting libraries, the target would be `//lhd:lhd`.
To build every target in LiveHD (helpful for checking if changes cause compilation failures), the target would be `//...`.  For more details on target syntax, see [this](https://bazel.build/run/build#specifying-targets-to-build) page.


## Release vs fastbuild (default) vs debug

For debugging/development use `-c dbg`, for benchmarking and testing `-c opt`.

 - Fast build: no optimization, minimal debugging information (no local variable information), assertions turned on (default)
```    
$ bazel build <target>
```

 - Debug build: some optimization, full debugging information, assertions turned on
```
$ bazel build -c dbg <target>
```

or use address sanitizer to detect memory leaks
```
$ bazel build -c dbg --config asan //...
```

or use thread sanitizer to detect data races
```
$ bazel build -c dbg --config tsan //...
```

or use undefined behavior sanitizer
```
$ bazel build -c dbg --config ubsan //...
```

 - Release build: most optimization, no debug symbols, assertions turned off
```
$ bazel build -c opt <target>
```

 - Benchmarking build: aggressive optimization for the current architecture (binary may not be portable!)
```
$ bazel build --config=bench <target>
```

## See the commands executed

The bazel '-s' option prints the command executed. The sandbox may still be deleted.

```
$ bazel build -s //lhd:lhd
```

## Keep all the files in bazel run for debugging

Bazel runs process in a sandbox what it is deleted after each run. To preserve it for debugging a failing test.

```
bazel test --sandbox_debug -c dbg //YOUR_TEST_HERE
```

Check the failing log, it will show you the sandbox location. You can change directory to it, and debug as usual.

## Test selection and runtime

```sh
bazel test -c dbg //path/to/package:target
bazel test -c opt //...
```

Aim for tests that finish in roughly 30 seconds; the configured 300-second
timeout is a hang safeguard. Reduce redundant work or split independent checks
without weakening coverage. Do not exclude or mark a test manual just because
it is slow. Tests must use repository fixtures or declared dependencies, not
sibling benchmark checkouts.

The current `.bazelrc` excludes existing `fixme` targets. To investigate one,
override both build and test tag filters explicitly and run its target:

```sh
bazel test --build_tag_filters= --test_tag_filters= //path/to/package:target
```

## List bazel targets starting from top directory
```
$ bazel query <target>
```
## List bazel targets starting from any directory
```
$ bazel query <target>
```
## List files needed for a given target
```
$ bazel query "deps(<target>)"
```
## List all the passes that use core (those should be listed at lhd/BUILD deps)
```
$ bazel query "rdeps(//pass/..., //core:all)" | grep pass_
```

## Clear out cache (not needed in most cases)

This command is useful for benchmarking build time, and when system parameters change (the compiler gets upgraded, for example)
```
$ bazel clean --expunge
```

## Debugging with bazel

First run the tests to see the failing one. Then run with debug options
the failing test. E.g:
```
$ bazel test -c dbg //lnast:all
```
To run with gdb
```
$ bazel build -c dbg //lnast:lnast_test
$ gdb bazel-bin/lnast/lnast_test
(gdb) b Lnast::dump
(gdb) r
```
(lldb is also supported.)

## To create a fully static binary

In the cc_binary of the relevant BUILD file, add `linkopts = ['-static']`

Notice that lhd still needs the directory inside
`bazel-bin/lhd/lhd.runfiles` when using the Yosys-based Verilog readers (the
`//inou/yosys:scripts` data dependency).

## Tracing and profiling

Every `lhd` binary can record where a run spends its time and memory: add
`--bench` to any command (no special build). See
[Where the time goes](02-usage.md#where-the-time-goes-bench) for the flag, the
trace and the table it prints.

### Adding regions

The steps a flow runs (every EPRP method through `run_step`, every
`Phase_timer` of the kernel) are *phases* of the trace already. Inside a pass,
mark the work worth seeing with a *slice*: it lands on the track of the thread
that ran it, with that thread's CPU time.

```cpp
#include "bench.hpp"

void Pass_foo::do_graph(Graph& g) {
  LHD_BENCH("pass", "foo.graph", g.get_name());  // category, name, optional detail; the rest of the block
  ...
}
```

The arguments are evaluated only while a trace is being recorded, and a site
costs one atomic load otherwise, so a slice per unit, graph or region is fine.
Keep the name a fixed string and put what varies (the module, the file) in the
detail: the table sums slices by name. Slices shorter than 100 us are counted
in the table but not written to the trace.

A step that the kernel times with neither `run_step` nor a `Phase_timer`
becomes a phase with a scope of its own:

```cpp
livehd::bench::Scope phase;
phase.begin_phase("synth.liberty");  // ends with the scope, or at phase.end()
```

Threads started through `core/worker_pool.hpp` (`run_workers`,
`parallel_for_each`, `Async_worker`) show as slices named after the region
that started them, one track per thread running at once. Threads a library
starts on its own (OpenTimer's taskflow pool) are still visible as `cpu thread
N` counter tracks: the recorder samples the CPU of every thread of the process.

The recorder (`core/bench.cpp`) writes the trace as it goes, so a run that is
killed leaves the steps finished so far and the one it was in. A forked child
never touches its parent's trace; its CPU is charged to the phase that waited
for it (`child s`). An `lhd` process started below a traced run (a route or
placement worker) records into the directory named by `LHD_BENCH_CHILDREN`,
which the owner sets, merges into its trace and removes.
