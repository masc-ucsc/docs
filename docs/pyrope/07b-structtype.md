# Structural Typing


Pyrope uses structural typing somewhat simular to other languages like
Typescript, but there are some difference simplifications like not references,
everything is passed by value, no union types.



## Type check


The `x does y` checks that `x` provides all the structure required by `y`, and
maybe more. In type system syntax, `x` is a subtype of `y`, or `y` is a
supertype of `x`. For tuples, this means every required field in `y` must be
available in `x`; extra fields in `x` are allowed.


Using the typical `Animal`, `Dog`, `Greyhound` set of tuples, `Dog does Animal`
and `Greyhound does Dog`, but `not (Animal does Dog)`.

Dealing with tuple assignments `y = x`, a compile error is generated unless the
type system satisfies `y does x` or an explicit type conversion is provided.
The basic behavior of `does` is explained in [Type
equivalence](07-typesystem.md#type-equivalence).

```pyrope
const Animal = (
  mut legs:Signed = nil,
  mut name = "unnamed",
  comb say_name(self) -> () { puts(self.name) }
)

const Dog = (...Animal,
  comb init(ref self) { self.legs = 4 },
  comb bark(self) -> () { puts("bark bark") }
)

comb bird_init_default(ref self)           { self.legs = 2 }
comb bird_init_animal(ref self, a:Animal)  { self.legs = 2; self.name = "bird animal" }

const Bird = (...Animal,
  mut seeds_eaten:Signed = nil,
  const init = [bird_init_default, bird_init_animal],
  comb eat_seeds(ref self, n) { self.seeds_eaten += n }
)

const Greyhound = (...Dog, // also extends Dog
  comb race(self) -> () { puts("running fast") }
)
```

```pyrope
mut a:Animal = nil
mut b:Bird = nil
mut d:Dog = nil

d = a       // error: 'a does d' is false
b = Bird(a) // OK, explicit conversion calls the Bird init for Animal

mut b2:Bird = a // OK, same conversion init at construction

a = d // OK, 'd does a' is true
a = b // OK, 'Bird does Animal' is true
```

When the `x` in `x = y` is an integer basic type, there is an additional
check to guarantee that no precision is lost. There is a single integer type
(`Signed`, of unlimited precision); widths such as `U16` and `U32` are just
range constraints on that one type. The `does` operator uses
the range-superset rule (`a does b` ⇔ `a.max >= b.max and a.min <= b.min`), so
`U32 does U16` is true but `U16 does U32` is false. The `x = y` assignment is a
separate check: it may still fail if the right-hand side can not be proven to
fit in the left-hand side. Otherwise, an explicit `wrap` or `sat`
statement-level prefix must be used.


### Typed `self` in methods

A method with a typed receiver (`self:T` / `ref self:T`) checks
**`receiver does T`** at every call site — a structural check, never
strict equivalence:

* every field of `T` must exist on the receiver with the same name
  (recursively for tuple fields), and the scalar kinds
  (integer/`Bool`/`String`/tuple) must match;
* an integer field's declared range on the receiver must be a SUBSET of
  the range declared in `T` (`U8` receiver field satisfies a `U32`
  declared field, not the other way around — no precision can be lost
  through the method's view of the receiver);
* extra receiver fields are fine (a superset receiver passes).

```pyrope
type T1 = (mut a:U32=nil, mut b:String="")
type T2 = (mut b:String="")
type T3 = (mut a:U32=nil, mut b:String="", mut c:Bool=false)

comb set(ref self:T1) { self.b = "set" }

mut x2:T2 = nil
mut x3:T3 = nil

x3.set()  // OK:    T3 does T1 (extra field c is fine)
x2.set()  // error: T2 lacks field `a` → `x2 does T1` is false
```

The error names the first failing field (e.g. ``missing field `a` `` or
``field `a` range exceeds declared``). The `does`-check applies to `self`
only; the remaining arguments follow the normal
[argument rules](06-functions.md). Note that the `self` dispatch check uses the
subset direction — receiver range ⊆ declared range (a receiver field may be
narrower than the declared field) — which is the opposite of the `does`
operator's superset rule (`a does b` ⇔ a's range ⊇ b's).

The same rules of assignments exists for arrays. In Pyrope, arrays can be
mutable, but they can never be passed by reference. This means that the typical
issue of mutable containers can not exists.


```pyrope
mut a_vec:[5]Animal = nil
mut b_vec:[5]Bird = nil
mut d_vec:[5]Dog = nil

a_vec[0] = d    // OK, d is a Dog
a_vec[1] = b    // OK, b is a Bird

d_vec[0] = d    // OK  'd does d'
d_vec[0] = g    // OK  'g does d' (g is a Greyhound)
d_vec[0] = b    // error: a Bird does not 'does' a Dog
d_vec[0] = a    // error: an Animal does not 'does' a Dog

b_vec[0] = Bird(d)  // OK, explicit conversion at construction
b_vec[0] = Bird(g)  // OK, explicit conversion at construction
b_vec[0] = b        // OK, 'b does b'
b_vec[0] = Bird(a)  // OK, explicit conversion at construction

comb do_animal_vec(a_vec:[]Animal) -> (r:[]Animal) {
  r = a_vec
  r[0] = d  // OK `d does r[0]`
}

mut x = do_animal_vec(b_vec) // OK, b_vec is a :[]Bird
// not legal cassert(x does :[]Animal) // not :[]Bird
```

### Basic types

One of the complains about structural type system is that two types with
exactly the same tuple fields have the same type. In Pyrope, the field name
should match. Since every element is a type of one, read/writing a named tuple
of one does not need the field, and hence it allows to create different types:

```pyrope
const Age = (
  mut age:Signed = nil
)
const Weight = (
  mut weight:Signed = nil
)

cassert(not (Age does Weight))

mut a:Age = 3
cassert(a == a.age == 3)
const a0 = a[0]  // error: a named tuple has no positions

mut w:Weight = 100

const err = a == w // error: not (a equals w)
```


### Lambda


A way to classify a language is to look at the generics and lambda calls.
Languages can have type constraints or type classes. Type classes (Hakell,
Rust, Swift) specify the "consent" of argumetns or return types allowed for
lambda or generic. Type constrains (C++, typescript, Pyrope) constraints the
arguments or return types allowed. Pyrope follows a type constraint approach.

The following `f` method has no constraints on the input arguments. It can pass
anything, but constraints the return value to be an integer.

```pyrope
comb f(a,b) -> (r:Signed) { r = xx(a) + xx(b) }
```

The type can be inferred for arguments and return values. If the lambda
definition has no type constraints. A "different" implementation lambda exist
for each combination of inferred types. It behaves like if the the lambda were
inlined in the caller.


The constraints can be different per type, or share one generic type. There is
no constraint clause in the generic list, so the `f1` example binds `a` and `b`
to one generic `T` and asserts in the body that `T does Some_type_class`
(TBD: that body check does not fold yet, see
[Implementation status](15-tbd.md)).

```pyrope
comb f1<T>(a:T,b:T) -> (r:Signed) {
  cassert(T does Some_type_class)
  r = xx(a) + xx(b)
}
```


While performing assignments checks that the left-hand-side tuple fields are
fully populated (`x=y`) by checking that `y does x`. The same check happens for
the lambda calls, but the check is performed when a lambda is passed as
an argument.


For each lambda call (`ret_val = f(ad1=a1, ad2=a2)`), the type system checks
against the defined lambda (`f = comb(ad1:ad1_t, ad2)->(rd1:rd1_t, rd2)`). In
this case, each argument must satisfy its parameter type (`a1 does ad1_t`).
Notice that some of the inputs (`ad2`) have no defined type, so those
unspecified arguments always satisfy the type check.

The output tuple is also used in the type system (`ret_val.rd1 does rd1_t`),
the check is the same as in an assignment (`lhs does rhs`). In
overloading cases explained later, the return type could also be part of the
overloading check.



```pyrope
comb fa_t(a:Animal) -> () { }
comb fd_t(d:Dog) -> () { }

comb call_animal(a:Animal) -> () {
   puts(a.name) // OK
}
comb call_dog(d:Dog) -> () {    // OK
   d.bark()    // OK
}

comb f_a(fa:fa_t) -> () {
  mut a:Animal = nil
  mut d:Dog = nil
  fa(a)  // OK
  fa(d)  // OK, `d does Animal` is true
}
f_a(call_animal) // OK
f_a(call_dog)    // error: `fa_t does call_dog` is false

comb f_d(fd:fd_t) -> () {
  mut a:Animal = nil
  mut d:Dog = nil
  fd(a)  // error: `a does Dog` is false
  fd(d)  // OK
}
f_d(call_animal) // OK, `fd_t does call_animal` is true
f_d(call_dog)    // OK
```


In tuple comparisons, `does` and `==`, a tuple is either all named or all
unnamed (see [Tuples](03-bundle.md)). Named tuples compare by name and the
field position is not used, so `(const a=1, const b=2) does (const b=2, const
a=1)` is true. Unnamed tuples compare by position.


Lambda calls follow the same idea: the arguments form a named tuple, so they
bind by name and their relative position does not matter. An argument may
omit its name only under the [argument naming](06-functions.md#argument-naming)
exceptions.


A trailing `...x` captures the arguments left over after binding the fixed
parameters. For named calls, it holds a named tuple: access each captured
field by its call-site name. The fixed parameters remain required and keep
their declared type constraints.

```pyrope
comb m(a:Signed, y:Signed, ...x) -> (r) {
  r = a + y + x.extra
}

cassert(m(a=1, y=3, extra=2) == 6)
// m(a=1, extra=2)              // error: required y is missing
// m(a="1", y=3, extra=2)      // error: a must be Signed
```


For all the checks that are not function references, the `x does y`
check could be summarized as `x` is a superset of `y`. `x` has all the
functionality of `y` and maybe more. In a more formal compiler nomenclature `x does
y` applied to tuples is called a covariant relationship. It is covariant
because adding the same extra fields to both `x` and `y` keeps the semantics
(`((const foo=3,...x) does (const foo=3,...y)) == x does y`). This allows to extend the
tuple semantics and the relationship is preserved.


When `x` and `y` are in a lambda passed as reference to another lambda (lambda
reference), the relationship is not covariant but contravariant. `Dog does
Animal` is true, but `comb(x:Dog)->()` type `does` type `:comb(x:Animal)->()` is false. The
reason is shown in the previous example. The `comb(fd:fd_t)` can be called
with `call_animal` because the fields accessed by `call_animal` are only a
subset of `Dog` and hence if called inside `f_d` it can handle the `Dog` type.
The opposite is not the case.


Given a lambda passed as argument (`comb(x:comb(c:c_t)->(d:d_t))->(y)`), the
check when passing the lambda as argument to `x` a function like
`comb(w:w_t)->(z:z_t)`. In this case, the `comb(w:w_t)->(z:z_t) does
comb(w:c_t)->(d:d_t)` is a contravariant test for inputs and covariant for
outputs. This makes it equivalent to `(c_t does w_t) and (z_t does d_t)`.


If the same type is used as input and output is an equivalence check (`((a does
b) and (b does a)) == (a equals b)`). In programming languages this is called
an invariance or bivariance.


Pyrope uses the typical check in modern languages where the function arguments
are contravariant and the return type is covariant. In Pyrope, the return type
is checked in the covariant and contravariant checks.

The contravariant rule is about LAMBDA REFERENCES passed as arguments; it
does NOT apply to `self`. A typed `self:T` is checked directly at each
call site as `receiver does T` (covariant, like any other `does` check —
see "Typed `self` in methods" above): a superset receiver passes, a
receiver missing a field of `T` fails.



## Lambda overloading

Pyrope does not have global scope for defined lambdas. Instead, all the lambda
must reside in a local variable or must be "imported". Nevertheless, a local
variable can have multiple lambdas. It is similar to Odin's "explicit lambda
overloading". This section explains how the overloading selection works.


By overloading, this section refers to typical ad-hoc polymorphism where the same
lambda name can have different functionality for different types.


For Pyrope overloading, lambdas are typically spliced at the end (`(...set, new_fun)`) of the tuple.
This means that it is NOT overwriting an existing functionality, but providing
a new call capability.

There is a priority of overloading in the tuple order. If the intention is to
intercept, the lambda must be added at the head of the tuple entry.

A named splice never redefines a field: `(...base, const fun1 = f)` is an
overlap error when `base` already has `fun1` (see
[splice](03-bundle.md#tuple-mutability)). An extension therefore lists each field it
changes and builds that field's lambda set from the base entry.

```pyrope
comb base_fun1() -> (r) { r = 1 }             // catch all
comb base_fun2() -> (r) { r = 2 }             // catch all
comb base_fun3() -> (r) { r = 3 }             // catch all
const base = (
  const fun1 = base_fun1,
  const fun2 = base_fun2,
  const fun3 = base_fun3
)

comb ext_fun1(a, b)    -> (r) { r = 4 }
comb ext_fun2_ab(a, b) -> (r) { r = 5 }
comb ext_fun2_noarg()  -> (r) { r = 6 }
comb ext_fun3_ab(a, b) -> (r) { r = 7 }
comb ext_fun3_noarg()  -> (r) { r = 8 }

const Ext = (
  const fun1 = ext_fun1,                                        // replace
  const fun2 = [base.fun2, ext_fun2_ab, ext_fun2_noarg],        // append
  const fun3 = [ext_fun3_ab, ext_fun3_noarg, base.fun3]         // prepend
)
const Bad = (...base, const fun1 = ext_fun1)  // error: 'fun1' already exists

mut t:Ext = nil

// t.fun1 only has Ext.fun1
assert(t.fun1(a=1,b=2) == 4)
t.fun1()                 // error: no option without arguments

// t.fun2 has base.fun2 and then Ext.fun2
assert(t.fun2(a=1,b=2) == 5) // EXACT match of arguments has higher priority
assert(t.fun2() == 2)    // base.fun2 catches all ahead of Ext.fun2

// t.fun3 has Ext.fun3 and then base.fun3
assert(t.fun3(a=1,b=2) == 7) // EXACT match of arguments has higher priority
assert(t.fun3() == 8)    // Ext.fun3 catches all ahead of base.fun3
```

A more traditional "overload" calling the is possible by calling the lambda directly:

```pyrope
comb x_fun1() -> (r) { r = base.fun1() + 100 }
const x = (
  const fun1 = x_fun1,     // replaces base.fun1
  const fun2 = base.fun2,
  const fun3 = base.fun3
)
```

To allow overloading the base `lambda` as `mut`. By concatenating lambdas to a
variable, we effectively create an unnamed tuple with multiple entries. Since
all the variables are tuples of size one too, the following rules apply to any
lambda call:


* Given a lambda call `f(a:a_t)->(r:r_t)` with defined call and return types.
  Iterate and pick all the lambda definitions `f(x)->(y)` that satisfy `x does
  a_t and y does r_t` using the previously explained lambda checks.

* If the `r_t` is unknown at call time, use only the call arguments `x does
  a_t`. Check that all the matching lambdas have the same defined return type.
  Otherwise a compile error is generated indicating that the type can not be
  infered.

* If the list is empty, generate a compile error (no possible lambda to call).

* If the list has more than one entry, and any of them is a `pipe`/`mod`/`fluid`,
  generate a compile error. Static dispatch resolves to exactly one
  `comb`/`pipe`/`mod`/`fluid` based on arg and return types.

Pyrope does not have a `where` clause on lambda declarations — dispatch is
purely static (by argument and return types). Any runtime dispatch is
expressed explicitly with an `if`/`elif` chain at the call site, picking
which named lambda to invoke. This keeps control flow visible locally; the
compiler does not hide the branch behind a declaration-time predicate.


```pyrope
comb fun_list_ab(a, b)         -> (r) { r = a + b }
comb fun_list_abc(a, b, c)     -> (r) { r = a + b + c }
comb fun_list_abcd(a, b, c, d) -> (r) { r = a + b + c + d }

const fun_list = [fun_list_ab, fun_list_abc, fun_list_abcd]

assert(fun_list.[size] == 3) // 3 lambda entries in fun_list

assert(fun_list(a=1,b=2) == 3)
assert(fun_list(a=1,b=2,c=4) == 7)
assert(fun_list(a=1,b=2,c=4,d=5) == 12)
assert(fun_list(a=1,b=2,c=4,d=5,e=6) == 18) // error: no function with 5 args


comb fun_list_ab100(a, b) -> (r) { r = 100 }
const fun_list2 = [fun_list_ab, fun_list_abc, fun_list_abcd, fun_list_ab100]
assert(fun_list2(a=1, b=2) == 3) // first match wins

comb fun_list_ab200(a, b) -> (r) { r = 200 }
const fun_list3 = [fun_list_ab200, fun_list_ab, fun_list_abc, fun_list_abcd]
cassert(fun_list3(a=1, b=2) == 200)
```

For untyped named argument calls:

```pyrope
comb f1_ab(a, b) -> (r) { r = a + b + 100 }
comb f1_xy(x, y) -> (r) { r = x + y + 200 }
const f1 = [f1_ab, f1_xy]

cassert(f1(a=1, b=2) == 103)
cassert(f1(x=1, y=2) == 203)
const bad = f1(1, 2) // error: untyped positional arguments are ambiguous
```

For typed calls:

```pyrope
comb fo_is(a:Signed, b:String) -> (result:Bool)   { result = true }
comb fo_ii_b(a:Signed, b:Signed)  -> (result:Bool)   { result = false }
comb fo_ii_s(a:Signed, b:Signed)  -> (result:String) { result = "hello" }
const fo = [fo_is, fo_ii_b, fo_ii_s]

const a = fo(3, "hello")        // type of each argument is unambiguous
cassert(a == true)

const b:Bool = fo(a=3, b=300) // return context selects the `Bool` overload
cassert(b == false)

const c:Signed = fo(a=3, b=300) // error: no lambda fulfills constrains
const c:String = fo(a=3, b=300)
cassert(c == "hello")
```

For runtime-conditional dispatch, write the condition chain directly at the
call site:

```pyrope
comb f1_a40(a, b)     -> (r) { r = b + 100 }
comb f1_x300(a, b)    -> (x) { x = b + 200 } // output x
comb f1_a20(a, b)     -> (a) { a = b + 300 } // input a
comb f1_x10(a, b)     -> (x) { x = b + 400 } // output x
comb f1_default(a, b) -> (r) { r = a + b + 1000 } // default

comb f1(a, b) -> (r) {
  if a > 40 {
    r = f1_a40(a, b)
  } elif (b + 200) > 300 {
    r = f1_x300(a, b)
  } elif a > 20 {
    r = f1_a20(a, b)
  } elif (b + 400) > 10 {
    r = f1_x10(a, b)
  } else {
    r = f1_default(a, b)
  }
}

test f1.check {
  for a in -100..=100 {
    for b in -100..=100 {
      assert(f1(a, b) != nil)
    }
  }
}
```

### Parametric polymorphism

Ad-hoc polymorphism overloads a function. Parametric polymorphism uses
explicit generic parameters to bind types at compile time.

```pyrope
comb make<T>(value:T) -> (r) { r = (mut xx:T = value) }

const text = make<String>(value="hello")
const number = make<Signed>(value=130)
cassert(text.xx == "hello")
cassert(number.xx == 130)
```

### Summary polymorphism


Subtype polymorphism: A subtype provides functionality/api for another super type.
```pyrope
const Animal = (
  comb speak(self) { }
)
const Cat = (...Animal,
  comb speak(self) { puts("meaow") }
)
const Bird = (...Animal,
  comb speak(self) { puts("pio pio") }
)
```

Parametric polymorphism: Same function works for many types
```pyrope
comb smallest(...a) -> (r) {
  r = a[0]
  for i in a[1..] {
    if i < r {
      r = i
    }
  }
}
```

Ad-hoc polymorphism: capacity to overload the same lambda name with different types.
```pyrope
comb speak_bird(a:Bird) -> () { puts("pio pio") }
comb speak_cat(a:Cat)   -> () { puts("meaow") }
const speak = [speak_bird, speak_cat]
```

Coercion polymorphism: Capacity to cast a type to another
```pyrope
const Type1 = (
  comb init(ref self, a:Signed) { }
)
const a:Type1 = 33
```

## Tuple mixin

There is no object inheritance in Pyrope, but tuples allow to build mixin and
composition.

A mixin is when an object or class can add methods and the parent object can
access them. In several languages, there are different constructs to build them
(E.g: an include inside a class in Ruby). Since Pyrope tuples are not
immutable, new methods can be added like in mixin.

```pyrope
const Say_mixin = (
  comb say(self, txt:String) -> () { puts(txt) }
)

const Say_hi_mixin = (
  comb say_hi(self) -> () { self.say("hi {self.name}") },
  comb say_bye(self) -> () { self.say("bye {self.name}") }
)

const User = (
  mut name:String = "",
  comb init(ref self, n:String) { self.name = n }
)

const Mixing_all = (...Say_mixin, ...Say_hi_mixin, ...User)

mut a:Mixing_all = "Julius Caesar"
a.say_hi()
```

Mixin is very expressive by allowing related method sets to be composed. If two
tuples have the same field and both values are tuples, the splice operator
(`...`) recursively merges their subfields. If the same final field is defined
on both sides, the merge is allowed only when one side is `nil` or constant
propagation proves both sides have the same value; otherwise it is a compile
error.


In a way, the splice just adds methods from two tuples to create a new
tuple. In programming languages with object-oriented programming (OOP), there
are many keywords (`virtual`, `final`, `override`, `static`...) to constrain
how methods can be updated/changed. In Pyrope, the `const` and `mut` keywords can
be added to any tuple field. The `const` makes the entry immutable when applied
to a method, it behaves like a `final` keyword in most languages.


Tuples are concatenated with the `...` splice, `(...t1, ...t2)`: it inserts
each tuple's fields into the new literal. Matching tuple-valued fields are
merged recursively, and a compile error is generated when both sides define the
same final field with different non-`nil` values. Private fields (leading
underscore) are privatized and hence do not trigger an overload failure.


```pyrope
const Int1 = (
  mut _counter:Signed = 0,
  comb add(ref self, v) { self._counter += v },
  comb get(self) -> (result:Signed) { result = self._counter },
  comb api_pending(ref self, x:Signed) -> (o:String) { }
)

const Int2 = (
  mut _counter:Signed = 0,
  comb accumulate(ref self, v) { self._counter += v; self._counter },
  comb api_pending(ref self, x:String) -> (o:String) { }
)

const Combined = (...Int1, ...Int2,
  comb api_pending(ref self, x:Signed) -> (o:String) {
    self.add(x)
    o = String(self.accumulate(self.get()))
  }
)
```

It is also important to notice that when one of the tuples has an entry, it can
have an undefined value (`nil` or `0sb?`). Undefined entries are useful for
declaring interfaces because the default value for a function is `nil`.

```pyrope
const Interface = (
  comb add(ref self, x),          // undefined method
  comb sub(ref self, x) { self.add(-x) }
)

Interface.add(3)                // error: undefined method

const My_obj = (
  mut val1:U8 = 0,
  comb add(ref self, x) { self.val1 += x },
  ...Interface                  // splice can come last
)

const My_obj2 = (
  ...Interface,                 // ... or first
  mut val1:U8 = 0,
  comb add(ref self, x) { self.val1 += x }
)
cassert(My_obj equals My_obj2)  // same behavior, no defined overlap fields

mut xx:My_obj = nil             // default initialization

cassert(xx.val1 == 0)
xx.add(3)
cassert(xx.val1 == 3)
xx.sub(2)
cassert(xx.val1 == 1)
```

Pyrope does not directly check that all the undefined methods are implemented,
but this will trigger a compile error whenever the undefined method is used.
This is different from most static type languages, but a bit closer to
dynamically typed languages. The difference is that the check is at compile
time, but an error happens ONLY if the method is used anywhere in the
instantiated project.


To build tuples that implement the functionality of other tuples, use the `...`
splice operator. It checks that there is no defined overlap between both tuples.


An issue with the splice operator is when more than one tuple has the `init`
method. Concatenating those tuples with `...` triggers an overlap error, which
is not the expected solution for a mixin.


The solution is to remove fields from the splice and to explicitly create the
new methods with some support method.


```pyrope
comb exclude(o, ...names) -> (new_tup) {
  new_tup = ()
  for (idx, e, key) in o {  // (index, value, key) — key is the field name
    // single-field tuple, merged by name into new_tup
    mut sing_tup = ()
    sing_tup[key] = e
    if not (key in names) {
      new_tup = (...new_tup, ...sing_tup)
    }
  }
}

const Shape = (
  mut name:String = "",
  comb area(self) -> (result:S32) { },           // undefined
  comb increase_size(ref self, x:S12) { },       // undefined

  comb init(ref self, name) { self.name = name }, // implemented
  comb say_name(self) { puts("name:{self.name}") }
)

const Circle = (
  ...exclude(o=Shape, names='init'),

  comb init(ref self) { Shape.init(ref self, "circle") },
  comb increase_size(ref self, x:S12) { wrap self.rad *= x },
  mut rad:S32 = 0,
  comb area(self) -> (result:S32) {
     const pi = import("math").pi
     wrap result = pi * self.rad * self.rad
  }
)
cassert(Circle does Shape) // extra check that the exclude did not remove too many fields
```

## Row type

Pyrope has structural typing and allows inferring types. Preconditions that
used to be carried on a `where` clause are now plain `cassert` / `assert`
statements at the top of the body (compile-time where possible, runtime
otherwise). The caller is responsible for meeting them. The
[formal contracts chapter](16-formal_contracts.md) lets a runtime
precondition be written as a `requires` clause on the signature, which
`lhd formal verify` proves at each caller.

```pyrope
comb rotate(a) -> (r) {
  cassert(a has 'x' and a has 'y')
  assert(a.y != 30)
  r = a
  r.x = a.y
  r.y = a.x
}
```

Callers decide which `rotate`-like lambda to call based on the tuple shape
using an `if`/`elif` chain or a match on tuple fields.
