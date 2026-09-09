# Glosario Completo de Palabras Clave, Identificadores Especiales y Símbolos de Lors

En Lors, cada palabra clave, identificador del sistema y símbolo cumple un propósito exclusivo, determinista y sin ambigüedades. 

A continuación se presenta el catálogo oficial y completo clasificado por su función técnica dentro del compilador.

---

## 1. Identificador Especial del Sistema: `genesis`

### `genesis`
* **Qué significa:** Origen, principio o punto de partida (del griego *génesis*).
* **Propósito:** Es el **identificador obligatorio y reservado para el punto de entrada principal** de cualquier programa ejecutable en Lors (equivalente a `main` en C, C++ o Rust).
* **Firma obligatoria:**
  ```lors
  algorithm genesis() -> whole
  begin
      // Inicio del programa
      result 0;
  end
  ```
* **Comportamiento interno:** Durante el enlazado del ejecutable, el compilador busca específicamente el algoritmo `genesis` para conectarlo con el punto de entrada del sistema operativo (`_start` / `main` de la biblioteca C). Si tu archivo no contiene `genesis`, el compilador no podrá generar un binario ejecutable independiente.

---

## 2. Palabras Clave Gramaticales Reservadas

### `algorithm`
* **Propósito:** Declara una función, procedimiento o método computacional reutilizable.
* **Ejemplo:** `algorithm calcular_total(precio : precise, cantidad : whole) -> precise`

### `begin`
* **Propósito:** Marca la apertura obligatoria del cuerpo de instrucciones de un `algorithm` o los campos de una `structure`. En Lors no se usan llaves `{ }`.
* **Ejemplo:** `begin`

### `end`
* **Propósito:** Cierra obligatoriamente el bloque abierto por un `begin` previo.
* **Ejemplo:** `end`

### `datum`
* **Propósito:** Declara una variable en memoria (del latín *datum*, dato singular). Cada sentencia `datum` declara una única variable con su tipo y su valor inicial.
* **Ejemplo:** `datum saldo : whole = 1000;`

### `structure`
* **Propósito:** Define un registro o tipo de dato compuesto personalizado que agrupa múltiples campos heterogéneos bajo un mismo nombre.
* **Ejemplo:**
  ```lors
  structure Punto2D
  begin
      datum x : precise;
      datum y : precise;
  end
  ```

### `incorporate`
* **Propósito:** Palabra clave reservada en la gramática para la modularización e inclusión de componentes entre archivos de código fuente.

### `verify`
* **Propósito:** Inicia una bifurcación condicional basada en una condición de tipo booleano (`state`). Equivale a la sentencia `if`.
* **Ejemplo:** `verify (edad >= 18) then ... conclude`

### `then`
* **Propósito:** Delimita el inicio de las instrucciones que se ejecutan cuando la condición de un `verify` se evalúa como verdadera (`true`).

### `otherwise`
* **Propósito:** Define la rama alternativa opcional de un `verify`. Se ejecuta únicamente cuando la condición fue falsa (`false`). Equivale a `else`.

### `conclude`
* **Propósito:** Cierra y finaliza obligatoriamente una estructura de control (`verify` o `cycle`). Elimina por diseño el problema del "else colgante" (*dangling else*).

### `cycle`
* **Propósito:** Declara un bucle iterativo que repite un bloque de instrucciones mientras su condición sea verdadera (`true`). Equivale a `while`.
* **Ejemplo:** `cycle (contador < 10) do ... conclude`

### `do`
* **Propósito:** Marca el inicio del bloque de instrucciones ejecutable subordinado a un bucle `cycle`.

### `result`
* **Propósito:** Devuelve el valor calculado al llamador y finaliza inmediatamente la ejecución del algoritmo actual. Equivale a `return`.
* **Ejemplo:** `result suma;`

### `reveal`
* **Propósito:** Imprime una expresión en la salida estándar (`stdout`) con salto de línea automático.
* **Ejemplo:** `reveal("Texto a mostrar");`

---

## 3. Tipos de Datos Primitivos y Colecciones

### `whole`
* **Significado:** Número entero de 64 bits con signo (`i64`). Rango: $-2^{63}$ a $2^{63}-1$.
* **Ejemplo:** `datum contador : whole = -42;`

### `precise`
* **Significado:** Número en coma flotante de doble precisión estándar IEEE 754 de 64 bits (`double` / `f64`).
* **Ejemplo:** `datum ratio : precise = 0.85;`

### `series`
* **Significado:** Cadena de texto alfanumérica inmutable terminada en null (`string`).
* **Ejemplo:** `datum mensaje : series = "Compilador Lors";`

