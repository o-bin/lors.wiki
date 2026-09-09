# History and Genealogy of Lors

This is the story of how Lors was born and how it evolved through 3 years of technical development, passing through 7 generations (stages) until reaching complete self-sufficiency and uniqueness in compiler theory.

---

## 1. The Initial Seed: Prototype in Python (Stage 0)

Lors was initially written in Python, running from the console as:

```text
python3 main/compiler.py <script>.lr
```

The initial source code of your frontend resided in `main/lors/src/`. This first stage (Stage 0) served as the founding laboratory where the first lexical rules, tokens, nodes of the abstract syntax tree (AST) and the base grammar of Lors were defined. At this stage, the compiler worked as a transpiler that translated the Lors code into C++ to be later compiled by `g++`.

---

## 2. The Birth of the First Native Binary (Stage 1)

Once the Python prototype was capable of processing the language, it was used to compile the Lors source code written in its own language: the file `lors_bootstrap.lr` located in `main/self_compiler/`.

When compiled by Stage 0, **Stage 1** (`lors_bootstrap`) was officially born. For the first time in its history, Lors existed as a native binary capable of compiling programs without relying on the Python interpreter to execute compiler logic.

---

## 3. The Twin and Early Self-Reproduction (Stage 2)

To validate that Stage 1 was capable of self-compiling its own source code, the file `lors_bootstrap.lr` was renamed to `twin.lr`, located at `main/twin.lr`.

The Stage 1 binary successfully processed `twin.lr`, managing to devour and compile its own end-to-end source code. From this milestone the **Stage 2** compiler (`twin`) was born, demonstrating that the language had the syntactic consistency necessary for self-hosting.

---

## 4. Architectural Improvements, Flags and Strict Validation (Stage 3 and Stage 4)

With the self-compilation base established, it was decided to incorporate substantial improvements: command line compilation flags and a memory collection and control system in the `main/self_compiler_s/` directory.

1. **Stage 3**: The Stage 2 compiler compiled the file `self_compiler_s/lors_bootstrap.lr`, giving rise to **Stage 3** (`stage3_compiler`).
2. **Stage 4**: To rigorously verify that the new logic was not broken or rigged, the validation clause was repeated renaming the source file to `stage4.lr`. Stage 3 successfully compiled to `stage4.lr`, producing the **Stage 4** binary, validating all historical test suites and confirming the stability of the advanced transpiler.

---

## 5. The Break with C++ (Stage 5)

Until Stage 4, the compiler continued to emit C++ code as an intermediate step. It was time to make Lors independent from any other high-level language.

Stage 4 compiled the project located at `main/self_hosted_v5/`, specifically the file `self_hosted_v5/lors_compiler.lr`.

Here **Stage 5** was born: for the first time, Lors **stopped being a transpiler forever**. The compiler started generating native low-level intermediate code without intermediaries. Although this stage still had certain limitations to consume its own code cyclically, it marked the point of no return towards the technical sovereignty of the language.

---

## 6. Pure and Infinite Auto-Play (Stage 6)

To overcome the restrictions of the previous generation, Stage 5 compiled the `main/v6-dv/` project, specifically the `v6-dv/compiler.lr` file.

Here **Stage 6** was born: a native compiler that not only moved away definitively from C++, but was able to self-reproduce and consume itself in a pure and infinite way, emitting direct low-level representations and successfully verifying 100% of the system's test suite.

---

## 7. The Singularity and Total Modularity (Stage 7)

Although the Stage 6 monolithic binary (`v6-dv/compiler`) was capable of eating its own source code, there was a practical limitation to the growth of the language: maintaining a giant monolithic file makes maintenance, debugging, and extensibility difficult.

The solution was to decompose the entire compiler into **68 independent modules**, organized by strict layers (Memory, Lexer, Parser, Semantics, Codegen and Driver), where each module respects a strict limit of less than 150 lines of source code.

Using the Stage 6 compiler and two supporting scripts developed from scratch:
- `build_all_modules.sh`: Individually compiles each of the 68 `.inc` modules to native `.o` objects.
- `link_all_modules.sh`: Resolves dependencies and topologically links the 68 objects in the final binary.

**Stage 7** (`compiler_dev`) was officially born, the modular compiler that today governs the language under the global command **`lr`**.

Lors thus achieved **singularity in compiler theory**: a language that was born in a Python script and that today is capable of reconstructing its own modular architecture, infinitely, reproducibly and without depending on any other previous compiler.
