# Bienvenidos a la Documentación Oficial de Lors

Lors es un lenguaje de programación de sistemas compilado, fuertemente tipado y de sintaxis rigurosamente determinista. Fue concebido bajo una premisa fundamental: **eliminar por completo las ambigüedades de sintaxis y los comportamientos indefinidos**, ofreciendo una alternativa clara y directa que se compila a código máquina nativo mediante una cadena de compilación autosuficiente desarrollada desde cero.

A diferencia de otros lenguajes de sistemas que acumulan décadas de reglas implícitas o sistemas de tipos abrumadores, Lors te exige ser explícito en cada declaración, bloque y llamada, asegurando que lo que escribes en el código fuente sea exactamente lo que la máquina ejecuta en memoria.

---

## Filosofía del Lenguaje

1. **Cero ambigüedad**: No existen conversiones de tipo ocultas ni inferencias automáticas impredecibles. Cada dato tiene su tipo y cada operación está claramente delimitada.
2. **Determinismo estructural**: Cada bloque tiene un inicio y un fin evidentes (`begin ... end`, `verify ... then ... conclude`, `cycle ... do ... conclude`).
3. **Cercanía al silicio**: Lors compila directamente a binarios nativos independientes, sin máquinas virtuales intermedias ni recolección de basura obligatoria en su etapa moderna.
4. **Independencia y soberanía técnica**: El compilador de Lors se reproduce y se compila a sí mismo, alcanzando la singularidad completa en su arquitectura modular.

---

## Primer Programa en Lors: Hola Mundo

Todo programa en Lors inicia su ejecución en el punto de entrada obligatorio llamado `genesis`.

Crea un archivo llamado `hola.lr`:

```lors
algorithm genesis() -> whole
begin
    reveal("Hola, bienvenido al lenguaje Lors!");
    result 0;
end
```

### Compilación y Ejecución

Si ya instalaste Lors globalmente en tu sistema, dispones del comando oficial `lr`:

```bash
# Compilar el archivo fuente a binario nativo
lr hola.lr

# Ejecutar el binario generado
./hola
```

Verás en tu terminal:
```text
Hola, bienvenido al lenguaje Lors!
```

---

## Mapa de la Documentación

Esta Wiki está organizada paso a paso para que aprendas el lenguaje en su totalidad, comprendiendo la sintaxis, las reglas obligatorias y las trampas que debes evitar:

1. [[Historia y Genealogía|Historia-y-Genealogia]]: La crónica de cómo nació Lors y evolucionó a lo largo de 7 generaciones.
2. [[Glosario de Palabras Clave|Glosario-de-Palabras-Clave]]: Significado individual e independiente de cada una de las 23 palabras reservadas.
3. [[Estructura Básica y Genesis|Estructura-Basica-y-Genesis]]: Anatomía de un programa, el algoritmo `genesis`, bloques y retorno.
4. [[Variables y Tipos de Datos|Variables-y-Tipos-de-Datos]]: Declaración con `datum`, tipos primitivos (`whole`, `precise`, `series`, `state`).
5. [[El Operador Flecha (->) y Tablas de Símbolos|Tablas-de-Simbolos-y-Operador-Flecha]]: Fundamentos del operador `->`, análisis semántico y pila de ámbitos.
6. [[Operadores y Expresiones|Operadores-y-Expresiones]]: Aritmética, lógica booleana, relaciones y concatenación.
7. [[Estructuras de Control|Estructuras-de-Control]]: Condicionales (`verify`) y bucles iterativos (`cycle`).
8. [[Colecciones y Estructuras|Colecciones-y-Estructuras]]: Secuencias dinámicas (`sequence<T>`) y registros (`structure`).
9. [[Funciones y Algoritmos|Funciones-y-Algoritmos]]: Definición de algoritmos, paso de múltiples parámetros y retorno.
10. [[Entrada, Salida y Terminal|Entrada-Salida-y-Terminal]]: `reveal`, lectura interactiva con `inquire` y argumentos de terminal.
11. [[Archivos y Sistema Operativo|Archivos-y-Sistema-Operativo]]: Lectura y escritura en disco, variables de entorno y comandos del sistema.
12. [[Librería Estándar y Utilidades|Libreria-Estandar-y-Utilidades]]: Matemáticas avanzadas, funciones de texto y comprobación de caracteres.
13. [[Buenas Prácticas y Qué Evitar|Buenas-Practicas-y-Errores-Comunes]]: Errores comunes, valores amañados y depuración con `-debug`.
