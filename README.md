# Zebra Puzzle Solver

**A constraint solver in plain Java that works out who owns the zebra.**

[![Tests](https://github.com/leahweldon/Zebra-Puzzle-Solver/actions/workflows/tests.yml/badge.svg)](https://github.com/leahweldon/Zebra-Puzzle-Solver/actions/workflows/tests.yml)
![Java](https://img.shields.io/badge/Java-no%20dependencies-b07219)
[![MIT licence](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)

![The solved puzzle: five houses with their colour, owner, pet, game and drink](docs/solution.png)

The Zebra Puzzle, also called Einstein's Riddle, describes five houses in a row. Each has a different colour, owner, pet, favourite game and drink, and fourteen clues pin down which goes where. The question is: who owns the zebra?

This solver reads the puzzle from a plain text file, cuts down the possibilities with **constraint propagation**, and finishes the job with a **backtracking search**. It was my project for CSU22012 Algorithms and Data Structures II at Trinity College Dublin (2022–23).

## How it solves the puzzle

Each of the 25 items (the five nationalities, colours, pets, games and drinks) is a variable whose domain is the house it could be in, `{1, 2, 3, 4, 5}`. The clues become 64 constraints between those variables.

**1. Propagation.** Every constraint removes values that can't satisfy it. For example, if Green has to be Ivory + 1, Ivory can't be house 5 and Green can't be house 1. Removing one value often makes other constraints remove more, so the solver keeps applying all of them until nothing changes.

**2. Search.** When propagation stalls, the solver picks the variable with the fewest values left, tries each value in turn and propagates again. If a branch empties a domain or breaks a constraint, it restores the saved domains and tries the next value.

On the full puzzle, propagation alone cuts the 125 possible placements down to 86 and fixes three variables (Norwegian = 1, Blue = 2, Milk = 3) before any guess. The search then needs **just five guesses, two of which hit a dead end and are undone**, and solves the puzzle in about half a millisecond once the JVM is warm.

| Constraint | Example from the puzzle | Meaning |
|---|---|---|
| `eqVV` | `English = Red` | Same house |
| `eqVC` | `Milk = 3` | A fixed house |
| `eqVPC` | `Green = Ivory + 1` | Immediately to the right |
| `abs` | `Pictionary - Fox = 1` | Next door, on either side |
| `diff` | `English,Spaniard` | Different houses |

The search lives in [`ConstraintSolver.java`](src/main/java/ConstraintSolver.java). Each constraint type is its own class extending [`Constraint`](src/main/java/Constraint.java), with an `isSatisfied()` check and a `reduce()` that prunes its variables' domains.

## Run it

You only need a JDK (8 or newer). There are no dependencies.

```bash
mkdir -p out
javac -d out src/main/java/*.java
java -cp out main.java.ConstraintSolver                              # solves data.txt
java -cp out main.java.ConstraintSolver examples/three-houses.txt    # or any other puzzle file
```

The output gives each variable's house:

```text
Sol-Norwegian-1
Sol-Japanese-5
Sol-Zebra-5
Sol-Water-1
...
```

## Write your own puzzle

Puzzles are plain text: one domain line, then the variables, then the constraints.

```text
Domain-1,2,3
Var-Aoife
Var-Ciaran
Var-Niamh
...
Cons-eqVPC(Aoife = Dog + 1)
Cons-abs(Aoife - Cat = 1)
Cons-eqVV(Ciaran = Tea)
Cons-eqVC(Cocoa = 3)
Cons-diff(Aoife,Ciaran)
...
```

[`examples/three-houses.txt`](examples/three-houses.txt) is a complete three-house puzzle with four clues and a single answer. [`data.txt`](data.txt) is the full Zebra Puzzle, in a version that uses board games in place of the original's cigarette brands.

## Tests

Every push runs [GitHub Actions](.github/workflows/tests.yml), which:

- compiles the solver
- solves the Zebra Puzzle and checks the answer against [`sol.txt`](sol.txt) line by line
- solves the three-house example and checks it against its expected answer
- runs the JUnit test in [`ZebraTest.java`](src/test_files/java/ZebraTest.java)

To run the JUnit test locally, download [JUnit 4.13.2](https://repo1.maven.org/maven2/junit/junit/4.13.2/junit-4.13.2.jar) and [Hamcrest Core 1.3](https://repo1.maven.org/maven2/org/hamcrest/hamcrest-core/1.3/hamcrest-core-1.3.jar) into the project folder, then:

```bash
javac -cp out:junit-4.13.2.jar -d out src/test_files/java/ZebraTest.java
java -cp out:junit-4.13.2.jar:hamcrest-core-1.3.jar org.junit.runner.JUnitCore test_files.java.ZebraTest
```

On Windows, use `;` instead of `:` in the classpath.

## Project structure

```text
.
├── src/main/java/
│   ├── ConstraintSolver.java           # parser, propagation and backtracking search
│   ├── Constraint.java                 # base class: isSatisfied() and reduce()
│   ├── ConstraintEqualityVarVar.java   # A = B
│   ├── ConstraintEqualityVarCons.java  # A = c
│   ├── ConstraintEqualityVarPlusCons.java  # A = B + c, and |A − B| = c
│   ├── ConstraintDifferenceVarVar.java # A ≠ B
│   ├── Variable.java
│   └── Domain.java                     # a variable's remaining values
├── src/test_files/java/ZebraTest.java
├── data.txt                            # the Zebra Puzzle
├── sol.txt                             # its solution
└── examples/                           # a smaller puzzle and its solution
```

## Licence

[MIT](LICENSE) © 2026 Leah Weldon
