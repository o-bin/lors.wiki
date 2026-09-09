# Funciones y Algoritmos en Lors

En Lors, los módulos de lógica reutilizable se denominan **`algorithm`**. Un algoritmo encapsula un conjunto de instrucciones que pueden recibir cero o más parámetros, realizar cómputos y devolver un resultado al llamador.

---

## 1. Definición Básica de un Algoritmo

La sintaxis general para declarar un algoritmo es:

```lors
algorithm nombre_algoritmo(param1 : tipo1, param2 : tipo2) -> tipo_retorno
begin
    // Instrucciones
    result valor_a_retornar;
end
```

### Ejemplo de función simple:
```lors
algorithm duplicar(numero : whole) -> whole
begin
    datum res : whole = numero * 2;
    result res;
end

algorithm genesis() -> whole
begin
    datum entrada : whole = 21;
    datum salida : whole = duplicar(entrada);
    
    reveal(salida); // Imprime 42
    result 0;
end
```

---

## 2. Cómo Pasar Múltiples Parámetros

Lors soporta múltiples parámetros separados por comas, pero exige una regla inquebrantable: **cada parámetro debe tener su tipo de dato explícito precedido por dos puntos (`:`)**.

### Ejemplo con 3 parámetros:
```lors
algorithm calcular_volumen(largo : precise, ancho : precise, alto : precise) -> precise
begin
    datum volumen : precise = largo * ancho * alto;
    result volumen;
end

algorithm genesis() -> whole
begin
    datum v : precise = calcular_volumen(10.0, 5.0, 2.0);
    reveal("El volumen calculado es: " + to_string(v)); // 100.0
    result 0;
end
```

---

## 3. Algoritmos sin Retorno (`-> void`)

Si una función realiza una tarea que no necesita devolver ningún valor (por ejemplo, imprimir un encabezado o registrar un mensaje), se especifica el tipo de retorno **`void`**:

```lors
algorithm imprimir_separador() -> void
begin
    reveal("==========================================");
end

algorithm genesis() -> whole
begin
    imprimir_separador();
    reveal("Programa Principal en Ejecución");
    imprimir_separador();
    
    result 0;
end
```

En funciones `void`, la sentencia `result;` es opcional; si se omite, la función retorna automáticamente al alcanzar la palabra clave `end`.

---

## 4. Recursión

Lors soporta recursión de forma nativa. Cada llamada recursiva crea su propio marco de pila en memoria:

```lors
// Cálculo del factorial de forma recursiva
algorithm factorial(n : whole) -> whole
begin
    verify (n <= 1) then
        result 1;
    otherwise
        result n * factorial(n - 1);
    conclude
end

algorithm genesis() -> whole
begin
    datum f : whole = factorial(5);
    reveal("Factorial de 5 es: " + to_string(f)); // Imprime 120
    result 0;
end
```

---

## 5. Prototipos Externos

Si necesitas declarar una función implementada en otra biblioteca o en código nativo externo sin definir su cuerpo en Lors, puedes declarar su prototipo terminando la línea en un punto y coma `;` (sin bloque `begin ... end`):

```lors
// Prototipo de una función externa
algorithm libreria_externa_calculo(dato : whole) -> whole;
```

---

## 6. Qué cosas NO debes hacer con algoritmos

### Error 1: Omitir los tipos en los parámetros (Causa de Fallo de Segmentación)
Este es el error más frecuente para quienes vienen de lenguajes como Python o JavaScript:
```lors
// ESTO ES UN ERROR GRAVE:
algorithm sumar(a, b) -> whole
begin
    result a + b;
end
```
**Por qué ocurre:** Lors es un lenguaje no ambiguo de bajo nivel. Si no especificas `: whole`, el compilador no puede deducir el tamaño en bytes que debe reservar en la pila ni los registros de procesador para la llamada a nivel de máquina. Al encontrarse una coma sin el tipo previo, el parser queda en un estado inconsistente y genera una violación de segmento (*segmentation fault*).

**Forma correcta:**
```lors
algorithm sumar(a : whole, b : whole) -> whole
begin
    result a + b;
end
```

### Error 2: Devolver un tipo incompatible con la firma
Si declaras `-> whole`, no puedes retornar un `series` ni un `precise` sin convertirlo previamente:
```lors
// ERROR:
algorithm obtener_numero() -> whole
begin
    result "42"; // Error: "42" es series, se esperaba whole
end
```

### Error 3: Modificar los parámetros como si fueran copias independientes
En la versión actual de Lors, es una buena práctica declarar variables locales con `datum` dentro de la función para manipular cálculos complejos en lugar de sobreescribir los parámetros directamente en la lógica inicial.
