# Formal contracts

A contract states what a unit needs, what it guarantees, and how work moves
through it. `lhd formal verify` proves it, and the hardware is the same as
without it.

```bash
lhd formal verify Queue.prp Queue.verify.prp --top Queue
```

Contract clauses, tokens, claims per token, token-atomic state, protocols,
closed units, helper blocks, the sign-off run and the Lean files work today.
The features that do not are marked **TBD** where they are described and
listed in [Implementation status](15-tbd.md); [What is
implemented](#what-is-implemented) has the exact limits. The `rocket/pyrope2`
core of lhdsuite is a large example.

## Goal

Pyrope rejects many mistakes with structural rules: cycle alignment
([Pipelining](06c-pipelining.md)), the invalid-read check
([Variables](04-variables.md#reading-an-invalid-value)), the fluid rules
([Fluid blocks](06d-fluid.md#the-fluid-rules)) and the overflow rule
([wrap and sat](04b-attributes.md#wrap-and-sat-modifier)). Where a structural
rule cannot decide, there are two choices today: the code is rejected, or the
check is switched off. Nothing is accepted because it was proven.

| Mistake | Opt-out today | Checked form |
|---------|---------------|----------------------------|
| State read at a stage other than its home (missing bypass or stall) | `timecheck=false` | [token-atomic claim](#token-atomic-state) |
| Token lost, duplicated, or answered with the response of another | `fluidcheck=false`, or a hand-written monitor | [declared tokens](#declared-tokens) |
| A stage register written by hand that carries the wrong token | `timecheck=false` | [checked homes](#homes), [claims per token](#claims-per-token) |
| Two blocks that disagree on the protocol between them | a protocol monitor in simulation | [protocols](#protocols) |
| A unit used outside what it supports | `assume` deferred to a runtime check | [contract clauses](#contract-clauses) |
| Overflow, index out of range, zero divisor | `wrap` | [operator side conditions](#operator-side-conditions) (TBD) |

Pipelining is where most hardware mistakes are made, so most of the chapter is
[Tokens](#tokens): a claim about a pipeline has to be as short to write as a
claim about one cycle.

## What goes where

The work is split between the language and an external prover:

| | Contents | Checked by |
|---|----------|------------|
| **Pyrope** | `requires`/`ensures`, clauses on declarations, `token`, homes, claims per token, `protocol` | `lhd formal verify`; in a build, with a small budget, under `--set compile.formal.contracts=true` |
| **Lean** | an architecture specification and the proof that a core implements it, proofs for all values of a generic, unbounded models, liveness, any goal the solver cannot close | [Lean files](#lean-collateral) next to the design, in a separate run |
| **Reserved** | `spec`, `progress`, the `proof` namespace | not implemented; the words are [kept free](#reserved-for-later) and the work is done in Lean |

The test for where a claim is **written** is who needs it. A claim that the
compiler, a caller or the reader of an interface uses is written in Pyrope,
however long its proof takes. The compiler cannot accept a hand-written bypass
because of a claim it does not see, and a caller cannot rely on one. A claim
about the design as a whole, that no caller uses, is written in Lean.

How long a proof takes decides only where it is **proven**. The same `ensures`
on a divider may close in a second at 8 bits and be out of reach at 64. Changing
the width moves the proof from the solver to Lean, and leaves the design source
as it was.

Two consequences keep builds fast. No build waits for a proof: a goal over its
budget is left [open](#goals) and closed later. And the contract of a unit is a
wall: an edit behind it is [checked alone](#incremental-checking).

## Goals

!!! NOTE "In a build"
    A build proves the contract goals only when asked
    (`--set compile.formal.contracts=true`), with a budget of 10 s unless
    `formal.work_budget` says otherwise. Without it they are goals of
    `lhd formal verify`.

The compiler turns each check into a **goal**: a formula together with the
facts known where it stands (path conditions, proven `assume`s, `requires`
clauses, the `ensures` of the units it calls). It tries, in order, structural
rules, linear integer arithmetic, and the SMT engine of `pass.formal` and
`lhd formal verify`. The result is one of three:

| Result | In a build | At sign-off |
|--------|------------|-------------|
| **proven** | nothing to say | nothing to say |
| **refuted** | an error, with the counterexample replayed as a simulation testbench as today | an error |
| **open** | depends on the class of the goal, below | an error, unless proven in [Lean](#lean-collateral) or [waived](#waivers) |

There are three classes, by what an open goal can fall back on:

* **Side conditions** of an operator (the value fits, the index is in range). An
  open one is a compile error, as overflow is today, because the source has a
  fix: `wrap`, `sat`, or the missing fact.
* **Value goals** can be checked while the design runs: a user `assert`, a
  `requires` at a call site, the invalid-read check. An open one becomes a
  runtime check and a warning, the behaviour `assert` has today.
* **Contract goals** cannot be checked that way: every `ensures`, every
  token-atomic claim, and the goals a [declared token](#declared-tokens)
  generates. An open one is **deferred**: the build succeeds, and the report
  names it.

A deferred goal does not disappear. The report of every build lists the open
ones, `lhd formal verify` works on them with a larger budget, and a [sign-off
run](#the-sign-off-run) fails while one is left. This is
weaker than a compile error during development, and stronger than
`timecheck=false`, which turns off every timing check of a lambda and is never
revisited.

Three rules keep the results honest:

* **A result says what it rests on.** A goal proven with the `ensures` of a child
  that is still open is *conditional*, and the report names what is missing. It
  becomes unconditional when the child is proven, with no new work.
* **Hardware rests only on what is proven.** An optimization may use a proven,
  unconditional fact and nothing else. A deferred goal can leave a bug in the
  design. It cannot make the compiler add one.
* **A budget counts solver work, not time.** The same source gives the same
  result on a slow machine, a fast one or a loaded one.

## Contract clauses

A lambda may carry `requires` and `ensures` clauses after its output list.
Each takes one Pyrope expression, and a clause never names something inside
the body. It may mention:

* the ports;
* the generics of the lambda and their fields (`C.xLen`), and compile-time
  constants;
* a pure `comb` declared outside the lambda, applied to those. Such a helper is
  how a reference function is shared between units. Its definition is part of
  the contract, so changing it re-proves every unit and caller that uses it.

A clause is never synthesized, so it may use operators that would be too
expensive as hardware (a full multiply or divide as the reference for an
iterative unit). An operator means in a clause exactly what it means in design
code, and its side conditions still apply: a division in a clause needs its
own guard against a zero divisor. A signed `/` rounds toward zero, the
counterpart of the truncated `%`; it is fixed here, since a reference
function depends on it.

```pyrope
pipe[3] div(a:U16, b:U16) -> (q:U16)
  requires(b != 0)
  ensures(q == a / b, "quotient")
{
  q = a / b
}
```

* `requires(expr)` is proven by **each caller**, in the caller's context, and is
  a known fact inside the body. This is the difference from a body `assume`,
  which is proven where it stands.
* `ensures(expr)` is proven **once, inside the unit**, with its `requires` as
  facts. A caller may then use it as a fact about that call, without opening
  the unit. This is what keeps goals small: a parent reasons with the contract
  of a child, never with its body, and an edit to a body re-proves callers only
  when the contract itself changed.
* A `requires` at a call site is a value goal: a caller that cannot prove it
  gets a runtime check and a warning, and may not use the `ensures` of that
  call (prove-then-use, as for `assume`). A caller may be driven by inputs it
  cannot constrain, so it is never forced to pass a precondition up just to
  compile.
* An `ensures` is a [contract goal](#goals): the unit that states a guarantee owns
  it. While it is open, what a caller proves with it is conditional.
* At the top unit there is no caller. A `requires` there is an environment
  constraint, in force without a check and disclosed in every verdict like
  `assume_nocheck`. It is not an error, unlike a plain `assume` over the top
  inputs: a unit compiles unchanged as a top or as an instance, which is what
  lets every unit be verified on its own against its contract.

```pyrope
pipe[3] ratio(x:U16, y:U16) -> (r:U16)
  requires(y != 0)                  // passed up: the callers of 'ratio' prove it
  ensures(r == x / y)               // proven from the ensures of 'div'
{
  stage[3] r = div(a=x, b=y)        // goal 'y != 0': proven from the clause above
}

mod safe_ratio(x:U16, y:U16) -> (r:U16@[3]) {
  mut t:U16 = nil
  if y != 0 {
    stage[3] d = div(a=x, b=y)      // goal 'y != 0': proven from the path condition
    t = d
  }
  r = if t.[valid] { t } else { 0 }
}
```

`ensures(q == a / b)` in the divider compares an output of cycle 3 with inputs
of cycle 0. That is a [claim per token](#claims-per-token), the default inside
a `pipe`.

A `requires` may mention an output, as in `requires(not (push and full))` on a
FIFO. To keep the argument from being circular, the facts a caller may use to
prove the `requires` of a cycle are the `ensures` of the child for every
earlier cycle, and for the current cycle only those that mention no input
(`full == (items.len() == DEPTH)`). The unit proves an `ensures` of that kind
from the `requires` of earlier cycles alone, so it never depends on the
requirement it helps to prove.

The `requires`/`ensures` that were removed from the language were body
statements that generated no goal. The clause position is new, and so is the
rule about who proves what. The old form becomes an error that says where a
clause goes.

A clause may also stand on a declaration, where `self` names the value:

```pyrope
reg grant:U4 ensures(self#+[..] == 1, "onehot") = 1
```

It holds for every value the declaration takes. On a register it is an invariant,
proven from the initial value and each write. Its main use is a
[token-atomic claim](#token-atomic-state).

## Tokens

A **token** is one unit of work moving through a design: one call of a `pipe`,
one transaction on a fluid port, one instruction in a processor. Pipelining
mistakes are mistakes about tokens: values of two tokens combined, a state read
that misses the update of an older token, a response handed to the wrong
request, a token lost in a flush. This section lets a design name its tokens,
so that each of those is a one-line claim.

Three notions carry the section:

* a **point** is a place where a token is seen: a cycle of a `pipe`, a fluid
  port, a stage of a hand-written pipeline;
* a **home** ties a value to one point of one token;
* a **claim per token** is a verification statement whose operands are each
  read at their home, for the same token.

### Where tokens come from

| Source | Points | How a token moves |
|--------|--------|-------------------|
| `pipe[N]`, `stage[N]` | the cycles `0..=N` | one point per cycle, never held |
| inferred `fluid` body | its fluid ports and fluid stages | held by `.[retry]` |
| `token` declaration | named by the declaration | as the declaration says |

The compiler infers the first two. Code that manages its own registers and
handshakes has no token the compiler knows: a `mod` with valid/ready ports, a
raw fluid block, a pipeline staged by hand under `timecheck=false`. That is
most of a large design. A first trial annotated a Rocket tile. Of about 150
clauses nearly all related ports within one cycle, no claim crossed a stage,
and most of the state written for the contracts was a hand-built record of which requests were
outstanding. A declared token gives that code the footing inferred code has.

### Declared tokens

```pyrope
mod Queue<T, DEPTH=2>(offer:Bool, payload:T, take:Bool)
  -> (head:T@[], ready:Bool@[], valid:Bool@[])
  token items(
    req  = (valid=offer, retry=not ready, data=payload),
    resp = (valid=valid, retry=not take,  data=head),
    pair = order,
  )
  ensures[items](head == payload, "order")            // per token
  ensures(ready == (items.len() < DEPTH), "space")    // per cycle
  ensures(valid == (items.len() > 0), "available")
{
  // ...
}
```

A `token` declaration names a token, lists its points
in the order a token visits them, and says how a token travels between them.
It is a clause of a signature, where it speaks about ports and callers see it,
or a statement of a body, where it speaks about the registers of that body.

A point is a tuple:

| Field | Meaning | Default |
|-------|---------|---------|
| `valid` | a token is at the point this cycle | at a `stage` point, derived from the movement; required elsewhere |
| `retry` | the token stays; it leaves when `valid and not retry` | `false` |
| `drop` | the token at the point is discarded this cycle | `false` |
| `data` | the ports that belong to the token at this point, one or a tuple | none |
| `pair` | how a token gets here from the previous point | the `pair` of the declaration |
| `tag` | the tag of the token, for the `tag` rule | |
| `when` | only tokens that meet this condition as they leave the previous point come here; the others finish there | `true` |
| `stable` | a retried token stays, with the same values | `false` |
| `beats` | how many transfers the token takes at this point (a burst) | `1` |
| `port` | a fluid port that supplies `valid`, `retry`, `stable` and `data` | |

The vocabulary is the one of a [fluid value](06d-fluid.md#tokens-valid-and-retry).
A fluid port or fluid variable is a point as it stands, so
`token op(req, resp, pair=one)` is short for `req=(port=req)` and
`resp=(port=resp)`. The points of a token read like fluid values too:
`items.req.[fire]` is the cycle a request is accepted. The declaration comes
after the ports it names and before the clauses that name it. Inside a body, a
`token` statement and a clause on a declaration may name values declared
further down: both speak about the finished cycle, and generate no hardware.

A stage with no valid bit of its own is written `s1 = ()`: the compiler knows
when a token is there. When the design does keep a valid bit it is given in `valid`, and that
is what gets checked. `when` describes work that ends early or late: a load that
hits finishes at write-back, one that misses goes on to a point where its data
arrives.

```pyrope
token inst(
  id   = (valid=idValid,   retry=stallID, drop=flush),
  ex   = (valid=exValid,   drop=flush),
  wb   = (valid=wbValid,   drop=replay, tag=wbRd, data=wbData),
  late = (valid=lateWrite, pair=tag,    tag=lateRd, when=miss, data=lateData),
  pair = stage,
)
```

How a token gets from one point to the next is one of a closed set of rules:

| `pair` | Travel from the previous point |
|--------|--------------------------------|
| `stage` | the token is here in the cycle after it left; the point holds one token |
| `order` | tokens leave this point in the order they entered the first one |
| `one` | at most one token is between the two points |
| `tag` | the token is recognized here by its tag, in any order |

`stage` describes registers written by hand, with one valid bit per stage. The
other three say nothing about what lies between the two points. The `ordered`
attribute of a fluid lambda is the `order` rule.

A rule belongs to one hop, so one token can cross regions of different kinds.
An instruction of an out-of-order core is one token:

```pyrope
token inst(
  decode = (valid=decValid, retry=decStall),
  rename = (valid=renValid, retry=robFull, pair=stage, tag=robTail),
  done   = (valid=wbValid,                 pair=tag,   tag=wbIdx),    // any order
  retire = (valid=retValid,                pair=order),               // program order
  kill   = mispredict and self.after(done),
)
```

`kill` discards tokens wherever they are, between points included. Its
condition is evaluated for each token in flight, which `self` names: `self.pc`
is a value homed at its first point, and `self.after(p)` holds when it is
younger than the token now at point `p`. The condition says which tokens must
die. The branch mask or the pointer rollback that does it in hardware is what
gets checked: a killed token that shows up at a later point is a token nobody
is owed, and refutes the goals below. `drop` is the same thing for the one
token at a point. A point may not have `beats` in a token with `kill` or `drop`
(TBD).

The word before a parenthesis or a name decides: `token` and `protocol` are
[ordinary names](#reserved-for-later) everywhere else.

**Goals.** A declaration is checked, not trusted. It generates these
[contract goals](#goals):

* `stage`: a `valid` that is given matches what the movement implies (a token
  arrived from the previous point, or one was retried), and a retried token is
  never overwritten;
* `order`, `one` and `tag`: no token at the point without a matching one that
  left the previous point; for `one`, never two outstanding; for `tag`, no tag
  reused while it is outstanding;
* a point with `beats`: the token leaves with its last transfer, and the
  transfers of two tokens do not interleave there;
* a `stable` point: a retried token is still valid in the next cycle, with the
  same [homed](#homes) values. For a fluid port outside an inferred body this
  is the [protocol check](06d-fluid.md#protocol-checks). Its companion, that a
  consuming effect happens only on `.[fire]`, is TBD.

Whether every accepted token is delivered once, and only once, is therefore not
a claim to write over hand-built sequences: it is what `order`, `one` and `tag`
mean. A unit that discards tokens on purpose says so with `drop` or `kill`.

**Model.** Each `order`, `one` or `tag` hop has a model that clauses and
verification statements read and hardware cannot: the tokens owed at the point it
leads to. The compiler keeps it, and nobody writes one. For `order` and `one` it
is a sequence, oldest first: `items.len()`, and `items[0]` for the next to leave.
For `tag` it is a map: `len()`, `r in inst.late`, and `inst.late[r]`. It has the name of that point, `inst.late`, and a token with a single hop
lends it its own name, `items`. An entry holds the values homed at the earlier
points, as they were when the token left them. The transitions are fixed:
leaving the previous point adds, leaving this one removes, and a drop or a clear
removes. A caller therefore knows how the model changes from the signature
alone. A token that is at both points in the same cycle (a flow-through queue) is
matched in that cycle. A `stage` hop has no model.

**Clear and clock.** A token is state of its lambda. Its events are sampled on
the clock of the scope it is declared in, or on one of its own
(`token inst::[clock_pin=gated](...)`), and a
reset or a [clear](06d-fluid.md#clear) of the lambda empties it as it empties a
register. A dropped or cleared token owes nothing afterwards.

**Size.** The model of an `order` hop keeps at most 8 tokens in a proof, and
`token items::[max=16](...)` sets another number, up to 64. Holding more is a
refuted goal of the token (`capacity`), never a silent limit.

### Homes

A home says at which point a value belongs to its token.

* In a `pipe` and under `stage[N]` the home is the cycle. Stage inference
  computes it and `@[N]` checks it, as today.
* The `data` field of a point gives its ports their home, and a fluid port used
  as a point is the home of its payload.
* `@[t.p]` on a declaration of the body gives it a home at point `p` of the
  declared token `t` (`reg memData:U64@[core.mem] = 0`). A register is homed
  where it is read: the stage register between `ex` and `mem` is `@[core.mem]`.
  As any cycle, a home comes before the attributes: `reg x:U8@[t.p]:[debug] = 0`.
* A value computed from values of one home has that home. A constant, a port no
  point names and a register with no home have none, and mix with any.

The check is structural, with no solver, the way stage inference checks cycles,
so every build runs it. One rule does it: a value that mixes two homes is a
compile error (`home-mix`) where it is assigned to a homed declaration or to a
`data` port, unless it is a `Bool`, or carries a [clause of its
own](#token-atomic-state). Two homes differ only when a `stage` hop lies between
them, since a token may cross an `order`, `one` or `tag` hop in the cycle it
arrives. The check follows a value through unhomed names and `comb` calls, and
stops at any other instance. A register homed at a `stage` point takes values
of the previous point, or of its own (a hold).

A `Bool` is a decision by its type, and hazard, kill and valid logic compares
stages on purpose. `exValid = running and not killID` stays as it is. The
condition of an `if` is free for the same reason. An internal value named in
`data` gets its home there, whatever it was computed from: a write-back
multiplexer serves several points, and the claims check it.

Wiring a decode-stage register number into the write-back address is then an
error at compile time. A wrong decision is not caught here. It is caught by the
goals of the token and the claims below.

A lambda that declares a `stage` token for its registers therefore does not need
`timecheck=false`. Where that opt-out stays, for a module imported from Verilog,
its token can be declared in a [formal block](05-assert.md#formal-blocks) over
the existing registers. Homes are only names there, and a wrong value is caught
by a claim.

### Claims per token

`assert`, `assume`, `requires` and `ensures` take a token in a bracket:

```pyrope
ensures[items](head == payload, "order")          // the queue above
ensures[op](resp.tag == req.tag, "destination")   // a divider with: token op(req, resp, pair=one)
```

The statement holds **for every token** of that name. It is checked in each
cycle the token is at the latest point the expression mentions, and an operand
homed at an earlier point is the value it had in the cycle the token left that
point. So `head == payload` says that what a consumer sees, in every cycle a
packet is presented, is what was accepted for that same packet. With the
`order` rule that is first-in first-out order. The delays this needs exist in
the specification, never in the hardware.

* Every operand needs a home in the named token, unless it is a constant, a
  generic or a token model. A `debug` declaration gives a home to anything
  else (`const late@[core.wb]::[debug] = ...`).
* A state element read in such a statement means its
  [token-atomic value](#token-atomic-state). The state may be a [`debug`
  output](#models-of-state) of a child (`rf.regs[r]`).
* `t.last` is the last point a token visits, which `when` makes different from
  one token to the next. `inst.last.data` is the result of an instruction,
  whether it came at write-back or later.
* Inside a `pipe`, or a timed `mod` whose operands carry static cycle homes
  (`@[N]`), the static cycle token of the lambda is the default and the bracket
  is omitted. A contract of a `pipe` therefore says what the unit computes
  whatever its depth. That matters for `pipe[1..<4]` and for a bare `pipe`,
  whose latency is not known at the declaration, and it is the reference model
  the [`pipe` contract](06c-pipelining.md#the-pipe-contract) already defines.
  The claim holds for valid tokens only.
* With no token, in a `comb`, a `timecheck=false` lambda, or over `@[]` /
  cycle-0 operands of a `mod`, every operand is read in the current cycle. A
  statement about `.[valid]` itself is an observation of that cycle, which is
  how an unexpected token is caught.

In design code a cycle mix in data stays an error, and its message should say
that a claim belongs in an `assert`. The exceptions are those of
[Homes](#homes).

### Tokens across a call

A caller sees the tokens of a child's signature as it sees its ports. For an
instance `div` of a unit that declares `token op(req, resp, pair=one)`,
`div.op` is the model, `div.op.req.[fire]` is an event, and the per-token
`ensures` of the child are facts about each of those tokens in the caller.
`div.op.req.[valid]`, `div.op.len()` and `t in div.op` work the same way. Reading
the data of one token (`div.op[t]`) from the caller is TBD. The
processor of the trial kept a hand-written sequence of pending divider tags,
updated it on three events and asserted three properties over it, to know that
a response belonged to the instruction that asked. With a declared token that
is the contract of the divider, and the caller writes none of it.

A connection is where the assumptions of two units meet. The goals a signature
token generates are split by who controls the event: a goal on an input point
(a `stable` request) is a `requires`, proven by each caller, and every other
goal is an `ensures` of the unit. A producer that may withdraw a request,
connected to a consumer that needs it held, then shows up as an unproven
`requires` at the connection, with a counterexample, and not as a lost request
in a long simulation.

A token of a body is not visible to a caller, so an input it depends on needs a
clause in the signature. A core that writes a register when the cache answers a
missed load is right only if the cache answers loads that were asked for. Its
own token cannot prove that, and the counterexample is an answer out of nowhere.
The contract is a second token in the signature, over the ports of the cache:

```pyrope
token load(
  s0   = (valid=req.valid, retry=not cacheReady, tag=req.tag),
  s1   = (drop=req.kill),
  s2   = (drop=nack),
  late = (valid=respReplay, tag=respTag, pair=tag, when=not respHit),
  pair = stage,
)
```

### Token-atomic state

!!! NOTE "TBD"
    The claim works with a declared token. In a `pipe` or a staged `mod` with no
    token, as in the first example, it is not implemented.

The reference meaning of a token is **one token at a time**: a token reads the
state left by every older token, and its own updates are complete before a
younger token reads. Nobody writes this reference. For a `pipe`, a `fluid` and
a staged `mod` the compiler derives it from the body by erasing the stages. For
a declared token it is the order in which tokens left the first point.

Stage inference pins a state register to a home stage, so reading it at any
other stage is rejected. That rejection is right when the read is an
off-by-one, and too strong when the designer supplies a bypass or a stall. The
checked form is a clause on the declaration that holds the value:

```pyrope
pipe[2] bump(addr:U5, inc:U64) -> (sum:U64) {
  reg rf:[32]U64 = 0                   // state: read at stage 0, written at stage 1

  wire nxt:U64  = nil                  // stage 1: new value of the token one stage ahead
  wire addr1:U5 = nil                  // stage 1: its address

  // stage 0: this token's read of rf, bypassed from the token ahead
  const old ensures(self == rf[addr]) =
    if addr1.[valid] and addr1 == addr { nxt } else { rf[addr] }

  // stage 1
  addr1 = delay[1](addr)
  wrap nxt = delay[1](old) + delay[1](inc)
  rf[addr1] = nxt

  sum = nxt                            // stage 1; the compiler pads one flop
}
```

* A clause on a declaration is the `ensures` of a signature for one value, which
  `self` names. It is a claim per token, so the state it reads is the
  token-atomic one: `rf[addr]` with every older write in it.
* Only the initializer of such a declaration may take the raw read of the state
  and read any value that belongs to a token further along. No list of sources
  is declared. The declared value lands at the stage of the token that owns it
  (stage 0 here), and the bypass sources do not count as dataflow for stage
  inference. A wrong source shows up as a refuted goal with a counterexample. If
  the solver cannot decide, the goal is open and no sign-off passes with it.
* Without the first arm of the `if` the claim is refuted. The counterexample
  is two tokens with the same address on consecutive cycles: the second reads
  `rf` before the write of the first has landed.

In a `pipe` a raw read cannot exist without its clause, so there is nothing to
forget. With a declared token the registers have no inferred stage, so the report
lists every state element that a token both reads and writes and no claim
mentions.

The same claim works on a declared token, which is where bypass and interlock
logic is written by hand. This is the unit above with its stage registers and
a stall written out:

```pyrope
mod bump_hs(go:Bool, addr:U5, inc:U64, wait:Bool) -> (sum:U64@[], done:Bool@[]) {
  reg rf:[32]U64 = 0
  reg busy:Bool = false                  // a token is in ex

  token op(
    rd = (valid=go,   retry=wait, data=(addr, inc)),
    ex = (valid=busy, retry=wait, data=sum),
    pair = stage,
  )
  reg addr1:U5@[op.ex] = 0
  reg old1:U64@[op.ex] = 0
  reg inc1:U64@[op.ex] = 0

  mut nxt:U64 = 0
  wrap nxt = old1 + inc1                 // ex: the value this token writes

  const old ensures[op](self == rf[addr]) =   // rd: bypassed from the token in ex
    if busy and addr1 == addr { nxt } else { rf[addr] }

  sum  = nxt
  done = busy and not wait
  assert[op](old1 == old, "old_carried") // ex holds what this token read in rd

  if not wait {
    if busy { rf[addr1] = nxt }
    busy  = go
    addr1 = addr
    old1  = old
    inc1  = inc
  }
}
```

* The read, and so `old`, belongs to point `rd`, and the state is written by a
  token at `ex`. The declared value is right when it equals `rf[addr]` as left
  by every older token.
* A stall is the other way to meet the claim. A design with no bypass for some
  case retries the reading point until the older token has written. Only the
  value a token leaves with counts, so a case covered by neither a bypass nor a
  stall is the counterexample. A missing interlock and a wrong bypass are the
  same refuted goal.

The claim binds only the tokens that finish:

> For every token that finishes, the claim holds with the state it reads taken
> as all the older tokens that also finish leave it.

A token finishes when it leaves the last point that every token visits, the last
one with no `when`. What an older token still writes at a later point counts as
its write, so a register waiting for a missed load is not readable, and the
interlock that enforces it is part of what the claim checks.

A token that read a stale value and is then killed owes nothing. So a replay is
a third way to meet the claim, next to a bypass and a stall, also when the kill
comes cycles after the read. A load that runs ahead of an older store and is
squashed when the addresses turn out equal is the same case, and
`const ld ensures[op](self == mem[addr]) = ...` is the claim for a store queue that
forwards. This is about one stream of tokens: the memory ordering seen between
cores is outside of it.

Two things keep the claim meaningful:

* That *no killed token has written the state* is a goal of its own. The claim
  alone would miss a wrong write that nobody reads. A design that writes early
  and rolls back needs a proof in Lean over the committed state.
* Older and younger must be settled when a token finishes, so the hop to that
  point is `stage`, `order` or `one`, not `tag`.

The compiler tries a cheaper sufficient form first: the value is right when the
token leaves the reading point, and a kill takes every younger token with it.
Most in-order pipelines meet that, and its counterexamples are short. Only when
it fails is the claim checked at the last point.

A processor pipeline has the same shape with more points. Its carry and
forwarding claims are per-token claims, written next to the registers
(declarations omitted):

```pyrope
token core(
  id  = (valid=idValid,  retry=stallID, drop=flush),
  ex  = (valid=exValid,  retry=stallEX, drop=flush),
  mem = (valid=memValid),
  wb  = (valid=wbValid),
  pair = stage,
)
assert[core](wbRd == memRd, "rd_carried")                        // one token, two stages
assert[core](memReady implies wbData == memData, "early_data")   // what mem forwards is what wb writes

const rs1 ensures[core](usesRs1 implies self == rf[idRs1]) =
  if   exValid  and exRd  == idRs1 and exReady  { exData }
  elif memValid and memRd == idRs1 and memReady { memData }
  elif wbValid  and wbRd  == idRs1              { wbData }
  else                                          { rf[idRs1] }
```

The cases the bypass does not cover, such as a load still in `ex`, must be
covered by `stallID`, and the claim on `rs1` is what checks that they are. The
condition in it matters: an instruction with no first operand reads anything.

The declaration may also stand at a later point than the read. A core that picks
the source in decode and takes the value in execute puts the clause on the value
in execute, where it exists, and says nothing about the encoding of the
selector.

Later, a register or memory may instead declare a **policy** and let the
compiler write the initializer, which satisfies the same claim by construction:

```pyrope
reg rf:[32]U64:[forward=true] = 0      // placeholder attribute
const old = rf[addr]                   // the compiler inserts the bypass
```

This mirrors the split between an inferred `fluid` body and a raw one
(`fluidcheck=false`). The hand-written form comes first, because it is the one
that checks designer-written logic.

## Protocols

Two large blocks fail at the connection, where each side assumed something the
other did not promise. A `protocol` writes the contract
of a connection once. It is a signature with no body, written from the side of
the unit that serves the request, with the clauses any signature has. Its ports
are [points](#declared-tokens), so they need no type:

```pyrope
pub protocol tl_ul<DW>(a) -> (d)
  token tx(
    req  = (port=a, beats=beats<DW>(data=a.opcode < 4, size=a.size)),
    resp = (port=d, beats=beats<DW>(data=d.opcode == 1, size=d.size)),
    pair = tag,
  )
  requires[tx](a.address & ((1 << a.size) - 1) == 0, "aligned")
  ensures[tx](d.opcode == answer(a.opcode) and d.size == a.size, "answers")
```

A unit says which side of it its ports are. A fluid port is a point as it
stands. Separate valid, ready and payload ports are put together in place, with
the fields of a point, so an interface that came from Verilog needs no wrapper:

```pyrope
mod sram(a:TlReq<32, 64, 4>) -> (d:TlResp<64, 4>)
  serves bus = tl_ul<DW=64>(a, d)
{ /* ... */ }

mod dma(aReady:Bool, dValid:Bool, dBits:TlD) -> (aValid:Bool@[], aBits:TlA@[])
  uses mem = tl_ul<DW=64>(
    a=(valid=aValid, retry=not aReady, tag=aBits.source, data=aBits),
    d=(valid=dValid, tag=dBits.source, data=dBits))
{ /* ... */ }
```

* `serves` adds the clauses to the signature as they are. `uses` adds them
  mirrored: what the server requires, the user must ensure, and what the server
  ensures, the user may rely on. The goals of the token are
  split by who controls the event, as in
  [Tokens across a call](#tokens-across-a-call): the user owes stable requests
  and tags that are not reused.
* Both sides prove their half alone. Connecting a user and a server of the same
  protocol with the same generics needs no solver: every `requires` is the
  other side's proven `ensures`. Two different protocols on one connection
  leave the `requires` as ordinary goals.
* A crossbar serves the protocol on some ports and uses it on others, with one
  name for each (`in0.tx`, `out1.tx`). Its own clauses relate those tokens.
* A burst is one token, so a truncated or interleaved one is a refuted goal of
  `beats`. A credit link is a clause over the model of the token,
  `ensures(credits + tx.len() == MAX)`, which a flush that leaks a credit breaks.

There is no second contract language here. A protocol can say what a signature
can, and nothing else.

A protocol is also a [wall](#incremental-checking) between two teams. Each side is
checked against it with the other side absent, so a cache and a core can change
on their own as long as the protocol does not.

A protocol says that nothing wrong is answered. It does not say that an answer
comes, since that needs [`progress`](#reserved-for-later). Two units that wait for
each other can both meet it.

## Models of state

Some contracts cannot be stated over ports alone. The `ensures` of a register
file needs the values that were written. The work a unit has outstanding is
covered by a [declared token](#declared-tokens); for the rest, a unit keeps a
model in [`debug`](04b-attributes.md#debug-attribute) state, which runs in
simulation and is removed at synthesis. An output may be
`debug` too, so a contract can mention the model and a caller can read it in its
own claims:

```pyrope
mod regfile(wen:Bool, waddr:U5, wdata:U64, raddr:U5)
  -> (rdata:U64@[0], reg regs:[32]U64@[0]:[debug] = nil,
     reg written:U32@[0]:[debug] = 1)
  // a register has no value before its first write; x0 always has one
  ensures(written#[raddr] != 0 implies
    rdata == (if raddr == 0 { 0 } elif wen and waddr == raddr { wdata } else { regs[raddr] }), "read")
{
  reg words:[31]U64 = nil                 // x0 has no storage

  if wen and waddr != 0 {
    words[waddr - 1] = wdata
    regs[waddr] = wdata                   // the model
    written#[waddr] = 1
  }
  rdata = if raddr == 0 { 0 } elif wen and waddr == raddr { wdata } else { words[raddr - 1] }
}
```

The model is written for the reader, and the storage is free to differ. The fact
that ties them is a helper, written in a
[formal block](05-assert.md#formal-blocks) in a sidecar file:

```pyrope
formal regfile.storage {
  mut dut = regfile
  for r in 1..<32 {
    assume(dut.written#[r] != 0 implies dut.words[r - 1] == dut.regs[r], "bank")
  }
}
```

It is proven before it is used, and once proven it is a fact for every goal of
that unit. A block with an `assume_nocheck` keeps its helpers to itself.

A `debug` output is not a hardware port. It takes no wiring and is skipped by
tuple destructuring and by the unwrapping of a single output. A model that needs
unbounded data, such as every address ever written, is written in Lean.

## Operator side conditions

!!! NOTE "TBD"
    The overflow rule uses range analysis only today.

Some operators are only correct under a condition: the value fits its typed
destination, an index is inside its array, a shift amount is inside the width,
a divisor is not zero, a cast lands on an enum entry. The rule is the one Pyrope
has today, with more facts behind it: the prover sees path conditions, `requires`
clauses and proven `assume`s. What cannot be proven is still a compile error,
fixed by `wrap`/`sat` or by stating the missing fact.

```pyrope
reg digit:Unsigned(max=9) = 0
if digit < 9 {
  digit = digit + 1         // fits: proven from the path condition, no 'wrap'
}
```

In addition the compiler reports every `wrap` and `sat` it can prove is never
exercised. Such a modifier can be deleted, and the plain assignment keeps its
check. Every `wrap` that remains is then one the compiler could not rule out.

## Incremental checking

Verification is run after every edit only if it costs about what the edit
costs. The contract is what makes that possible.

**The unit of work is a lambda specialization.** It has two parts:

* its **interface**: the ports, generics, `requires`/`ensures`, `token` and
  `protocol` clauses, and `debug` outputs;
* its **body**: everything else.

**A unit with clauses is closed.** A proof about a caller sees the interface of
a child and never its body, even when looking inside would help. The proof then
cannot depend on something the child did not promise. A `comb`, or any child with
no clauses, is open: its body is its contract. So a design with no clauses works
as it does today, and each contract added is one more place where work stops
spreading. A unit that means nothing to the claims of its callers can be closed
with a contract that says nothing: `ensures(true, "closed")`.

A unit stays open when its contract is not only about ports: an output in
[`debug`](04b-attributes.md#debug-attribute) state, a `serves` or `uses`, a `ref`
argument, a `Clock` or `Reset` output, or a clause that reads a register of the
body. `--set formal.closed=false` opens all of them, which tells a contract that
is too weak from a bug.

**No side of the wall proves itself.** An `ensures` is a fact for the callers in
the cycles where every `requires` of the unit holds. A caller that breaks a
`requires` cannot use the result it was promised to show that it did not. The
clauses are claims about the cycles after reset, so neither side may count on the
other during reset: a register that captures a child's output while reset is
active holds any value.

**Everything is keyed by content.** The digest of a goal covers its formula, the
body of its own unit, the bodies of the open units and types it uses, the
*interfaces* of the closed units it calls, and the version of the checker. File
names, line numbers and comments are not in it. A stored result is used only
while its digest matches.

| Edit | What is checked again |
|------|-----------------------|
| comment, layout, moved line | nothing |
| the body of a closed unit | the goals of that unit |
| an `ensures` or a `token` of a unit | that unit, and the goals of its direct callers |
| a `requires` | the same: the unit has a new fact, the callers a new goal |
| an open `comb`, or a type | the units that use it |
| a generic, at one instance | that specialization, and its callers |
| a `protocol` | the units that serve or use it, not the connections between them |

The work stops as soon as something comes out the same. A caller that is checked
again and keeps its own interface does not disturb the callers above it.

* **Goals are independent**, so they run in parallel, and one that runs out of
  budget costs the others nothing.
* **An open goal is remembered too**, with its budget. The next build does not
  spend that budget again on the same digest.
* **A sign-off run starts from an empty store.** A wrong key would make a stale
  "proven" look like a fresh one, and the run that decides does not take that
  risk.
* **The report counts**: goals checked, reused, conditional and open, and the
  time spent. After an edit to one unit of a core, the goals checked should be
  about the goals of that unit. That is the number to watch; there is no
  measurement of it yet.

`lhd formal verify --workdir` does this: it reuses a verdict per property, keyed
by the logic the property depends on
([Incremental re-verification](../livehd/07-formal.md#incremental-re-verification)),
and that logic ends at the contract of a closed child. A run covers the top and
every unit under it. The closed ones are proven beside their contract, on any
input the contract allows.

**Changing the latency of a unit** is the edit that hurts most without this. A
unit behind a handshake is seen through its clauses. It is proven again, alone,
and its callers are not touched. A result taken with `stage[N]` moves values in
the caller, so there stage inference and the token goals run again, and a stall
that was not extended is a counterexample a few cycles long that names the two
tokens.

## Lean collateral

Lean is where the long work goes, outside the design source. A Pyrope file is the
same whether a goal was closed by the solver, by Lean, or is still open. No
Pyrope syntax refers to a proof.

**What LiveHD exports.** `lhd formal verify --emit-dir lean:DIR` writes two files
for the top, following the same wall:

| File | Contents | Changes when |
|------|----------|--------------|
| `<Unit>_Lgraph.lean` | the model of the unit: input, output and state records, a next-state and an output function ([Exporting to theorem provers](../livehd/07-formal.md#exporting-to-theorem-provers)) | its body, or the contract of a child, does |
| `<Unit>_Goals.lean` | one statement per goal, by name, over every run from reset | the same |

A closed child is not in the model. Its outputs are free inputs, and its contract
is a condition on the run, next to the `requires` of the unit. So each closed
unit is exported on its own, with `--top`, and an edit inside a child does not
touch the files of its callers. A plain `assume` is a goal too; only
`assume_nocheck` is given. The comment on each statement says what the solver
made of it.

**Names are the link.** A goal is named `kind.name` under its lambda, from the
source: the message of a clause (`MulDiv.ensures.result`), the declaration that
carries a claim (`bump.ensures.old`), or the token and its rule
(`Queue.token.items.order`). A goal with no name of its own gets a number, and
the report marks it as fragile. A theorem that proves the statement of a goal
closes it. File and line are never part of a name, so an unrelated edit breaks no
proof.

```lean
-- Proofs.lean, written by hand or by an agent
import ct_Goals
open Goals.Model ct_Lgraph

theorem ct.small : Goals.ct.small := by
  intro i s n hn run
  ...                                  -- induction over `after i s n`
```

**A library (TBD).** Proofs about pipelines repeat the same steps, so those belong in
one library, proven once: what each token rule means (`stage`, `order`, `one`,
`tag`), how two hops compose, the step from a token-atomic claim to "the
pipeline equals one token at a time", refinement of an architecture by a
pipeline, and a decreasing measure as an argument for progress. A design proof
should mostly choose a theorem and supply an invariant.

**What to prove there:**

* **An architecture.** The specification of an instruction set is a Lean function,
  one instruction per step. The claim is that the tokens which leave the
  write-back point of `inst`, in order, are the steps of that function. The
  exported token is what makes it short to state: stalls, bubbles and killed
  instructions are not in the list. The local claims of the core (bypass,
  scoreboard, the contracts of the cache and the divider) are used as facts.
* **All values of a generic.** The compiler checks each specialization. A theorem
  over every `W` or `DEPTH` closes the goal for each of them.
* **Something always happens.** A core that retires nothing agrees with every
  specification, so a refinement proof needs a progress proof next to it.
* **A goal that is too hard for the solver**, such as a wide multiplier.

**What not to prove there.** Finite bit-vector facts are the solver's work. Within
Lean, `bv_decide` does the same; it trusts compiled code beyond the Lean kernel,
which the report says. Hand proofs are worth their cost for induction,
composition and unbounded data.

**A proof is accepted** when Lean checks it and it uses no axiom but the three of
Lean itself (`propext`, `Classical.choice`, `Quot.sound`). `--set
formal.proofs=Proofs.lean` runs that check. The statements are written again from
the design in every run, so a proof of what a goal used to say does not
compile. The compiled file is replayed through the Lean kernel and judged by a
separate program, so nothing the proof file defines takes part in the check. One
with a `sorry` is not a proof. One that uses compiled code (`native_decide`)
counts if that code gives the same answer again, and the sign-off names it as
trusted. `lean` and `leanchecker` have to be installed, and `LEAN_PATH` has to name the build of `formal/lean` in LiveHD.

Lean is the first backend because LiveHD already exports to it. The statement of a
goal is kept in a small neutral form (integers, booleans, bit vectors, tuples,
arrays, sequences, an initial state and a step), so another prover can be added
if there is a reason to. Its proofs would be written again.

### Waivers

A goal may be accepted without a proof by name, with a reason, in the file given
by `--set formal.waivers=FILE`. Each line is a goal, its digest and the reason:

```
Queue.token.items.order 3508948b413a98ab  bursts are checked in simulation
```

A failed sign-off prints the line to add for each goal that is left. A waiver is
listed in every sign-off. It stops working when the logic under its goal
changes, and it never covers a goal that was refuted. An open goal has no logic
of its own yet, so its waiver lasts until the file, or one it imports, changes in
more than comments and layout. It replaces reaching for
`timecheck=false`.

### The sign-off run

`lhd formal verify --set formal.signoff=true` is the run that decides. It starts
from an empty store, and fails unless every goal is proven, by the solver or in
Lean, or waived:

```
sign-off: 'cu1.cu1' PASS
  claim    9413ee6e5f4e4202
  goals    8: 8 proven, 0 waived, 0 left
  trusts   checked to cycle 7 only: cu1.ensures.odd, mulbox.token.op.order, ...
```

The same account is written to `signoff/signoff.json` under `--workdir`. A goal
that never reached the solver is left, and a contract whose instances were all
removed, because no output of the design reads them, is listed as not checked. The
run takes every goal, so it refuses `formal.goal`. A goal
proven up to a bound passes, and is listed as such. A gate that wants a proof of
every cycle asks for an empty `trusted` list.

## Reading the result

A person reads the claims and a short account of what was taken on trust. The
design and its proofs may both be written by a program.

**What was claimed.** The report carries a digest of the statements that define
correctness for this run: the clauses of the top signature and the protocols it
uses. A review fixes that digest, and a
later run that weakened a clause shows a different one. The clauses of inner
units are not part of it: they are proven, so a wrong one can only make a proof
fail.

**What was trusted.** Every verdict comes with one list of what it rests on that
was not proven:

* goals still open, and what is conditional on them;
* waivers, and each `assume_nocheck`;
* the `requires` clauses of the top unit;
* value goals left to a runtime check, and goals checked only up to a bound;
* lambdas under `timecheck=false`, `validcheck=false` or `fluidcheck=false`, and
  modules with no source;
* what a token read from a cell declared `= nil` that nothing had written;
* contracts of units that no output of the design reads;
* compiled code that a Lean proof relied on.

An empty list and the reviewed digest is what an automated gate can ask for. The
top `requires` are listed because a constraint that is too strong proves
anything. One that no input meets is the vacuity error of today, and a token that
can never enter under the constraints is reported the same way.

**What to do next.** A goal that is not proven is one of four cases:

| Case | What is known | Usual fix |
|------|---------------|-----------|
| refuted | a run from reset breaks the goal; the trace names the tokens involved | the design, or the claim |
| not inductive | no failure up to the bound, but a step from some state breaks it; the state is shown | a helper `assume` if that state cannot be reached |
| contract too weak | it fails with the contract of a child and holds with its body | an `ensures` of that child |
| undecided | the solver ran out of its budget | split the goal, or prove it in Lean |

The second case is not proof that the design is right. The state shown may be
reachable after more cycles than the bound.

**What remains trusted** is the translation from Pyrope to a goal and to Lean, the
solver where a goal has no Lean proof, and Lean itself. The
equivalence checks LiveHD runs between its own stages cover the step from the
checked design to the netlist.

The structural rules are worth one proof of their own, done once in Lean over a
small core calculus: that stage inference, the valid chain, the fluid rules, the
token rules with their goals, and [closed units](#incremental-checking) are
sound. Well-staged code then needs no goal per design.

## Reserved for later

These could move into Pyrope if the Lean route shows that they are needed often.
Until then the words are reserved, with an error that says "reserved, not
implemented", and the work is done in [Lean](#lean-collateral). Any syntax shown
is a sketch.

| Word | Intended meaning | Until then |
|------|------------------|------------|
| `spec` | a lambda kind where one call is one architectural step, stepped by a token: `isa[dut.inst.wb](...)`. It would also run as the reference model of a `test` | a Lean function, and a refinement theorem over the exported token |
| `progress` | a bound on how long a token may take: `progress[op](within=66, except=...)`, and a check that units do not wait for each other in a cycle | a Lean theorem with a decreasing measure; a timeout in simulation |
| `proof` | proof-only state (`::[proof]`) and unbounded types (`proof.seq`, `proof.map`, `proof.set`) | `debug` state for finite models, Lean for the rest |

A **refinement type**, a predicate on a type beyond its range
(`type OneHot4 = U4 requires(self#+[..] == 1)`), is also left for later. It needs
no new word. Until then the predicate is written as a clause on the declaration
or the port.

**How the words are reserved.** No word of this chapter is a keyword. `requires`,
`ensures`, `token`, `protocol`, `serves` and `uses` are special only where a
clause, a statement or a top-level declaration starts, and only when what follows
fits one, so `token = x1` and `const ensures = 3` are ordinary code. `spec` and
`progress` will follow the same rule. `proof` is reserved as a built-in
namespace, like `std`, and as an attribute name.

## What is implemented

The compiler reads all the syntax above. It checks the names, the points and
their fields, the rules a token names, and the shape of every claim. Then it
takes the contract out: the hardware is the same as without it, and `debug`
outputs that only the contract reads are gone too. The [home check](#homes) runs
in every build. The goals run in one only on request.

`lhd formal verify` turns the contract into goals, named as in
[Lean collateral](#lean-collateral) without the lambda (`ensures.order`,
`token.items.capacity`), and proves them with the engine that already proves an
`assert`:

| Part | State |
|------|-------|
| `requires`, `ensures`, clauses on declarations | proven for a `mod`, a `comb`, a `fluid` and a `pipe`. A `requires` is a disclosed constraint at the top and an obligation at an instance |
| `token` with `stage`, `order`, `one` and `tag` hops; `drop`, `when`, `stable`, `beats`, `kill`; fluid ports as points; its models | proven, in a signature or a body |
| claims per token | proven. An operand with no home is an error (`claim-home`) |
| [token-atomic state](#token-atomic-state) | proven for a declared token and one state element. Not for state written before the claim has its operands, nor in a token with `beats` |
| `protocol`, `serves`, `uses` | proven, for wires grouped in place. A `comb` the protocol calls is `pub` |
| `formal` blocks as helpers | a block about a lambda with a contract, and with no `assume_nocheck`, is proven and then used |
| [homes](#homes) | checked in every build |
| tokens and `debug` outputs of a child, read by its caller | work, except the data of one token (`div.op[t]`) |
| [closed units](#incremental-checking), [waivers](#waivers), [sign-off](#the-sign-off-run), [Lean files](#lean-collateral) | work |
| `beats` with `drop` or `kill`, `t.last` | open |
| [operator side conditions](#operator-side-conditions) from path conditions, a generated bypass, token-atomic state with no declared token, the Lean library | not implemented |

An open goal is a warning with its name and reason
(`` open goal: `Queue.token.items.*` is not checked ``), is never counted as
proven, and fails a sign-off. A result that uses the contract of a unit that is
not proven says `CONDITIONAL on`, and names the goal.

Three things the first large example, a RISC-V core, taught:

* The register file has no value at reset. A claim that reads a cell declared
  `= nil` takes it to hold what the token read, until its first write. Two reads
  of such a cell are not compared, so the sign-off lists it as trusted.
* A claim that covers a whole core is expensive. Closing the units it does not
  depend on halved its logic. It is still decided only for the first cycles
  after reset.
* A counterexample inside a caller may only mean that a contract is too weak. Run
  it again with `formal.closed=false` before changing the design.

For a `tag` hop the proof follows one arbitrary tag, which covers all of them.
A claim that is assumed, or that indexes the model, needs the values of every
tag and costs more.

## Open points

* **Splitting one token.** A load that looks up the TLB and the cache at the same
  time is one token in two places. Today the parts are tokens of their own, tied
  to the parent by a tag. A `fork`/`join` rule would say it directly.
* **Several tokens at one point.** A superscalar stage holds more than one. A
  point could be an array of lanes, the older token in the lower lane.
* **Values of a burst.** A claim on a point with `beats` needs a way to name the
  data of one transfer.
* **State written early and rolled back.** A renamed register file writes
  before a token is known to finish. The token-atomic claim does not cover it.
* **Closed units and existing asserts.** Adding a first `ensures` to a unit closes
  it, and an `assert` in a caller that was proven by looking inside may become
  open. The report says "contract too weak" and names the child. Whether that is
  enough help is to be seen.
* **The budget.** How much solver work a build may spend per goal has to be
  measured on real designs.

Spelling not settled, since the feature is not implemented:

* `t.last`;
* the policy attributes for a generated bypass or stall (`forward` in the
  example);
* the names in the Lean library.
