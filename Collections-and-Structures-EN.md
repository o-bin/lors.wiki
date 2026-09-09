# Collections and Structures in Lors

Lors provides two primary mechanisms to model compound and aggregated data:
1. **`sequence<T>`**: Contiguous, homogeneous dynamic arrays.
2. **`structure`**: Composite records grouping heterogeneous fields.

---

## 1. Dynamic Arrays and Sequences: `sequence<T>`

A sequence in Lors represents an ordered, contiguous list of elements of the same type, with $O(1)$ constant-time random access by index.

### Declaration and Initialization
Use `sequence<Type>` and enclose elements in brackets `[ ... ]` separated by commas:

```lors
datum numbers : sequence<whole> = [10, 20, 30, 40, 50];
datum floats : sequence<precise> = [1.5, 2.5, 3.5];
datum cities : sequence<series> = ["Caracas", "Valencia", "Merida"];
```

### Element Access (`arr[index]`)
Indices in Lors are zero-based:
```lors
algorithm genesis() -> whole
begin
    datum arr : sequence<whole> = [100, 200, 300];

    datum first : whole = arr[0];  // 100
    datum second : whole = arr[1]; // 200

    reveal(first);
    reveal(second);

    result 0;
end
```

### Element Modification
Reassign elements at existing indices using indexing syntax on the left-hand side of `=`:

```lors
algorithm genesis() -> whole
begin
    datum arr : sequence<whole> = [1, 2, 3];
    
    arr[1] = 99; // Modifies second element
    reveal(arr[1]); // Prints 99

    result 0;
end
```

### Iterating Over Sequences with `cycle`
```lors
algorithm genesis() -> whole
begin
    datum values : sequence<whole> = [10, 20, 30, 40];
    datum i : whole = 0;
    datum total_elements : whole = 4;

    cycle (i < total_elements) do
        reveal("Index " + to_string(i) + ": " + to_string(values[i]));
        i = i + 1;
    conclude

    result 0;
end
```

---

## 2. Composite Records: `structure`

Structures define custom types grouping related variables under a single name, equivalent to `struct` in C or Rust.

### Structure Declaration
Structures are declared at file scope before algorithms that reference them:

```lors
structure Server
begin
    datum host : series;
    datum port : whole;
    datum is_active : state;
end
```

### Instantiation (Implicit Constructor)
Declaring a structure automatically generates a constructor with the same identifier, taking arguments in the exact order fields were declared:

```lors
algorithm genesis() -> whole
begin
    datum srv : Server = Server("127.0.0.1", 8080, true);

    result 0;
end
```

### Member Access with Dot (`.`)
Read or modify individual fields using the dot operator:

```lors
algorithm genesis() -> whole
begin
    datum srv : Server = Server("127.0.0.1", 8080, true);

    reveal("Connecting to " + srv.host + " on port " + to_string(srv.port));

    srv.port = 9000;
    reveal("Updated port: " + to_string(srv.port));

    result 0;
end
```

---

## 3. Structures as Algorithm Parameters and Return Values

Structures are first-class citizens: they can be passed as parameters and returned from algorithms:

```lors
structure Vector2D
begin
    datum x : precise;
    datum y : precise;
end

algorithm add_vectors(v1 : Vector2D, v2 : Vector2D) -> Vector2D
begin
    datum new_x : precise = v1.x + v2.x;
    datum new_y : precise = v1.y + v2.y;
    
    datum res : Vector2D = Vector2D(new_x, new_y);
    result res;
end

algorithm genesis() -> whole
begin
    datum a : Vector2D = Vector2D(1.5, 2.0);
    datum b : Vector2D = Vector2D(3.5, 4.0);

    datum sum : Vector2D = add_vectors(a, b);

    reveal("Result vector X: " + to_string(sum.x)); // 5.0
    reveal("Result vector Y: " + to_string(sum.y)); // 6.0

    result 0;
end
```

---

## 4. What NOT to Do with Sequences and Structures

### Error 1: Index out-of-bounds access
Accessing indices beyond sequence boundaries (e.g., `arr[5]` on an array of length 3) accesses unallocated memory, causing memory corruption or a **segmentation fault**. Always track collection bounds.

### Error 2: Mixed types in sequence literals
Sequences are strictly homogeneous:
```lors
// ERROR: Cannot mix integers and strings in sequence
datum invalid : sequence<whole> = [1, "two", 3];
```

### Error 3: Accessing undeclared structure fields
The semantic analyzer verifies member fields at compile time. Accessing `srv.protocol` when `protocol` was not declared in `structure Server` produces an immediate compile-time error.
