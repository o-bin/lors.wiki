# The Arrow Operator (->) and Symbol Tables in Lors

To understand how Lors eliminates undefined behaviors and prevents memory errors, two core architectural concepts are essential: the arrow operator **`->`** and the **Symbol Table**.

---

## 1. The Arrow Operator (`->`): Type Mapping and Return Contract

In every algorithm definition in Lors, the arrow symbol `->` is required:

```lors
algorithm calculate_power(base : precise, exponent : precise) -> precise
```

### What does the `->` operator represent?
1. **Type Theory Foundation**: In theoretical computer science and mathematics, a function maps an input domain to an output codomain:
   $$f: \text{Domain} \longrightarrow \text{Codomain}$$
   The `->` operator in Lors specifies this transition: input parameters remain on the left, and the output contract is defined on the right.

2. **Zero Syntactic Ambiguity**: In languages like C (`int foo()`), the return type precedes the function identifier, which causes parsing ambiguities with function pointers and complex declarations. By placing `-> type` at the end of the signature, Lors allows the parser to identify the function name and parameters before evaluating the return type.

3. **Return Contract and Calling Convention**:
   The `->` operator establishes a contract for native code generation:
   - If an algorithm declares `-> whole`, the compiler knows that upon reaching `result`, the 64-bit integer must be placed into the processor's primary accumulator register (`RAX` on x86-64).
   - If it declares `-> precise`, the compiler emits instructions targeting floating-point registers (`XMM0`).
   - If it declares `-> void`, the compiler reserves no return registers and expects no expression in `result`.

---

## 2. The Symbol Table in Lors

In compiler architecture, the **Symbol Table** is the central data structure for semantic analysis. It tracks every identifier in the source program, ensuring no variable or function is referenced improperly.

### How the Symbol Table Operates in Lors
Lors implements scope-based symbol management:

1. **Scope Stack (`sym_current_scope`)**:
   - Scope 0: Global scope (algorithms and structures).
   - Scope 1: Function-level scope (parameters and local variables declared with `datum`).
   - Scope 2+: Nested blocks inside `verify` branches or `cycle` loops.

2. **Scope Lifecycle**:
   - When the compiler enters a block or algorithm, `sym_enter_scope()` increments the depth counter.
   - Each variable declared via `datum` is registered with its identifier, type tag, and current scope level.
   - Upon encountering `conclude` or `end`, `sym_exit_scope()` executes, and **all variables registered at that depth are immediately destroyed**.

3. **Hierarchical Lookup (`sym_lookup_var`)**:
   When evaluating a variable in an expression (e.g., `total + 5`), the compiler searches backwards through the symbol stack from the innermost scope toward the global scope. This implements strict lexical scoping (*shadowing*).

---

## 3. Function Registry and Signature Validation

The Symbol Table in Lors also maintains a catalog of all declared functions:
- **Algorithm identifier**.
- **Exact parameter count**.
- **Explicit type for each parameter**.
- **Return type established by the `->` operator**.

### Compile-Time Safeguards
If a function call passes 2 arguments to an algorithm declared for 3, or if a `series` is passed where a `whole` was expected, the Symbol Table flags the mismatch during semantic analysis and halts compilation, preventing corrupted binaries from ever reaching execution.
