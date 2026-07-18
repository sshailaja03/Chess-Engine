# Sofia Chess Engine

Sofia is a UCI-compatible chess engine written in C++17. It explores game trees with iterative deepening, alpha-beta pruning, quiescence search, and move ordering while keeping the codebase approachable for learning and experimentation.

## Why I built it

I built Sofia to apply recursion, tree search, object-oriented design, and performance-aware C++ to a real system. The project demonstrates how search strategy and move ordering reduce the number of positions an engine must examine.

## Search pipeline

1. **Iterative deepening** searches progressively deeper positions.
2. **Alpha-beta pruning** skips branches that cannot affect the final choice.
3. **MVV-LVA move ordering** examines promising captures earlier.
4. **Quiescence search** extends tactically unstable leaf positions.
5. **Static evaluation** scores quiet positions.
6. **Principal variation tracking** records the current best line.

## Features

- Universal Chess Interface (UCI) support
- Negamax search with alpha-beta pruning
- Iterative deepening
- Quiescence search
- MVV-LVA capture ordering
- Principal variation table
- Static position evaluation
- Perft positions for move-generation validation

## Build

### Requirements

- GCC, Clang, or another C++17 compiler
- Optional: CMake 3.16+
- Optional: Arena or Cute Chess for a graphical interface

### CMake

```bash
git clone https://github.com/sshailaja03/Chess-Engine.git
cd Chess-Engine
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/sofia
```

### Direct GCC build

```bash
git clone https://github.com/sshailaja03/Chess-Engine.git
cd Chess-Engine
g++ -std=c++17 -O3 -o sofia *.cpp
./sofia
```

On Windows with MinGW, use `sofia.exe`. If a runtime DLL is missing, add `-static` to the compiler command.

## Connect to a chess GUI

1. Build the Sofia executable.
2. Open Arena, Cute Chess, or another UCI-compatible GUI.
3. Add a new UCI engine and select the executable.
4. Start a game or engine match.

## Example UCI session

```text
uci
isready
position startpos
go depth 5
quit
```

## Architecture

The code separates board representation, attack detection, move generation, search, evaluation, UCI communication, position validation, and principal-variation storage into focused translation units.

## Roadmap

- Add repeatable search and perft tests
- Improve positional evaluation
- Add transposition-table integration
- Improve time management and search statistics
- Benchmark nodes searched per second
- Add an opening book

## What this project demonstrates

- Modern C++ fundamentals and modular design
- Recursive adversarial search
- Algorithmic optimisation and move ordering
- Protocol-driven application design
- Debugging and performance-oriented thinking

## License

This project is currently provided for learning and review. Add a formal license before redistributing it.
