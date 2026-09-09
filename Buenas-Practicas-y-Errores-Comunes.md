# Buenas Prácticas y Errores Comunes en Lors

Al ser un lenguaje diseñado con una sintaxis rígida y sin ambigüedades, Lors espera que el programador sea preciso. Esta guía recopila los errores más habituales que experimentan los desarrolladores al empezar con Lors y las mejores prácticas para escribir código limpio, robusto y eficiente.

---

## 1. Los Tres Errores Sintácticos Más Comunes

### Error 1: Olvidar los dos puntos y el tipo en los parámetros de un algoritmo
* **El fallo:** Escribir parámetros al estilo de lenguajes de tipado dinámico:
  ```lors
  // INCORRECTO:
  algorithm calcular(x, y) -> whole
  begin
      result x + y;
  end
  ```
* **Consecuencia:** Como Lors compila directamente a bajo nivel, necesita saber los tipos exactos de cada registro de llamada. Si no encuentra los dos puntos `:`, el árbol sintáctico se corrompe y puede generar un fallo de segmentación (*segmentation fault*) durante la emisión de código.
* **La solución:** Declara siempre cada parámetro con su tipo explícito:
  ```lors
  // CORRECTO:
  algorithm calcular(x : whole, y : whole) -> whole
  begin
      result x + y;
  end
  ```

---

### Error 2: Intentar pasar múltiples argumentos a `reveal(...)`
* **El fallo:** Intentar separar valores por coma en `reveal`:
  ```lors
  // INCORRECTO:
  reveal("El valor de X es: ", x);
  ```
* **Consecuencia:** `reveal` solo acepta **una única expresión**. Al ver la coma, el analizador detecta un token inesperado y aborta.
* **La solución:** Concatena usando `+` y convierte los números a texto con `to_string(...)`:
  ```lors
  // CORRECTO:
  reveal("El valor de X es: " + to_string(x));
  ```

---

### Error 3: Declarar múltiples variables en una sola línea de `datum`
* **El fallo:**
  ```lors
  // INCORRECTO:
  datum a, b : whole = 0;
  datum (x, y);
  ```
* **Consecuencia:** Cada sentencia `datum` en Lors está reservada para una única variable, garantizando que el tipo y el valor inicial queden 100% claros.
* **La solución:** Declara cada variable en su propia línea:
  ```lors
  // CORRECTO:
  datum a : whole = 0;
  datum b : whole = 0;
  ```

---

## 2. Errores de Tiempo de Ejecución (Runtime)

### 1. Acceso a índices fuera de rango en secuencias (*Buffer Overflow*)
Lors no utiliza una máquina virtual pesada que compruebe límites en cada milisegundo de ejecución para no restar rendimiento nativo al procesador.

Si tienes un arreglo de tamaño 3:
```lors
datum arr : sequence<whole> = [10, 20, 30];
```
Los índices válidos son `0`, `1` y `2`. Si intentas acceder a `arr[3]` o `arr[10]`, estarás leyendo memoria no asignada, lo que ocasionará corrupción de datos o una violación de segmento del sistema operativo.

**Buenas prácticas:** Mantén siempre una variable o constante que guarde el tamaño de la secuencia y utilízala en tus condiciones de bucle:
```lors
datum total : whole = 3;
datum i : whole = 0;
cycle (i < total) do
    reveal(arr[i]);
    i = i + 1;
conclude
```

---

### 2. División por cero
La división por cero es una trampa mortal a nivel de hardware. Si el divisor llega a ser cero, la CPU disparará una excepción fatal de punto flotante o de división aritmética:

```lors
algorithm dividir_seguro(a : precise, b : precise) -> precise
begin
    verify (absolute(b) < 0.00001) then
        reveal("Aviso: Intento de división por cero evitado.");
        result 0.0;
    otherwise
        result a / b;
    conclude
end
```

---

## 3. Evitar el Código "Amañado" (*Hardcoded*)

Un principio clave del desarrollo en Lors es la claridad arquitectónica. No dejes números mágicos ni rutas de archivos fijadas directamente en el medio de las operaciones lógicas:

```lors
// CODIGO AMAÑADO (A evitar):
algorithm procesar() -> whole
begin
    datum r : series = file_read("/tmp/data_test_99.bin");
    result 0;
end

// CODIGO MODULAR Y LIMPIO:
algorithm procesar_archivo(ruta : series) -> whole
begin
    verify (file_exists(ruta)) then
        datum contenido : series = file_read(ruta);
        // ... procesar contenido
        result 0;
    otherwise
        reveal("Error: Archivo no encontrado: " + ruta);
        result 1;
    conclude
end
```

---

## 4. Cómo Depurar tu Código con la Bandera `-debug`

Si tu programa en Lors no compila o estás recibiendo un error inesperado al generar el binario, el compilador `lr` incluye la bandera **`-debug`**:

```bash
lr mi_programa.lr -debug
```

### ¿Qué hace `-debug`?
1. Muestra la traza paso a paso del compilador durante el análisis léxico, el parseo del AST y la verificación semántica de tipos.
2. Si la fase de backend falla, imprime en consola el registro detallado con la línea exacta y el motivo del fallo, permitiéndote identificar si el problema radica en un tipo inconsistente, una función no declarada o un identificador mal escrito.
