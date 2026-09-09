# El Operador Flecha (->) y la Tabla de Símbolos en Lors

Para comprender cómo Lors garantiza que no existan comportamientos indefinidos ni errores de memoria sorpresa, es necesario entender dos pilares fundamentales de su diseño: el operador flecha **`->`** y la **Tabla de Símbolos** (*Symbol Table*).

---

## 1. El Operador Flecha (`->`): Mapeo de Tipos y Contrato de Retorno

En la definición de cualquier algoritmo en Lors, verás siempre el símbolo `->`:

```lors
algorithm calcular_potencia(base : precise, exponente : precise) -> precise
```

### ¿Qué representa el operador `->`?
1. **Fundamento en Teoría de Tipos**: En matemáticas y ciencias de la computación teórica, una función no es más que una transformación que mapea elementos de un conjunto origen (dominio) hacia un conjunto destino (codominio):
   $$f: \text{Dominio} \longrightarrow \text{Codominio}$$
   El operador `->` en Lors materializa explícitamente esta transición: a la izquierda quedan todos los datos que entran; a la derecha se define qué tipo de dato debe salir.

2. **Cero Ambigüedad Sintáctica**: En lenguajes como C (`int foo()`), el tipo de retorno se coloca antes del nombre de la función, lo que dificulta la lectura cuando se manejan tipos complejos o punteros anidados. Al ubicar `-> tipo` al final de la firma, Lors permite que el analizador sintáctico identifique primero el nombre y los parámetros sin ambigüedad antes de validar el tipo de salida.

3. **Contrato de Retorno y Convención de Llamada**:
   El operador `->` establece un contrato inquebrantable con el generador de código nativo:
   - Si un algoritmo declara `-> whole`, el compilador sabe que al llegar a la sentencia `result`, el valor de 64 bits debe colocarse en el registro acumulador de la CPU (como el registro `RAX` en la arquitectura x86-64).
   - Si declara `-> precise`, el compilador emitirá las instrucciones necesarias para colocar el dato en los registros de punto flotante de la CPU (como `XMM0`).
   - Si declara `-> void`, el compilador sabe que no debe reservar registros de retorno ni esperar una expresión en `result`.

---

## 2. La Tabla de Símbolos en Lors

En teoría de compiladores, la **Tabla de Símbolos** es el "cerebro administrativo" del análisis semántico. Es la estructura de datos que rastrea cada identificador presente en el código fuente, garantizando que ninguna variable ni función se utilice de manera incorrecta.

### ¿Cómo opera la tabla de símbolos en Lors?
Lors implementa su tabla de símbolos mediante un registro jerárquico por capas de ámbito (*scopes*):

1. **Pila de Ámbitos (`sym_current_scope`)**:
   - Ámbito 0: Nivel global (funciones y estructuras).
   - Ámbito 1: Nivel de función (parámetros y variables locales declaradas con `datum`).
   - Ámbito 2 o superior: Bloques anidados dentro de condicionales `verify` o bucles `cycle`.

2. **Entrada y Salida de Ámbitos**:
   - Cuando el compilador ingresa a un bloque o algoritmo, ejecuta `sym_enter_scope()`, subiendo el nivel de profundidad.
   - Cada variable declarada con `datum` se registra con su nombre, su tipo y su nivel de ámbito actual.
   - Al alcanzar `conclude` o `end`, el compilador ejecuta `sym_exit_scope()`. En ese instante, **todas las variables que pertenecían a ese nivel se eliminan de la tabla**.

3. **Búsqueda Jerárquica Hacia Atrás (`sym_lookup_var`)**:
   Cuando escribes el nombre de una variable en una expresión (por ejemplo, `total + 5`), el compilador busca el identificador en la tabla de símbolos comenzando desde el ámbito más profundo hacia el exterior. Esto permite el sombreado léxico (*lexical scoping*), garantizando que las variables locales tengan prioridad sobre variables del mismo nombre en ámbitos más externos.

---

## 3. Registro de Funciones y Verificación de Firmas

La tabla de símbolos de Lors no solo rastrea variables; también mantiene un catálogo riguroso de todas las funciones del programa:

- **Nombre del algoritmo**.
- **Cantidad exacta de parámetros requeridos**.
- **Tipo de dato de cada parámetro**.
- **Tipo de retorno fijado por el operador `->`**.

### ¿Qué previene esto?
Si en tu código intentas invocar una función pasándole 2 argumentos cuando fue declarada para recibir 3, o si intentas pasarle un `series` a un parámetro que esperaba un `whole`, la tabla de símbolos detecta la discordancia inmediatamente durante el análisis semántico y detiene la compilación, impidiendo que se genere un ejecutable corrupto que pueda fallar en la máquina del usuario.
