# Complete Glossary of Keywords, Special Identifiers, and Symbols in Lors

In Lors, every keyword, system identifier, and symbol serves an exclusive, deterministic, and unambiguous purpose.

Below is the complete official reference classified by technical function within the compiler.

---

## 1. Special System Identifier: `genesis`

### `genesis`
* **Meaning:** Origin, beginning, or starting point (from Greek *génesis*).
* **Purpose:** It is the **mandatory and reserved identifier for the main entry point** of any executable program in Lors (equivalent to `main` in C, C++, or Rust).
* **Mandatory Signature:**
  ```lors
  algorithm genesis() -> whole
  begin
      // Program entry point
      result 0;
  end
  ```
* **Internal Behavior:** During linking, the compiler specifically searches for the `genesis` algorithm to connect it to the operating system entry point (`_start` / `main` in the C library). If your file does not contain `genesis`, the compiler cannot produce a standalone executable binary.

---

## 2. Reserved Grammatical Keywords

### `algorithm`
* **Purpose:** Declares a reusable computational function, procedure, or method.
* **Example:** `algorithm calculate_total(price : precise, quantity : whole) -> precise`

### `begin`
* **Purpose:** Marks the mandatory opening of the instruction body of an `algorithm` or the field block of a `structure`. In Lors, curly braces `{ }` are not used.
* **Example:** `begin`

### `end`
* **Purpose:** Closes the block opened by a preceding `begin`.
* **Example:** `end`

### `datum`
* **Purpose:** Declares a variable in memory (from Latin *datum*, singular unit of data). Each `datum` statement declares a single variable with its explicit type and initial value.
* **Example:** `datum balance : whole = 1000;`

### `structure`
* **Purpose:** Defines a custom composite data record grouping multiple heterogeneous fields under a single identifier.
* **Example:**
  ```lors
  structure Point2D
  begin
      datum x : precise;
      datum y : precise;
  end
  ```

### `incorporate`
* **Purpose:** Reserved grammatical keyword for modularization and inclusion of components across source files.

### `verify`
* **Purpose:** Initiates a conditional branch based on a boolean expression (`state`). Equivalent to `if`.
* **Example:** `verify (age >= 18) then ... conclude`

### `then`
* **Purpose:** Delimits the start of instructions executed when the `verify` condition evaluates to true (`true`).

### `otherwise`
* **Purpose:** Defines the optional alternative branch of a `verify`. Executes only when the condition evaluates to false (`false`). Equivalent to `else`.

### `conclude`
* **Purpose:** Closes and finalizes a control structure (`verify` or `cycle`). Eliminates the "dangling else" ambiguity by grammatical design.

### `cycle`
* **Purpose:** Declares an iterative loop that repeats a block of instructions while its condition remains true (`true`). Equivalent to `while`.
* **Example:** `cycle (count < 10) do ... conclude`

### `do`
* **Purpose:** Marks the beginning of the executable instruction block subordinated to a `cycle` loop.

### `result`
* **Purpose:** Returns the computed value to the caller and terminates the execution of the current algorithm immediately. Equivalent to `return`.
* **Example:** `result total;`

### `reveal`
* **Purpose:** Prints an expression to standard output (`stdout`) followed by an automatic newline.
* **Example:** `reveal("Process completed successfully.");`

---

## 3. Primitive Data Types and Collections

### `whole`
* **Meaning:** 64-bit signed integer (`i64`). Range: $-2^{63}$ to $2^{63}-1$.
* **Example:** `datum counter : whole = -42;`

### `precise`
* **Meaning:** IEEE 754 standard 64-bit double-precision floating-point number (`double` / `f64`).
* **Example:** `datum ratio : precise = 0.85;`

### `series`
* **Meaning:** Immutable, null-terminated alphanumeric character string (`string`).
* **Example:** `datum message : series = "Lors Compiler";`

### `state`
* **Meaning:** Binary logical boolean state that only accepts `true` or `false`.
* **Example:** `datum is_active : state = true;`

### `void`
* **Meaning:** Empty type used exclusively as the return type in algorithms that return no data.
* **Example:** `algorithm log_event(msg : series) -> void`

### `sequence`
* **Meaning:** Contiguous, homogeneous collection of ordered elements (`sequence<T>`).
* **Example:** `datum list : sequence<whole> = [10, 20, 30];`

---

## 4. Logical Operators and Literals

### `and`
* Logical boolean conjunction (AND). Returns `true` if and only if both operands are true.

### `or`
* Logical boolean disjunction (OR). Returns `true` if at least one operand is true.

### `not`
* Unary logical boolean negation (NOT). Inverts the value from `true` to `false` and vice versa.

### `true` / `false`
* Boolean state literals representing logical truth (1) or logical falsehood (0).

---

## 5. Built-in Runtime Functions (*Built-ins*)

These intrinsic functions are provided directly by the compiler runtime:

### Input, Output, and Arguments
* **`inquire()`**: Reads text or numbers from standard input (`stdin`).
* **`arg_count()`**: Returns the total number of command-line arguments passed to the program.
* **`arg_value(i)`**: Returns the command-line argument at index `i` as a `series`.

### Filesystem and Operating System
* **`file_write(path, data)`**: Creates or overwrites a file on disk with the specified content.
* **`file_read(path)`**: Reads and returns the entire contents of a file as a `series`.
* **`file_exists(path)`**: Checks whether a file exists on disk (returns `state`).
* **`file_remove(path)`**: Deletes a file from disk.
* **`env_get(var_name)`**: Retrieves the value of an environment variable.
* **`execute_system(command)`**: Executes a system shell command and returns its exit code (`whole`).
* **`exit_program(code)`**: Terminates the program immediately with an exit status code.

### Mathematics
* **`sine(x)`**, **`cosine(x)`**, **`tan(x)`**: Trigonometric functions in radians.
* **`root(x)`**: Square root ($\sqrt{x}$).
* **`power(base, exp)`**: Exponentiation ($base^{exp}$).
* **`absolute(x)`** (also `abs` / `abs_val`): Absolute value.
* **`math_pi`**: Mathematical constant $\pi$ (`3.141592653589793`).

### String Manipulation and Characters
* **`length(s)`**: Length of a string or element count of a sequence.
* **`reverse(s)`**: Reverses the character order of a string.
* **`to_upper(s)`** / **`to_lower(s)`**: Case conversion.
* **`substring(s, start, len)`**: Extracts a substring slice.
* **`char_at(s, index)`**: Returns the ASCII code of the character at the specified index.
* **`split_lines(s)`**: Splits a text block by newline delimiters.
* **`is_upper(c)`**, **`is_lower(c)`**, **`is_digit(c)`**, **`is_alnum(c)`**: Character classification checks.

### Type Conversions
* **`to_string(x)`**: Converts `whole` or `precise` values to `series`.
* **`to_whole(s)`** (also `to_integer`): Parses string to 64-bit integer.
* **`to_precise(s)`**: Parses string to double-precision float.

---

## 6. Special Symbols and Delimiters

* **`->`**: Return type arrow / type mapping operator. Separates parameter lists from algorithm return types.
* **`:`**: Strict type assignment operator for variables (`datum x : whole`) and parameters (`p : series`).
* **`;`**: Mandatory statement terminator.
* **`//`**: Single-line comment delimiter.
* **`[ ]`**: Sequence literal delimiter and array index operator (`arr[0]`).
* **`.`**: Dot operator for accessing `structure` member fields (`point.x`).
* **`(` `)`**: Parentheses for grouping expressions, argument lists, and conditions in `verify` and `cycle`.
