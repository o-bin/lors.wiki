# Operators and Expressions in Lors

Lors provides mathematical, logical, and relational operators designed to evaluate expressions deterministically.

---

## 1. Arithmetic Operators

Lors supports standard mathematical operations for both integers (`whole`) and double-precision floats (`precise`):

| Operator | Operation | Example with `whole` | Example with `precise` |
| :---: | :--- | :--- | :--- |
| **`+`** | Addition | `10 + 5` $\rightarrow$ `15` | `2.5 + 1.2` $\rightarrow$ `3.7` |
| **`-`** | Subtraction / Unary Minus | `10 - 4` $\rightarrow$ `6` / `-10` | `5.0 - 2.5` $\rightarrow$ `2.5` |
| **`*`** | Multiplication | `7 * 6` $\rightarrow$ `42` | `3.0 * 2.5` $\rightarrow$ `7.5` |
| **`/`** | Division | `20 / 4` $\rightarrow$ `5` (Truncating integer division) | `7.0 / 2.0` $\rightarrow$ `3.5` |

### Example:
```lors
algorithm genesis() -> whole
begin
    datum a : whole = 100;
    datum b : whole = 7;

    datum sum : whole = a + b;         // 107
    datum diff : whole = a - b;        // 93
    datum prod : whole = a * b;        // 700
    datum quot : whole = a / b;        // 14 (integer truncation)

    reveal(sum);
    reveal(quot);

    result 0;
end
```

> **Note on integer division:** Dividing two `whole` variables truncates the result toward zero. For decimal precision, use the `precise` type.

---

## 2. String Concatenation Operator (`+`)

The `+` operator is overloaded to support text concatenation when both operands are of type `series`:

```lors
algorithm genesis() -> whole
begin
    datum greeting : series = "Hello, ";
    datum name : series = "World";
    datum message : series = greeting + name;

    reveal(message); // Prints: Hello, World

    result 0;
end
```

*Reminder:* To concatenate numbers to a text string, convert them first using the `to_string(number)` built-in function.

---

## 3. Relational Operators (Comparison)

Relational operators compare two values and produce a boolean result (`state`, i.e., `true` or `false`):

| Operator | Meaning | Example |
| :---: | :--- | :--- |
| **`==`** | Equal to | `x == 10` |
| **`!=`** | Not equal to | `x != 0` |
| **`<`** | Less than | `a < b` |
| **`>`** | Greater than | `a > b` |
| **`<=`** | Less than or equal to | `counter <= 100` |
| **`>=`** | Greater than or equal to | `age >= 18` |

---

## 4. Logical Operators (`and`, `or`, `not`)

To compose boolean expressions, Lors uses keywords instead of punctuation symbols (`&&`, `||`, `!`):

| Operator | Meaning | Behavior |
| :---: | :--- | :--- |
| **`and`** | Logical Conjunction (AND) | Evaluates to `true` if and only if both conditions are true |
| **`or`** | Logical Disjunction (OR) | Evaluates to `true` if at least one condition is true |
| **`not`** | Logical Negation (NOT) | Inverts boolean state: `true` becomes `false` and vice versa |

### Example:
```lors
algorithm genesis() -> whole
begin
    datum age : whole = 20;
    datum has_permission : state = true;

    verify (age >= 18 and has_permission) then
        reveal("Access granted");
    conclude

    verify (not (age < 18)) then
        reveal("User is of legal age");
    conclude

    result 0;
end
```

---

## 5. Precedence and Evaluation Order

Expressions in Lors follow mathematical precedence:
1. Parenthesized expressions: `( ... )`
2. Unary operators: `not`, `-`
3. Multiplicative operators: `*`, `/`
4. Additive and concatenation operators: `+`, `-`
5. Relational operators: `<`, `<=`, `>`, `>=`, `==`, `!=`
6. Logical operators: `and`, then `or`

**Readability Practice:** Use explicit parentheses in complex arithmetic or boolean expressions to ensure readability.
