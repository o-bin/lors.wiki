# Standard Library and Built-in Utilities in Lors

Lors includes optimized runtime built-in functions linked directly to the C math library (`libm`) and standard library (`libc`). No imports or header inclusions are necessary.

---

## 1. Mathematical Functions

All mathematical functions operate on or produce double-precision floats (`precise`):

| Function | Description | Example | Result |
| :--- | :--- | :--- | :--- |
| **`sine(rad)`** | Sine in radians | `sine(0.0)` | `0.0` |
| **`cosine(rad)`** | Cosine in radians | `cosine(0.0)` | `1.0` |
| **`tan(rad)`** | Tangent in radians | `tan(0.0)` | `0.0` |
| **`root(x)`** | Square root ($\sqrt{x}$) | `root(16.0)` | `4.0` |
| **`power(b, e)`** | Exponentiation ($b^e$) | `power(2.0, 3.0)` | `8.0` |
| **`absolute(x)`** | Absolute value ($|x|$) | `absolute(-10.5)` | `10.5` |
| **`math_pi`** | Constant $\pi$ | `reveal(math_pi)` | `3.141592653589793` |

### Example: Hypotenuse Calculation (Pythagorean Theorem)
```lors
algorithm calculate_hypotenuse(a : precise, b : precise) -> precise
begin
    datum a2 : precise = power(a, 2.0);
    datum b2 : precise = power(b, 2.0);
    datum h : precise = root(a2 + b2);
    result h;
end

algorithm genesis() -> whole
begin
    datum hyp : precise = calculate_hypotenuse(3.0, 4.0);
    reveal("Hypotenuse of 3-4 triangle: " + to_string(hyp)); // 5.0
    result 0;
end
```

---

## 2. String Manipulation and Text Utilities

| Function | Description | Example | Result |
| :--- | :--- | :--- | :--- |
| **`length(s)`** | Character count or sequence size | `length("Lors")` | `4` |
| **`reverse(s)`** | Inverts character order | `reverse("Hello")` | `"olleH"` |
| **`to_upper(s)`** | Converts to uppercase | `to_upper("hi 123")` | `"HI 123"` |
| **`to_lower(s)`** | Converts to lowercase | `to_lower("HI")` | `"hi"` |
| **`substring(s, start, len)`** | Extracts substring slice | `substring("Compiler", 0, 4)` | `"Comp"` |
| **`char_at(s, idx)`** | Returns ASCII code at `idx` | `char_at("ABC", 0)` | `65` |

### Example: Palindrome Verifier
```lors
algorithm genesis() -> whole
begin
    datum word : series = "radar";
    datum rev : series = reverse(word);

    verify (word == rev) then
        reveal("The word '" + word + "' is a palindrome.");
    otherwise
        reveal("Not a palindrome.");
    conclude

    result 0;
end
```

---

## 3. Character Classification

Functions accept an integer ASCII code (`whole`) and return a boolean (`state`):

| Function | Checks if character is... | Example |
| :--- | :--- | :--- |
| **`is_upper(c)`** | Uppercase letter (`A-Z`) | `is_upper(char_at("Hello", 0))` $\rightarrow$ `true` |
| **`is_lower(c)`** | Lowercase letter (`a-z`) | `is_lower(char_at("Hello", 1))` $\rightarrow$ `true` |
| **`is_digit(c)`** | Numeric digit (`0-9`) | `is_digit(char_at("9", 0))` $\rightarrow$ `true` |
| **`is_alnum(c)`** | Alphanumeric (letter or number) | `is_alnum(char_at("!", 0))` $\rightarrow$ `false` |

---

## 4. Type Casting and Conversions

- **`to_string(value)`**: Converts integers (`whole`) or floats (`precise`) to strings (`series`).
- **`to_whole(text : series) -> whole`**: Parses text to a 64-bit integer.
- **`to_precise(text : series) -> precise`**: Parses text to a double-precision float.

### Example:
```lors
algorithm genesis() -> whole
begin
    datum input_text : series = "42";
    datum number : whole = to_whole(input_text);

    datum total : whole = number + 8;
    reveal("Calculated: " + to_string(total)); // 50

    result 0;
end
```
