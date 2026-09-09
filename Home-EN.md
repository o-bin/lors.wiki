# Welcome to the Official Lors Documentation

Lors is a compiled, strongly typed systems programming language with rigorously deterministic syntax. It was conceived under a fundamental premise: **completely eliminate syntax ambiguities and undefined behaviors**, offering a clear and direct alternative that compiles to native machine code using a self-sufficient compilation chain developed from scratch.

Unlike other system languages ​​that accumulate decades of implicit rules or overwhelming type systems, Lors requires you to be explicit in every statement, block, and call, ensuring that what you write in source code is exactly what the machine executes in memory.

---

## Philosophy of Language

1. **Zero ambiguity**: There are no hidden type conversions or unpredictable automatic inferences. Each data has its type and each operation is clearly delimited.
2. **Structural determinism**: Each block has an obvious beginning and end (`begin ... end`, `verify ... then ... conclude`, `cycle ... do ... conclude`).
3. **Close to silicon**: Lors compiles directly to standalone native binaries, without intermediate virtual machines or mandatory garbage collection in its modern stage.
4. **Independence and technical sovereignty**: The Lors compiler replicates and compiles itself, achieving complete uniqueness in its modular architecture.

---

## First Program in Lors: Hello World

Every program in Lors starts its execution at the mandatory entry point called `genesis`.

Create a file called `hola.lr`:

```lors
algorithm genesis() -> whole
begin
    reveal("Hola, bienvenido al lenguaje Lors!");
    result 0;
end
```

### Compilation and Execution

If you have already installed Lors globally on your system, you have the official command `lr`:

```bash
# Compilar el archivo fuente a binario nativo
lr hola.lr

# Ejecutar el binario generado
./hola
```

You will see in your terminal:
```text
Hola, bienvenido al lenguaje Lors!
```

---

## Documentation Map

This Wiki is organized step by step so that you learn the language in its entirety, understanding the syntax, the mandatory rules and the traps you should avoid:

1. [[History and Genealogy|History-and-Genealogy-EN]]: The chronicle of how Lors was born and evolved over 7 generations.
2. [[Keyword Glossary|Keywords-Glossary-EN]]: Individual and independent meaning of each of the 23 reserved words.
3. [[Basic Structure and Genesis|Basic-Structure-and-Genesis-EN]]: Anatomy of a program, the `genesis` algorithm, blocks and return.
4. [[Variables and Data Types|Variables-and-Data-Types-EN]]: Declaration with `datum`, primitive types (`whole`, `precise`, `series`, `state`).
5. [[The Arrow Operator (->) and Symbol Tables|Symbol-Tables-and-Arrow-Operator-EN]]: Fundamentals of the `->` operator, semantic analysis and scope stack.
6. [[Operators and Expressions|Operators-and-Expressions-EN]]: Arithmetic, Boolean logic, relationships and concatenation.
7. [[Control Structures|Control-Structures-EN]]: Conditionals (`verify`) and iterative loops (`cycle`).
8. [[Collections and Structures|Collections-and-Structures-EN]]: Dynamic sequences (`sequence<T>`) and records (`structure`).
9. [[Functions and Algorithms|Functions-and-Algorithms-EN]]: Definition of algorithms, passing multiple parameters and returning.
10. [[Entry, Exit and Terminal|Input-Output-and-Terminal-EN]]: `reveal`, interactive reading with `inquire` and terminal arguments.
11. [[Files and Operating System|Files-and-Operating-System-EN]]: Reading and writing to disk, environment variables and system commands.
12. [[Standard Library and Utilities|Standard-Library-and-Utilities-EN]]: Advanced mathematics, text functions and character checking.
13. [[Good Practices and What to Avoid|Best-Practices-and-Common-Errors-EN]]: Common errors, rigged values ​​and debugging with `-debug`.
