# Functions and Algorithms in Lors

In Lors, reusable computation blocks are called **`algorithm`**. An algorithm encapsulates statements that take zero or more typed parameters, perform operations, and return a result to the caller.

---

## 1. Algorithm Definition

General syntax:

```lors
algorithm algorithm_name(param1 : type1, param2 : type2) -> return_type
begin
    // Statements
    result return_value;
end
```

### Example:
```lors
algorithm double_val(num : whole) -> whole
begin
    datum res : whole = num * 2;
    result res;
end

algorithm genesis() -> whole
begin
    datum input_val : whole = 21;
    datum output_val : whole = double_val(input_val);
    
    reveal(output_val); // Prints 42
    result 0;
end
```

---

## 2. Passing Multiple Parameters

Lors supports multiple parameters separated by commas with one strict rule: **every parameter must include its explicit type preceded by a colon (`:`)**.

### Example with 3 parameters:
```lors
algorithm calculate_volume(length : precise, width : precise, height : precise) -> precise
begin
    datum volume : precise = length * width * height;
    result volume;
end

algorithm genesis() -> whole
begin
    datum v : precise = calculate_volume(10.0, 5.0, 2.0);
    reveal("Calculated volume: " + to_string(v)); // 100.0
    result 0;
end
```

---

## 3. Void Algorithms (`-> void`)

For procedures performing actions without producing a return value, specify `-> void`:

```lors
algorithm print_header() -> void
begin
    reveal("==========================================");
end

algorithm genesis() -> whole
begin
    print_header();
    reveal("Application Running");
    print_header();
    
    result 0;
end
```

In `void` algorithms, `result;` is optional; execution returns automatically upon reaching `end`.

---

## 4. Recursion

Lors natively supports recursion with standard call stack semantics:

```lors
// Recursive factorial
algorithm factorial(n : whole) -> whole
begin
    verify (n <= 1) then
        result 1;
    otherwise
        result n * factorial(n - 1);
    conclude
end

algorithm genesis() -> whole
begin
    datum f : whole = factorial(5);
    reveal("Factorial of 5 is: " + to_string(f)); // Prints 120
    result 0;
end
```

---

## 5. External Prototypes

To declare an external function implemented in a native C library without defining its body in Lors, terminate the declaration line with a semicolon `;`:

```lors
algorithm external_compute(input_val : whole) -> whole;
```

---

## 6. What NOT to Do with Algorithms

### Error 1: Omitting parameter types (Causes Segmentation Fault)
```lors
// CRITICAL ERROR:
algorithm add(a, b) -> whole
begin
    result a + b;
end
```
**Why it fails:** Lors generates native machine code directly. Without explicit types, the compiler cannot determine byte widths or allocate calling convention registers. Encountering a comma without a preceding type corrupts the AST and triggers a segmentation fault during code generation.

**Correct form:**
```lors
algorithm add(a : whole, b : whole) -> whole
begin
    result a + b;
end
```

### Error 2: Returning incompatible types
Returning a `series` when `-> whole` was declared is an immediate semantic error:
```lors
// ERROR:
algorithm get_num() -> whole
begin
    result "42"; // Error: "42" is series, expected whole
end
```
