# Input, Output, and Terminal in Lors

Lors provides native facilities to output text, read keyboard input, and process command-line arguments without requiring external runtime libraries.

---

## 1. Console Output: `reveal`

The **`reveal`** keyword prints an expression to standard output (`stdout`) followed by an automatic newline:

```lors
reveal(expression);
```

### The Cardinal Rule of `reveal`
`reveal` accepts **a single expression**. It can be an integer, float, string, boolean, or function call result:

```lors
algorithm genesis() -> whole
begin
    reveal("Hello, Lors!"); // Prints text
    reveal(100);            // Prints integer
    reveal(3.14159);        // Prints float
    reveal(true);           // Prints boolean
    
    result 0;
end
```

### Printing Multiple Variables on One Line
Passing comma-separated arguments to `reveal(x, y)` is invalid. Instead, concatenate strings using `+`. For numerical values, convert them using **`to_string(...)`**:

```lors
algorithm genesis() -> whole
begin
    datum x : whole = 10;
    datum y : whole = 20;

    // Correct method:
    reveal("X: " + to_string(x) + " | Y: " + to_string(y));

    result 0;
end
```

---

## 2. Interactive Input from Keyboard: `inquire`

To receive user input from standard input (`stdin`), Lors provides the built-in function **`inquire()`**.

`inquire()` adapts automatically to the target variable type:

### 1. Reading a string (`series`):
```lors
algorithm genesis() -> whole
begin
    reveal("Enter your name:");
    datum name : series = inquire();
    reveal("Welcome, " + name + "!");
    result 0;
end
```

### 2. Reading an integer (`whole`):
```lors
algorithm genesis() -> whole
begin
    reveal("Enter your age:");
    datum age : whole = inquire();
    
    verify (age >= 18) then
        reveal("Adult access granted.");
    otherwise
        reveal("Minor access restricted.");
    conclude

    result 0;
end
```

### 3. Reading a float (`precise`):
```lors
algorithm genesis() -> whole
begin
    reveal("Enter Celsius temperature:");
    datum celsius : precise = inquire();
    datum fahrenheit : precise = (celsius * 1.8) + 32.0;
    
    reveal("Temperature in Fahrenheit: " + to_string(fahrenheit));
    result 0;
end
```

---

## 3. Command-Line Arguments: `arg_count` and `arg_value`

When running binaries from the terminal (e.g., `./app data.csv --verbose`), Lors accesses CLI arguments via two built-ins:

- **`arg_count()` -> whole**: Returns the total argument count (including executable path at index 0).
- **`arg_value(index : whole)` -> series**: Returns the argument at `index` as text (`series`).

### Example: CLI Utility Processing Arguments
```lors
algorithm genesis() -> whole
begin
    datum total_args : whole = arg_count();
    reveal("Total arguments: " + to_string(total_args));

    datum i : whole = 0;
    cycle (i < total_args) do
        reveal("Arg [" + to_string(i) + "]: " + arg_value(i));
        i = i + 1;
    conclude

    result 0;
end
```

Compilation and invocation:
```bash
lr cli.lr
./cli data.csv 100
```
Output:
```text
Total arguments: 3
Arg [0]: ./cli
Arg [1]: data.csv
Arg [2]: 100
```

---

## 4. What NOT to Do in I/O

### Error 1: Using commas in `reveal`
```lors
// INCORRECT (Syntax failure / segfault):
reveal("Result is", total);

// CORRECT:
reveal("Result is " + to_string(total));
```
