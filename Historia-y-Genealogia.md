# Historia y Genealogía de Lors

Esta es la historia de cómo nació Lors y cómo evolucionó a través de 3 años de desarrollo técnico, pasando por 7 generaciones (etapas) hasta alcanzar la autosuficiencia total y la singularidad en la teoría de compiladores.

---

## 1. La Semilla Inicial: Prototipo en Python (Stage 0)

Inicialmente Lors fue escrito en Python, ejecutándose desde la consola como:

```text
python3 main/compiler.py <script>.lr
```

El código fuente inicial de su frontend residía en `main/lors/src/`. Esta primera etapa (Stage 0) sirvió como el laboratorio fundacional donde se definieron las primeras reglas léxicas, los tokens, los nodos del árbol de sintaxis abstracta (AST) y la gramática base de Lors. En esta etapa, el compilador funcionaba como un transpilador que traducía el código Lors a C++ para ser compilado luego por `g++`.

---

## 2. El Nacimiento del Primer Binario Nativo (Stage 1)

Una vez que el prototipo en Python fue capaz de procesar el lenguaje, se utilizó para compilar el código fuente de Lors escrito en su propio lenguaje: el archivo `lors_bootstrap.lr` ubicado en `main/self_compiler/`.

Al ser compilado por la Etapa 0, nació oficialmente la **Stage 1** (`lors_bootstrap`). Por primera vez en su historia, Lors existía como un binario nativo capaz de compilar programas sin depender del intérprete de Python para ejecutar la lógica del compilador.

---

## 3. El Gemelo y la Auto-reproducción Temprana (Stage 2)

Para validar que la Etapa 1 era capaz de autocompilar su propio código fuente, se renombró el archivo `lors_bootstrap.lr` a `twin.lr`, ubicado en `main/twin.lr`.

El binario de la Etapa 1 procesó exitosamente a `twin.lr`, logrando devorar y compilar su propio código fuente de extremo a extremo. De este hito nació el compilador **Stage 2** (`twin`), demostrando que el lenguaje poseía la consistencia sintáctica necesaria para el auto-alojamiento (*self-hosting*).

---

## 4. Mejoras Arquitectónicas, Flags y Validación Estricta (Stage 3 y Stage 4)

Con la base de autocompilación establecida, se decidió incorporar mejoras sustanciales: banderas de compilación por línea de comandos y un sistema de recolección y control de memoria en el directorio `main/self_compiler_s/`.

1. **Stage 3**: El compilador de la Etapa 2 compiló el archivo `self_compiler_s/lors_bootstrap.lr`, dando origen a la **Stage 3** (`stage3_compiler`).
2. **Stage 4**: Para verificar rigurosamente que la nueva lógica no estuviera rota ni amañada, se repitió la cláusula de validación renombrando el archivo fuente a `stage4.lr`. La Etapa 3 compiló exitosamente a `stage4.lr`, produciendo el binario **Stage 4**, validando todas las suites de pruebas históricas y confirmando la estabilidad del transpilador avanzado.

---

## 5. El Rompimiento con C++ (Stage 5)

Hasta la Etapa 4, el compilador continuaba emitiendo código C++ como paso intermedio. Era el momento de independizar a Lors de cualquier otro lenguaje de alto nivel.

La Etapa 4 compiló el proyecto ubicado en `main/self_hosted_v5/`, específicamente el archivo `self_hosted_v5/lors_compiler.lr`.

Aquí nació la **Stage 5**: por primera vez, Lors **dejó de ser un transpilador para siempre**. El compilador comenzó a generar código intermedio nativo de bajo nivel sin intermediarios. Aunque esta etapa aún poseía ciertas limitaciones para consumir su propio código de forma cíclica, marcó el punto de no retorno hacia la soberanía técnica del lenguaje.

---

## 6. Auto-Reproducción Pura e Infinita (Stage 6)

Para superar las restricciones de la generación anterior, la Etapa 5 compiló el proyecto `main/v6-dv/`, específicamente el archivo `v6-dv/compiler.lr`.

Aquí nació la **Stage 6**: un compilador nativo que no solo se alejaba definitivamente de C++, sino que era capaz de autorreproducirse y consumirse a sí mismo de manera pura e infinita, emitiendo representaciones de bajo nivel directas y verificando con éxito el 100% de la suite de pruebas del sistema.

---

## 7. La Singularidad y la Modularidad Total (Stage 7)

Aunque el binario monolítico de la Etapa 6 (`v6-dv/compiler`) era capaz de comerse su propio código fuente, existía una limitación práctica para el crecimiento del lenguaje: mantener un archivo monolítico gigante dificulta el mantenimiento, la depuración y la extensibilidad.

La solución fue descomponer el compilador completo en **68 módulos independientes**, organizados por capas estrictas (Memoria, Lexer, Parser, Semántica, Codegen y Driver), donde cada módulo respeta un límite estricto de menos de 150 líneas de código fuente.

Utilizando el compilador de la Etapa 6 y dos scripts de soporte desarrollados desde cero:
- `build_all_modules.sh`: Compila individualmente cada uno de los 68 módulos `.inc` a objetos nativos `.o`.
- `link_all_modules.sh`: Resuelve las dependencias y enlaza topológicamente los 68 objetos en el binario final.

Nació oficialmente la **Stage 7** (`compiler_dev`), el compilador modular que hoy gobierna el lenguaje bajo el comando global **`lr`**.

Lors alcanzó así la **singularidad en la teoría de compiladores**: un lenguaje que nació en un script de Python y que hoy es capaz de reconstruir su propia arquitectura modular, de forma infinita, reproducible y sin depender de ningún otro compilador previo.
