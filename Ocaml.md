ocamlopt    native code compiler
ocamlc      bytecode compiler
ocaml       REPL

dune init proj <project-name>
dune build @check --watch

### OCAML   - Objective,   Categorical Abstract Machine Language

### What is Functional Language?
- defines computations as mathematical functions
- avoid mutable state
- Expressions Specify **What to Compute** instead of **How to Compute**
    - Variables never change value
    - Functions never have side effects

Mutability breaks referential transparency, the ability to replace functions expressions 
with the result value e.g. if f(x) = y, substitue y anywhere you see f(x)  
Reality of immutability, no need to think about state

### About Language
- Statically-typed and type-safe programming language
- no statements in ocaml, only expressions
- no designated main function
- all expressions have values and all values have types
- An expression can also be impure, if they produce side effects,
    or evaluate to a different value if you evaluate it more than once
    (like a function for getting current system time, for example).
- functions themselves are values.

### Features
- Algebraic Data Types
- Type Inference
- First Class Functions, functions can be passed around like values
- Parametric Polymorphism
- Garbage Collection
- Modules


## Constants and Types

- 4.0, 3.5, 1. — floating point literals have type float.
- 'c', '\n' — character literals have type char.
- "foo", "bar\n" — string literals have type string
- true, false — boolean literals have type bool


OCaml integers are 63 bits  
why 31 or 63 instead of 32 or 64? The OCaml garbage collector needs
to distinguish between integers and pointers. The runtime representation of
these therefore steals one bit to flag whether a word is an integer or a pointer.

### Casting from one type to other
string_of_bool
string_of_float
string_of_int

int_of_char
int_of_float
int_of_string

float_of_int
float_of_string

bool_of_string

### Operators

= and == are Equality Operators  
<> and != are respective Inequality Operators

= and <> examine structural equality  
== and ~= examine physical equality


### unit

- Since many functions are used just for their side effects and don’t produce any useful values,
some type must have been invented just to have them comply with the “all values have types” rule
- `unit` type has only one value. `()`
- also used in functions that take no useful arguments, in OCaml a function cannot have no arguments either.

```ocaml 
# ();;
- : unit = ()
```

## Programs with multiple expressions and variables

- To create a variable, you bind a value to a name.
- let <name> = <value> in <expr>    let hello = "hello world" in print_endline hello
- let <name> = <value>) makes a binding accessible to all expressions below it.
-  multiple expressions of the unit type, you can chain them using semicolons


## Shadowing
Shadowing is not mutable assignment
in below, x varaible binded to 10, shadowed by x bindin to 100, so compiler throws 
unused variable warning for the initially defined x
```ocaml
let x = 10 in
let x = 100 in
x;;
```

> Line 1, characters 4-5:
> Warning 26 [unused-var]: unused variable x.
> - : int = 100

```ocaml 
# let x = 42;;
val x : int = 42
# let f y = x + y;;
val f : int -> int = <fun>
# f 0;;
: int = 42
# let x = 22;;
val x : int = 22
# f 0;;
- : int = 42  (* x did not mutate! *)
```





## If Expressions
```ocaml
if 3 + 5 > 2 then "yay!" else "boo!"
```

- then and else expression must return the same type
- Guard expression must evaluate to true

**Examples**
```ocaml 
4 + (if 'a' = 'b' then 1 else 2)
```

```ocaml 
if e1 then e2
else if e3 then e4
else if e5 then e6
...
else en
```

**Dynamic semantics.**
if e1 ===> true and e2 ===> v, 
    then (if e1 then e2 else e3) ===> v

if e1 ===> false and e3 ===> v, 
    then (if e1 then e2 else e3) ===> v

**Static Semantics**
called this as typing rule
if e1:bool and e2:t and e3:t 
    then (if e1 then e2 else e3) : t


# functions

## Anonymous Functions
let inc = fun x -> x + 1
let inc x = x + 1


below both are same, 
(fun x -> x + 1) 2;;
let x = 2 in x + 1;;

## Recursive Functions

let rec fact n = if n = 0 then 1 else n * fact (n - 1)

## Pipeline Operator 

```ocaml 
5 |> inc |> square;;
```

Application Operator:
@@

## Polymorphic Functions

(* More interesting types include so called type constructors.
   Constructors must start with a capital letter. *)
```ocaml
type ml = OCaml | StandardML ;;
let lang = OCaml ;;  (* Has type "ml". *)
```
