# Operadores y Expresiones en Lors

Lors ofrece un conjunto completo de operadores matemáticos, lógicos y relacionales diseñados para evaluar expresiones de manera determinista.

---

## 1. Operadores Aritméticos

Lors soporta las cuatro operaciones matemáticas fundamentales tanto para números enteros (`whole`) como para números decimales (`precise`):

| Operador | Operación | Ejemplo con `whole` | Ejemplo con `precise` |
| :---: | :--- | :--- | :--- |
| **`+`** | Suma | `10 + 5` $\rightarrow$ `15` | `2.5 + 1.2` $\rightarrow$ `3.7` |
| **`-`** | Resta o Negativo unario | `10 - 4` $\rightarrow$ `6` / `-10` | `5.0 - 2.5` $\rightarrow$ `2.5` |
| **`*`** | Multiplicación | `7 * 6` $\rightarrow$ `42` | `3.0 * 2.5` $\rightarrow$ `7.5` |
| **`/`** | División | `20 / 4` $\rightarrow$ `5` (División entera) | `7.0 / 2.0` $\rightarrow$ `3.5` |

### Ejemplo:
```lors
algorithm genesis() -> whole
begin
    datum a : whole = 100;
    datum b : whole = 7;

    datum suma : whole = a + b;         // 107
    datum resta : whole = a - b;        // 93
    datum producto : whole = a * b;     // 700
    datum cociente : whole = a / b;     // 14 (división entera en whole)

    reveal(suma);
    reveal(cociente);

    result 0;
end
```

> **Nota sobre la división entera:** Al dividir dos variables de tipo `whole`, el resultado es un número truncado (sin decimales). Si requieres precisión decimal, utiliza el tipo `precise`.

---

## 2. Operador de Concatenación de Texto (`+`)

El operador `+` está sobrecargado para permitir la unión de cadenas de texto cuando ambos operandos son de tipo `series`:

```lors
algorithm genesis() -> whole
begin
    datum saludo : series = "Hola, ";
    datum nombre : series = "Mundo";
    datum resultado : series = saludo + nombre;

    reveal(resultado); // Imprime: Hola, Mundo

    result 0;
end
```

*Recuerda:* Para concatenar números a una cadena de texto, primero debes convertirlos usando la función `to_string(numero)`.

---

## 3. Operadores Relacionales (Comparación)

Permiten comparar dos valores y siempre producen un resultado de tipo booleano (`state`, es decir, `true` o `false`):

| Operador | Significado | Ejemplo |
| :---: | :--- | :--- |
| **`==`** | Igual a | `x == 10` |
| **`!=`** | Distinto de / No igual | `x != 0` |
| **`<`** | Menor que | `a < b` |
| **`>`** | Mayor que | `a > b` |
| **`<=`** | Menor o igual que | `contador <= 100` |
| **`>=`** | Mayor o igual que | `edad >= 18` |

---

## 4. Operadores Lógicos (`and`, `or`, `not`)

Para combinar condiciones booleanas, Lors utiliza palabras reservadas legibles en lugar de símbolos como `&&`, `||` o `!`:

| Operador | Significado | Comportamiento |
| :---: | :--- | :--- |
| **`and`** | Conjunción lógica (Y) | Es `true` solo si ambas condiciones son verdaderas |
| **`or`** | Disyunción lógica (O) | Es `true` si al menos una de las condiciones es verdadera |
| **`not`** | Negación unaria (NO) | Invierte el valor: convierte `true` en `false` y viceversa |

### Ejemplo:
```lors
algorithm genesis() -> whole
begin
    datum edad : whole = 20;
    datum tiene_permiso : state = true;

    verify (edad >= 18 and tiene_permiso) then
        reveal("Acceso concedido");
    conclude

    verify (not (edad < 18)) then
        reveal("El usuario es mayor de edad");
    conclude

    result 0;
end
```

---

## 5. Precedencia y Orden de Evaluación

Las expresiones en Lors respetan la jerarquía matemática estándar:
1. Expresiones entre paréntesis: `( ... )`
2. Operadores unarios: `not`, `-`
3. Multiplicación y división: `*`, `/`
4. Suma, resta y concatenación: `+`, `-`
5. Operadores relacionales: `<`, `<=`, `>`, `>=`, `==`, `!=`
6. Operadores lógicos: `and`, luego `or`

**Consejo de legibilidad:** Si tienes una expresión matemática o lógica con múltiples operaciones, usa paréntesis para hacer explícita tu intención.
