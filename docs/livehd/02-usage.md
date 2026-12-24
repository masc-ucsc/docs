# Usage

This is a high level description of how to use LiveHD.

## The lhd driver

LiveHD is driven by a single command line binary called `lhd`. It replaces the
legacy interactive shell (`lgshell`) and its `|>` pipeline syntax, which were
removed from the tree. `lhd` is a *stateless kernel*: one invocation runs one
step — `(declared inputs, config) -> (declared outputs, exit code)` — which
makes it directly callable from build systems (Make, Ninja, Bazel) and by
coding agents.

Two invariants are properties of the binary, not flags:

* **Deterministic**: output bytes are a pure function of the inputs. The
  reported `run_id` is a content hash of (tool version + command + resolved
  config + input bytes), never wall-clock/random. The input bytes include
  every file a Pyrope source's `import(...)` resolves to, transitively, so
  editing an imported file moves the `run_id`. A library module
  (`import("prp/cursor")`) is part of the binary: its text moves the `run_id`
  too, and no list of inputs or depfile names it. If a timestamp must be
  embedded it comes from the `SOURCE_DATE_EPOCH` convention.
* **Hermetic**: a source file the frontend cannot find within its declared
  inputs is a `missing_file` error, never a silent reach into the filesystem.

To build and get started:

```sh
$ bazel build //lhd:lhd
$ ./bazel-bin/lhd/lhd help
$ ./bazel-bin/lhd/lhd help compile
```

The [algorithm reference](../lhd/index.md) explains how the compiler and
downstream flows fit together. `lhd describe <command>` reports the current
argument and output contract.

## Commands

The split rule: commands that ingest source are language-qualified; commands
that operate on IR are language-agnostic. The language word is optional — it
is inferred from the file extension (`.prp` vs `.v`/`.sv`).

