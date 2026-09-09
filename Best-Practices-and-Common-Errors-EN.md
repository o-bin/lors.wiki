# Best Practices and Common Errors in Lors

As a deterministic, statically-typed language with strict syntax, Lors expects precision from the programmer. This guide covers common errors encountered when starting with Lors and best practices to ensure reliable code.

---

## 1. Top Three Syntactic Errors

### Error 1: Omitting colons and types in algorithm parameters
* **The Failure:** Writing parameters dynamically:
  ```lors
  // INCORRECT:
  algorithm add(x, y) -> whole
  begin
      result x + y;
  end
  ```
* **Consequence:** Because Lors compiles directly to machine code via LLVM, parameter types determine register allocations. When the parser encounters a comma without a preceding type annotation, the AST is corrupted and can trigger a segmentation fault during code generation.
* **The Solution:** Always declare each parameter with its explicit type:
  ```lors
  // CORRECT:
  algorithm add(x : whole, y : whole) -> whole
  begin
      result x + y;
  end
  ```

---

### Error 2: Passing multiple arguments to `reveal(...)`
* **The Failure:** Using comma-separated arguments:
  ```lors
  // INCORRECT:
  reveal("The value of X is: ", x);
  ```
* **Consequence:** `reveal` strictly accepts **one expression**. The unexpected comma causes a syntax parse error.
* **The Solution:** Concatenate using `+` and convert numbers to text with `to_string(...)`:
  ```lors
  // CORRECT:
  reveal("The value of X is: " + to_string(x));
  ```

---

### Error 3: Declaring multiple variables in a single `datum` statement
* **The Failure:**
  ```lors
  // INCORRECT:
  datum a, b : whole = 0;
  datum (x, y);
  ```
* **Consequence:** Each `datum` statement is reserved for exactly one variable declaration.
* **The Solution:** Declare each variable on its own line:
  ```lors
  // CORRECT:
  datum a : whole = 0;
  datum b : whole = 0;
  ```

---

## 2. Runtime Hazards

### 1. Array Index Out-of-Bounds (*Buffer Overflow*)
Lors does not run an interpretive virtual machine that checks every memory index at runtime to ensure native execution speed.

If you allocate a sequence of length 3:
```lors
datum arr : sequence<whole> = [10, 20, 30];
```
Valid indices are `0`, `1`, and `2`. Accessing `arr[3]` accesses unallocated memory, causing silent data corruption or an operating system segmentation fault.

**Best Practice:** Always store and check collection bounds:
```lors
datum total : whole = 3;
datum i : whole = 0;
cycle (i < total) do
    reveal(arr[i]);
    i = i + 1;
conclude
```

---

### 2. Division by Zero
Dividing by zero causes a CPU hardware exception. Always validate divisors before executing division:

```lors
algorithm safe_divide(a : precise, b : precise) -> precise
begin
    verify (absolute(b) < 0.00001) then
        reveal("Warning: Division by zero prevented.");
        result 0.0;
    otherwise
        result a / b;
    conclude
end
```

---

## 3. Avoiding Hardcoded Values

Do not embed magic numbers or rigid filesystem paths directly in logic routines. Structure programs cleanly:

```lors
// RIGID / HARDCODED (Avoid):
algorithm process() -> whole
begin
    datum r : series = file_read("/tmp/data_99.bin");
    result 0;
end

// MODULAR AND ROBUST:
algorithm process_file(path : series) -> whole
begin
    verify (file_exists(path)) then
        datum content : series = file_read(path);
        // ... process content
        result 0;
    otherwise
        reveal("Error: File not found: " + path);
        result 1;
    conclude
end
```

---

## 4. Debugging with the `-debug` Flag

If your Lors program fails to compile or generates an unexpected backend error, invoke `lr` with **`-debug`**:

```bash
lr my_program.lr -debug
```

### What `-debug` provides:
1. Emits intermediate AST and semantic resolution passes.
2. In the event of a backend compilation failure, prints the exact line, symbol, or type conflict, pinpointing undeclared identifiers or type mismatches immediately.
