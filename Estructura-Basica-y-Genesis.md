# Estructura Básica de un Programa y el Algoritmo Genesis

En Lors, cada archivo ejecutable debe tener una estructura clara y predecible. A diferencia de lenguajes como C, C++ o Rust donde la función principal suele llamarse `main`, en Lors el punto de entrada oficial y obligatorio se llama **`genesis`**.

---

## 1. El Algoritmo `genesis`

El punto donde comienza la ejecución de todo programa en Lors se define con la siguiente firma:

```lors
algorithm genesis() -> whole
begin
    // El cuerpo del programa se escribe aquí
    result 0;
end
```

### Desglose de cada elemento:
- **`algorithm`**: Es la palabra reservada que indica la definición de una función o procedimiento en Lors.
- **`genesis()`**: Es el identificador único del punto de entrada. En su forma estándar no recibe argumentos directamente en los paréntesis; los argumentos de línea de comandos se obtienen a través de las funciones del sistema (`arg_count()` y `arg_value()`).
- **`-> whole`**: Indica el tipo de dato que retorna el algoritmo. Para `genesis`, siempre debe retornar un entero (`whole`), que representa el código de salida que el programa entrega al sistema operativo (por convención, `0` indica ejecución exitosa sin errores).
- **`begin` y `end`**: Son los delimitadores obligatorios que abren y cierran el bloque de instrucciones de la función. En Lors no se usan llaves `{ }`.
- **`result 0;`**: Es la instrucción que finaliza la ejecución de la función y devuelve el valor especificado al llamador.

---

## 2. Delimitación de Sentencias: El Punto y Coma (`;`)

En Lors, cada instrucción simple debe terminar obligatoriamente con un punto y coma `;`. 

El analizador sintáctico de Lors no asume finales de línea automáticos como en Python o JavaScript. Esto garantiza que el código sea completamente independiente de los saltos de línea o espacios en blanco accidentales.

```lors
algorithm genesis() -> whole
begin
    datum a : whole = 5;
    datum b : whole = 10;
    reveal(a + b);
    result 0;
end
```

---

## 3. Comentarios en el Código

Lors soporta comentarios de línea utilizando dos barras diagonales `//`:

```lors
// Esto es un comentario explicativo. El compilador lo ignora por completo.
algorithm genesis() -> whole
begin
    datum respuesta : whole = 42; // También se puede comentar al final de una línea
    reveal(respuesta);
    result 0;
end
```

---

## 4. Qué cosas NO debes hacer en la estructura básica

Para que no te encuentres con errores inesperados o fallos de segmentación, ten muy presentes estas reglas:

### Error 1: Llamar a la función principal `main`
Si escribes:
```lors
// INCORRECTO:
algorithm main() -> whole
begin
    reveal("Hola");
    result 0;
end
```
El compilador compilará la función `main`, pero el enlazador no encontrará el punto de entrada `genesis` y fallará al intentar crear el ejecutable. **Siempre usa `genesis`**.

### Error 2: Omitir la sentencia `result`
Si defines que una función o `genesis` retorna `-> whole`, estás firmando un contrato estricto con el compilador. Si olvidas colocar `result <valor>;` antes de `end`, la función llegará al final sin devolver un valor en el registro de retorno de la CPU, lo que genera comportamiento indefinido en el sistema operativo.

### Error 3: Usar llaves `{}` en lugar de `begin` y `end`
En Lors, los bloques de algoritmos siempre usan `begin` y `end`. Las llaves `{}` no existen en la gramática de funciones.

---

## Resumen de la Estructura Mínima

Copia esta plantilla cada vez que vayas a iniciar un nuevo programa en Lors:

```lors
algorithm genesis() -> whole
begin
    // Tu lógica aquí
    
    result 0;
end
```
Guarda el archivo con extensión `.lr` (por ejemplo, `app.lr`) y compílalo desde tu consola:
```bash
lr app.lr
./app
```
