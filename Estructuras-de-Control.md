# Estructuras de Control en Lors

El flujo de ejecución de un programa en Lors se controla mediante dos estructuras fundamentales: la sentencia condicional **`verify`** y el bucle iterativo **`cycle`**.

En Lors, cada estructura de control se abre con una cláusula de acción (`then` o `do`) y se cierra de manera obligatoria con la palabra clave **`conclude`**.

---

## 1. La Sentencia Condicional: `verify`

El condicional en Lors evalúa una expresión de tipo booleano (`state`). Si la condición es `true`, ejecuta el bloque de código subsiguiente.

### Sintaxis simple:
```lors
verify (condicion) then
    // Instrucciones a ejecutar si la condición se cumple
conclude
```

### Sintaxis con rama alternativa (`otherwise`):
```lors
verify (condicion) then
    // Código si la condición es verdadera
otherwise
    // Código si la condición es falsa
conclude
```

### Ejemplo práctico:
```lors
algorithm genesis() -> whole
begin
    datum calificacion : whole = 85;

    verify (calificacion >= 50) then
        reveal("Aprobado con éxito");
    otherwise
        reveal("Reprobado, debes presentar recuperación");
    conclude

    result 0;
end
```

---

## 2. Condicionales Anidados y Múltiples Alternativas

Para evaluar múltiples condiciones en secuencia, se anida un nuevo bloque `verify` dentro de la sección `otherwise`:

```lors
algorithm genesis() -> whole
begin
    datum codigo_operacion : whole = 2;

    verify (codigo_operacion == 1) then
        reveal("Operación: Consultar saldo");
    otherwise
        verify (codigo_operacion == 2) then
            reveal("Operación: Realizar transferencia");
        otherwise
            verify (codigo_operacion == 3) then
                reveal("Operación: Retirar fondos");
            otherwise
                reveal("Operación no reconocida");
            conclude
        conclude
    conclude

    result 0;
end
```

> **Regla de oro:** Por cada `verify` que abras, debe existir exactamente un `conclude` que lo cierre.

---

## 3. El Bucle Iterativo: `cycle`

En Lors, todas las repeticiones se realizan con la estructura **`cycle`**. Funciona evaluando una condición antes de cada iteración: mientras la condición sea `true`, el bloque dentro de `do ... conclude` continuará ejecutándose.

### Sintaxis:
```lors
cycle (condicion_de_continuidad) do
    // Instrucciones que se repiten
conclude
```

### Ejemplo: Contador ascendente
```lors
algorithm genesis() -> whole
begin
    datum i : whole = 0;
    datum limite : whole = 5;

    cycle (i < limite) do
        reveal("Iteración número: " + to_string(i));
        i = i + 1; // Actualizamos la variable para avanzar hacia la condición de parada
    conclude

    reveal("Ciclo completado satisfactoriamente");
    result 0;
end
```

### Ejemplo: Acumulador (Sumatoria de los primeros 10 números)
```lors
algorithm genesis() -> whole
begin
    datum n : whole = 1;
    datum suma_total : whole = 0;

    cycle (n <= 10) do
        suma_total = suma_total + n;
        n = n + 1;
    conclude

    reveal("La suma de 1 al 10 es: " + to_string(suma_total)); // Imprime 55
    result 0;
end
```

---

## 4. Bucles Anidados

Puedes colocar un `cycle` dentro de otro para recorrer matrices o generar combinaciones:

```lors
algorithm genesis() -> whole
begin
    datum fila : whole = 0;

    cycle (fila < 3) do
        datum columna : whole = 0;
        cycle (columna < 2) do
            reveal("Coordenada: [" + to_string(fila) + ", " + to_string(columna) + "]");
            columna = columna + 1;
        conclude
        fila = fila + 1;
    conclude

    result 0;
end
```

---

## 5. Qué cosas NO debes hacer en estructuras de control

### Error 1: Olvidar el `conclude`
Cada bloque `verify` y `cycle` requiere obligatoriamente su propio `conclude`. Si olvidas uno, el analizador sintáctico no podrá determinar dónde termina el bloque y arrojará un error de compilación indicando que esperaba `conclude` antes del final del archivo.

### Error 2: Omitir la actualización en el cuerpo de un `cycle` (Bucle infinito)
Si la condición del bucle nunca cambia a `false`, el programa quedará atrapado en un bucle infinito consumiendo CPU al 100%. Asegúrate siempre de que dentro del bloque exista una instrucción que modifique el estado de la condición:
```lors
// ERROR GRAVE: Bucle infinito
datum contador : whole = 0;
cycle (contador < 10) do
    reveal(contador);
    // Falta: contador = contador + 1;
conclude
```

### Error 3: No usar paréntesis en la condición
La condición de `verify` y de `cycle` debe estar obligatoriamente encerrada entre paréntesis:
```lors
// INCORRECTO:
verify x > 0 then ... conclude

// CORRECTO:
verify (x > 0) then ... conclude
```
