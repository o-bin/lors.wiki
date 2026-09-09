# Librería Estándar y Funciones Integradas en Lors

Lors incorpora en su runtime una colección de funciones nativas (*built-ins*) altamente optimizadas, directamente vinculadas a la biblioteca matemática de C (`libm`) y a la biblioteca estándar (`libc`). No necesitas incluir cabeceras ni importar paquetes; están listas para usar.

---

## 1. Funciones Matemáticas

Todas las funciones matemáticas aceptan o devuelven números decimales (`precise`):

| Función | Descripción | Ejemplo de Uso | Resultado |
| :--- | :--- | :--- | :--- |
| **`sine(rad)`** | Seno de un ángulo en radianes | `sine(0.0)` | `0.0` |
| **`cosine(rad)`** | Coseno de un ángulo en radianes | `cosine(0.0)` | `1.0` |
| **`tan(rad)`** | Tangente de un ángulo en radianes | `tan(0.0)` | `0.0` |
| **`root(x)`** | Raíz cuadrada ($\sqrt{x}$) | `root(16.0)` | `4.0` |
| **`power(b, e)`** | Potencia ($b^e$) | `power(2.0, 3.0)` | `8.0` |
| **`absolute(x)`** | Valor absoluto ($|x|$) | `absolute(-10.5)` | `10.5` |
| **`math_pi`** | Constante $\pi$ | `reveal(math_pi)` | `3.141592653589793` |

### Ejemplo: Cálculo de la hipotenusa (Teorema de Pitágoras)
```lors
algorithm calcular_hipotenusa(cateto_a : precise, cateto_b : precise) -> precise
begin
    datum a2 : precise = power(cateto_a, 2.0);
    datum b2 : precise = power(cateto_b, 2.0);
    datum h : precise = root(a2 + b2);
    result h;
end

algorithm genesis() -> whole
begin
    datum hipo : precise = calcular_hipotenusa(3.0, 4.0);
    reveal("La hipotenusa de un triángulo 3-4 es: " + to_string(hipo)); // 5.0
    result 0;
end
```

---

## 2. Manipulación de Texto y Cadenas (`series`)

| Función | Descripción | Ejemplo | Resultado |
| :--- | :--- | :--- | :--- |
| **`length(s)`** | Devuelve el número de caracteres | `length("Lors")` | `4` |
| **`reverse(s)`** | Invierte el orden de los caracteres | `reverse("Hola")` | `"aloH"` |
| **`to_upper(s)`** | Convierte todo el texto a mayúsculas | `to_upper("hola 123")` | `"HOLA 123"` |
| **`to_lower(s)`** | Convierte todo el texto a minúsculas | `to_lower("HOLA")` | `"hola"` |
| **`substring(s, ini, len)`** | Extrae una subcadena desde `ini` con longitud `len` | `substring("Compilador", 0, 4)` | `"Comp"` |
| **`char_at(s, idx)`** | Devuelve el código numérico ASCII del caracter en `idx` | `char_at("ABC", 0)` | `65` |

### Ejemplo: Verificador de Palíndromos
```lors
algorithm genesis() -> whole
begin
    datum palabra : series = "radar";
    datum invertida : series = reverse(palabra);

    verify (palabra == invertida) then
        reveal("La palabra '" + palabra + "' es un palíndromo.");
    otherwise
        reveal("No es un palíndromo.");
    conclude

    result 0;
end
```

---

## 3. Comprobación y Clasificación de Caracteres

Estas funciones reciben el valor numérico entero (`whole`) correspondiente al código ASCII del caracter y devuelven un booleano (`state`):

| Función | Comprueba si el caracter es... | Ejemplo |
| :--- | :--- | :--- |
| **`is_upper(c)`** | Letra mayúscula (`A-Z`) | `is_upper(char_at("Hola", 0))` $\rightarrow$ `true` |
| **`is_lower(c)`** | Letra minúscula (`a-z`) | `is_lower(char_at("Hola", 1))` $\rightarrow$ `true` |
| **`is_digit(c)`** | Dígito numérico (`0-9`) | `is_digit(char_at("9", 0))` $\rightarrow$ `true` |
| **`is_alnum(c)`** | Alfanumérico (letra o número) | `is_alnum(char_at("!", 0))` $\rightarrow$ `false` |

---

## 4. Funciones de Conversión de Tipos

Lors ofrece funciones específicas para transformar datos entre formatos numéricos y textuales:

- **`to_string(valor)`**: Convierte un número entero (`whole`) o decimal (`precise`) en una cadena de texto (`series`).
- **`to_whole(texto : series) -> whole`**: Convierte una cadena de texto a número entero.
- **`to_precise(texto : series) -> precise`**: Convierte una cadena de texto a número decimal.

### Ejemplo de conversión:
```lors
algorithm genesis() -> whole
begin
    datum entrada_texto : series = "42";
    datum numero : whole = to_whole(entrada_texto);

    datum suma : whole = numero + 8;
    reveal("Resultado sumado: " + to_string(suma)); // 50

    result 0;
end
```
