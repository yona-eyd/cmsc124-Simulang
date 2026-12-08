# Simulang - A Simulator Language

## Creators

- Adrienne Nicole V. Tipon (strg-ze)
- Ryona Cassandra P. Honrado (rcssndr)

## Overview

Simulang is an imperative language for simulation, built for people who like to describe how a system changes over time. A program keeps its state in variables, packages its rules as laws (functions that can read and change that state), and lets the system evolve by repeating a step until a stated condition holds. Writing it feels like setting up the rules of a small world and letting it run until it settles.

## Host language and build

- Host language: Rust (stable channel; built and tested with rustc 1.98.0)
- Version metadata: `rust-toolchain.toml` (channel = "stable")
- Build: `./build.sh`
- - A fresh clone needs Rust (via rustup) to build and run programs. Python 3 is needed only to run the tests (`run_tests.py`). 
- `build.sh` and `run` are shell scripts. On Windows, use Git Bash. On Linux and macOS, run `chmod +x build.sh run` first if they aren't executable.


## Running it

| Command | What it does |
|---|---|
| `./run <file>` | Scans, parses and runs the program. Only `print` statements produce output. |
| `./run --tokenize <file>` | Prints the token stream. |
| `./run --parse <file>` | Prints the parsed tree, one statement per line. |
| `./run --eval <file>` | Evaluates each expression or print statement and print its value. Other statements are rejected (exit 65). |
| `./run` | Starts the REPL: one line at a time, state kept between lines, bare expressions print their value, errors doesn't end the session. |


Exit codes: 0 when the program ran to completion, 64 for wrong command-line usage, 65 for lextical or syntax error (nothing runs), 66 for a missing or unreadable file, 70 on runtime errors.

## File extension

`.src`

## Lexical structure

### Keywords

