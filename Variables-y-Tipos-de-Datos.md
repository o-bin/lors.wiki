# Variables y Tipos de Datos en Lors

En Lors, la gestión de memoria y el sistema de tipos fueron construidos para ser completamente transparentes y predecibles. No existen tipos con nombres oscuros o ambiguos como `long`, `unsigned short` o `auto`. Cada tipo describe de manera inequívoca la naturaleza del dato.

---

## 1. Declaración de Variables con `datum`

Toda variable en Lors se declara mediante la palabra reservada **`datum`**, seguida obligatoriamente del nombre de la variable, dos puntos `:`, el tipo de dato y su valor inicial:

```lors
datum nombre_variable : tipo = valor_inicial;
```

### Ejemplo:
```lors
algorithm genesis() -> whole
begin
    datum edad : whole = 25;
    datum pi : precise = 3.14159;
    datum saludo : series = "Hola, Lors!";
    datum activo : state = true;

    reveal(edad);
    reveal(saludo);

    result 0;
end
```

---

## 2. El Catálogo de Tipos Primitivos

Lors ofrece 4 tipos de datos primitivos fundamentales y un tipo especial para funciones sin retorno:

| Tipo en Lors | Significado | Representación Interna | Rango o Valores Posibles |
| :--- | :--- | :--- | :--- |
| **`whole`** | Número entero con signo | Entero de 64 bits (`i64`) | $-2^{63}$ a $2^{63} - 1$ |
| **`precise`** | Número decimal / flotante | Coma flotante de 64 bits (`double`) | Precisión doble estándar IEEE 754 |
| **`series`** | Cadena de texto | Puntero a caracteres contiguos terminados en null (`ptr` / `i8*`) | Texto delimitado por comillas dobles `"..."` |
| **`state`** | Estado booleano lógico | Booleano de 1 bit (`i1`) | Únicamente `true` o `false` |
| **`void`** | Ausencia de tipo | Vacío | Se utiliza en funciones que no devuelven ningún valor |

---

## 3. Reasignación de Variables

Una variable declarada con `datum` puede cambiar su valor más adelante en el código utilizando el operador de asignación `=`. 

**Regla de oro:** El nuevo valor asignado debe ser del **mismo tipo exacto** con el que la variable fue creada:

```lors
algorithm genesis() -> whole
begin
    datum contador : whole = 0;
    reveal(contador); // Imprime 0

    contador = 10;
    reveal(contador); // Imprime 10

    contador = contador + 5;
    reveal(contador); // Imprime 15

    result 0;
end
```

---

## 4. Buenas Prácticas: Evitar Valores "Amañados" (*Hardcoded*)

En el desarrollo de software profesional, un error muy común es dejar valores **amañados** (fijos en el código) en lugar de abstraerlos en variables o parámetros configurables.

### Ejemplo de código con valores amañados (A evitar):
```lors
// MAL: El tamaño del búfer y el límite están amañados directamente en la lógica
algorithm genesis() -> whole
begin
    datum i : whole = 0;
    cycle (i < 500) do // ¿Por qué 500? Si cambia el requerimiento, hay que buscar y cambiar todo a mano
        i = i + 1;
    conclude
    result 0;
end
```

### Ejemplo limpio y profesional:
```lors
// BIEN: Se declaran variables descriptivas que dan claridad al propósito del dato
algorithm genesis() -> whole
begin
    datum limite_iteraciones : whole = 500;
    datum i : whole = 0;

    cycle (i < limite_iteraciones) do
        i = i + 1;
    conclude

    result 0;
end
```

---

## 5. Qué cosas NO debes hacer con `datum` y los tipos

### Error 1: Declarar múltiples variables en la misma línea
Lors no permite comas en la declaración `datum`:
```lors
// ESTO ES UN ERROR (causa fallo en el parser):
datum a, b : whole = 10;
datum (x, y);

// FORMA CORRECTA:
datum a : whole = 10;
datum b : whole = 10;
```

### Error 2: Omitir los dos puntos `:` o el tipo de dato
Lors es fuertemente tipado. No existe tipado implícito:
```lors
// ESTO ES UN ERROR:
datum numero = 100;

// FORMA CORRECTA:
datum numero : whole = 100;
```

### Error 3: Mezclar tipos en una asignación sin convertir
No puedes asignarle un decimal a un entero ni viceversa directamente:
```lors
// ESTO ES UN ERROR DE TIPOS:
datum precio : whole = 10.5; // Error: 10.5 es precise, no whole

// FORMA CORRECTA:
datum precio : precise = 10.5;
```
Para realizar conversiones explícitas, Lors dispone de funciones dedicadas como `to_whole(...)` y `to_precise(...)`.