| Command | Purpose |
|---------|---------|
| `lhd compile [verilog\|pyrope] SRCS/IR...` | compile and normalize source or saved IR; emit IR or generated source |
| `lhd synth SRCS/IR...` | compile, partition, map and time a design; placement is opt-in |
| `lhd lec --impl S --ref S` | logic equivalence check between two designs (also spelled `lhd formal lec`) |
| `lhd formal verify DESIGN [SIDECARS.prp...]` | prove the design's `assert`/`assume` obligations by BMC + induction (per-assert verdict table) |
| `lhd sim SRCS...` | compile and run the design's `test` blocks (simulation driver) |
| `lhd pass <sub> ...` | run one pass over IR (`abc`, `color`, `partition`, `semdiff`, `formal`, ...) |
| `lhd tool cat\|grep\|diff\|tree ...` | unified `ln:`/`lg:` inspector |
| `lhd tool sta lg:DIR` | critical paths annotated in a mapped netlist |
| `lhd tool memory SRCS\|lg:DIR` | [inventory of the memories](#memory-inventory) and their ports |
| `lhd tool register SRCS\|lg:DIR` | [inventory of the registers](#register-inventory-and-state-comparison), with their clocks and resets |
| `lhd tool diff A B --memory --register` | [compare the state](#register-inventory-and-state-comparison) of two designs |
| `lhd scan FILES.prp...` | report each Pyrope file's `import` strings (dependency discovery) |
| `lhd pyrope fmt\|lsp` | Pyrope formatter / language server over stdio (JSON-RPC) |
| `lhd list steps\|emit-kinds\|error-classes\|options\|log-channels [REGEX]` | discovery (JSON when piped; `options` prints human text on a terminal) |
| `lhd describe <command\|emit-kind\|pass.flag\|dump\|config>` | self-documentation (JSON output; `pass.flag` shows one option's full help) |
| `lhd version` / `lhd help [command]` | meta |

Shared arguments honored by the execution commands:

| Argument | Meaning |
|----------|---------|
| `--emit KIND:PATH` | declared single-file typed output (`verilog:` only) |
| `--emit-dir KIND:DIR/` | declared directory output (`ln:`, `lg:`, `pyrope:`, `lnast-dump:`) |
| `--top <name>` | top module/function |
| `--config lhd.toml` | pass-flag defaults from a config file (see below) |
| `@FILE` | more command-line arguments read from `FILE` (see below) |
| `--bench[=FILE]` | record time, memory and busy threads per phase ([see below](#where-the-time-goes-bench)) |
| `--result-json PATH` | structured result object (JSON) to a file (else stdout) |
| `--workdir DIR` | named workspace for logs, intermediates and persistent reuse; controlled by `lhd.incremental` |
| `-q`/`--quiet`, `--verbose` | stderr verbosity; never pollutes the stdout protocol |
| `--diag-fmt auto\|jsonl\|pretty` | rendering of the stdout result envelope and the stderr diagnostics; `auto` (default) = `pretty` on a terminal, `jsonl` when piped/captured (agents, CI) |

Use `--set lhd.jobs=N` for the shared ceiling on formal solvers, LLVM
simulation compilation and native synthesis. Zero (the default) selects the
CPUs available to the process. CPU load and measured/predicted memory may
reduce concurrency; one job is always allowed to make progress. Host C++
compilation chooses a fixed limit when launched. ABC keeps the independent
`--set abc.threads=N` limit (0 selects its automatic cap). The former
`formal.jobs`, `sim.jobs` and `synth.threads` settings are retired.

`lhd sim` speed knobs live under `sim.tune.*` and never change a simulated
value. `--set sim.tune.region=off|on|auto` (default `auto`, since 2026-11-29) controls
token-region kernels: a register that loads only under a runtime guard (a
stage payload under its token valid, a clock-gate activation) holds while the
guard is off, so the logic only it needs is compiled into kernels the
simulator calls only while the guard holds, with no change check. `on` forms
every region of at least 32 words of code (64 without activity gating);
`auto` forms only the regions a static cost model expects to pay, none in a
small design that is one kernel without them, and gates a design too large
for activity gating when the regions it would take gated cover a large share
of it (and keeps it ungated when fewer survive once it is cut). The numbers
behind `auto` are in `pass/lg2lnast/README.md` (`lhd describe
sim.tune.region` prints the option's help).

## Typed inputs and outputs (kinds)

Every input/output is a typed slot `KIND:PATH`. The main IR kinds:

| Kind | Contents |
|------|----------|
| `ln:` | the design's LNAST units — an `hhds::Forest` save directory (`forest.txt` + binary tree bodies) plus a `manifest.json` unit index. Alias: `lnast:` |
| `lg:` | the design's LGraphs — an `hhds::GraphLibrary` save directory (`library.txt` + binary graph bodies; a Pyrope compile also records there which modules each design saved and its top modules, `lhd_owners.json`, so a compile sharing the directory never prunes another design's tops or anything they still instantiate). Aliases: `design:`, `lgraph:` |
| `verilog:` | Verilog source. As `--emit`, a deterministic name-sorted concatenation of the per-module `inou.cgen.verilog` output |
| `pyrope:` | Pyrope source. As `--emit-dir`, a `.prp` source tree re-emitted via `pass.prp_writer` from Pyrope, native Slang Verilog, or `ln:` input; `lg:` has no source-level reverse lowering |
| `lnast-dump:` | round-trippable textual LNAST dump (the `Lnast::dump` text form), one `<unit>.lnast` per unit. A debug/test observable; the binary interchange form is `ln:` |

Because a design always holds *many* units/graphs, `ln:`/`lg:`/`pyrope:` are
directory containers (`--emit-dir` only). `--emit verilog:PATH` is the one
single-file output. `ln:`/`lg:` inputs are given positionally.

### Re-emitting Pyrope

The native Slang Verilog reader retains the source-level representation needed
by the Pyrope writer. Use the same top, filelist, and preprocessor definitions
as the reference build:

```sh
lhd compile verilog --top TOP --emit-dir pyrope:generated -- -F rtl/filelist.f -DSYNTHESIS
lhd compile generated/TOP.prp --top TOP --emit verilog:generated.v
lhd pyrope fmt -i generated/*.prp
```

Keep the generated helper files beside the emitted top. The output is compiler
source, not an idiomatic rewrite, but it must compile untouched and remain valid
after formatting. Generic bindings, array shapes, lexical scopes, and physical
`Clock`/`Reset` types must survive re-emission. Pyrope input can also be re-emitted;
a graph-only `lg:` input cannot be reconstructed as Pyrope.

The writer checks its own output: after writing, it recompiles the emitted
files (parse and type check, no graph lowering) and fails the command with
`prp-writer-invalid-output`, naming the first error, when they do not re-read.
A failure there is a writer defect; `--set prp_writer.selfcheck=false` keeps
the unchecked output for inspection.

## Verilog compilation

One shot — elaborate, optimize, and emit Verilog:

```sh
$ lhd compile foo.v --top foo --emit verilog:foo.gen.v
```

Or as separate steps with the `lg:` container in between (`compile` is the
single action; an `lg:`-only input skips the frontend):

```sh
$ lhd compile foo.v --top foo --emit-dir lg:foo_lgs/
$ lhd compile lg:foo_lgs/ --emit verilog:foo.gen.v
```

The Verilog frontend has three readers, selected with
`--reader slang|yosys-slang|yosys-verilog` (default `slang`):

* `slang` — the direct `inou.slang` SV→LNAST front-end (the default); the
  design becomes LNAST and joins the Pyrope flow.
* `yosys-verilog` — Yosys' native Verilog frontend, into LGraphs.
* `yosys-slang` — Yosys' integrated `read_slang` frontend (SystemVerilog), into LGraphs.

Because Verilog `` `include `` + `+incdir` can read files that are not on the
command line, the Verilog frontend supports `--depfile PATH` to write a
Make-syntax dependency file for build systems.

## Pyrope compilation

```sh
$ lhd compile bar.prp --emit verilog:bar.gen.v
```

A `.prp` file can define several functions; compiling with `--emit-dir ln:`
emits one LNAST unit per elaborated unit into an `ln:` directory. Files related by `import`
ride along as pre-elaborated `ln:` inputs. The canonical per-file → top flow:

```sh
# per pyrope file, in parallel (no imports)
$ lhd compile f1.prp --emit-dir ln:f1_lns/ --emit-dir lg:f1_lgs/

# a file importing f1: its pre-elaborated ln: rides along
$ lhd compile f2.prp ln:f1_lns/ --emit-dir ln:f2_lns/ --emit-dir lg:f2_lgs/

# top target: aggregate ln: units into ONE library, then synth
$ lhd compile ln:f1_lns/ ln:f2_lns/ --top foo --emit-dir lg:top_lgs/
$ lhd compile lg:top_lgs/ --emit-dir lg:top_opt_lgs/ --emit verilog:top.v
```

To discover the import relationships without elaborating (Pyrope `import`
arguments are comptime string literals, so the list is exact):

```sh
$ lhd scan f1.prp f2.prp     # imports reported in the result's "scan" member
```

## Source maps

Verilog source maps emitted by codegen are ECMA-426 compliant. Enable them with
`cgen.srcmap=1`; the generated `.v` and source-map sidecar can be loaded by
standard source-map tools.

```sh
# Generate Verilog with source maps.
$ lhd compile inou/prp/tests/equiv/mod_varargs_csa.prp --emit-dir verilog:tmp --set cgen.srcmap=1

# Visualize the mapping.
# Open https://evanw.github.io/source-map-visualization/
# Upload the tmp/mod_varargs_csa.blk_add__u8.v* files.
```

## Linking libraries (Pyrope + a Verilog black box)

A design can mix leaves from different frontends. `import("lg:NAME")` pulls a
*compiled* LGraph (from a previous Pyrope or Verilog/yosys run) into a Pyrope
module as a black box — instantiated by name, body resolved at link time.
`compile` then **assembles** several `lg:`/`ln:` inputs, starting from
`--top`, into one new `lg:` library you can synthesize.

The lg: name is the full graph name: a Verilog module keeps its name (`inv`), a
Pyrope unit is `file.entity` (`adder.adder`).

Cut-and-paste from the LiveHD root (writes Verilog to `./tmp`); this is exactly
the flow exercised by `lhd/tests/lhd_usage_merge_test.sh`:

```sh
$ bazel build //lhd:lhd

# 1. a Verilog leaf -> lg: (through yosys; the default reader is now slang, so
#    request the yosys frontend explicitly for this black-box leaf)
$ ./bazel-bin/lhd/lhd compile lhd/tests/merge_demo/inv.v --top inv --reader yosys-verilog --emit-dir lg:tmp/inv_lg/

# 2. a Pyrope leaf -> lg:
$ ./bazel-bin/lhd/lhd compile lhd/tests/merge_demo/adder.prp --emit-dir lg:tmp/adder_lg/

# 3. a top Pyrope that imports BOTH (a yosys black box + a Pyrope module) -> ln:
#    (elaborated only; the lg: imports stay unresolved until the link step)
$ ./bazel-bin/lhd/lhd compile lhd/tests/merge_demo/top.prp --emit-dir ln:tmp/top_ln/

# 4. LINK: merge the two lg: libraries and lower the top against them -> a new lg:
$ ./bazel-bin/lhd/lhd compile --top top lg:tmp/inv_lg/ lg:tmp/adder_lg/ ln:tmp/top_ln/ --emit-dir lg:tmp/merged_lg/

# 5. synthesize the assembled library -> Verilog
$ ./bazel-bin/lhd/lhd compile lg:tmp/merged_lg/ --emit verilog:tmp/top.v
```

`tmp/top.v` holds three modules — `inv`, `adder.adder`, and `top.top` — with
`top` instantiating the other two (`y = (-x) + 1`). Because gids are a
deterministic hash of the graph name, a name shared across libraries keeps the
same gid, so the merge is conflict-free.

## Configuration: lhd.toml

Graph compilation runs constant propagation and bitwidth inference
(`pass.bitwidth`). The default constant-propagation engine is `pass.aegraph`;
`--set compile.cprop.engine=classic` selects the reference `pass.cprop` engine,
and `aegraph+classic` runs both. There is no optimization level or
`--recipe` selection. `--set pass.flag=value` overrides one knob, e.g.
`--set cgen.srcmap=1`. A typo'd pass or flag is a usage error (never a silent
no-op). Introspect with:

```sh
$ lhd list options             # every --set/--config pass.flag, with defaults
$ lhd list options 'cgen\..*'  # regex-filtered
$ lhd describe upass.toln      # one option, full help text
```

`--config lhd.toml` provides pass-flag defaults as a declared input file. It
is a strict TOML *subset*: `#` comments, pass tables (`[upass]`, `[cprop]`,
`[bitwidth]`, `[cgen]`), and `key = value` entries with quoted strings, booleans, or
integers. Every entry must live under a pass table: any top-level key is a
`config` error, and so is a typo'd pass table (never a silent no-op).

```toml
[upass]
constprop = true
verifier  = false
```

File entries are defaults: explicit `--set` always wins, so one `lhd.toml` can
serve every step of a flow. The config is folded in before `run_id` hashing,
so a config file and the equivalent explicit flags hash identically.

```sh
$ lhd describe config    # prints the lhd.toml schema
```

### Options files (`@FILE`)

Any argument that starts with `@` is replaced, in place, by the arguments read
from that file, as with `gcc @file` and `clang @file`. Unlike `--config`, the
file holds ordinary command-line text (commands, sources, `--top`, `--set`,
`--emit`), so a long flow invocation ported from a script stays readable:

```sh
$ cat asap7.opts
# cell libraries and constraints shared by every step
--set synth.liberty=lib/AO_RVT_FF.lib,lib/INVBUF_RVT_FF.lib,lib/SEQ_RVT_FF.lib
--set synth.lef=lef/tech.lef,lef/cells.lef
--set "synth.sdc=constraints/my design.sdc"
$ lhd synth @asap7.opts cpu.sv --top cpu --workdir W
```

Arguments are separated by whitespace, so one per line or several per line
both work. `'...'` and `"..."` keep blanks inside one argument, a backslash
takes the next character literally (at the end of a line it continues the
line), and `#` where an argument would start comments out the rest of the
line. A file may name other `@FILE`s. Paths inside the file are relative to
the working directory, exactly as if typed. Nothing after a bare `--` is
expanded, and a missing file is an error. The recorded invocation and the
`run_id` are those of the expanded command.

## Where the time goes (`--bench`)

`--bench` works with every command and every build. It records the run's
main steps and writes two files: a trace (`lhd_bench.json`, or the `FILE` of
`--bench=FILE`) and a table of the phases next to it (`lhd_bench.txt`), which
is also printed at the end unless `-q` is given.

```sh
$ lhd synth cpu.sv --top cpu --workdir W --bench
lhd bench: lhd synth verilog: 2.790 s wall, 3.230 s cpu (1.16 threads, lhd.jobs=18), peak memory 834 MB
  phase                     n     wall s      %  threads  max thr   child s    mem MB   peak MB  delta MB
  lhd synth verilog         1      2.789  100.0     1.16     1.91                  42       834       +34
    (in no phase)                  0.527   18.9
    synth.liberty           1      1.002   35.9     1.00     1.06                 545       545      +525
    inou.slang              1      0.065    2.3     1.10     1.10                 576       576       +31
    ...
    pass.color              1      0.154    5.5     1.00     1.05                 576       576        +0
    pass.abc                1      0.435   15.6     1.00     1.03                 586       586        +9
    pass.opentimer          1      0.601   21.5     1.73     1.91                  42       834      -544
regions inside the phases, summed over the threads that ran them:
  region                          n     wall s      cpu s
  OPENTIMER_work                  1      0.582      0.103
  verilog_tolnast                 1      0.065      0.065
  ...
single-threaded steps (lhd.jobs=18):
  synth.liberty: 1.002 s (35.9% of the run) on 1.00 threads
  trace: lhd_bench.json (open in https://ui.perfetto.dev)
```

Per phase: how often it ran (`n`), its wall time and share of the run, the
average number of busy threads (`threads`: the CPU of the process and of the
child processes the phase waited for, over its wall time), the busiest 100 ms
(`max thr`), the CPU of those children (`child s`), and the memory of the
process when the phase ended, the highest it reached during the phase and the
change across it. Memory is the resident set on Linux and the physical footprint
on macOS. `(in no phase)` is the time of the run no step accounts for. The
regions are the instrumented parts of the passes, summed by name over every
thread that ran them (wall time and that thread's CPU: `OPENTIMER_work` above
mostly waits for its pool). A step of at least one second and 5% of the run
that stayed near one thread while `lhd.jobs` allows more is listed again at the
end.

The trace is a Chrome trace-event file: drop it on
[ui.perfetto.dev](https://ui.perfetto.dev) (or `chrome://tracing`). It holds

- the phases, nested, on the `main` track, each with the numbers of the table;
- the instrumented regions inside them (a unit, a graph, a worker) on the track
  of the thread that ran them, with that thread's CPU time;
- counter tracks sampled over the whole run: `mem_mb`, `threads_busy` and one
  `cpu main` / `cpu thread N` per thread of the process, so a pool that no
  region instruments still shows which threads worked and when;
- the `lhd` worker processes the run started (route, placement), as processes
  of their own.

The file is written while the run goes: a run that is killed or times out
leaves a trace that ends with the step it was in.

`--bench-hw` also reads the hardware counters and adds instructions per cycle
(`ipc`) to every phase and as a counter track; on Linux (`perf_event_open`,
when `perf_event_paranoid` allows it) also cache and branch misses per
thousand instructions. It is off by default.

`--bench` is not an input of the run: the `run_id`, every cache key and the
recorded invocation are the same with and without it. While it is off, the
instrumentation costs one atomic load per region.

## Equivalence checking (LEC)

`lhd lec` (also spelled `lhd formal lec`) proves two designs equivalent; each
side can be a `verilog:`/`pyrope:` file or an `ln:`/`lg:` directory (a bare
`.v`/`.sv`/`.prp` path infers its kind):

```sh
$ lhd lec --impl foo.gen.v --ref foo.v --top foo
```

An input of a Pyrope design ranges over the values of its declared type: for
`i:Unsigned(max=4)` the values 5 to 7 are not compared, also when the other side
is Verilog. The detail of the verdict names each port (`input(s) hold their
declared range: i in [0,4]`). This holds for the ports of the top module only: a
submodule, a register and a memory are compared over every pattern of their bits.
Declare the port by its bits (`i:U3`) to compare every pattern. `lgcheck`
(`formal.solver=lgyosys`) does not know the range, so it cannot confirm two
designs that differ for the other values.

The default backend is the in-process cvc5 engine. The default LEC effort is
`test`, which checks sampled input vectors; use `--set formal.effort=proof`
when a proof is required. Hierarchical proof checking works leaves-first and
abstracts proven children in their parents. The debug option
`formal.solver=lgyosys` cross-checks native LEC against `inou/yosys/lgcheck`;
it does not silently replace the native check.

Read the qualified verdict, not just the exit code. `PROVEN-full` is an
unbounded proof, `PROVEN-bounded(n)` covers the stated depth, and
`TESTED-sampled(N)` is sampled agreement. `TIMEOUT-time` and `TIMEOUT-memory`
warn and exit zero but are not proofs. `REFUTED-cex` exits 10; other
`REFUTED-*` causes exit 7. Machine verdicts in `lec.verdict` use lowercase.
The removed `formal.strict` option is not needed or accepted. See the
[verdict contract](07-formal.md#one-verdict-contract) for the full distinction.

A counterexample with `--workdir` produces replay artifacts, including
`lecfail.prp`, so the divergence can be inspected with simulation tools.

Explicit state correspondences use actual reference and implementation names:

```sh
lhd lec --ref before.prp --impl after.prp --top TOP \
  --set formal.lec.match='old_inst.q=new_inst.q' --set formal.timeout=180
```

The left name belongs to the reference and the right to the implementation;
`ref.` and `impl.` are not side qualifiers. Unresolved explicit state names
produce a usage error before proving. Regenerate mappings after changing the
hierarchy instead of keeping stale names.

For an independent check of Pyrope-to-Verilog generation, compare emitted
Verilog against the original Verilog with Yosys-backed `inou/yosys/lgcheck`,
using its `--gold_reader slang` and `--gate_reader slang` options when needed.
Reading LiveHD-emitted Verilog on both sides can hide a shared lowering defect.
`LGCHECK_EQUIV_TIMEOUT=180` sets a shared solver budget across its strategies;
source reading occurs before that budget. Use an outer wall limit if the whole
invocation must stop within three minutes. Early inconclusive or setup errors
are distinct from a timeout.

`lgcheck` checks clock/reset behavior using a global-clock model when ordinary
single-edge induction is unsafe. `LGCHECK_BMC_STEPS` controls its bounded
counterexample search; passing those steps alone is not a proof.
`LGCHECK_INDUCT_AFTER_BMC=1` optionally tries whole-miter induction after a
completed, non-refuting bounded check, using the remaining shared budget. It
uses the same clock, reset, input, and initialization model without guessed
internal correspondence cuts. A failed induction hypothesis is inconclusive,
not a refutation.

## Formal verification (assert / assume)

`lhd formal verify` proves ONE design's `assert` / `assert_always` / `assume`
obligations by bounded model checking from reset, on the same engine LEC uses.
Each obligation is checked per cycle as its own solver query; every proven
fact immediately prunes the search for the rest, and a timeout costs one
obligation at one cycle — the run reports a per-assert verdict table, not a
single verdict:

```sh
$ lhd formal verify cnt.prp cnt.verify.prp --top cnt --set formal.bound=10
formal verify: 'cnt.cnt' REFUTED-cex (...)
  assert at cnt.prp:5: PROVEN-full
  assert at cnt.prp:6 "counter hit 5": REFUTED-cex at cycle 7
    counterexample inputs: cyc0: enable=0, reset=1 | ... | cyc6: enable=1, reset=0
  assume at cnt.verify.prp:4 [cnt.quiet]: in force (UNCHECKED assume_nocheck; verdicts are conditional and unchecked)
```

The same qualified verdicts apply per assertion and to the overall run.
Bounded and sampled success must not be interpreted as unbounded proof.
A contradictory assumption set is `REFUTED-vacuous`; a solver deadline is
`TIMEOUT-time`. A plain `assume` is checked and may constrain other properties
only after it is proven. `assume_nocheck` supplies an unchecked environment
constraint, disclosed in the report.

Properties can live inline in the design or in *sidecar* files as
`formal name.dotted { ... }` blocks — declarative every-cycle claims over
dotted signal paths, activated by listing the file and filtered with
`--formal <glob>`; see
[Pyrope verification](../pyrope/05-assert.md#formal-blocks) for the block
syntax. Engine knobs are shared with LEC under `--set formal.*`
(`formal.bound`, `formal.timeout` for the run deadline, `formal.phase`, `formal.reset`);
LEC-only knobs live under `formal.lec.*`. The same checks also run in a don't-try-hard mode inside every
`lhd compile` (`pass.formal`): proven obligations are elided from the netlist,
refuted ones fail the build, undecided ones stay as runtime checks with a
deferral warning.

## Inspecting the IRs

Textual LNAST dump (round-trips through `Lnast::read`):

```sh
$ lhd compile bar.prp --emit-dir lnast-dump:dump_dir/
```

The dump is the post-upass form; `--dump parse` prints the LNAST right after
the front-end parse instead (`lhd describe dump` lists the observables). The
`ln:`/`lg:` directories themselves are the binary interchange
forms (`hhds::Forest::save` / `hhds::GraphLibrary::save`).

### Memory inventory

`lhd tool memory` lists every memory instance of a design with its shape, its
ports and the source of each access. It takes an `lg:` directory or the sources
themselves. Two banks written by halves, with a probe that reads any row:

```pyrope
mod bank(clock:Clock, row:U8, probe:U8, half:U2, d:U88) -> (q:U88@[1], seen:U88@[0]) {
  reg rows:[256]U88 = nil
  reg out:U88 = nil
  q = out
  out = rows[row]
  seen = rows[probe]
  if half#[0] == 1 {
    rows[row]#[0..=43] = d#[0..=43]
  }
  if half#[1] == 1 {
    rows[row]#[44..=87] = d#[44..=87]
  }
}

pub mod cache(clock:Clock, row:U8, probe:U8, half:U4, d:U88) -> (q:U176@[1], seen:U176@[0]) {
  for i in 0..<2 {
    const one = bank(clock=clock, row=row, probe=probe, half=half#[i*2..+2], d=d)
    q#[i*88..+88] = one.q
    seen#[i*88..+88] = one.seen
  }
}
```

```sh
$ lhd tool memory cache.prp --top cache.cache
memory                     realization   depth  width   bits  lanes  r  w  addrs  src
cache.cache.one__li0.rows  inferred-ram    256     88  22528      2  2  1      2  cache.prp:2:7
    2 banks of cache.cache.one.rows, clock cache.cache.clock posedge
    w0  addr a0 cache.cache.row  lanes 0-1  src cache.prp:8:5 cache.prp:11:5
    r0  addr a0 cache.cache.row  latency 0 + data register  ordering old  rw-capable  src cache.prp:5:3
    r1  addr a1 cache.cache.probe  latency 0  ordering old  src cache.prp:6:3
    a0: w0  one masked port for 2 accesses
cache.cache.one__li1.rows  inferred-ram    256     88  22528      2  2  1      2  cache.prp:2:7
    2 banks of cache.cache.one.rows, clock cache.cache.clock posedge
    w0  addr a0 cache.cache.row  lanes 0-1  src cache.prp:8:5 cache.prp:11:5
    r0  addr a0 cache.cache.row  latency 0 + data register  ordering old  rw-capable  src cache.prp:5:3
    r1  addr a1 cache.cache.probe  latency 0  ordering old  src cache.prp:6:3
    a0: w0  one masked port for 2 accesses
2 memories
```

Both writes became `w0`, one port with a write enable per half of the row. The
`rows[probe]` on line 6 is the only access that needs a second address (`a1`).
Ports with the same `aN` read the same net, also across instances. `rw-capable`
marks a read at the address of a write.

`--diag-fmt json` prints one object per memory, with `null` for what the design
does not establish. Some of the fields:

```json
{"t": "memory", "schema_version": 1, "path": "cache.cache.one__li0.rows", "realization": "inferred-ram", "depth": 256, "width": 88, "reads": 2, "writes": 1, "addresses": 2, "replica_group": null, "write_groups": [{"address": 0, "ports": [0], "lanes": [0, 1], "disjoint_lanes": null, "accesses": 2, "one_masked_port": true}]}
```

The filters are those of `lhd tool cat`, over the record fields:

```sh
$ lhd tool memory cache.prp --top cache.cache 'reads>1' depth=256 --max 1
```

On a mapped netlist the arrays that became flops are listed as `registers`, and
`--set synth.liberty=cells.lib` identifies the memory macros. See the
[field reference](https://github.com/masc-ucsc/livehd/blob/master/lhd/README.md#memory-inventory).

### Register inventory and state comparison

`lhd tool register` lists the flops and latches in the same way. The examples
use this FIFO:

```verilog
module store(input clk, we, input [3:0] wa, ra, input [31:0] d, output [31:0] q);
  reg [31:0] mem [0:15];
  assign q = mem[ra];
  always @(posedge clk) if (we) mem[wa] <= d;
endmodule

module fifo(input clk, rst, push, pop, input [31:0] d, output [31:0] q);
  reg [3:0] wptr, rptr;
  store data(clk, push, wptr, rptr, d, q);
  always @(posedge clk)
    if (rst) begin
      wptr <= 0;
      rptr <= 0;
    end else begin
      if (push) wptr <= wptr + 1;
      if (pop) rptr <= rptr + 1;
    end
endmodule
```

```sh
$ lhd tool register fifo.v --top fifo
register   kind  width  cells  clock     edge     gate  reset          initial  enable  src
fifo.rptr  flop      4      1  fifo.clk  posedge  -     sync fifo.rst  0        yes     fifo.v:8:19
fifo.wptr  flop      4      1  fifo.clk  posedge  -     sync fifo.rst  0        yes     fifo.v:8:13
2 registers
```

`lhd tool diff A B` with `--memory`, `--register` or both compares the state of
two designs, for example a design and its translation, or a design and its
netlist (add `--lib lg:models` for the cells). This translation renames two
elements, starts one pointer at 1 and adds a read:

```pyrope
mod store(clock:Clock, we:Bool, wa:U4, ra:U4, d:U32) -> (q:U32@[0], first:U32@[0]) {
  reg rows:[16]U32 = nil
  q = rows[ra]
  first = rows[0]
  if we { rows[wa] = d }
}

pub mod fifo(clock:Clock, reset:Reset, push:Bool, pop:Bool, d:U32) -> (q:U32@[], first:U32@[]) {
  reg head:U4 = 0
  reg rptr:U4 = 1
  const data = store(clock=clock, we=push, wa=head, ra=rptr, d=d)
  q = data.q
  first = data.first
  if push { wrap head = head + 1 }
  if pop { wrap rptr = rptr + 1 }
}
```

```sh
$ lhd tool diff fifo.v fifo.prp --memory --register --ref-top fifo --impl-top fifo.fifo
candidate fifo.data.mem -> fifo.fifo.data.rows  (the same shape)
    reads 1 -> 2
    extra port in b r1 addr 0 src fifo.prp:4:3
    reason: no counterpart
memories: 1 in a (fifo), 1 in b (fifo.fifo): 0 paired by name, 0 by structure; 1 candidate pair(s); 0 only in a, 0 only in b; 1 with different fields
fifo.rptr -> fifo.fifo.rptr  (paired by name)
    initial 0 -> 1
candidate fifo.wptr -> fifo.fifo.head  (the same shape)
    reason: no counterpart
registers: 2 in a (fifo), 2 in b (fifo.fifo): 1 paired by name, 0 by structure; 1 candidate pair(s); 0 only in a, 0 only in b; 1 with different fields
```

`lhd pass semdiff` decides the pairs, by name first and then by structure. A
`candidate` is a guess for what it left unpaired, and `reason` tells why.
State that agrees is only counted, so two equal designs print `identical`.

When `lhd pass semdiff` or `lhd lec` cannot pair all the registers or memories
of the two sides, it prints the `lhd tool diff` command that explains them. See
the [field reference](https://github.com/masc-ucsc/livehd/blob/master/lhd/README.md#state-comparison).

## Results, exit codes, and error classes

A step's success is *only* the process exit code: `0` = pass, non-zero = fail.
The structured result (one JSON object, to `--result-json PATH` or stdout)
carries the detail: command, status, `run_id`, inputs, outputs, the expanded
pass steps (`recipe`: the passes+flags that actually ran, so an artifact is
self-describing), `phases`, and on failure an `error` block:

| error.class | Meaning |
|---------------|------------------------------------------------|
| `usage` | invalid CLI usage or unsupported argument |
| `syntax` | input file has syntax errors |
| `internal` | LiveHD bug or unhandled case |
| `equiv_fail` | equivalence check failed |
| `signal` | process killed by signal (segfault, abort) |
| `timeout` | step exceeded time limit |
| `missing_file`| required file or path does not exist |
| `config` | missing or invalid configuration |
| `dependency` | required external tool or prior artifact absent |
| `unsupported` | requested feature is known but not implemented |

`syntax` is the class (and exit code 6) of every source-level design error,
not only a parse error: a name, type, bitwidth or timing mistake too. When a
diagnostic caused the failure, the `error` block also carries its
`category` (`syntax`, `name`, `type`, `bitwidth`, `time`, ...), and the pretty
summary line prints that category (`error[bitwidth]: ...`).

`phases` is the per-phase wall clock: an array of `{"name", "ms"}` in completion
order, keyed by the *bare* step name (`inou.prp`, `pass.cprop`, `pass.lec`) plus
a few phases that are real work without a recipe line of their own
(`lhd.run_id` for the input content hash, `inou.prp.imports` for transitive
import parsing, `lnast.tolg`, `lg.save`, `lec.load`, `sim.hostbuild`,
`sim.run`). A name repeats when a step runs more
than once, so a consumer sums the array; the leftover against wall time is
process startup and output-dir cleanup. It is never part of `run_id`. Add
`--diag-fmt pretty --verbose` to see the same breakdown as text.

`lhd` emits nothing on stdout except the selected protocol — no banners, no
echoed commands, no raw pass logs. Per-step raw logs land under
`--workdir/logs/`.

### Diagnostics

Errors and warnings are also emitted as a finer JSONL stream — **one line per
diagnostic** — alongside the step result. Point it at a file with
`--emit diagnostics:PATH`. The stderr rendering follows `--diag-fmt`:
clang-style text in `pretty` mode (the default on a terminal), the same JSONL
records in `jsonl` mode (the default when stdout is piped/captured). The
machine stream is the source of truth; the human text is a rendering of it.
Diagnostics are designed to be triaged by a coding agent as much as read by a
human, which drives the schema below.

Each record is one JSON object:

| field | meaning |
|---|---|
| `severity` | `error` (compilation cannot proceed), `warning` (proceeds, likely issue), or `note` (a secondary location) |
| `code` | stable, greppable id (kebab-case, e.g. `range-fit`) — survives message rewording, so tooling branches on it instead of the prose |
| `category` | what kind of fix is needed (below) |
| `pass` | originating stage (e.g. `inou.prp`, `upass.attributes`) |
| `message` | one human-readable line, without the location |
| `span` | source location, or `null` when unknown |
| `hint` | one actionable suggestion (optional) |

`category` says *who is wrong*:

| category | meaning |
|---|---|
| `syntax` / `name` / `type` / `bitwidth` | the source — fix the Pyrope/Verilog |
| `unsupported` | valid input LiveHD cannot lower yet — rewrite around it, do not "fix" the source |
| `internal` | a LiveHD bug — reduce to a repro, do not change the source |

A run collects every diagnostic (not just the first), so all problems surface in
one compile; duplicates of the same diagnostic within a step are reported once.
The step result's `error` block summarizes the fatal diagnostic and points back
at the diagnostics file with per-severity counts. The renderer prints a
clang/rust-style block with a caret line when a span is available and degrades to
a single line — never a fabricated location — when it is not.

## Pyrope language server

`lhd pyrope lsp` serves the Pyrope LSP (JSON-RPC over stdio) for `.prp` files:
real-time compile diagnostics (syntax, name, type, bit-width) in any editor.
The `scripts/prplsp` wrapper picks the right `lhd` binary (in-checkout build
when inside a livehd checkout, `$PATH` otherwise) — point your editor at that.

## Bazel integration

A thin Starlark ruleset ships in the LiveHD repo (`//tools:lhd.bzl`) so a
BUILD file can run LiveHD as a hermetic action:

```python
load("//tools:lhd.bzl", "lhd_verilog")

lhd_verilog(
    name = "foo_net",
    top  = "foo",
    srcs = ["foo.v", "bar.v"],
    out  = "foo.gen.v",   # also writes foo.gen.v.result.json
)
```

## Low level directed build

To compile an individual pass:

```sh
$ bazel build -c dbg //pass/cprop:pass_cprop
$ bazel build -c dbg //inou/yosys:all
```
