# Semantics - What is it?

- how to describe a prog language?
  - need to give:
    - syntax
    - semantics (meaning of the programs/ how they behave). What effect does it have on the world?
- how can we describe what a program does?
  - language defined by whatever some implementation/ compiler does.
    - usually works fine until there's a bug in the compiler/program
  - natural language definitions (language spec)
    - a language and some other interpretation for other architectures/systems.
    - specifies a lot of details in natural languages.
  - mathematically:
    - to get natural language definitions to always translate to the same meaning for all syntaxes of the language.
    - natural language can be ambigous
    - math representation of syntax use formal grammars eg. BNF - that's precise, concise and clear.
    - Work with mathematical definitions of semantics/behaviour

## Benefits of semantics

1. To understand a particular language:
   1. what can you depend on as a programmer, what you must provide as a compiler engineer
   2. A contract between the programmer and compiler writer. Such that you can ask questions to the compiler engineers: "is this a bug" when something goes wrong.
2. As a tool for language design:
   1. for clear design
   2. for expressing design choices, understanding language features and how they interact.
   3. for proving properties of a language, eg. type safety, decidability of type inference.
3. as a foundation for proving properties of a particular program(s).

### Design choices, Micro to Macro

1. basic values
2. evaluation order
3. what can be stored
4. what can be abtracted over
5. what is guaranteed at compile-time &amp; runtime
6. how effects are controlled
7. how concurrency is supported
8. how information hiding is enforceable
9. how large-scale development and re-use are supported

<!-- $\lambda$gcc -->

## Styles of Semantic definitions

1. Operational Semantics
   1. sematics that describes the operations of a program.
   2. tells you how a program evaluates.
   3. eg. given an abstract machine, it tells you how the given abstract machine will take steps to reach an answer of termination.
   4. a good way to describe precisely how a program operates
2. Denotational Semantics
   1. idea is take a PL and interpret each program as a mathematical object.
   2. gain ability to use all of math to define what program does.
3. Axiomatic, or Logical Semantics

## 'Toy' Languages

- real programming languages are large
- have many features and often have redundant constructs.
- usually define a small 'toy' language with just what you're interested in. Can scale up later.
- Even small languages can involve delicate design choices.
- biologist use this approach to study organisms (model organisms)

### Practical implementation

#### Core

- operational semantics and typing for a tiny language
- technical tools (ast, inductive definitions, proof)
- design for functions, data and references

#### Advanced topics

- subtyping and objects
- semantic equivalence
- concurrency