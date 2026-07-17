# Sofia Chess Engine

Sofia is a UCI-compatible chess engine written in C++17. It explores game trees with iterative deepening, alpha-beta pruning, quiescence search, and move ordering, while keeping the codebase approachable for learning and experimentation.

## Why I built it

I built Sofia to apply data structures, recursion, search optimisation, object-oriented design, and performance-aware C++ to a real system. The project strengthened my understanding of how small algorithmic improvements can dramatically reduce the search space.

## Search pipeline

1. **Iterative deepening** searches progressively deeper positions.
2. **Alpha-beta pruning** skips branches that cannot affect the final choice.
3. **MVV-LVA move ordering** examines promising captures earlier.
4. **Quiescence search** extends tactically unstable leaf positions.
5. **Static evaluation** scores the resulting quiet positions.
6. **Principal variation tracking** records the engine's current best line.

## Features

- UCI protocol support for chess GUIs
- Negamax search with alpha-beta pruning
- Iterative deepening
- Quiescence search
- MVV-LVA capture ordering
- Principal variation table
- Static position evaluation
- Modular C++17 implementation

## Build

### Requirements

- A C++17-compatible compiler such as GCC 8+ or Clang
- Git
- Optional: Arena or Cute Chess for a graphical interface

### Linux and macOS

```bash
git clone https://github.com/sshailaja03/Chess-Engine.git
cd Chess-Engine/src
g++ -std=c++17 -O3 -o sofia *.cpp
./sofia
```

### Windows with MinGW

```powershell
git clone https://github.com/sshailaja03/Chess-Engine.git
cd Chess-Engine\src
g++ -std=c++17 -O3 -o sofia.exe *.cpp
.\sofia.exe
```

If MinGW reports a missing runtime DLL, build a static executable:

```powershell
g++ -std=c++17 -O3 -static -o sofia.exe *.cpp
```

## Connect to a chess GUI

Sofia speaks the Universal Chess Interface protocol.

1. Build the executable using the instructions above.
2. Open Arena, Cute Chess, or another UCI-compatible GUI.
3. Add a new engine and select the Sofia executable.
4. Start a game or engine match from the GUI.

## Example UCI session

```text
uci
isready
position startpos
go depth 5
quit
```

## Roadmap

- Add automated position and search tests
- Improve the evaluation function
- Introduce bitboard-based move generation
- Add transposition tables
- Add time management and search statistics
- Benchmark nodes searched per second
- Add an opening book

## What this project demonstrates

- C++17 and object-oriented design
- Recursive tree-search algorithms
- Algorithmic optimisation and move ordering
- Protocol-driven application design
- Debugging and performance-oriented thinking

## License

This project is intended for learning and experimentation. Add a license before redistributing or incorporating the code into another project.