| Keyword | Purpose |
|---|---|
| `entity` | Reserved for future use. Scanned as a keyword, but no grammar rule uses it, so it is a syntax error in a program and cannot be an identifier. |
| `law` | Declares a function (a rule). It can read and change variables in the scopes around it. |
| `evolve` | Repeats a statement until the `until` condition holds (while and do-while forms). |
| `until` | Gives the stopping condition of an `evolve`; the loop stops when it is truthy. |
| `when` | Conditional (the language's if). |
| `otherwise` | The else branch of a `when`. |
| `var` | Declares a variable (an initializer is required). |
| `print` | Prints a value. |
| `return` | Returns a value from a law. |
| `and` / `or` | Logical conjunction and disjunction (both short-circuit). |
| `true` / `false` | Boolean literals. |
| `nil` | The absence of a value. |

### Operators
| Operator | Category | Operands | Associativity | Precedence (0 = tightest) |
|---|---|---|---|---|
| `( )` grouping | grouping | one expression | none | overrides all precedence |
| `f( )` call | postfix | callee and 0+ arguments | left | 0 |
| `!` `-` (unary) | logical / arithmetic | unary | right | 1 |
| `*` `/` `%` | arithmetic | binary | left | 2 |
| `+` `-` | arithmetic | binary | left | 3 |
| `<` `<=` `>` `>=` | comparison | binary | left | 4 |
| `==` `!=` | equality | binary | left | 5 |
| `and` | logical | binary | left | 6 |
| `or` | logical | binary | left | 7 |
| `=` | assignment | binary | right | 8 (loosest) |

`{ } , ;` are punctuation. `:`, `->` and `.` are scanned but no grammar rule uses them yet.

#### Additional Tokens
`{ }` delimits blocks, `,` separates parameters and arguments, and  `;` terminates statements. `:`, `->` and `.` are scanned but no grammar rule uses them yet.

### Literals

| Kind | Syntax | Produces |
|---|---|---|
| number | `42`, `3.14` | a 64-bit float (`f64`) |
| string | `"hello"` | a `String` holding the text between the quotes |
| boolean | `true`, `false` | keyword token; the token's literal is `null` |
| nil | `nil` | keyword token; the token's literal is `null` |


### Identifiers

- Start characters: `A-Z`, `a-z`, `_`
- Continue characters: `A-Z`, `a-z`, `0-9`, `_`
- Case-sensitive: yes (`var` is a keyword, `Var` is an identifier)
- Keywords are reserved and cannot be used as identifiers. A name is read in full before the keyword check, so `variable` is an identifier, not `var` followed by `iable`.
- ASCII only. Any non-ASCII character is a lexical error.

### Comments

- Line comments: `//`, reads until end of line
- Block comments: not supported
- Nesting: not supported
- Harness note: `comment_prefix` in `tests/lab*/manifest.json` is set to `//`

## Whitespace and termination

- Whitespace significant: no
- Statement terminator: semicolon (`;`)
- Block delimiters: braces (`{ }`)
- Grouping delimiters: parentheses (`( )`)

## Token output format

```
Token(type=VAR, lexeme=var, literal=null, line=1)
```

`type` is token category  (from Keywords/Operators/ Literals)
`lexeme` is raw source text
`literal` is the runtime value for literals only (`null if not applicable`)
`line` is 1-indexed

Frozen as of Lab 1; changes are recorded in the changelog.

## Grammar

```
program     → declaration* EOF
declaration → funDecl | varDecl | statement
funDecl     → "law" IDENTIFIER "(" parameters? ")" block
parameters  → IDENTIFIER ( "," IDENTIFIER )*
varDecl     → "var" IDENTIFIER "=" expression ";"
statement   → printStmt | exprStmt | block | whenStmt | evolveStmt | returnStmt
printStmt   → "print" expression ";"
exprStmt    → expression ";"
block       → "{" declaration* "}"
whenStmt    → "when" "(" expression ")" statement ( "otherwise" statement )?
evolveStmt  → "evolve" "until" "(" expression ")" statement 
              | "evolve" statement "until" "(" expression ")" ";"
returnStmt  → "return" expression? ";"
expression  → assignment
assignment  → IDENTIFIER "=" assignment | logic_or
logic_or    → logic_and ( "or" logic_and )*
logic_and   → equality ( "and" equality )*
equality    → comparison ( ( "!=" | "==" ) comparison )*
comparison  → term ( ( ">" | ">=" | "<" | "<=" ) term )*
term        → factor ( ( "-" | "+" ) factor )*
factor      → unary ( ( "/" | "*" | "%" ) unary )*
unary       → ( "!" | "-" ) unary | primary | call
call        → primary ( "(" arguments? ")" )*
arguments   → expression ( "," expression )*
primary     → NUMBER | STRING | "true" | "false" | "nil" | IDENTIFIER | "(" expression ")"
```

- A program is a sequence of declarations and statements at the top level.
- `var` and `law` declarations may appear at the top level or inside any block to any depth. They may not be the direct body of a `when` or `evolve`, because those take a statement. Use braces to put a declaration there.
- A block `{...}` is a statement and may contain declarations and statements, including more blocks.
- `when` and `evolve` are statements. They may appear at the top level of a program or inside a block, and as the branch or body of another `when` or `evolve`. Their branches and bodies are statements, so a single statement needs no braces.
- `return` is parsed anywhere a statement is allowed. Whether it is legal is decided at runtime: a `return` outside any `law` is a runtime error.
- A call is a postfix `(...)` applied to any expression, so `f(1)(2)` is a call whose callee is a call.

Notes:
- Grammar is unambiguous as each level delegates only to the next tighter one, so a level only receive finished subtrees from tighter levels.
- Every binary level is left-associative as it is a loop. Assignment and unary are right-associative because they recurse on the right.
- `and` and `or` are words, each with their own level.
- `%` sits right with `*` and `/`.
- `;` terminates every simple statement: expression statements, `print`, `var`, `return`. and the do-while form of `evolve`.


## Parse output format

```
(+ 1.0 2.0)                                one binary expression
(print (call add 1.0 2.0))                 print of a call
(var x 1.0)                                declaration
(= x (+ x 1.0))                            assignment
(block (print x))                          block
(when (> x 0.0) (print x))                 when without otherwise
(evolve-until (== i 3.0) (block ...))      loop, condition checked first
(evolve (block ...) until (== i 3.0))      loop, body runs at least once
(law add (a b) (return (+ a b)))           function declaration
(return)                                   bare return
```

- Groupings print as: `(group <inner>)`, e.g.  `(group (+ 1.0 2.0))`
- Numbers print as: a number with a decimal point, e.g. `3` prints as `3.0` and `3.14` as `3.14`

## Semantics

#### Values and types

Five runtime values, stored in a Rust enum called `Value`. A tagged enum lets us match on which kind a value is, and the compiler warns us if we forget a case.

- `Num(f64)`: a 64-bit floating-point number, written `42` or `3.14`. Whole numbers print without a decimal part (`10`, not `10.0`). It supports arithmetic and comparison, and it is truthy, including `0`. Equal only to another number with the same value. Dividing by zero (`/` or `%`) is a runtime error.
- `Str(String)`: the text between double quotes, with no escape sequences. It prints without quotes. `+` joins two strings, and mixing a string with a number is a runtime error. Strings are compared by content, and an empty string is truthy. Ordering (`<`, `>`) is for numbers only, so it is a runtime error on strings.
- `Bool(bool)`: `true` or `false`. It is produced by the literals, by comparison and equality operators, and by `!`. It prints as `true` or `false`. `false` is falsey, and `true` is truthy.
- `Nil`: the absence of a value, written `nil`. It prints as `nil`, is falsey, and is equal only to `nil`. A function that has no `return` (or a bare `return;`) produces `nil`.
- `Callable(Rc<dyn Callable>)`: a function created by `law`. It prints as `<law name>`, is truthy, and equals only itself (the same object).

Values of different kinds are never equal (`1 == "1"` is `false`), and comparing them with `==` is not an error. Only `false` and `nil` are falsey. `and` and `or` return the operand that decided the result, not a forced boolean.

### Value printing

- Numbers: whole numbers print without a decimal part (10, not 10.0); other numbers print as they are (2.5 prints as 2.5)
- Nil: `nil`
- Strings: without quotes
- Functions: <law name\>

### Truthiness

`false` and `nil` are falsey. Everything else is truthy, including `0` and the empty string.

### Operator semantics

- Arithmetic: `-`, `*`, `/`, `%` and unary `-` accept numbers only.
- `+` on strings: two strings are concatenated. Two numbers are added.
- Mixed types: a runtime error, with no coercion ("a" + 1 is an error).
- Comparison: `<`, `<=`, `>`, `>=` accept numbers only.
- Equality across types: false, not an error (1 == "1" is false). Strings are compared by content.
- Division by zero: a runtime error ("Division by zero."), for both `/` and `%`.
- Evaluation order: left to right. `and` and `or` short-circuit and return the operand itself, not a forced boolean.
- !: flips truthiness and always returns a boolean.

### Scope and bindings

- Redeclaration in the same scope: A runtime error (exit 70), since a declaration states a fact. An inner scope may still shadow.
- Uninitialized variable holds: `var` requires an initializer; `var x;` is a syntax error.
- Shadowing: A `var` in an inner scope hides an outer binding of the same name until the inner scope ends. The outer binding is unchanged and visible again afterward.
- Undefined name: Reading or assigning a name that was never declared is a runtime error (exit 70).
- Scope rule. Lexical (static). Each block creates a new scope, called a Context in the interpreter, linked to the scope it is written inside. Lookup starts in the innermost scope and walks outward, and the innermost binding wins.

### Control flow and functions

- Logical operators return the operand.
- Dangling `otherwise` (else) binds to the nearest `when` (if)
- Per-iteration capture for variables declared inside a block-bodied loop, shared for outer variables.
- A function with no `return` statement produces `nil`.
- Arity mismatch: `Expected N arguments but got M.`, exit 70.
- Non-callable gives `Can only call functions.`
- A top-level `return` is a runtime error.

#### Functions

- `law name(params) { body }` creates a function value and defines it under `name` in the current scope. Declaring the same name twice in one scope is a runtime error.
- Functions are first-class: they can be stored in variables, passed as arguments, and returned.
- A call evaluates the callee, then the arguments left to right, then checks that the callee is a function and the argument count matches the parameter count.
- Each call gets a fresh scope whose parent is the scope the law was declared in (lexical scope), not the caller's. Parameters are defined in it.
- `return expr;` ends the call with that value. `return;` and falling off the end of the body both give `nil`. A return inside nested `when`, `evolve` or blocks still ends the whole call.
- Recursion and mutual recursion work, because names are looked up when the call runs.
- Closures: a law keeps its defining scope alive, so captured variables persist between calls. Each call to a factory creates its own scope, so two counters from one factory are independent.

#### Native functions

| Name | Arguments | Returns | Notes |
|---|---|---|---|
| [name] | [count and types] | [type] | [caveats] |


### Language decisions

- Paradigm: imperative (mutable variables, statements run in order) with first-class functions.
- Mutability: variables change through assignment, which updates an existing binding and never creates one.
- Typing and binding time: dynamically typed. A name is bound to a value when its `var` or `law` statement runs, and lookups happen when the name is used. A variable may hold a different type after assignment.
- Visibility: a binding is visible from the moment its declaration runs until its scope ends. Reading it earlier is an "Undefined variable" runtime error. A function body may still use a global that is declared after the function, as long as it exists when the function is called.
- Storage lifetime: storage begins when the declaration runs and ends when nothing references its scope any more (scopes are reference counted). That is normally when the block or call ends, but a closure that captured the scope keeps it alive longer. Global bindings last until the program or REPL session ends.
- Output: the `print` statement. In the REPL, a bare expression also prints its value.
- Evaluation order: left to right, including call arguments. `and` and `or` return the operand that decided the result.


## Errors and diagnostics

Message format:

```
[line 1] Error at '1': Expect ';' after expression.
[line 1] Runtime error: Operands must be two numbers or two strings.
```


| Failure | Exit code |
|---|---|
| Usage errror, e.g. wrong command-line usage | 64 |
| Lexical error, e.g. an unexpected character (rejected before running) | 65 |
| Syntax error, e.g. a missing ';' (rejected before running) | 65 |
| Missing or unreadable file | 66 |
| Runtime error, e.g. `"a" + 1;` or `1 / 0;` (started running then failed) | 70 |


## Testing conventions


| Folder | Activity | Mode | Flag |
|---|---|---|---|
| tests/lab1 | Scanner | sidecar | `--tokenize` |
| tests/lab2 | Parser | sidecar | `--parse` |
| tests/lab3 | Evaluator | inline | `--eval` |
| tests/lab4 | Context | inline | none |
| tests/lab5 | Functions | inline | none |


```
| Folder | What it covers |
|---|---|
| `when/` | conditionals: each branch, nested `when`, `otherwise` chains, a dangling `otherwise` binding to the nearest `when`, and `0` being truthy |
| `evolve/` | both loop forms (condition checked first can run zero times, body first runs at least once), and variable scope inside the loop body |
| `short-circuit/` | `and` / `or` skip the right side when the left decides, run it when needed, and return the operand |
| `return/` | bare `return`, return from nested `when`, return from inside a loop |
| `higher-order/` | functions as values and closures: passing and returning functions, independent counters, lexical scope, loop capture, recursion and mutual recursion |
| `arrays/` | array literals (empty, single, mixed types, strings), index read, element assignment, aliasing, equality, truthiness, and arrays captured by a closure |
| `native/` | native functions: `pow` (basic, zero exponent, negative base, negative exponent), `random` and `seed` (same seed, different seed, advancing, range, `seed` returning nil), and `bound` (value above, below and inside the range) |
| `programs/` | whole programs run through the interpreter (`sample1`, `sample2`) |
| `errors/` | syntax errors (unclosed call arguments, missing law name, unclosed parameter list, missing `;` after `return`, unclosed `[`) and runtime errors (arity, calling a non-function, top-level `return`, array index out of range for reads and writes, indexing a non-array, a non-numeric index) |
```

Run locally with:

```bash
curl -sSL https://raw.githubusercontent.com/WhiteLicorice/cmsc-124-harness/v1.1/run_tests.py -o run_tests.py
./build.sh
python3 run_tests.py tests/lab1
```

## Sample code

```
var energy = 100;
var cost = 15;
print energy;
{
  var cost = 40;
  energy = energy - cost;
  print energy;
}
energy = energy - cost;
print energy;
```

Output:

```
100
60
45
```

## Design rationale

State is mutable because the focus of a rule-based simulation is how values evolve as laws are applied. Representing updates through rebinding would force every law to handle that complexity explicitly. Declarations are treated as statements of fact, so redeclaring a name within the same scope is considered an error rather than silently replacing the existing binding. Likewise, var declarations require an initializer, ensuring that every name is associated with a value from the moment it is introduced. Names are resolved at the point of use rather than before execution, allowing laws to reference definitions that may appear elsewhere in the program without requiring an additional preprocessing phase. The scope chain is referred to as a Context rather than an environment to clearly distinguish it from the simulation's world model.

## Known limitations

1. String literals do not process escape sequences. They are taken literally, like any other character inside "".
2. Comments are line comments only. No block comments.
3. Empty input still emits a single Eof token at the very first line.
4. scan_tokens() collects error in the file before returning rather than stopping at the first one.
5. REPL scans one line at a time. A token split across multiple lines is read as undfinished and returns an error immediately.
6. AST formats number with Rust's `{:?}` for `f64`, which switches to exponent form for values greater than or equal to 1e16 or less than 1e-4. (e.g. `10000000000000000;` prints `1e16`, `0.00001;` prints `1e-5`). Values in between print normally. 
7. The REPL reads one line at a time, so a multi-line `law` or block must be put in a file.
8. A function stored in the scope it captured forms a reference cycle, so such scopes are never freed before the program ends.
9. Very deep recursion can overflow the host stack and crash instead of raising a runtime error.
10. `entity` is reserved but not implemented. Using it is a syntax error, and closures are how state is kept between calls.
11. `:`, `->` and `.` are valid tokens but no grammar rule uses them.
12. `--eval` runs only expression and print statements.

## Changelog


| Activity | What changed in the language |
|---|---|
| Lab 2 | Added the parser, the grammar, and `--parse` output. |
| Lab 3 | Added the evaluator: values, truthiness, operators, runtime errors (exit 70), and `--eval`. |
| Lab 4 | Added `var`, assignment, blocks, scope---s (Context), plain `./run`, and the REPL keeping state. |
| Lab 5 | Added `when` / `otherwise`, `evolve` (while and do-while), `law` functions, calls, `return`, closures, native functions, and arity checking. |