### `state`
* **Significado:** Estado booleano lógico binario que solo admite `true` o `false`.
* **Ejemplo:** `datum activo : state = true;`

### `void`
* **Significado:** Tipo vacío utilizado exclusivamente en algoritmos que no devuelven ningún dato.
* **Ejemplo:** `algorithm registrar_log(msg : series) -> void`

### `sequence`
* **Significado:** Colección contigua y homogénea de elementos ordenados (`sequence<T>`).
* **Ejemplo:** `datum lista : sequence<whole> = [10, 20, 30];`

---

## 4. Operadores Lógicos y Literales

### `and`
* Conjunción booleana lógica (Y). Retorna `true` si ambos operandos son verdaderos.

### `or`
* Disyunción booleana lógica (O). Retorna `true` si al menos un operando es verdadero.

### `not`
* Negación booleana lógica unaria (NO). Invierte el valor de `true` a `false` o viceversa.

### `true` / `false`
* Literales de estado booleano que representan la verdad lógica o la falsedad lógica.

---

## 5. Funciones Integradas e Intrínsecas del Runtime (*Built-ins*)

Estas palabras corresponden a operaciones integradas en el compilador sin necesidad de bibliotecas externas:

### Entrada y Salida
* **`inquire()`**: Lee texto o números desde la entrada estándar (`stdin`).
* **`arg_count()`**: Devuelve la cantidad de argumentos de línea de comandos recibidos por el programa.
* **`arg_value(i)`**: Devuelve el argumento en la posición `i` como cadena de texto (`series`).

### Sistema de Archivos y Sistema Operativo
* **`file_write(ruta, datos)`**: Crea o sobreescribe un archivo en disco con el contenido especificado.
* **`file_read(ruta)`**: Lee y retorna el contenido íntegro de un archivo como `series`.
* **`file_exists(ruta)`**: Comprueba si un archivo existe en disco (retorna `state`).
* **`file_remove(ruta)`**: Elimina un archivo del disco.
* **`env_get(variable)`**: Obtiene el valor de una variable de entorno del sistema.
* **`execute_system(comando)`**: Ejecuta un comando en la consola del sistema operativo y retorna el código de salida.
* **`exit_program(codigo)`**: Finaliza la ejecución del proceso inmediatamente con un código de estado.

### Matemáticas
* **`sine(x)`**, **`cosine(x)`**, **`tan(x)`**: Trigonometría en radianes.
* **`root(x)`**: Raíz cuadrada ($\sqrt{x}$).
* **`power(base, exp)`**: Potenciación ($base^{exp}$).
* **`absolute(x)`** (o `abs` / `abs_val`): Valor absoluto.
* **`math_pi`**: Constante matemática $\pi$ (`3.141592653589793`).

### Manipulación de Texto y Caracteres
* **`length(s)`**: Longitud de una cadena o cantidad de elementos en una secuencia.
* **`reverse(s)`**: Invierte el orden de los caracteres de una cadena.
* **`to_upper(s)`** / **`to_lower(s)`**: Conversión entre mayúsculas y minúsculas.
* **`substring(s, inicio, largo)`**: Extrae una porción de texto.
* **`char_at(s, indice)`**: Obtiene el código ASCII del caracter en una posición.
* **`split_lines(s)`**: Divide un bloque de texto por saltos de línea.
* **`is_upper(c)`**, **`is_lower(c)`**, **`is_digit(c)`**, **`is_alnum(c)`**: Comprobación de categorías de caracteres.

### Conversión de Tipos
* **`to_string(x)`**: Convierte enteros (`whole`) o flotantes (`precise`) a texto (`series`).
* **`to_whole(s)`** (o `to_integer`): Convierte texto a entero de 64 bits.
* **`to_precise(s)`**: Convierte texto a flotante de doble precisión.

---

## 6. Símbolos Especiales y Delimitadores

* **`->`**: Flecha de tipo de retorno / mapeo de tipo. Separa la lista de parámetros del tipo de resultado en un algoritmo.
* **`:`**: Operador de asignación de tipo en variables (`datum x : whole`) y parámetros (`p : series`).
* **`;`**: Terminador obligatorio de instrucciones simples.
* **`//`**: Comentario de línea única; todo el texto posterior en la misma línea es ignorado por el compilador.
* **`[ ]`**: Delimitador de arreglos literales e indexación de secuencias (`arr[0]`).
* **`.`**: Operador punto para acceder a campos individuales de una `structure` (`punto.x`).
* **`(` `)`**: Paréntesis para agrupar expresiones, pasar argumentos a algoritmos y encerrar condiciones en `verify` y `cycle`.
