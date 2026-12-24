# Pyrope std lib

Like most languages, a standard library provides some common functionality around.

* The built-in `std` namespace is part of the language (it is not the `prp`
  library below). Every file sees it without an `import`:
  `std.clog2(x)` (Verilog `$clog2` semantics, comptime only), plus
  `std.readmemh(file)` / `std.readmemb(file)` for memory startup images. See
  [Built-in `std` namespace](13-stdlib.md#built-in-std-namespace).
* The `prp` library is Pyrope source shipped inside `lhd`. Import one module at
  a time: `const queue = import("prp/cursor")` gives typed positions in a
  circular queue, see [`prp/cursor`](13-stdlib.md#prpcursor). The methods for the
  basic types (`Unsigned`, `Signed`, `String`, `Bool`) and other utility code like
  fifos are not implemented yet (TBD, see [Standard Library](13-stdlib.md) and
  [Implementation status](15-tbd.md)).
