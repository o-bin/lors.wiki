# Control Structures in Lors

Execution flow in Lors is governed by two control structures: the conditional statement **`verify`** and the iterative loop **`cycle`**.

Every control structure opens with an action clause (`then` or `do`) and closes with the mandatory keyword **`conclude`**.

---

## 1. The Conditional Statement: `verify`

The conditional construct evaluates an expression of type boolean (`state`). If true, it executes the enclosed block.

### Basic Syntax:
```lors
verify (condition) then
    // Executed if condition is true
conclude
```

### Syntax with Alternative Branch (`otherwise`):
```lors
verify (condition) then
    // Executed if condition is true
otherwise
    // Executed if condition is false
conclude
```

### Practical Example:
```lors
algorithm genesis() -> whole
begin
    datum score : whole = 85;

    verify (score >= 50) then
        reveal("Passed successfully");
    otherwise
        reveal("Failed, retake required");
    conclude

    result 0;
end
```

---

## 2. Nested Conditionals and Multiple Branches

To evaluate sequential conditions, nest a new `verify` block inside the `otherwise` clause:

```lors
algorithm genesis() -> whole
begin
    datum operation_code : whole = 2;

    verify (operation_code == 1) then
        reveal("Operation: Check balance");
    otherwise
        verify (operation_code == 2) then
            reveal("Operation: Transfer funds");
        otherwise
            verify (operation_code == 3) then
                reveal("Operation: Withdraw funds");
            otherwise
                reveal("Unknown operation code");
            conclude
        conclude
    conclude

    result 0;
end
```

> **Rule:** Every opened `verify` requires exactly one matching `conclude`.

---

## 3. Iterative Loops: `cycle`

In Lors, all repetition is performed with **`cycle`**. The condition is evaluated before each iteration: while true, the block inside `do ... conclude` repeats.

### Syntax:
```lors
cycle (continuation_condition) do
    // Repeated statements
conclude
```

### Example: Ascending Counter
```lors
algorithm genesis() -> whole
begin
    datum i : whole = 0;
    datum limit : whole = 5;

    cycle (i < limit) do
        reveal("Iteration: " + to_string(i));
        i = i + 1; // Update iteration variable to advance toward loop termination
    conclude

    reveal("Loop completed successfully");
    result 0;
end
```

### Example: Accumulator (Sum of numbers 1 to 10)
```lors
algorithm genesis() -> whole
begin
    datum n : whole = 1;
    datum total_sum : whole = 0;

    cycle (n <= 10) do
        total_sum = total_sum + n;
        n = n + 1;
    conclude

    reveal("Sum of 1 to 10 is: " + to_string(total_sum)); // Prints 55
    result 0;
end
```

---

## 4. Nested Loops

Loops can be nested to iterate over multi-dimensional spaces:

```lors
algorithm genesis() -> whole
begin
    datum row : whole = 0;

    cycle (row < 3) do
        datum col : whole = 0;
        cycle (col < 2) do
            reveal("Coordinate: [" + to_string(row) + ", " + to_string(col) + "]");
            col = col + 1;
        conclude
        row = row + 1;
    conclude

    result 0;
end
```

---

## 5. What NOT to Do in Control Structures

### Error 1: Forgetting `conclude`
Every `verify` and `cycle` construct requires its own `conclude`. Omitting it causes parser syntax failure.

### Error 2: Missing the loop variable update (Infinite Loops)
If the condition never becomes false, the program hangs in an infinite loop:
```lors
// CRITICAL ERROR: Infinite loop
datum counter : whole = 0;
cycle (counter < 10) do
    reveal(counter);
    // Missing: counter = counter + 1;
conclude
```

### Error 3: Omitting parentheses around conditions
The condition for `verify` and `cycle` must be enclosed in parentheses:
```lors
// INCORRECT:
verify x > 0 then ... conclude

// CORRECT:
verify (x > 0) then ... conclude
```
