
# Pipelining

## Registers and State

In hardware, registers (built from flip-flops) are essential for storing information and creating pipeline stages. Our language provides a clear and safe syntax for managing these stateful elements.

While it's possible to instantiate low-level flops, the recommended, programmer-friendly method is to declare a **register** using the `reg` keyword. This makes statefulness explicit and prevents common bugs. The compiler guarantees that a `reg` is a state-holding element.

A register's value at the start of a cycle is its **current state**. New
values are assigned with plain `=` (e.g., `counter = d`, or
`wrap counter = counter + 1` when the new value may overflow).

Reads follow **program order**, exactly like a variable: a read returns the
last value written before it, and the current state when no write precedes it.
Where the read sits therefore decides the hardware:

```pyrope
mod total_q(add:U8) -> (result:U9@[1]) {
  reg total:U9 = 0
  result = total             // before the write: the flop output
  wrap total = total + add
}

mod total_d(add:U8) -> (result:U9@[0]) {
  reg total:U9 = 0
  wrap total = total + add
  result = total             // after the write: flop plus adder
}
```

The two outputs differ by one cycle, and the [timing
check](04b-attributes.md#timecheck-timing-check-escape-hatch) tells them apart. To keep the current
state for later in the cycle, copy it before the write
(`const total_q = total`). `ordering="old"` makes every read of a register the
flop output (see [Tuple registers](04-variables.md#tuple-registers)).

=== "Structural flop style"
    !!! WARNING "TBD"
        `__flop(...)` is not currently implemented: `lhd compile` rejects it
        with `call to undefined function '__flop'`. The block below is
        illustrative only; use the Pyrope style. See
        [Implementation status](15-tbd.md).

    ```pyrope
    wire counter_next:U8 = nil

    const counter_q = __flop(din=counter_next         // single-driver net, driven below
                       ,reset_pin=my_rst, clock_pin=my_clk
                       ,enable=my_enable            // enable control
                       ,posclk=true
                       ,initial=3                   // reset value
                       ,async=false)                // synchronous reset

    wrap counter_next = counter_q + 1
    ```

=== "Pyrope style"
    ```pyrope
    reg counter:U8:[reset_pin=my_rst, clock_pin=my_clk, posclk=true] = 3
    const tmp1 = counter             // snapshot q before any updates this cycle

    wire counter_next:U8 = nil
    if my_enable {
      wrap counter_next = counter + 1
      counter = counter_next
      assert(tmp1 != counter_next)    // compare against the next-state net
    }
    ```



!!! NOTE
    Attributes ending in `_pin` (like `clock_pin`, `reset_pin`) are always
    connections, so they take the signal directly, with no `ref`
    (`clock_pin=my_clk`, `reset_pin=my_wire`). A reset is Bool-like, so
    `my_wire` may be a computed Bool (`rst or soft_rst`), and the constant
    `reset_pin=false` means no reset. A constant clock never ticks:
    `clock_pin=0` is a warning, and the register is simplified away.

Without `clock_pin`/`reset_pin`/`clear_pin`, a `reg` binds by type to the
module's single `Clock` variable, single `Reset` input, and single `Clear`
input, whatever their names. A module with two or more `Clock` variables (or
two or more `Reset`/`Clear` inputs) must name the pin on each register, as in
`clock_pin=my_clk` above. `Clock`, `Reset`, and `Clear` are defined in
[Type system](07-typesystem.md); the binding rules are in
[Implicit clock and reset](04b-attributes.md#implicit-clock-and-reset) and
[Implicit clear](04b-attributes.md#implicit-clear).

## Retiming

!!! WARNING "TBD"
    The `retime` attribute is not yet implemented in LiveHD (it parses, but
    nothing lowers it — the compiler reports `reg-attr-not-lowered`). See
    [Implementation status](15-tbd.md).

Registers declared with `reg` are preserved by default, meaning synthesis tools cannot move or optimize them away. This ensures that intentional state is maintained.

If a register is intended to be a flexible pipeline stage rather than a fixed state-holding element, it can be marked with the `retime` attribute. This allows synthesis tools to perform optimizations like moving logic across the register, duplication, or elimination to improve performance.

```pyrope
reg my_reg::[retime=true, clock_pin=my_clk] = 0
```


## Pipelined Lambdas (`pipe`)

A `pipe` lambda is a fixed-latency pipeline with at least one stage. The
number of pipeline stages is written as an argument to the `pipe` keyword, in
the same `[N]` position used by `stage[N]`; `N` must be positive. A zero-cycle
block is `comb`, not `pipe[0]`.

```pyrope
pipe mul(a:U16, b:U16) -> (c:U32)         { c = a * b } // bare: caller picks at call site
pipe[5]     mul(a:U16, b:U16) -> (c:U32)  { c = a * b } // fixed 5-cycle latency
pipe[1..<4] mul(a:U16, b:U16) -> (c:U32)  { c = a * b } // flexible range; caller/compiler picks
```

The three forms behave as follows:

* **Bare `pipe foo(...)`** — latency is unspecified at declaration. The caller
  must pick a concrete positive number of cycles at the call site using
  `stage[N]`.
* **`pipe[N] foo(...)`** — fixed latency. Every call produces its result
  exactly `N` cycles later (`N > 0`), and the caller's `stage[M]` must satisfy
  `M == N`.
* **`pipe[A..<B] foo(...)`** — flexible range. The caller picks a `stage[M]`
  with `A <= M < B` and `M > 0`, and the compiler/synthesizer places stages
  accordingly. Any range spelling is accepted (`pipe[A..=B]`, `pipe[A..+N]`);
  the `[...]` argument is just a range.

The depth `N` (and a `stage[N]` count) is a literal, a compile-time
constant, a generic of the lambda that declares it, or a compile-time
expression over those (`stage[latency - 1]`); a generic is folded when the
lambda is specialized, so each specialization has its own literal depth:

```pyrope
pipe[latency] mul<latency=3>(a:U64, b:U64) -> (c:U64) { wrap c = a * b }

mod unit<latency=3>(go:Bool, a:U64, b:U64) -> (p:U64@[]) {
  mut r:U64 = nil
  if go {
    stage[latency] t = mul<latency=latency>(a, b)   // the pipe and the stage agree per specialization
    r = t
  }
  p = if r.[valid] { r } else { 0 }
}
```

The folded value follows the rules of a literal one: an integer of at least 1
(`mul<latency=0>(a, b)` is `invalid-pipe-depth`, a generic `stage[latency]`
bound to 0 is `invalid-stage-count`). A call that takes the generic's default
(`mul(a, b)`) is a pipe of the default depth like any other bind, and a
caller's `stage[M]` is checked against the folded depth as against a literal
one. A depth that names anything else is `invalid-pipe-depth`
(`invalid-stage-count` for a stage). Inside a `fluid` body the stage count of
a pipe call stays a literal (`fluid-stage-count`), which must equal the
folded depth of the pipe it calls (`fluid-pipe-latency`).

### The `pipe` contract

A `pipe` makes two promises — one behavioral, one structural:

* **Latency (behavioral):** every output at cycle `t` is a function of the
  inputs at cycle `t-N`, plus register state that summarizes strictly older
  cycles: `out[t] = f(in[t-N], state)`. All outputs land at the same
  latency `N >= 1`.

* **No feedthrough (structural):** there is never a combinational path from
  an input to an output — every input-to-output path crosses at least one
  flop.

The *reference model* for simulation, verification, and logic equivalence
checking (LEC) is the body evaluated as combinational dataflow at input
time, with `N` flops appended at each output. This is a statement about
behavior, **not** about flop placement: the synthesis tool may place the
actual flops anywhere that preserves the contract — distributed through the
logic by retiming, at the inputs (an SRAM macro with registered inputs is a
valid `pipe[1]`), or at the outputs. Pipeline flops inserted by the
compiler are intended to be freely movable by synthesis; state registers
(next section) are preserved.
Compiler-inserted flops also inherit the `.[valid]` of the value they
transport: on cycles where the value is invalid the flop need not be
clocked, enabling automatic clock gating as bubbles travel through the
pipeline (see [Fluid blocks](06d-fluid.md#relation-to-optional-valid)).

!!! Observation
    Because no input-to-output combinational path exists, any feedback loop
    closed through a `pipe` is sequential by construction. A `mod` can
    instantiate `pipe`s in feedback topologies without creating
    combinational loops, and loop checking stays modular.

### Calling a `pipe` conditionally

A `pipe` handles *tokens*. An unconditional call starts one every cycle. A
call under a condition starts one only when the condition holds, and that
condition is the token's `.[valid]`:

```pyrope
pipe[3] mul(a:U16, b:U16) -> (c:U32) { c = a * b }

mod sparse(start:Bool, a:U16, b:U16) -> (reg total:U48@[3] = 0) {
  if start {
    stage[3] p = mul(a, b)      // one token per cycle in which `start` holds
    wrap total = total + p      // runs at cycle 3 of that token
  }
}
```

* **In-flight tokens complete.** A token started at cycle `t` lands at
  `t+N`, whatever the condition does afterwards. The condition never freezes
  the pipe: it only decides whether a new token enters.
* **Each stage follows its token.** A stage flop holds the valid of the token
  it transports and is clocked only for a valid token. This is the clock
  gating described above, now driven by the call condition.
* **One valid chain per token.** The caller already keeps the token's valid
  up to the cycle the result lands (the result's `.[valid]` and the
  statements that read it), and the stages inside the `pipe` load from the
  taps of that same chain, so `sparse` above keeps three one-bit valid
  registers, not three in the caller and two more in `mul`. A reset or a
  clear of the caller empties the chain, so a token in flight is dropped
  inside the pipe too. A `pipe` with its own reset or clear (a `Reset` or
  `Clear` input, declared or implied) keeps its own chain, which follows
  them. (In LiveHD a `pipe` with one fixed latency `N >= 2` on every output,
  at most one `Clock` and no reset or clear of its own takes the taps as
  the hidden inputs `__valid_v1` .. `__valid_v<N-1>`, beside its activation
  `__valid`; a declared port with one of those names is the error
  `valid-tap-collision`.)
* **State registers ignore bubbles.** A state register (an accumulator, a
  counter), a memory write and the valid of a `= nil` register are written
  only when the token at their stage is valid, so a cycle without a token
  leaves them unchanged. A reset or a clear is not a token: it lands in its
  own cycle, also on an `async=true` register.
* **The result carries valid.** Statements that read the result inside the
  conditional block run for the token that produced it. Elsewhere the read
  must be guarded by `p.[valid]`; committing an invalid result is an error
  (see [Reading an invalid value](04-variables.md#reading-an-invalid-value)).
* **A `pipe` is never stalled by its consumer.** Its output cannot be
  retried, and a result nobody reads is simply dropped. To stall a pipe on
  purpose, bind its `Clock` to an explicit gated clock. A stage of a `mod` can
  be held (see [Holding and killing a stage](#holding-and-killing-a-stage)).
  Inside `fluid` code a
  token that could be dropped is an error (see
  [`pipe` inside a fluid path](06d-fluid.md#pipe-inside-a-fluid-path)).
* **A clear empties it.** A `Clear` bound at the call drops the tokens in
  flight and resets the state registers that do not opt out
  (see [Implicit clear](04b-attributes.md#implicit-clear)).

A stage flop of depth `N` is `N` registers, one per stage, and each loads
only under the valid of the token at its stage: the enable a clock gate (or
the simulator's update guard) reads directly. The payload of an absent token
is never written, so the registers of a stage that holds no token keep their
old value and toggle nothing. The one exception is a stage that loads before
its token's condition exists: in `stage[1] c = s; if c { stage[2] y = b }`
(`b` a cycle-0 value) the first register of `y` loads every cycle and the
second loads under `c`. A value read through an array lane (`a[i]`) is timed
like any other, and a constant lands with its condition.

One select reads one token valid, so the results merged into a variable by
the `if` that starts them must land in the same cycle: `if g { stage[2] t =
p2(a); x = t } elif h { stage[1] u = p1(a); x = u }` is the compile error
`stage-merge-latency` (give each result its own variable, read under its own
`.[valid]`, or pad the shorter one with `stage[N]`).

An `if` or `match` expression whose arm calls a `pipe` follows the same
rule as the statement form: `o = if start { mul(a, b) } else { 0 }` is
`if start { o = mul(a, b) } else { o = 0 }`, and its select reads the token
valid of the cycle the result lands at. An unconditional call is the
same whether or not the callee is also called under a condition somewhere
else: its tokens are valid from the first cycle.

!!! WARNING "TBD"
    A `clear=` at the call does not drop the tokens of a callee with no
    clearable state (the valid flops of the caller follow the caller's own
    clear). See
    [Conditional stateful calls](06b-instantiation.md#conditional-stateful-calls-and-clockreset-domains)
    and [Implementation status](15-tbd.md).

### Holding and killing a stage

A plain `stage[N]` moves its token every cycle. A stage in a `mod` also takes
the control attributes of a register, so it can hold its tokens and drop them:

```pyrope
type Meta = (id:U4, way:U3)

mod read_pipe<L=1>(req:Bool, addr:U4, meta:Meta, hold:Bool, kill:Bool, we:Bool, waddr:U4, wdata:U16)
  -> (rsp:Bool@[L], q:U16@[L], id:U4@[L]) {
  reg bank:[16]U16:[ports="1r1w", lat=L] = nil
  mut m:Meta = nil
  mut d:U16  = nil
  if req {                 // the request is the token
    m = meta
    d = bank[addr]
  }
  stage[L] tag:Meta:[enable=not hold, clear_pin=kill] = m
  stage[L] data:U16:[enable=not hold, clear_pin=kill] = d
  if we { bank[waddr] = wdata }

  assert(data.[valid] == tag.[valid])
  rsp = tag.[valid]
  q   = if tag.[valid] { data } else { 0 }
  id  = if tag.[valid] { tag.id } else { 0 }
}
```

The controls act on all `N` registers of the declaration at the clock edge:

| Priority | Control | Every register of the stage |
|---|---|---|
| 1 | reset, or the clear (`clear_pin`) | is empty: no token is held, in flight or accepted in this cycle |
| 2 | `enable` is false | keeps its payload and its valid |
| 3 | otherwise | takes the value before it |

* **The valid follows the token.** `tag.[valid]` is true while the last register
  holds a token. A token enters in each cycle where the staged value is valid,
  so give the value its condition (`mut m:Meta = nil`, `if req { m = meta }`).
  A value without a condition is a token in every cycle. A tuple is one token
  with one valid.
* **A kill empties the stage and leaves the payload.** Read the payload under
  `.[valid]`. A stage with a `clear_pin` whose valid is never read has the
  warning `clear-pin-unread-valid`. In the cycle of the kill the last token is
  still visible, as in a register.
* **`N` stays the latency.** It is a positive literal, a constant or a generic,
  as in any stage. `stage[0]` is an error (`invalid-stage-count`): a wire has no
  register to hold or to empty. With an `enable`, `@[N]` counts the cycles that
  advance. The compiler does not compare the controls of two stages: an `assert`
  on their `.[valid]` does.
* **The valid is a status of the current cycle.** A held token has no fixed
  age, so `.[valid]` can be combined with values of any cycle. For example,
  `go = ready or not tag.[valid]` can enable the same stage. An output computed
  from it lands at the cycle of the stage, or of a value combined with it, or is
  declared `@[0]` or `@[]`.
* **A condition does not wait with a held token.** Where a condition of an
  earlier cycle selects a staged value, another condition on the same path must
  read `.[valid]` (`if go { if tag.[valid] { … } }`), and both are read now.
  Otherwise it is the error `stage-control-condition`: read `.[valid]`, or send
  the condition through a stage with the same controls. A value computed under
  its valid before (`x = if tag.[valid] { tag } else { 0 }`) does not count: use
  the condition beside the `.[valid]`, or stage it.
* **A condition still moves with a plain stage.** With `stage[1] p = a` beside
  the held stage, `if go { if tag.[valid] { total = p } }` writes `p` under the
  `go` of its own token, one cycle earlier, and the `tag.[valid]` of now. One
  condition that selects a held value and a value of a plain stage is the same
  error.
* **One token takes one arm.** An arm that writes a constant, `nil` or the
  register's own value has no token of its own, so its conditions follow the
  values of plain stages written to the same register:
  `if go { r = p } elif set { r = 9 }` reads the `go` and the `set` of the token
  in `p`, also when another write of `r` takes a held value. A register that
  takes only held values, constants and its own value reads every condition now,
  and so do a memory write of a constant and an `assert` on values of the
  current cycle.
* **The valid of a merge lands with its value.** For a `= nil` register or
  variable, each write sets the valid in the cycle it sets the value, also when
  one arm writes a held value and another the value of a plain stage.
* **Metadata beside a memory.** Put the read and its metadata in two stages
  with the same count and controls. They hold one valid chain, so the `assert`
  above is proven for every depth, and it fails if one stage has other controls.
  The first register of `data` is directly on the read data, which is the
  latency that `lat=L` checks (see [Port spec](08-memories.md#port-spec)).
  `read_pipe<L=2>` has one more memory cycle; nothing else changes.

A stage takes `enable`, `clear_pin`, `reset_pin`, `clock_pin`, `posclk`,
`negreset` and `async`, with the meaning they have on a
[register](04b-attributes.md#registers-and-pipestage-attribute-list). Without
`clear_pin` it follows the implicit clear of the module, and `clear_pin=false`
opts out. `reset_pin=false` removes the reset and the implicit clear: the stage
starts empty at power-on, and a `clear_pin` named beside it still empties it. The
payload has no reset. `initial`, `latch` and the memory attributes are the error
`stage-attr`. Another name has the warning `reg-attr-not-lowered`, as on a
register.

A stage with controls has one count and one place:

| Code | Not legal |
|---|---|
| `stage-control-range` | a range or `stage[]` |
| `stage-control-conditional` | a stage under an `if`, or in a `mod` that is called under an `if` |
| `stage-control-call` | the result of a `pipe` or `mod` call. Stage the call first, then its result |
| `fluid-plain-stage`, `stage-control-fluid` | a stage in a `fluid`: the handshake holds its tokens (`fluid stage[N]`) |
| `stage-not-in-mod` | a stage in a `pipe`, which has a fixed latency |

An `enable` that is an input or a register gives the stage a global hold: bubbles
between tokens stay. A stage that fills its bubbles enables each register when
the next one is free. Write it as a chain of `stage[1]`:

```pyrope
mod slot(v:Bool, d:U8, ready:Bool) -> (iready:Bool@[], ov:Bool@[], o:U8@[]) {
  mut x:U8 = nil
  if v { x = d }
  wire go:Bool
  stage[1] s:U8:[enable=go] = x
  go     = ready or not s.[valid]      // an empty stage always loads
  iready = go
  ov     = s.[valid]
  o      = if s.[valid] { s } else { 0 }
}
```

A clear drops every token of the stage. A kill that depends on the token (a
request tag, a branch mask) is ordinary code on a `= nil` register:

```pyrope
mod squash(v:Bool, id:U4, hold:Bool, bad:Bool, bad_id:U4) -> (ov:Bool@[], o:U4@[]) {
  reg slot:U4 = nil
  const drop = slot.[valid] and bad and slot == bad_id   // only this token
  ov = slot.[valid] and not drop
  o  = if slot.[valid] { slot } else { 0 }
  if not hold {
    slot = nil
    if v { slot = id }
  } elif drop {
    slot = nil
  }
}
```

### A `pipe` that calls a `pipe`

A `pipe` may be built from other pipes. The call is staged as in a `mod`, and
`stage[N]` moves the result by the latency of the callee:

```pyrope
pipe[3] mul(a:U16, b:U16) -> (c:U32) { c = a * b }

pipe[4] mul_add(a:U16, b:U16, d:U32) -> (r:U33) {
  stage[3] p = mul(a, b)       // p is at stage 3
  r = p + delay[3](d)          // both at stage 3; the compiler pads one flop
}
```

* Every argument of the call must be at the same stage, like the operands of
  any operation.
* The parent keeps its own promise. A deeper callee that no longer fits the
  declared latency is an error in the parent, unless the parent takes the depth
  as a generic (`pipe[LAT + 1] mul_add<LAT>`) or is a bare `pipe`.
* Feedback through a called `pipe` is rejected. A state register keeps its value
  within one stage, and the loop would be `N` cycles long. An accumulator over a
  pipelined adder belongs in a `mod`.
* A token of the parent is a token of the callee: a bubble in one is a bubble in
  the other, and a call under a condition follows
  [the same rules](#calling-a-pipe-conditionally) as in a `mod`.

A design that only needs fixed latencies can therefore stay a `pipe` at every
level. A `mod` is for outputs that land at different cycles, and for handshakes.

!!! WARNING "TBD"
    LiveHD accepts neither the call nor `stage[N]` inside a `pipe` yet. See
    [Implementation status](15-tbd.md).

### Registers inside a `pipe`: state vs stage

A `pipe` body may declare `reg` variables. The compiler classifies every
register into one of two roles from the dataflow graph alone — the role is
never annotated:

* **State register** — participates in feedback: its next value depends,
  directly or transitively, on its own current value. Accumulators,
  counters, valid bits, FSM state. A state register is *pinned* to a home
  stage and adds no pipeline latency. A read before its write returns the
  current state (`q`), exactly like `reg` everywhere else in Pyrope.

* **Stage register** — pure feedforward transport: its next value is a
  function of inputs and earlier stages only. It is an explicit pipeline
  stage and counts toward the declared latency `N`.

Two rules fall out of the classification:

* **An incomplete write is feedback.** `if en { tmp = a }` means `tmp`
  holds its value when `en` is false — an implicit `tmp = tmp` on the
  untaken path. Holding is self-dependence, so an incompletely written
  register is always a state register. A conditional assignment that writes
  every control path can still be feedforward. Equivalently: a stage
  register must be written on every path.

* **A `reg` output must be state.** `pipe[1] counter(en) -> (reg count)` is
  the counter idiom: the state register itself is the output (its home
  stage must be `N-1`, which is stage 0 in a `pipe[1]`; TBD: LiveHD rejects
  this idiom today, see [Implementation status](15-tbd.md)). A *feedforward*
  `reg` in the output list is rejected: outputs are already registered by
  the contract, so it would either duplicate the output flop or silently
  add one extra cycle to a single output.

### Accepting and rejecting `pipe` bodies

Legality of a `pipe` body is decided by one compiler pass, **stage
inference**. Every value is tagged with a stage number `σ`: a value with
stage `σ` computed at cycle `t` derives from the inputs of cycle `t-σ`.

1. **Build the dataflow graph.** One node per operation. Each register `r`
   contributes a sequential edge from its write side `r.d` (next value) to
   its read side `r.q` (current value). A read that a write precedes in
   program order is not a read of `r.q`: it is a combinational use of the
   written value. Incomplete writes are completed
   first with the implicit hold (`r.d = r.q` on untaken paths).

2. **Classify registers (strongly connected components).** Run an SCC pass
   (Tarjan) over the graph, sequential edges included:
     * an SCC containing only combinational edges is a combinational loop —
       rejected, as everywhere in Pyrope;
     * a register whose `d -> q` edge lies inside an SCC is a **state**
       register;
     * every other register is a **stage** register.

3. **Solve the stage constraints.** Propagate `σ` over the graph:
     * input: `σ = 0`; constants and `comptime` values carry no stage
       (they unify with any stage)
     * combinational op: all operands must have **equal** `σ`; the result
       inherits it
     * stage register: `σ(q) = σ(d) + 1`
     * state register: `σ(q) = σ(d)` — pinned at its home stage
     * `delay[n](x)` and `stage[n] y = x`: `σ = σ(x) + n`
     * a call of a `pipe[n]`: every result has `σ = σ(arguments) + n`
     * `wire` net: a combinational net carries the stage of its driver —
       never a stage shift
     * plain output: `σ <= N`; the compiler appends the missing `N - σ`
       flops at that output
     * `reg` (state) output: home stage must equal `N - 1`; the register
       `q` itself is the output, with no appended flop

The rules in step 3 form a system of difference constraints solved with an
offset (weighted) union-find in near-linear time; a conflict is reported at
the operation that introduced it, naming both stages.

!!! NOTE
    The compiler pads **only at outputs**, never internally. Output padding
    is always safe — outputs feed nothing else inside the pipe, so adding
    flops there cannot change relative alignment. An internal stage
    mismatch, in contrast, has two plausible meanings (delay the early
    operand, or the writer made an off-by-one mistake), and silently
    picking one is precisely the bug class `pipe` exists to eliminate. Use
    `delay[n](x)` or an explicit stage register to state which alignment was
    intended.

!!! NOTE "Contracts"
    These rules are about design code. The
    [formal contracts chapter](16-formal_contracts.md) keeps them and adds two
    things: a verification statement may compare values of one token at
    different stages, and a state element may be read away from its home stage
    through a declaration that carries a proven claim, a bypass or a stall (the
    second is not implemented).

For `pipe[A..=B]`, the body must support the **entire** declared range:
its intrinsic depth `max σ(output)` must be `<= A`, or the declaration
is rejected — the declaration is an interface, and a caller may rely on
any latency in `[A, B]` without knowing the body. For bare `pipe`, the
body fixes a *minimum* latency `max σ(output)`: the caller's `stage[M]`
(or the latency the tool picks) must be at least that minimum. In both
cases output padding fills the difference.

!!! NOTE
    For a range (`pipe[A..=B]`) or a bare `pipe`, the **tool** owns the
    depth choice within the legal range. Synthesis may pick any value to
    meet timing, and simulation may re-roll the choice per seed: a caller
    that bakes in an unwarranted latency assumption then fails fast under
    randomized legal latencies instead of working by accident at one
    depth. Code that respects the `stage[N]`/`@[N]` checks is unaffected
    by the choice.

A body accepted by stage inference is retiming-equivalent to the canonical
spelling of the same function — a combinational body with `N` appended
output flops. Different legal spellings of the same `pipe` therefore pass
LEC against each other by construction.

!!! WARNING "TBD"
    LiveHD does not retime yet: a comb body keeps its `N` stage flops at the
    outputs, so the whole body is one cycle of logic ahead of them, and
    `lhd synth` does not move them. Where the logic should be split, write the
    stage registers in the body (the "Explicit stage register" example below).
    See [Implementation status](15-tbd.md).

The diagnostics name the offending nodes and stages:

* `stage mismatch: 'tmp' is at stage 1, 'a' at stage 0` — cross-stage
  operand mix
* `output 'x' lands at stage 2, pipe declares 1` — latency exceeded
* `feedforward register 'x' in output list` — stage register as output
* `combinational loop through 'v'`

#### Accepted examples

=== "Comb body (canonical)"
    ```pyrope
    pipe[3] mul(a:U16, b:U16) -> (c:U32) {
      c = a * b           // σ=0; the compiler appends the 3 stage flops
    }
    // c[t] == a[t-3] * b[t-3]
    ```

=== "State register"
    ```pyrope
    pipe[1] acc_mix(a:U32, b:U32) -> (x:U32) {
      reg tmp:U32 = 0
      wrap x = tmp + a    // state q ⊕ input: both σ=0 — legal
      wrap tmp += a + b   // reads its own q → state register, home stage 0
      // Equivalent: wrap tmp = tmp + a + b
    }
    // x[t] == tmp[t-1] + a[t-1]
    ```

=== "Explicit stage register"
    ```pyrope
    pipe[1] split(a:U32, b:U32) -> (x:U32, y:U32) {
      reg tmp:U32 = 0
      x = tmp             // σ=1 == N: the explicit reg is the pipeline flop
      wrap y = tmp + 1    // σ=1 == N
      wrap tmp = a + b    // unconditional, feedforward → stage register
    }
    // LEC-equivalent to:
    // pipe[1] split(a:U32, b:U32) -> (x:U32, y:U32) {
    //   wrap x = a + b ; wrap y = x + 1
    // }
    ```

=== "State output (counter idiom)"
    !!! WARNING "TBD"
        LiveHD rejects this idiom today (`state register 'count' … homes at
        stage 0 but its declared landing cycle 1 requires home 1`). Use the
        `mod` form `mod counter(enable:Bool) -> (reg count:U8@[0] = 0)`. See
        [Implementation status](15-tbd.md).

    ```pyrope
    pipe[1] counter(enable:Bool) -> (reg count:U8 = 0) {
      if enable { wrap count += 1 }  // incomplete conditional write → state; q is the output
    }
    // count[t] == count[t-1] + enable[t-1]
    ```

=== "State at an internal stage"
    ```pyrope
    pipe[2] mac(a:U16, b:U16) -> (acc:U32) {
      reg prod:U32 = 0
      reg sum:U32 = 0
      acc = sum           // σ=1; the compiler pads 1 flop → lands at N=2
      wrap sum += prod    // state register, home stage 1 (anchored by prod.q)
      wrap prod = a * b   // stage register: prod.q at σ=1
    }
    ```

#### Rejected examples

=== "Cross-stage mix"
    ```pyrope
    pipe[1] bad_mix(a:U32, b:U32) -> (x:U32) {
      reg tmp:U32 = 0
      wrap x = tmp + a    // ERROR: 'tmp' is at stage 1, 'a' at stage 0
      wrap tmp = a + b    // feedforward → stage register: tmp.q at σ=1
    }
    ```

    The important distinction is not compound assignment versus plain
    assignment; it is whether the register's next value reads its own `q`.
    `tmp += a + b` and `tmp = tmp + a + b` are both feedback and therefore
    both make `tmp` state. The rejected version above is different because
    `tmp = a + b` is pure feedforward: `tmp` becomes a one-stage delay, and
    `tmp + a` adds yesterday's `a + b` to today's `a` — almost always an
    off-by-one bug. If the mix is intended, align it explicitly:

    ```pyrope
      wrap x = tmp + delay[1](a)  // both at stage 1 — accepted
    ```

=== "Feedforward reg output"
    ```pyrope
    pipe bad_out(a:U32, b:U32) -> (reg x:U32, reg y:U32) {
      wrap y = x + 1      // reads x.q at σ=1 → y would land at σ=2, x at σ=1
      wrap x = a + b      // ERROR: feedforward register 'x' in output list
    }
    ```

    The outputs are already registered by the `pipe` contract. The intended
    function is spelled without output registers:

    ```pyrope
    pipe[1] good(a:U32, b:U32) -> (x:U32, y:U32) {
      wrap x = a + b
      wrap y = x + 1      // x is the stage-0 comb value; both land at cycle 1
    }
    ```

=== "Latency exceeded"
    ```pyrope
    pipe[1] too_deep(a:U32) -> (x:U32) {
      reg st1:U32 = 0
      reg st2:U32 = 0
      x = st2             // ERROR: output 'x' lands at stage 2, pipe declares 1
      wrap st2 = st1 + 1  // stage register: σ=2
      wrap st1 = a + 1    // stage register: σ=1
    }
    // legal as pipe[2] (or as bare pipe called with stage[M], M >= 2)
    ```

#### References

The stage-inference pass combines three standard algorithms:

* R. E. Tarjan, *Depth-First Search and Linear Graph Algorithms*, SIAM
  Journal on Computing 1(2), 1972 — the SCC pass used to classify state vs
  stage registers (step 2).
* T. H. Cormen, C. E. Leiserson, R. L. Rivest, C. Stein, *Introduction to
  Algorithms* — systems of difference constraints (single-source shortest
  paths chapter); the `σ` constraint solving in step 3.
* C. E. Leiserson, J. B. Saxe, *Retiming Synchronous Circuitry*,
  Algorithmica 6(1), 1991 — stage inference accepts exactly the bodies that
  are retiming-equivalent to the canonical comb-plus-output-flops form, and
  the same framework licenses the tool-side freedom in flop placement.


## Multiply-Add Example

Let's re-examine the example of integrating a 3-cycle multiplier with a 1-cycle adder. The main challenge in most HDLs is that the syntax is not aware of timing, forcing the programmer to manually track and align signals from different pipeline stages. This is error-prone.

Our syntax solves this with **explicit timing annotations**, making such errors impossible to ignore.


`mod` blocks allow arbitrary mixing of variable clock cycles. Where `pipe`
declares one uniform latency for all outputs (`N >= 1`, no feedthrough),
a `mod` declares a **landing cycle per output** at its interface, and any
cycle from 0 up is legal — `mod f(a:U8) -> (x:U8@[2], y:U8@[0])` has one
output two cycles after the inputs and one combinational feedthrough.
`reg` in the output list (`-> (reg count:U8@[0])`) declares a persistent
register whose q is the output, and `@[N]` declares the cycle that q lands
at; `reg` on an input is a compile error (inputs are driven at each call).
A caller sees each child output at that output's own declared cycle. The
opt-out `@[]` keeps the timing slot but sets min and/or max to `nil`
(unconstrained) — the form foreign Verilog modules, which carry no
markings, ingest as. Omitting `@[...]` on a `mod` output entirely is a
compile error: the interface is the timing contract callers rely on. The
full set of rules is in
[Cycle rules for `mod` outputs](06-functions.md#cycle-rules-for-mod-outputs);
a plain `reg` declared in the *body* written every cycle and read directly by
an output lands one cycle after its inputs (see
[Implementation status](15-tbd.md) for the cases not settled yet). Inside the body, `mod` blocks have
two complementary timing mechanisms for strong compile-time checking:

* **`stage[N]`** on a declaration: a declaration modifier (in the same slot as
  `const`, `mut`, `reg`) that pipelines the whole RHS over `N` cycles. It is
  the *action* that inserts or chooses pipeline stages.
  `stage[N] lhs = rhs` reads as "`lhs` is `rhs` delivered `N` cycles later".
  `N` must be positive; use a plain assignment for same-cycle delivery.
  Without a type, `lhs` keeps the width and sign of `rhs` (`stage[1] t = a - 200`
  delivers a negative value).

* **`foo@[N]`** on a variable use: a pure **type check** asserting that `foo`
  lands at cycle `N`. It never inserts flops; a mismatch is a compile error.
  Works identically on LHS declarations (`lhs@[N] = ...`) and on RHS uses
  (`... = add(a=a@[3], b=b@[3])`).

`foo@[N]` never inserts flops — it is *only* an alignment assertion. To
trigger delay flop insertion use an explicit `stage[N]` declaration or
`delay[N](x)`. There is no future-cycle read in synthesizable code.

* Bare `counter` reads the last value written before it, or the current 'q'
  value when no write precedes it; snapshot with a local
  (`const counter_q = counter`) if you need 'q' after an in-cycle update.
* `delay[n](counter)` reads the value `n` cycles ago. The compiler inserts
  the flops, and the result lands `n` cycles later.
* A register's next-state value is a read after its last write. To read it
  *before* the write textually, name it as a `wire` (see
  [Wire](04-variables.md#wire-single-driver-combinational-nets)).
* `stage[N]` picks how many pipeline stages the RHS `pipe` call inserts
  (`pipe`, `mod` and `fluid`). A `pipe` may accept a single fixed count or a range; the
  caller picks within it with `stage[N]`. `N` must be positive; `stage[0]` is
  a compile error and should be written as a plain assignment. `stage[A..=B]`
  accepts any positive count in the range, and `stage[]` lets the toolchain
  pick a default.
* `@[N]` is a pure cycle-count typecheck — it asserts that the value is
  produced at (LHS) or read at (RHS) absolute cycle `N`, counted from the
  enclosing `mod`/`pipe` inputs. `@[]` opts out of that check.
* `next`, `eventually`, `rose`, … (debug only) cover future-peek and
  window-quantified sampling.

`stage[N]` is valid inside `pipe`, `mod` and `fluid` blocks (it is not allowed
in `comb`). Plain `stage[N]` inserts fixed-latency pipeline stages
(inside `fluid`, a token in it must not be droppable — see
[`pipe` inside a fluid path](06d-fluid.md#pipe-inside-a-fluid-path));
`fluid stage[N]` (valid in both `mod` and `fluid`) inserts retry-aware
fluid registers (see [Storage is explicit](06d-fluid.md#storage-is-explicit)). `@[N]`, being a
pure check that never changes the hardware, is legal inside both `mod`
and `pipe` bodies (in a `pipe` it asserts the value's inferred stage σ);
it is rejected in `comb`, where every value is by definition at cycle 0.
Inside a `mod`, register state is read via bare variable references
(current value); the next-state value is exposed by naming it as a `wire`,
and prior-cycle values via `delay[n](x)`.

`mod` blocks naturally use `reg` for persistent state across cycles. A
single `mod` can both orchestrate pipeline stages with explicit timing and
maintain stateful elements like accumulators or counters.


```pyrope
// Define primitive components with 'pipe'.
pipe mul(a:U16, b:U16) -> (c:U32) { c = a * b }   // bare; caller picks latency via stage
pipe add(a:U32, b:U32) -> (c:U32) { wrap c = a + b } // bare; caller picks latency via stage

// Define the composite mod that orchestrates the primitives.
mod multiply_add(in1:U16, in2:U16) -> (out:U32@[4]) {
    // Stage 1: run mul over 3 cycles. tmp lands at cycle 3.
    stage[3] tmp = mul(a=in1, b=in2)

    // Stage 2: to add 'in1' to the result we must align it with 'tmp'.
    // Insert 3 flops of pure delay.
    stage[3] in1_d = in1

    // Stage 3: both inputs to 'add' are aligned at cycle 3.
    // The adder takes 1 cycle, so the final output is at cycle 4.
    stage[1] out@[4] = add(a=tmp@[3], b=in1_d@[3])
}
```

The two mechanisms catch different classes of bugs:

* `stage[N]` makes the pipelining contract explicit at every declaration
  site. The number `N` is the **latency of the RHS call**, not an absolute
  cycle.
* `@[N]` on uses and on declarations catches alignment mismatches at compile
  time — both "the input I'm using isn't at the cycle I expected" and "the
  output doesn't land at the cycle I promised". The number `N` is the
  **absolute cycle** counted from the enclosing module/pipe inputs.

Use the empty forms (`stage[]`, `x@[]`) when you deliberately want to skip
one of those checks — for instance during exploration, or when the cycle
budget is determined elsewhere and you don't want the local check to
constrain it. On a `mod` output declaration, `@[]` keeps the timing slot
with min and/or max set to `nil` — the contract exists but is
unconstrained, which is also how imported Verilog modules (no markings)
present their outputs. To turn off every timing check of a whole lambda,
`::[timecheck=false]` is the escape hatch (see
[timecheck](04b-attributes.md#timecheck-timing-check-escape-hatch)); it is
meant for generated code, not for idiomatic Pyrope.

```pyrope
mod example(in1:U16, in2:U16, in3:U32) -> (out:U33@[5]) {
    stage[3] res1 = mul(a=in1, b=in2)

    // in3 arrives at cycle 0; we need it at cycle 3 to mix with res1.
    // Introduce an explicit stage binding — no implicit alignment.
    stage[3] in3_d = in3

    stage[2] res2a@[5] = res1@[3] + in3_d@[3]

    out = res2a          // res2a is at cycle 5; out lands at the declared @[5]

    // error: res1 is at cycle 3, not 2
    // stage[2] bad@[5] = res1@[2] + in3_d@[3]

    // error: computed cycle is 5, not 4
    // stage[2] bad2@[4] = res1@[3] + in3_d@[3]
}
```

This syntax makes the required pipelining obvious and enforces it at compile
time, preventing bugs caused by mixing values from different cycles.

## Analogy: `pipe` and `stage` vs. software `async`/`await`

Readers familiar with software `async`/`await` will find the model similar:
`pipe` declares a lambda whose result arrives later (like an `async fn`
returning a future), and `stage[N]` at the call site consumes that future
after a specified number of cycles. The key difference is that Pyrope's
`stage[N]` is a **static, structural** specification — `N` is part of the
hardware contract and must be known at elaboration time — whereas software
`await` is dynamic suspension with runtime-determined latency. Also, `@[N]`
has no software counterpart; it is a hardware-specific type check for
multi-input cycle alignment.

The caller is never suspended. A [conditional call](#calling-a-pipe-conditionally)
starts one operation and returns at once; the bound variable plays the role of
the future, its `.[valid]` says whether a result arrived, and the statements
that read it are the continuation. The "outstanding requests" a software runtime
tracks are the valid bits of the stage flops. Dynamic latency and backpressure
belong to [fluid blocks](06d-fluid.md).

```mermaid
graph TD
    subgraph "Cycle 0"
        in1_0[in1]
        in2_0[in2]
    end
    subgraph "Cycle 1"
        m1(mul)
        in1_1(flop)
    end
    subgraph "Cycle 2"
        m2(mul)
        in1_2(flop)
    end
    subgraph "Cycle 3"
        m3(mul) --> a0[add]
        in1_3(flop) --> a0
    end
    subgraph "Cycle 4"
        a0 --> out[out]
    end

    in1_0 --> m1
    in2_0 --> m1
    in1_0 --> in1_1

    m1 --> m2
    in1_1 --> in1_2

    m2 --> m3
    in1_2 --> in1_3
```
