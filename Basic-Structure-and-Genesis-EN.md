# Basic Program Structure and the Genesis Algorithm

In Lors, every executable source file follows a clear, predictable structure. Unlike C, C++, or Rust where the main entry point is called `main`, in Lors the official and mandatory entry point is named **`genesis`**.

---

## 1. The `genesis` Algorithm

Program execution in Lors begins at the `genesis` function:

```lors
algorithm genesis() -> whole
begin
    // Program body goes here
    result 0;
end
```

### Breakdown of each component:
- **`algorithm`**: Reserved keyword denoting the definition of a function or procedure.
- **`genesis()`**: The unique identifier for the main entry point. In standard form, it takes no parameters; command-line arguments are accessed via system built-ins (`arg_count()` and `arg_value()`).
- **`-> whole`**: Return type specification. For `genesis`, it must always return an integer (`whole`), representing the process exit code returned to the operating system (`0` indicates success).
- **`begin` and `end`**: Mandatory block delimiters opening and closing the body of the function. Curly braces `{ }` are not part of function grammar in Lors.
- **`result 0;`**: Terminating statement returning the value to the caller.

---

## 2. Statement Delimitation: Semicolon (`;`)

In Lors, every simple statement must terminate with a semicolon `;`.

The Lors compiler does not perform automatic semicolon insertion. This ensures source code is completely independent of accidental line breaks or whitespace variations:

```lors
algorithm genesis() -> whole
begin
    datum a : whole = 5;
    datum b : whole = 10;
    reveal(a + b);
    result 0;
end
```

---

## 3. Comments

Lors supports single-line comments using double slashes `//`:

```lors
// Explanatory comment. Completely ignored by the compiler.
algorithm genesis() -> whole
begin
    datum answer : whole = 42; // Inline trailing comment
    reveal(answer);
    result 0;
end
```

---

## 4. What NOT to Do in Basic Program Structure

### Error 1: Naming the main function `main`
```lors
// INCORRECT:
algorithm main() -> whole
begin
    reveal("Hello");
    result 0;
end
```
The compiler compiles `main` as a normal algorithm, but the linker fails because the mandatory entry symbol `genesis` is missing. **Always use `genesis`**.

### Error 2: Omitting the `result` statement
If an algorithm declares `-> whole`, you must explicitly return a value before reaching `end`. Reaching `end` without `result <value>;` in a non-void function results in undefined behavior at machine level.

### Error 3: Using curly braces `{}` instead of `begin` and `end`
In Lors, function blocks are strictly delineated by `begin` and `end`. Curly braces `{}` are not valid function delimiters.

---

## Minimal Program Template

Copy this template whenever you start a new program in Lors:

```lors
algorithm genesis() -> whole
begin
    // Your logic here
    
    result 0;
end
```

Save the file with a `.lr` extension (e.g., `app.lr`) and compile using `lr`:
```bash
lr app.lr
./app
```
