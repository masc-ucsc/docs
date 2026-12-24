# Fluid Blocks

!!! NOTE "Implementation status"
    LiveHD lowers `fluid` lambdas with a combinational handshake: the
    inferred valid/retry, `try`/`else`, the `x.[retry] = ...` and
    `o.[valid] = ...` overrides, calls from `mod` and `fluid`, generic
    fluid lambdas, raw fluid blocks (`fluidcheck=false`), fluid storage
    (`fluid stage[N]` in a `fluid` body, a `mod` or a raw fluid block, a
    tuple payload included) and a `pipe` inside a fluid path
    (`stage[N] r = p(…)`) (task `3f-fluid`, subtasks E, F, FM, G, L and M),
    and the randomized harness and fluid-flop jitter of `lhd sim`
    ([Testing fluid code](#testing-fluid-code), subtask I).
    Still TBD, and marked so below: fluid attributes and some protocol
    checks. See [Implementation status](15-tbd.md). The rules on this page were settled on
    2026-11-27 and replace the earlier draft, in which retry was always written
    by hand.

## Motivation

`comb`, `pipe`, and `mod` describe static dataflow and static cycle
relationships. A `pipe` result is available at a known latency, and `@[N]`
checks that a value is aligned to a known cycle.

A **fluid** block is different. It describes a stream of transactions
(*tokens*) where each input and output has a valid/retry handshake. The
latency of a transaction may stretch because an internal unit is busy or
because a downstream consumer applies backpressure. A fluid block is
*latency-insensitive*: its results do not depend on how many cycles any
stage takes, only on the order of the tokens it sees.

A typical example is a floating-point unit in a CPU. The CPU presents an
operation when it can issue one. The FPU may retry the request when a long
operation such as square root is already running. Later, when a result is
ready, the CPU or scoreboard may retry the response if writeback is blocked.

This is not a `pipe@[1..]` case. `@[N]` is a static cycle-alignment type
check; fluid availability is dynamic and protocol-driven.

## Tokens: valid and retry

Every lambda kind handles tokens; the kinds differ in what they promise
about latency and backpressure:

| Kind | Latency promise | Output may be retried | Storage |
|------|-----------------|-----------------------|---------|
| `comb` | 0 | same stage as the caller | none |
| `pipe[N]` | exactly `N` | never | one register and a valid bit per stage (plus explicit `reg`) |
| `fluid` | none (latency-insensitive) | yes | explicit (`fluid stage`, `stage`, `reg`) |
| `mod` | per output, `@[N]` | raw wires | explicit (`stage`, `fluid stage`, `reg`) |

Two independent bits describe a token on a port `x`:

* `x.[valid]` goes from producer to consumer: the payload is meaningful
  this cycle. It is the same inferred bit every Pyrope value has (see
  [Optional](04-variables.md#optional)); the `if` around an assignment or a
  call sets it.
* `x.[retry]` goes from consumer to producer: backpressure (`!ready` — the
  consumer cannot accept a token this cycle; if `x.[valid]` holds, keep the
  payload stable and present it again). `.[valid]` and `.[retry]` are
  independent signals — any combination of the two is legal, so `x.[retry]`
  may be `true` even when `x.[valid]` is `false`. A stall is retry; it is
  never expressed by making a condition false.
* `x.[fire]` is shorthand for `x.[valid] and !x.[retry]`.

Valid/retry is wire-compatible with valid/ready (`retry` is `!ready`). Retry
is preferred over a "stop" that chains combinationally through the stages:
the fluid register registers it (see [Storage](#storage-is-explicit)).

## Fluid Lambdas (`fluid`)

A `fluid` lambda is a block whose inputs and outputs are transactional by
default:

```pyrope
type FpuReq = (
  const state: U10 = nil,
  const round: U2  = nil,
  const op:    U7  = nil,
  const src1:  U64 = nil,
  const src2:  U64 = nil,
)

type FpuResp = (
  const state:  U10 = nil,
  const result: U64 = nil,
  const icc:    U3  = nil,
)

fluid fpu(req:FpuReq) -> (resp:FpuResp) {
  // req and resp have payload fields plus .[valid], .[retry], and .[fire]
  resp = (state=req.state, result=req.src1 + req.src2, icc=0)
}
```

The payload is still the declared type. For tuple payloads, fields are
accessed normally (`req.op`). The handshake belongs to the whole
transaction, not to each field.

## The fluid rules

Inside a `fluid` body the handshake is **inferred** from where fluid values
are read and written. The unit is the *stage*: the logic between stage
registers (a body with no `stage` is one stage). Four rules, from the Liam
model[^liam], describe a stage:

* **Atomicity.** A stage evaluates top to bottom. If it completes without
  aborting, everything it touched updates together: every fluid output it
  wrote becomes valid, every register it wrote updates, and every fluid
  input it read is consumed.
* **Abortion.** A stage aborts when it reads a fluid input that is not
  valid, or writes a fluid output that is being retried.
* **Consumption.** A valid input that the stage does not consume is retried,
  so its producer holds it until it is consumed.
* **Isolation.** An aborted stage consumes no input, produces no valid
  output, and changes no register or memory.

The compiler turns the rules into the handshake logic, evaluated in parallel
with the data path:

```text
abort       = (some input read and not valid) or (some output written and retried)
out.[valid] = written and not abort   (out's own retry does not count as an abort)
in.[retry]  = abort or not read       (in's own missing valid does not count as an abort)
reg write   = written and not abort
```

"Does not count" holds everywhere in the stage: an output's valid is computed
with its own retry taken as false, also inside the abort of a `try` whose
`else` arm the stage would run instead (see [`try` blocks](#try-blocks)).

A tuple output is one token. It is written when the whole tuple is assigned,
or when every field the stage writes by a field path (`r.p = ...`) is
written: a field written only on some paths leaves the token unwritten on the
others, so it never leaves with an undefined field. Its handshake belongs to
the whole port: `r.p.[valid] = c` or `a.p.[retry] = c` on a field of a fluid
port is an error (`fluid-handshake-field`), in a raw fluid block too.

The two handshake wires of a port never depend on each other inside the block:

* An output's valid never depends on its own retry: a retried output stays
  presented and simply does not move (it fires when `valid and !retry`, which
  is the same with or without that term).
* An input's retry never depends on its own valid: it says whether the stage
  could take a token on that input now, and with no token present it changes
  nothing. What the compiler leaves out is the abort the missing valid
  would cause.
* Reading a handshake attribute is an observation: `x.[valid]`,
  `x.[retry]` and `x.[fire]` never read the payload, so a statement that
  only tests one consumes nothing, and the inferred handshake never depends
  on such a test of the port's own other wire. A body that tests
  `i.[valid]` itself (an optional input, `if a.[valid] { r = a } else {
  r = 0 }`) has its retry evaluated as if `a` were valid (`a_retry =
  r_retry` there), and a body that tests `o.[retry]` (`if o.[retry] { }
  else { o = a }`) has its output valid evaluated as if `o` were not
  retried (`o_valid = a_valid`). A priority merge (`if a.[valid] { o = a }
  elif b.[valid] { o = b }`) gives `a_retry = o_retry` and `b_retry =
  a_valid or o_retry`.
* The same holds at a call boundary: a fluid call result is a token the body
  consumes, so the retry the body answers into the call is evaluated with the
  result's own valid as 1 (`fluid m = finc(a); if m.[valid] { o = m } elif
  b.[valid] { o = b }` gives `a_retry = o_retry`, as when `a` is tested
  directly). The observation is structural, on the combinational logic of
  the body itself: a test that passes through a call (a `comb` helper fed
  `a.[valid]`, whose result picks the token) is opaque to it, so there the
  retry keeps the valid term (correct, only more conservative while no token
  is present). Test the attribute directly to get the plain form.
* An explicit `i.[retry] = c` is the author's and is set independently of
  any valid; the common pass-through copies an output's back pressure to the
  inputs, `a.[retry] = o.[retry]`. (Inside it too, `a.[valid]` reads as
  true: an input's retry never depends on its own valid.)

This keeps the boundary free of combinational loops: a producer's valid never
waits on the retry its consumer derives from that valid, and a block that only
passes tokens through adds no path from valid to retry. Two outputs of one
stage still see each other's retry, so a token never leaves through one while
the stage aborts, and the inputs of a join still see each other's valid. Two
outputs written only in different arms of one `if`/`elif`/`else` or
`match` (a switch) never are both written, so neither valid depends on the
other's retry (likewise an input's retry on the terms of a write in another
arm than its read): a switch whose outputs meet again in a merge closes no
loop.

The simplest block passes the handshake straight through, and a block that
reads two inputs is a join: it fires only when both are present.

```pyrope
fluid finc(a:U8) -> (r:U9) {
  r = a + 1          // r.[valid] = a.[valid];  a.[retry] = r.[retry]
}

fluid fadd(a:U8, b:U8) -> (s:U9) {
  s = a + b          // waits for both; an input that arrived early is held
}
```

A join of two tokens that are never present together never fires. The
compiler warns (`fluid-join-exclusive`) when a stage reads two outputs of one
fluid call directly (not under an `if` that tests that output's own
`.[valid]`) and the callee writes them in different arms; read such outputs
in a merge (`if a.[valid] { … } elif b.[valid] { … }`). A token that goes
through a fluid stage or another fluid unit first may be held there and meet a
later token of the other output, so that join can fire and is not warned.

Control flow decides which inputs are read, so the same rules give a switch.
Only the selected input is consumed; the other one is held:

```pyrope
fluid switch(s:Bool, a:U32, b:U32) -> (o:U32) {
  if s {
    o = a            // consumes s and a; b is not read, so it is held
  } else {
    o = b            // consumes s and b
  }
}
```

What counts as a read is decided where the statement runs:

* A statement reads every fluid input its expressions name. An `if`/`elif`
  chain reads each condition only where the earlier conditions are false, and
  its arms run under their conditions. An `if` or `match` used as an
  *expression* (`x = if c { a } else { b }`) reads the inputs of all its
  arms; write an `if` statement to consume selectively.
* An attribute read (`a.[valid]`, `a.[bits]`) never reads the payload.
* A fluid input cannot be assigned (`fluid-input-write`); copy it into a
  `mut` first.
* A fluid call result the stage never reads is not consumed: its retry is
  held, so the token handed to the callee stays where it is.

A designer reasons about a stage in sequential terms ("it gets to this line
and waits"), while the generated logic is parallel. The rules also remove a
class of bugs of hand-written handshakes: invalid data taken as valid, and a
retried token overwritten.

!!! NOTE
    The wait applies only inside `fluid` bodies. In `comb`, `pipe` and
    `mod` code, reading an invalid value is an error, never a wait (see
    [Reading an invalid value](04-variables.md#reading-an-invalid-value)).
    A `mod` that binds fluid values handles the raw handshake itself: it
    tests `.[valid]` or `.[fire]` and drives `.[retry]`
    (see [Calling fluid blocks](#calling-fluid-blocks)).

### Checking without waiting

Reading the handshake attributes never aborts (the other half of each
handshake, an input's `.[retry]`, an output's `.[valid]` and `.[fire]` of
either, is what the stage itself computes, so the stage cannot read it:
`fluid-handshake-self`):

* `x.[valid]` tells whether a token is present on an input.
* `x.[retry]` tells whether an output is being pushed back.

Because a fluid block may look at these bits and decide, the order in which
tokens leave a block can depend on timing. This is deliberate: it is what
lets an opportunistic merge or an out-of-order unit keep full throughput. A
design must not assume an ordering it does not enforce.

A merge with fixed priority reads only the input it selects, so the others
are held:

```pyrope
fluid result_queue(add:AddResp, mul:MulResp, sqrt:SqrtResp, div:DivResp)
  -> (resp:FpuResp) {

  // priority: add > mul > sqrt > div
  if add.[valid]    { resp = add_to_resp(add) }
  elif mul.[valid]  { resp = mul_to_resp(mul) }
  elif sqrt.[valid] { resp = sqrt_to_resp(sqrt) }
  elif div.[valid]  { resp = div_to_resp(div) }
  // if resp is retried the stage aborts, and the selected input is held too
}
```

### Holding a transaction

The producer's half of a handshake cannot be written (`x.[valid]` of an
input, `x.[retry]` of an output: `fluid-handshake-write`). The other half
can be overridden, and the override holds only where it runs (the other paths
keep the inferred value).

The inferred handshake can be overridden, as valid can: an explicit
`x.[retry] = cond` on an input, or `x.[valid] = cond` on an output, replaces
the inferred value. It is allowed and never required. The override still obeys
isolation: an aborted stage presents no valid output and consumes no input,
whatever the override says (`o.[valid] = a != 0` waits for `a` like any read
of `a`, and `x.[retry] = false` takes `x` only when the stage completes). An
output's valid is not overridden inside the `else` arm of a `try`
(`fluid-valid-override-else`): that arm runs when the try aborts, possibly
because the output is retried.

The override is how a stage looks at a token without consuming it. A decode
stage that must wait for a hazard to clear:

```pyrope
fluid decode(tok:FetchTok) -> (out:DecodeTok) {
  if raw_hazard(tok.inst) {
    tok.[retry] = true       // looked at, not consumed: tok stays for the next cycle
  } else {
    out = decode_inst(tok)
  }
}
```

A retried transaction costs no local storage: the producer keeps the payload
stable while `valid and retry` holds. To use a transaction's data beyond the
cycle where it is consumed, capture what is needed into a `reg`.

### `try` blocks

An abort covers the whole stage unless a `try` block catches it. The
statements of a `try` are atomic among themselves; if they abort, only they
are undone, and the optional `else` runs instead.

```pyrope
fluid one2two(inp:U64) -> (o1:U64, o2:U64) {
  try {
    o1 = inp                 // first choice
  } else {
    o2 = inp                 // taken when inp is valid but o1 is retried
  }
}

fluid regfile(r1addr:U5, r2addr:U5, waddr:U5, wdata:U64) -> (r1:U64, r2:U64) {
  reg data:[32]U64 = nil
  try { r1 = data[r1addr] }             // each port works on its own
  try { r2 = data[r2addr] }
  try { data[waddr] = wdata }
}
```

When a `try` aborts, the `mut` variables and registers it wrote get back
the values they had before it (a `wire` has no state and is not restored).
Since a register reads its current (flop) value, a register or a fluid output
written inside a `try` may not also be written before it in the same stage
(`fluid-try-rewrite`, `fluid-try-output`), and a register is declared outside
any `try` (`fluid-try-reg`). A memory or array written inside a `try` is not
read after it in the same stage (`fluid-try-mem-read`): the write lands only
when the try completes, while a later read follows program order. Outside a
`fluid` lambda nothing aborts, so a `try` there is an error
(`try-outside-fluid`).

Without the three `try` blocks the register file would be one atomic stage:
no read could happen unless a write was requested in the same cycle. Putting
both reads in one `try` would instead guarantee that the two values are
produced in the same cycle. `try` adds no capability over testing `.[valid]`
and `.[retry]` by hand; it removes the need to work out what must be tested.

## State in a fluid block

Registers and memories never cause an abort, but their writes obey
isolation: a write inside an aborted stage does not happen. State therefore
stays in step with the tokens. A read of a memory after a write in the same
stage still sees that write (program order, see
[Memories](08-memories.md)): the read matters only when the stage completes,
so the forwarded value never waits on the stage's own handshake.

An in-flight operation is held in an *empty register*: a register declared
with `= nil` starts invalid, a valid write fills it, and writing `nil`
empties it (see [Registers and valid](04-variables.md#registers-and-valid)).
Its `.[valid]` is the "busy" bit, so no separate flag is needed:

```pyrope
fluid div(req:DivReq) -> (resp:DivResp) {
  reg op:DivState = nil            // empty after reset or clear

  if op.[valid] {
    if op.done {
      resp = result(op)            // aborts, so op is kept, while resp is retried
      op   = nil
    } else {
      op = advance(op)
    }
  } else {
    op = start(req)                // consumes req; while busy, req is not read and is held
  }
}
```

A fluid block has work in a cycle only if an input token is valid or one of
its registers holds a valid token. Clock gates and simulation skipping are
derived from that fact. In `lhd sim` the skipping is a speed option,
`--set sim.tune.region=off|on|auto` (default `auto`): the logic only a
token-guarded register needs becomes token-region kernels that the simulator
calls only while the token valid holds, with no check of the data they read.
The simulated values are the same with every setting.

## Calling fluid blocks

A `fluid` call is bound with a `fluid` declaration. Inside a `fluid` body the
caller is a stage like any other: reading the result waits for it.

```pyrope
fluid fmadd(a:FpIn, b:FpIn, c:FpIn) -> (r:FpOut) {
  fluid (p=r) = fmul(a, b)         // p is the token on fmul's output r
  fluid (s=r) = fadd_fp(p, c)      // a join of p and c
  r = s
}
```

`fluid p = f(…)` assigns the call's value to `p`, as `const p = f(…)` does,
and makes sure `p` is the output of a fluid flop: when `f` is a `fluid`
lambda nothing is added, and when `f` is a `comb` it becomes a fluid comb
with one fluid-flop stage, exactly `fluid stage[1] p = f(…)`. A one-output call whose output is a tuple binds that tuple, for every callee
kind ([Binding return values](06-functions.md#binding-return-values)): `p.v`
reads its field and `p` is handed whole to another call (the instance spelling
`p.r.v` is an error, `call-value-field`). The conversion applies to a `comb`
defined in the same file or in the unit it is imported from (`const f =
import("lib.f")`, or `lib.f(…)`). (TBD: a `comb` reached through a re-export
is not seen; that binding is an error, `fluid-bind-not-fluid`: write
`fluid stage[1] p = f(…)`.)

A `mod` is not a stage and never waits. It creates the request with an
ordinary conditional assignment, whose path condition is the token's valid,
and handles the response handshake itself:

```pyrope
mod cpu(issue_fpu:Bool, rd_state:U10, round:U2, op:U7, rs1:U64, rs2:U64,
        other_stall:Bool, writeback_blocked:Bool) -> (stall:Bool@[0]) {
  reg regfile:[1024]U64 = nil
  fluid mut fpu_req:FpuReq = nil

  if issue_fpu {
    fpu_req = (state=rd_state, round=round, op=op, src1=rs1, src2=rs2)
  }                                  // fpu_req.[valid] is issue_fpu

  fluid (fpu_resp=resp) = fpu(fpu_req)

  // The CPU must account for request retry when issuing or the operation could be lost
  // (fpu_req.[retry] is independent of valid, so it may be true while idle).
  stall = (issue_fpu and fpu_req.[retry]) or other_stall

  fpu_resp.[retry] = writeback_blocked

  if fpu_resp.[fire] {
    regfile[fpu_resp.state] = fpu_resp.result
  }
}
```

The following is rejected (`fluid-call-unbound`), as is a fluid call used
inline (`o = fpu(fpu_req)`): its handshake would be dropped.

```pyrope
const fpu_resp = fpu(fpu_req)  // ERROR: fluid call result must be fluid
```

Each output of a fluid lambda is its own token. A callee with several
outputs is bound one name per output (`fluid (o1, o2) = one2two(x)`, or
`fluid (a=o1, b=o2) = ...` to rename); inside a `fluid` body that is the only
form, and in a `mod` a single name also works, with the handshake per output
(`t.o1.[retry] = c`, `t.o2.[fire]`; `t.[retry]` is `fluid-multi-output`). A
renamed output is the token itself, also when it is a tuple: in a `mod`,
`fluid (r=resp) = f(x)` binds `r` to `resp`, so `r.[retry] = busy`,
`r.[valid]`, `r.[fire]` and `r.data` follow it. A
response that is never read still has its `.[retry]` honoured.

A fluid call is unconditional: the instance always exists and the handshake
says when a token moves (`fluid-call-conditional`); put the `if` around the
request's assignment instead. Inside a `fluid` body each data argument is a
fluid input of the caller or the result of another fluid call, and its token
is handed over whole: the stage does not read it and nothing else may
consume it (`fluid-token-shared`, also for a `fluid mut` of a `mod` handed to
two calls). A data argument passed by name (`f(a=x)`) follows the same rules
as a positional one; only `Clock`, `Reset` and `Clear` ports take side
signals, and a side-signal argument (`clear=k`, `clock=c`) carries no token:
its source never gains a valid (a `reg k = nil` feeding a `clear=` stays a
raw register). A value the stage computes reaches a
fluid call through a `fluid stage`: `fluid stage[1] t = a + 1` stores it,
and `fluid r = f(t)` hands the stored token over whole (`t` is then not read by
any stage). A `fluid mut` inside a `fluid` body is not supported
(`fluid-mut-in-fluid`): a token the stage computes and hands to a call whose
result the same stage reads would close a valid/retry loop through the
callee. In a
`mod`, `fluid mut x:T = nil` is an ordinary `mut` whose valid is the path
condition of its assignments, `x.[retry]` after the call reads the callee's
retry, and a response whose `.[retry]` is never written is always accepted.
The request's valid is that path condition and nothing else: assigning a
value makes it valid, `x = nil` empties it, an explicit `x.[valid] = c`
overrides it in program order (also after an unconditional `x = v`), and a
token assigned whole (another `fluid mut`, a fluid call result, a fluid
input) moves with its own valid and its payload's. An if or match expression
assigned whole is its statement form: `x = if c { v } else { nil }` is
`if c { x = v } else { x = nil }` (valid = c), so a `nil` arm empties the
request. A plain value that happens to be `nil` (`x = p` with an empty
`p`) is a value: the request is valid and its payload invalid. The valid
of the payload is not part of it. An invalid part of the payload is a
don't-care for the hardware, and the payload commits where the call takes the
request: while the request is valid, an invalid payload is the
[invalid-read](04-variables.md#reading-an-invalid-value) error (a compile
error when provable, otherwise a simulation error). So a payload read from a
raw pipeline register still starts the callee:

```pyrope
reg ex:(x:U8, y:Bool) = nil   // written per field: its shared valid never rises
ex.x = d
ex.y = have
fluid mut a:U8 = nil
if ex.y { a = ex.x }          // valid = ex.y; the payload is only checked
fluid s = slowinc(a)
```

`fluid` calls are allowed only inside `mod` and `fluid` lambdas, and a `fluid`
lambda may not instantiate `mod`:

* `comb` may only instantiate `comb` (a fluid call is `fluid-call-from-comb`).
* `pipe` may instantiate `comb` and `pipe` (via `stage[N]`; a fluid call is
  `fluid-call-from-pipe`).
* `fluid` may instantiate `comb`, `pipe` (via `stage[N]`, see
  [`pipe` inside a fluid path](#pipe-inside-a-fluid-path)), and `fluid` — not
  `mod`, unless it is a [raw fluid block](#raw-fluid-blocks)
  (`::[fluidcheck=false]`).
* `mod` may instantiate `comb`, `pipe`, `fluid`, and `mod`.

The `fluid`-inside-`fluid` rule is needed for hierarchy. A large unit such as
an FPU can contain internal stages, arbiters, result queues, and other
fluid sub-blocks while exposing one fluid request/response interface.

### Raw fluid blocks

A `fluid` body may not instantiate a `mod`. A `mod` promises cycles, not
tokens, and inside an inferred stage nothing says whether it should run or
freeze when the stage aborts. The escape hatch is a lambda attribute, in the
family of [`timecheck`](04b-attributes.md#timecheck-timing-check-escape-hatch)
and [`validcheck`](04b-attributes.md#validcheck-invalid-read-opt-out):

```pyrope
fluid div_ip::[fluidcheck=false](req:DivReq) -> (resp:DivResp) {
  // any mod, also one read from Verilog; it runs every cycle
  const m = ext_div(start=req.[valid], a=req.a, b=req.b, pop=!resp.[retry])

  req.[retry]  = !m.ready          // the body drives the handshake itself
  resp         = (q=m.q, tag=m.tag)
  resp.[valid] = m.done
}
```

`::[fluidcheck=false]` keeps the fluid **interface** and turns the fluid
rules off for the **body**:

* **Outside, it is an ordinary fluid block.** Each port is a payload with
  valid and retry, a call is bound with `fluid`, and the stages of its
  callers wait on it like on any other.
* **Inside, nothing is inferred and nothing waits.** The body follows the
  `mod` rules for fluid values: it tests `.[valid]`, `.[retry]` and
  `.[fire]`, and it drives the `.[retry]` of its inputs and the `.[valid]` of
  its outputs itself. There is no stage to abort, so a `try` block is an
  error there.
* **It may instantiate whatever a `mod` may**: a `mod`, a unit read from
  Verilog, a `pipe`. An instance runs every cycle unless the body calls it
  under a condition.
* **The author owes the protocol**: no token lost or duplicated, a payload
  stable while valid and retry both hold, and a retry that does not depend
  combinationally on the fire of the same port. The block can be tested from
  outside like any fluid block (see [Testing fluid code](#testing-fluid-code)).
* **The handshake it drives is an ordinary value of the body.** A write
  under an `if` keeps its path condition and the last write wins, as for a
  `mut`; a read of the half the body drives (`req.[retry]`,
  `resp.[valid]`, and `.[fire]` of either port) sees what the body wrote
  so far. An input whose `.[retry]` is never written is held (retry stays
  1), and an output whose `.[valid]` is never written is never valid. The
  other half of each port belongs to the peer: writing `req.[valid]` or
  `resp.[retry]` is an error (`fluid-handshake-write`).
* **A half the body never writes reads the live handshake**, as in a `mod`.
  An input handed whole to a fluid call (`fluid s = f(req)`) has the
  callee's retry, so `req.[retry]` and `req.[fire]` read it (after the
  call: a read before it is `fluid-retry-read-order`); any other input
  reads as held. An output whose valid is never written reads `false`.
* **The ports stay fluid**: a fluid input cannot be assigned
  (`fluid-input-write`), and a `fluid mut` of the body is a fluid name a
  fluid call may take, with the path condition of its assignment as its
  valid (the `mod` rule).
* **The invalid-read check still applies**, as in a `mod`; add
  `validcheck=false` to turn that off too. A fluid output's payload commits
  only while the `.[valid]` the body drives for it is high.

Use it for the glue around an external or a legacy block. A unit that only
needs state of its own stays an ordinary `fluid` with `reg`s, where the
compiler writes the handshake.

## Storage is explicit

A `fluid` lambda boundary carries only the handshake, combinationally: no
register is added at a port or at a call. Storage appears where the code
asks for it with `fluid stage[N]` (`N >= 1`), valid in both `fluid` and `mod`
blocks:

```pyrope
fluid fbuf(a:U8) -> (r:U8) {
  fluid stage[1] t = a       // one fluid register
  r = t
}
```

On a fluid value, `fluid stage[N]` inserts `N` retry-aware registers. The default is the
*fluid flop*, a two-entry buffer: it keeps one extra token so that retry is
registered and never propagates combinationally from stage to stage. Where
the fluid lambda itself shows that no retry can reach a stage (see the
fluid flop below), it emits a single register and a valid bit, exactly like
a `pipe` stage. A fluid stage without a type keeps its value's width and sign, like a
`stage` (`fluid stage[1] t = a - 200` stores a negative value), but
hands no declared type to a generic fluid call: write `fluid stage[1] t:U8 = …`
there. An untyped fluid stage of a fluid call result (`fluid (r=o) = f(x)`,
then `fluid stage[1] s = r`) takes the declared type of that output when
`f` is a file-scope fluid lambda declared earlier in the same file (and no
nested lambda reuses its name); otherwise a tuple payload needs its type
written (`fluid stage[1] s:T = r`). The result of an imported fluid
(`pkg.f(…)`) always needs it: its output types are not known while the file
lowers (`fluid-stage-tuple`).

A fluid stage splits the body into stages. Writing `t` is an output of the
stage that computes it; reading `t` is an input of a later stage, and the
fluid rules above (abortion, consumption, isolation) hold per stage: each
stage commits, aborts and answers retry on its own, and a register updates
under the commit of the stage that writes it. Which stage a statement
belongs to follows from what it reads:

* `fluid stage[N] t = e` written in stage `s` is read from stage `s + N` on.
* A statement belongs to the latest stage among the fluid stages and the
  values it reads (stage 0 when none). A fluid input or a fluid call result
  is consumed by the stage that reads it, and a call result is read from the
  stage of its arguments on.
* Every write of a variable, an output or a register belongs to the latest
  stage that writes it (so `r = 0` followed by `if t > 3 { r = t }` writes
  `r` in the stage of `t`). Registers and memories are state: any stage
  reads them.
* A value computed in one stage is read by a later stage only through a
  fluid stage (`fluid-stage-cross`): compute it in the later stage, or store
  it in a fluid stage of its own (the later stage then joins the two tokens).
  A token is consumed by one stage (`fluid-stage-split`).
* A variable is not written from a fluid stage that reads it
  (`fluid-stage-cycle`: in `mut x = a; fluid stage[1] t = x; x = t` the
  write of `x` would move the stage after itself); give the later value its
  own name, or keep the state in a `reg`.
* Reading the handshake of a port (`a.[valid]`, `r.[retry]`, `.[fire]`)
  reads no payload, so it ties a statement to no stage: `const run =
  !r.[retry]` belongs to the stage of what else it reads (stage 0 when
  nothing), not to the stage that writes `r`. Such a statement commits with
  that stage, every cycle it commits: `if a.[valid] { wrap cnt += 1 }` alone
  counts the cycles in which a token is presented on `a`, not the tokens a
  later stage takes from `a`. To count tokens, count in the statement that
  reads the token (`if a.[valid] { r = a; wrap cnt += 1 }`).
* A `fluid stage` sits at the top level of the body (`fluid-stage-conditional`),
  declares one name (`fluid-stage-lvalue`) with a value
  (`fluid-stage-value`) and has one literal depth from 1 to 1024
  (`fluid-stage-count`); its name is not assigned again
  (`fluid-input-write`). `t.[valid]` reads whether a token is stored.
* Its register attributes go to its fluid flops: `clock_pin` (the clock of
  all four registers), `reset_pin` (the reset of both valids, and the
  reset that retries the producer), `clear_pin` (`clear_pin=false` keeps
  the unit's clear away) and `async`. Any other attribute, and
  `reset_pin=false` (a valid always resets), is `fluid-stage-attr`.

```pyrope
fluid fpipe(a:U8, b:U8) -> (r:U11) {
  fluid stage[1] x = a + 1      // stage 0: computes the token and stores it
  fluid y = finc(x)             // the stored token handed whole to a fluid call
  fluid stage[2] z = y          // two fluid flops: from stage 1 to stage 3
  r = z + b                     // stage 3: a join of z and b
}
```

The fluid flop is the `fflop` of the fluid repository (`USE_SELF_W2R1`):
the payload register `t_q` and its shadow `t_shadow` (no reset), the valid
`t_valid` and the shadow valid `t_shadow_valid` (reset, and emptied by a
clear); the producer is retried while the shadow is full or reset is high
(a clear never retries it: a token presented in the clear cycle is dropped,
as `fflop.v` drops it).
With `fflop=false` each payload register loads only when it holds a token
next cycle (`t_q` when it is not resending and a token is pending,
`t_shadow` when it captures a token the retry turns back), and a stage that
never retries `t` keeps only `t_q` and `t_valid`; by default (below) the
stage is `fflop.v` exactly.

Every typed fluid stage is one instance of a generated mod that is exactly
`fflop.v` (the default): both payload entries load
every cycle they are free, so an absent token's payload is don't-care and only
it can differ from the earlier lowering, and a shadow entry nothing can fill
stays. `lhd pass fflop` turns each instance into one LGraph `Fflop` cell, the
cell a Verilog `fflop` instance also becomes, so a Pyrope design and its
Verilog twin pair fluid flop to fluid flop in `lhd pass semdiff` and
`lhd lec`. The lambda attribute `fflop=false` (`fluid f::[fflop=false](…)`,
also on a raw fluid block or a `mod`) keeps the register lowering described
above for that body.

Because fluid code is latency-insensitive, a tool may later merge two
stages, split one, or move logic across them without changing the results.
Such transformations start from the stages the source writes; the compiler
never adds a stage on its own.

Hand-written state uses ordinary registers (the `div` example above), and a
deeper buffer is a queue written as a `fluid` lambda.

A fluid stage may hold a tuple: the tuple is one token, its fluid flops copy
it whole, and one valid covers every field (decision Q7). An untyped fluid
stage of an input port, of a typed local (`const v:Pair = …`) or of an
earlier fluid stage takes that type; a tuple literal, or an untyped local
holding one, needs a declared type (`fluid stage[1] t:Pair = (x=a, y=b)`, else
`fluid-stage-tuple`). A tuple whose field widths name a generic of the
enclosing lambda (`(x:Unsigned(bits=W), …)`, a beat typed by a `sourceBits`
generic) and a tuple bound to a type-valued generic (`T=Pair` of a
`mod buf<T>` or a `fluid f<T>(din:T)`) are fluid payloads like any other. A plain `stage[N]` inside a
`fluid` body that does not call a `pipe` is rejected (`fluid-plain-stage`),
since its register would drop a token the next stage retries; a `pipe` is
called through `stage[N]`, see the next section.

### A fluid stage in a `mod`

A `mod` (and a [raw fluid block](#raw-fluid-blocks)) drives the handshake
itself, so a fluid stage there follows the mod rules of a fluid call. It
stores a fluid name whole: a `fluid mut`, a fluid call result, another fluid
stage, or in a raw block a fluid input (anything else is `fluid-stage-arg`):

* **The input side** takes the stored token's valid (for a `fluid mut`, the
  path condition of its assignments), and `x.[retry]` reads the stage's
  retry, which is registered: the shadow entry is full, or reset is high.
* **The output side** is the token `t`: `t.[valid]` says one is held,
  `t.[retry] = c` holds it (a stage whose `.[retry]` is never written is
  always accepted), `t.[fire]` is `t.[valid] and !t.[retry]`, and `t` can be
  handed whole to a fluid call or to another fluid stage, which then drives
  its retry. Reading the payload while no token is held is an
  [invalid read](04-variables.md#reading-an-invalid-value), as for any fluid
  call result: guard a plain output with `t.[valid]`.
* **It always exists**, like a fluid call: it sits at the top level of the
  body (`fluid-stage-conditional`); put the `if` around the assignment of
  the `fluid mut` it stores.
* **Clear and attributes** work as in a `fluid` body: a declared `Clear`
  input of the mod empties both entries, `clear_pin=k` names another clear,
  `clear_pin=false` opts out, and `clock_pin`/`reset_pin`/`async` go to its
  fluid flops.
* **Its payload type** is the stage's declared type, else that of the name it
  stores (a `fluid mut x:T`, an earlier fluid stage, a fluid input); a fluid
  call result with no declared type is specialized from the call. The type may
  name the mod's generics, its local `type` aliases (also as tuple fields) and
  its local `const`s. Storing an untyped `fluid mut` is `fluid-stage-type`. A
  declared type never narrows the stored value: a wider value is a
  `bitwidth-overflow` at the stage, as in a `fluid` body.

```pyrope
mod channel(have:Bool, a:U8, busy:Bool) -> (r:U8@[], rv:Bool@[], ready:Bool@[]) {
  fluid mut x:U8 = nil
  if have { x = a }            // x.[valid] is `have`
  fluid stage[1] t = x         // one fluid flop between producer and consumer
  t.[retry] = busy             // back pressure from the consumer
  ready = not x.[retry]        // registered: never a combinational path from busy
  rv    = t.[valid]
  r     = if t.[valid] { t } else { 0 }
}
```

This is the two-entry buffer of a ready/valid channel (`Queue` with two
entries, BOOM's `ElasticReg`) without a hand-written queue. It lowers to the
same fluid flop as a `fluid` body's stage, in an instance of its own.

## Clear

A flush drops tokens. Pyrope has one mechanism for it, shared by every
lambda kind: `Clear`, an implicit signal bound by type like `Clock` and
`Reset` (see [Implicit clear](04b-attributes.md#implicit-clear)).

```pyrope
fluid resp = div(req, clear=kill)   // everything under div sees the clear
```

A clear acts as a reset on everything under the cleared lambda: fluid
registers and empty registers become empty, and registers and memories with
a reset value return to it. A clear empties both entries of a fluid flop. A
clear is not a retry: a token presented in the clear cycle is taken and
DROPPED, exactly as `fflop.v` drops it (its `dinRetry` is the full shadow
or the reset, never the clear). An inferred `fluid` body under a clear takes,
presents and commits as in any other cycle while its state takes the clear,
so a token stored into a register the clear empties is lost, and one passed
straight through (or handed to a child whose state ignores the clear,
`clear_pin=false`) is delivered once. A producer that must not lose a token
holds it while the clear is high. A register or memory opts out with
`clear_pin=false`. A lambda that declares a `Clear` input can test it in its
body (`if clr { ... }`), like a reset.

A `mod` that drives its own hold and kill does not need a fluid stage: a plain
stage takes them as attributes (`stage[N] t:T:[enable=go, clear_pin=kill] = v`,
see [Holding and killing a stage](06c-pipelining.md#holding-and-killing-a-stage)).
It has `N` registers and no shadow entry, and its hold stops all of them in the
same cycle.

A kill that depends on the token (a branch mask, a request tag) is not a
clear. Write it as code: a stage that reads the token and does not forward
it has dropped it.

```pyrope
fluid squash(tok:Uop) -> (out:Uop) {
  if !tok.wrong_path {
    out = tok                // forwarded
  }                          // else: tok was read, so it is consumed and dropped
}
```

## `pipe` inside a fluid path

A `pipe[N]` keeps its promise everywhere: the result lands exactly `N`
cycles after the call, and it never accepts retry. Its stage registers
cannot hold a token. In fluid code, a `pipe` result that the consuming stage
could leave unread, because the stage may abort in the cycle the result
arrives, would be lost. That is an error: at compile time where the compiler
can prove it, otherwise in simulation.

A fluid body calls a `pipe` through `stage[N]`, with `N` the pipe's
latency (a literal; another count is `fluid-pipe-latency`, a direct call
without `stage[N]` is `fluid-pipe-call`, and a `stage[N]` over a call of
anything else, a `comb` or a cast, is `fluid-plain-stage`, since its value
would not be delayed with its token):

* `stage[N] r = p(args)` sits at the top level of the body
  (`fluid-stage-conditional`) in the stage of what its arguments read. The
  call starts an operation when that stage commits and every operand named
  in the arguments is valid: an operand that is `nil` starts nothing, so an
  operation is started conditionally by assigning its operand conditionally.
  A fluid input passed to it is consumed by that stage.
* `r` is a token of the stage `N` later: the statements that read it run
  there, like those that read a `fluid stage[N]`. A pipe with several
  outputs gives one token, read through its fields (`r.q + r.s`).
  `r.[valid]` reads whether a token arrived. Its `.[retry]` cannot be
  written (`fluid-pipe-retry`): the pipe keeps moving.
* The token is lost when its stage does not take it in the cycle it arrives
  (the stage aborts, or does not read `r`). The compiler reports it
  (`fluid-pipe-drop`) when `r` is never read, or when the stage that reads
  it may wait on a signal the lambda does not control: the valid of a fluid
  input it reads, or the retry of a fluid output it writes. Any other case (a
  fluid call result, a fluid stage, a `try`) is checked in simulation: a lost
  token is an invalid read, reported once per site, which fails the test
  (`validcheck=false` opts out, as for every invalid-read check).

```pyrope
pipe[3] mul(a:U16, b:U16) -> (c:U32) { c = a * b }

fluid bad(a:U16, b:U16) -> (p:U32) {
  stage[3] r = mul(a, b)
  p = r                      // ERROR: when p is retried, the token in r is lost
}
```

The fix is written out, so its cost is visible:

* stall the pipe by binding it a gated `Clock` that stops while the output
  is retried. A gated Clock built in the body (`Clock(clock_pin=c,
  enable=e)`) and bound to the call (`p(…, clock=g)`; a `clock_pin=` on the
  `stage` declaration is `fluid-stage-attr`) stalls the pipe and the valid
  bits that carry its tokens. Those bits run on the ungated Clock `c` and
  move only while `e` is true, so a reset or a clear always empties them,
  stalled or not. The stage that starts an operation waits while `e` is
  false, so a stalled pipe takes no new token; the stage the result arrives
  in may take it while the pipe is stalled (its output holds), and the token
  then leaves the last valid bit, so it is taken once:

  ```pyrope
  fluid gated(clock:Clock, a:U16, b:U16) -> (p:U32) {
    const g = Clock(clock_pin=clock, enable=!p.[retry])
    stage[3] r = mul(a, b, clock=g)   // frozen while p is retried
    p = r
  }
  ```

* start an operation only when its result is sure to be accepted: store the
  result in a `fluid stage` and count the operations in flight against its
  free space. A register written in a stage commits only with that stage, so
  two counters count the starts and the results taken:

  ```pyrope
  fluid credit(a:U16, b:U16) -> (p:U32) {
    reg started:U2 = 0
    reg done:U2    = 0
    mut used:U2    = 0
    wrap used = started - done
    mut x:U16 = nil
    mut y:U16 = nil
    if used != 2 {                 // a fluid stage holds two tokens
      x = a                        // a and b are consumed only when an operation starts
      y = b
      wrap started += 1
    }
    stage[3] r = mul(a=x, b=y)     // starts only for valid operands
    fluid stage[1] q = r           // the stage that takes r only stores it
    {
      p = q
      wrap done += 1               // counts when p is taken
    }
  }
  ```

  The compiler cannot prove this scheme, so the run-time check stays on: a
  wrong count fails the simulation at the statement that reads `r`.

In plain `mod` code this is not an issue: an unread `pipe` result is a wire
nobody looked at.

## Protocol checks

The compiler checks fluid protocol use in addition to ordinary type
compatibility:

* Every data argument to a `fluid` call must be an explicit `fluid` variable
  or port in both `mod` and `fluid` (bind an expression to a `fluid` variable
  first; `Clock`, `Reset`, and `Clear` arguments are exempt), and a `fluid`
  call result must be bound with `fluid` (`fluid-call-arg`,
  `fluid-call-unbound`).
* A token is never lost or duplicated by generated logic: a stage either
  completes or changes nothing.
* In a `mod` or a [raw fluid block](#raw-fluid-blocks), a payload is an
  optional value like any other: it may be computed with freely, and
  committing it needs `.[valid]` (the
  [invalid-read check](04-variables.md#reading-an-invalid-value)). A
  **consuming effect** (updating a `reg` from a transaction, deriving an
  output transaction from it) must be guarded by `.[fire]`.
* In a `mod`, a request-side `.[retry]` must be used to stall, hold, or
  otherwise preserve the request. Ignoring it is a compile error unless
  explicitly waived: an ignored retry silently drops operations. (TBD: not
  checked yet, nor the `.[fire]` guard of a consuming effect.)
* An input's `.[retry]` must not combinationally depend on that same
  input's `.[fire]` (checked as a handshake combinational loop). Inside a
  `fluid` body this holds by construction: the stage cannot read the half of
  a handshake it computes (`fluid-handshake-self`).
* A payload presented under `valid and retry` must be stable across cycles.
  `lhd sim` checks it where a `mod` or a raw fluid block presents a token
  from its own registers (a request to a fluid call, or a raw block's fluid
  output): a token held one cycle and still presented the next must carry
  the same payload, an invalid-read error otherwise (`validcheck=false`
  opts out). Withdrawing a retried token is the ignored-retry rule above.
  The check in simulation covers no payload taken from an input. A [declared
  token](16-formal_contracts.md#declared-tokens) proves it in every case.
* A `pipe` token must not be droppable (previous section).

## Relation to Optional Valid

Fluid validity is not a new mechanism. Pyrope already infers `.[valid]` for
ordinary values as the path condition of their assignment. That one
inferred bit serves three roles:

* **Read safety** — using a value whose valid is false is an error outside
  `fluid`, and a wait inside it.
* **Power** — a flop holding a value with inferred valid `C` does not need
  to be clocked when `!C`. Because invalid data can not be committed, payload
  flops are don't-care on invalid cycles, which licenses automatic clock
  gating — including the compiler-inserted `pipe` stage flops, which
  inherit the valid of the value they transport and gate themselves as
  bubbles travel (see [Pipelining](06c-pipelining.md)).
* **Protocol** — under `fluid`, the same bit becomes the producer half of
  the handshake, with `.[retry]` and `.[fire]` added on top.

## Relation to `pipe`, `stage[N]`, and `@[N]`

`pipe`, `stage[N]`, and `@[N]` remain the right tools for static latency:

```pyrope
stage[3] tmp = mul(a=a, b=b)
stage[1] out@[4] = add(a=tmp@[3], b=c@[3])
```

Fluid is for dynamic availability:

```pyrope
fluid resp = fpu(req)
if resp.[fire] {
  writeback(resp)
}
```

`resp@[N]` is rejected for fluid values. Even if a fluid block has a bounded
internal latency, downstream retry can delay the visible transaction.

If latency bounds are useful for verification or scheduling, express them as
fluid attributes:

```pyrope
fluid[lat=1..=70, ordered=true] fpu(req:FpuReq) -> (resp:FpuResp) {
  resp = (result=req.src1)  // the operation itself
}
```

These attributes constrain protocol behavior, but they do not make the
result cycle-addressable with `@[N]`. `lat` is how many pipeline stages the
block may use from beginning to end, so a tool may repipeline it within that
range; `ordered` says the tokens must keep their order through such a
transformation. (TBD: LiveHD has no fluid repipeline pass yet, so it accepts
the bracket, ignores it and warns, `fluid-config-tbd`.)

The [formal contracts chapter](16-formal_contracts.md#declared-tokens) makes
`ordered` one of the travel rules of a declared token. For ports grouped as
valid/ready wires, and for fluid ports, `lhd formal verify` proves the order and
a stable payload.

## Lowering

Every data port of a `fluid` lambda is a token; `Clock`, `Reset` and
`Clear` ports (also through a type alias) are side signals. (TBD: a plain
data side signal that never aborts has no spelling yet; a producer that ties
its `_valid` high and ignores its `_retry` gives the same circuit.) A port `p` lowers to its payload plus two
1-bit ports named `p_valid` and `p_retry` (`p_valid` in and `p_retry` out
for an input, the reverse for an output). A tuple port is one transaction:
its fields share one pair, named after the port. A declared port that takes
one of those names is an error (`fluid-port-collision`). A fluid output has
no landing cycle (`r:T@[N]` is `fluid-output-timing`). The generated module
for `fadd` above:

```verilog
module fadd(input  [7:0] a, input  a_valid, output a_retry,
            input  [7:0] b, input  b_valid, output b_retry,
            output [8:0] s, output s_valid, input  s_retry);
  assign s       = a + b;
  assign s_valid = a_valid && b_valid;    // never reads its own s_retry
  assign a_retry = !b_valid || s_retry;   // never reads its own a_valid
  assign b_retry = !a_valid || s_retry;
endmodule
```

For a request/response FPU:

```text
req payload        -> state, round, op, src1, src2
req.[valid]        -> start
req.[retry]        <- out_retry

resp payload       <- fpu_result, fpu_state, fpu_icc
resp.[valid]       <- fpu_ready
resp.[retry]       -> in_retry
```

For a fluid register (`fluid stage[1]`):

```text
input payload      -> din
input.[valid]      -> dinValid
input.[retry]      <- dinRetry

output payload     <- q
output.[valid]     <- qValid
output.[retry]     -> qRetry
```

`.[fire]` does not need to lower to a stored signal unless it is referenced;
it is the combinational expression `valid and !retry`.

## Testing fluid code

Latency-insensitive code can be tested the same way whatever it computes:

* drive random valid on the inputs and random retry on the outputs, and
  compare the output stream with the combinational function applied to the
  input stream;
* let fluid registers add a random delay in simulation, which exposes code
  that assumed a latency;
* compare two variants of a design (more stages, a forwarding path) after
  merging each into a single stage, where they must be equivalent.

`lhd sim` does the first two without a hand-written testbench.

### Randomized harness (`sim.fuzz.*`)

`--set sim.fuzz.lambda=NAME` runs a generated harness on the `fluid` lambda
`NAME` instead of the file's `test` blocks. A `mod` whose ports follow the
fluid lowering (`x`, `x_valid`, `x_retry`) and a `pipe[N]` lambda work too.

```text
lhd sim fpu.prp --set sim.fuzz.lambda=fpu                            # vs a second fpu
lhd sim fpu.prp --set sim.fuzz.lambda=fpu --set sim.fuzz.golden=fpu_ref  # vs a comb
lhd sim mul.prp --set sim.fuzz.lambda=mul3 --set sim.fuzz.golden=mul_comb # a pipe[3]
lhd sim fpu.prp --set sim.fuzz.lambda=fpu --seed 7 --set sim.fluid.jitter=20
```

The harness behaves like a legal producer and consumer:

* An idle input presents its next token in a cycle with probability
  `sim.fuzz.valid` (default 50%). It holds the token, with a stable payload,
  until the token is taken (`valid and !retry`). Each input sends
  `sim.fuzz.tokens` tokens (default 200).
* Each output is retried in a cycle with probability `sim.fuzz.retry`
  (default 30%). After the last input token is taken the outputs drain
  without retry.
* The payload of token `k` on an input is a hash of the seed, the port, the
  field and `k`. A lost, duplicated or reordered token therefore shows up as
  a wrong payload, never as an accidental match.

Each output token is checked in order against a reference
(`sim.fuzz.golden`):

* A `comb` with the same port names: token `j` of every output must equal
  the comb applied to token `j` of every input. This mode assumes that each
  firing takes one token from every input and gives one token to every
  output, like a join.
* A lambda with the same fluid ports, or nothing (the default, the lambda
  itself): a second instance runs at another timing. It takes every input
  token as soon as it can, and its outputs wait only while the design under
  test lags. The two output streams must be equal. This mode covers switches
  and other lambdas that do not consume every input on every firing.
* For a `pipe[N]` lambda, which has no handshake ports, a `comb` is
  required. A token enters every cycle, and the output at cycle `t` must
  equal the comb of the input at `t-N`. `N` is read from the literal
  `pipe[N] NAME` declaration.

The first mismatch fails the test and is reported with the output, the token
index, the cycle, and every payload field of the design and of the reference:

```text
fluid fuzz: first mismatch on output `r` of `drop_retry`: token 0 (cycle 11): r design=44 reference=67
```

At the end, every input must have taken all its tokens (otherwise the run
deadlocked) and no reference token may be left over (lost) or design token
be unmatched (duplicated). A stall of 2000 cycles stops the run.

The run is reproducible: `--seed` (`lhd.seed`, default 0) fixes every payload
and every valid and retry choice. The harness is ordinary Pyrope test code.
It is written to `<workdir>/fuzz/fuzz_NAME.prp`, where it can be read or
copied into a hand-written test.

A design whose output order depends on timing does not fit the in-order
check. Examples are a priority merge on `.[valid]`, a `try`/`else` that picks
an output by its retry, and an out-of-order unit pool. Such a design fails
against a second instance at another timing, as the rules allow (see
[Checking without waiting](#checking-without-waiting)). Check it with a
scoreboard that does not depend on order.

### Random fluid-flop delay (`sim.fluid.jitter`)

`--set sim.fluid.jitter=P` (0 to 99, default 0) makes every fluid flop
withhold its token in a cycle with probability `P`%. The flop then drives
`valid` low to its consumer and resends internally, as if the consumer had
retried a token it never saw. The flop's `dinRetry` is unchanged, so the
shadow entry takes the producer's token as for any retry. A token that was
already presented and retried in the previous cycle is never withdrawn: it
stays on the output until it fires.

This is legal fluid behaviour that only adds latency. A latency-insensitive
design still passes every test that does not count cycles, while a design
that assumes a fluid flop's one-cycle latency fails. The jitter applies to
the default fflop lowering of a typed `fluid stage` (one `___fflop_*` mod per
flop) and works with any test, not only with the harness. A stage that opts
out (`fflop=false`, or an untyped stage) is not jittered. It is simulation
only: synthesis, `lhd lec` and `lhd compile` never see it. The seed is
`--seed`, and each flop salts it with its own name.

[^liam]: Liam: An Actor Based Programming Model for HDLs, Haven Skinner, Rafael
T. Possignolo, and Jose Renau. 15th ACM-IEEE International Conference on Formal
Methods and Models for System Design (MEMOCODE), October 2017. See also Fluid
Pipelines: Elastic Circuitry meets Out-of-Order Execution (ICCD 2016).
