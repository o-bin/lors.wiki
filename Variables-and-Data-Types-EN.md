# Variables and Data Types in Lors

In Lors, memory management and type specifications are designed to be transparent, unambiguous, and predictable. The language avoids ambiguous types such as `long` or `unsigned short`. Every type explicitly describes the underlying machine representation.

---

## 1. Variable Declaration with `datum`

Every variable in Lors is declared with the reserved keyword **`datum`**, followed by the variable identifier, a colon `:`, the explicit type, and an initial value:

```lors
datum variable_name : type = initial_value;
```

### Example:
```lors
algorithm genesis() -> whole
begin
    datum age : whole = 25;
    datum pi : precise = 3.14159;
    datum greeting : series = "Hello, Lors!";
    datum is_active : state = true;

    reveal(age);
    reveal(greeting);

    result 0;
end
```

---

## 2. Primitive Data Types

| Type in Lors | Meaning | Internal Representation | Values / Range |
| :--- | :--- | :--- | :--- |
| **`whole`** | Signed integer | 64-bit signed integer (`i64`) | $-2^{63}$ to $2^{63}-1$ |
| **`precise`** | Double-precision float | 64-bit IEEE 754 floating point (`double`) | Standard IEEE 754 precision |
| **`series`** | String literal / text | Pointer to contiguous null-terminated bytes (`ptr` / `i8*`) | Text in double quotes `"..."` |
| **`state`** | Boolean logic state | 1-bit boolean flag (`i1`) | Only `true` or `false` |
| **`void`** | Absence of type | Empty | Used for algorithms returning no value |

---

## 3. Variable Reassignment

Variables declared with `datum` can have their values updated using the assignment operator `=`.

**Rule:** The new value assigned must strictly match the declared type of the variable:

```lors
algorithm genesis() -> whole
begin
    datum counter : whole = 0;
    reveal(counter); // Prints 0

    counter = 10;
    reveal(counter); // Prints 10

    counter = counter + 5;
    reveal(counter); // Prints 15

    result 0;
end
```

---

## 4. Best Practices: Avoiding Hardcoded Values

In professional software development, hardcoding magic numbers or rigid configuration values directly into business logic degrades maintainability.

### Anti-pattern (Hardcoded / Rigid values):
```lors
// POOR PRACTICE: Limit is hardcoded directly in the loop condition
algorithm genesis() -> whole
begin
    datum i : whole = 0;
    cycle (i < 500) do
        i = i + 1;
    conclude
    result 0;
end
```

### Clean, Professional Approach:
```lors
// GOOD PRACTICE: Meaningful variable defining the threshold
algorithm genesis() -> whole
begin
    datum max_iterations : whole = 500;
    datum i : whole = 0;

    cycle (i < max_iterations) do
        i = i + 1;
    conclude

    result 0;
end
```

---

## 5. What NOT to Do with `datum` and Types

### Error 1: Declaring multiple variables in a single statement
Lors does not permit comma-separated declarations in `datum`:
```lors
// ERROR (Parser syntax failure):
datum a, b : whole = 10;
datum (x, y);

// CORRECT:
datum a : whole = 10;
datum b : whole = 10;
```

### Error 2: Omitting the colon `:` or the explicit type
Lors is strictly typed. There is no implicit type inference:
```lors
// ERROR:
datum number = 100;

// CORRECT:
datum number : whole = 100;
```

### Error 3: Mismatched types during assignment without conversion
You cannot assign floats to integers directly:
```lors
// TYPE ERROR:
datum price : whole = 10.5; // Error: 10.5 is precise, not whole

// CORRECT:
datum price : precise = 10.5;
```
For explicit type casting, Lors provides functions such as `to_whole(...)` and `to_precise(...)`.
