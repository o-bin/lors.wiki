# Entrada, Salida y Terminal en Lors

La interacción con el usuario a través de la terminal es un aspecto fundamental de cualquier programa de consola. Lors proporciona herramientas sencillas y potentes para imprimir datos en pantalla, leer información del teclado y procesar argumentos pasados por línea de comandos.

---

## 1. Salida por Pantalla: `reveal`

La palabra clave **`reveal`** es la instrucción que imprime datos en la salida estándar (`stdout`), añadiendo automáticamente un salto de línea al final:

```lors
reveal(expresion);
```

### Regla de oro de `reveal`
`reveal` toma **una sola expresión** como argumento. Puede ser un número, una cadena, un booleano o el resultado de una función:

```lors
algorithm genesis() -> whole
begin
    reveal("Hola, Lors!"); // Imprime texto
    reveal(100);            // Imprime un entero
    reveal(3.14159);        // Imprime un decimal
    reveal(true);           // Imprime el valor booleano
    
    result 0;
end
```

### ¿Cómo imprimir múltiples variables en una sola línea?
Si intentas escribir `reveal(x, y);` al estilo de Python o JavaScript, el compilador fallará. En Lors, debes concatenar los valores usando el operador `+`. Si los valores son numéricos, conviértelos a texto con **`to_string(...)`**:

```lors
algorithm genesis() -> whole
begin
    datum x : whole = 10;
    datum y : whole = 20;

    // Método correcto:
    reveal("Coordenada X: " + to_string(x) + " | Coordenada Y: " + to_string(y));

    result 0;
end
```

---

## 2. Lectura Interactiva desde el Teclado: `inquire`

Para recibir datos del usuario desde la entrada estándar (`stdin`), Lors provee la función integrada **`inquire()`**.

Lo fascinante de `inquire()` es que **se adapta automáticamente al tipo de variable donde la almacenas**:

### 1. Leer una cadena de texto (`series`):
```lors
algorithm genesis() -> whole
begin
    reveal("¿Cuál es tu nombre?");
    datum nombre : series = inquire();
    reveal("Hola, " + nombre + "!");
    result 0;
end
```

### 2. Leer un número entero (`whole`):
```lors
algorithm genesis() -> whole
begin
    reveal("Ingresa tu edad:");
    datum edad : whole = inquire();
    
    verify (edad >= 18) then
        reveal("Eres mayor de edad.");
    otherwise
        reveal("Eres menor de edad.");
    conclude

    result 0;
end
```

### 3. Leer un decimal (`precise`):
```lors
algorithm genesis() -> whole
begin
    reveal("Ingresa la temperatura en Celsius:");
    datum temp : precise = inquire();
    datum fahrenheit : precise = (temp * 1.8) + 32.0;
    
    reveal("Temperatura en Fahrenheit: " + to_string(fahrenheit));
    result 0;
end
```

---

## 3. Argumentos de Línea de Comandos: `arg_count` y `arg_value`

Cuando ejecutas un binario desde la terminal (por ejemplo: `./mi_programa archivo.txt --verbose`), Lors permite leer esos parámetros mediante dos funciones nativas:

- **`arg_count()` -> whole**: Devuelve la cantidad total de argumentos pasados al programa (incluyendo el propio nombre del ejecutable en la posición 0).
- **`arg_value(indice : whole)` -> series**: Devuelve el argumento en la posición indicada como una cadena de texto (`series`).

### Ejemplo: Herramienta CLI que procesa argumentos
```lors
algorithm genesis() -> whole
begin
    datum total_args : whole = arg_count();
    reveal("Total de argumentos recibidos: " + to_string(total_args));

    datum i : whole = 0;
    cycle (i < total_args) do
        reveal("Argumento [" + to_string(i) + "]: " + arg_value(i));
        i = i + 1;
    conclude

    result 0;
end
```

Si compilas este programa y lo ejecutas:
```bash
lr cli.lr
./cli datos.csv 100
```
La salida será:
```text
Total de argumentos recibidos: 3
Argumento [0]: ./cli
Argumento [1]: datos.csv
Argumento [2]: 100
```

---

## 4. Qué cosas NO debes hacer en Entrada y Salida

### Error 1: Poner comas dentro de `reveal`
```lors
// INCORRECTO (Error sintáctico / segfault):
reveal("El resultado es", total);

// CORRECTO:
reveal("El resultado es " + to_string(total));
```

### Error 2: Asignar `inquire()` a un tipo incompatible sin validar
`inquire()` espera recibir datos válidos acordes al tipo de la variable receptora. Si declaras `datum n : whole = inquire();` y el usuario ingresa letras en lugar de números, la conversión numérica en el runtime fallará. Asegúrate de orientar al usuario con un mensaje claro antes de llamar a `inquire()`.
