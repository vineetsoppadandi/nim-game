# NIM Game — COMP90041 Programming & Software Development

Java implementation of the NIM game built across three project phases as part of a Masters-level subject at the University of Melbourne. **Grade: 88%**

## Project Phases

| Folder | Description |
|--------|-------------|
| `projA` | Basic NIM game with player management |
| `projB` | Extended version introducing the `NimGame` class |
| `projC` | Full version with AI player (`NimAIPlayer`) and human player (`NimHumanPlayer`) |

## How to Run

Requires **Java JDK 8+** installed.

### Run the latest version (projC)

```bash
cd projC
javac *.java
java Nimsys
```

### Run earlier versions

```bash
# projB
cd projB
javac *.java
java Nimsys

# projA
cd projA
javac *.java
java Nimsys
```

## Concepts Covered

- Object-oriented programming (encapsulation, inheritance, polymorphism)
- Abstract classes and interfaces
- Game logic and player persistence
- AI player using the Nim strategy

## Docs

Assignment specification is in [`docs/COMP90041.pdf`](docs/COMP90041.pdf).
