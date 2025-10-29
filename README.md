# Enemy-Castle Simulator

This project implements a C++ console-based simulation of a battle between a castle and various types of enemies. It features different enemy behaviors, simulation modes, and post-simulation data analysis capabilities.

## Purpose and Main Features

The primary purpose of this project is to simulate a dynamic battle scenario where a castle defends itself against incoming enemies. The simulation tracks enemy states, castle health, and interaction logic over discrete time steps.

Key features include:
*   **Diverse Enemy Types**: Fighters, Healers, and Freezers, each with unique movement, attack, and interaction logic.
*   **Super Soldier Unit**: A special allied unit activated by the castle under specific health conditions, capable of powerful attacks against multiple enemies.
*   **Castle Defense Mechanics**: The castle can attack active enemies, and its health is affected by enemy attacks and Freezer's "ice" accumulation.
*   **Simulation Modes**: Interactive, Step-by-Step, and Silent modes allow for flexible execution and observation of the battle.
*   **File I/O**: Load battle scenarios from input files and save detailed simulation statistics and frame-by-frame data to output files.
*   **Graphical User Interface (GUI) Integration**: Displays the battle state visually, though the GUI source files are not provided, its interaction is a core part of the `Battle` class.
*   **Post-Simulation Analysis**: Executes Python scripts for data processing and visualization after the simulation concludes.

## File Summary

Here's a concise overview of each C++ file's role and key logic:

*   **`Battle.h`**: Declares the `Battle` class, which serves as the central controller for the entire simulation. It manages the `Castle`, various enemy collections (inactive, active, frosted, killed, fighter priority queue, healer stack, freezer queue, super soldier queue), and the `Super_Sol` unit. It defines the public interface for running the simulation, handling file I/O, updating game state, and interacting with the `GUI`.
*   **`Battle.cpp`**: Implements the core simulation logic outlined in `Battle.h`. This includes `Activation()` for moving inactive enemies to active lists, `AttackandMove()` for handling combat and enemy movement, and `UpdateLists()` for transitioning enemies between active, frosted, and killed states based on their health and status. It supports various `PROG_MODE`s (Interactive, Step-by-Step, Silent, Demo), manages loading scenario data from input files (`LoadFromFile`), saving simulation results and statistics (`SaveToFile`), and periodically recording simulation "frames" into a `Game_data` directory (`SaveFrames`). It also includes a `IDunique()` check during file loading to ensure enemy IDs are distinct.
*   **`Defs.h`**: A header file defining essential constants and enumerations used throughout the project. This includes `MaxDistance`, `MinDistance`, `MaxVerticalEnemies`, and `MaxEnemyCount`. It also defines `ENMY_TYPE` (FIGHTER, HEALER, FREEZER, SUPERSOLID), `ENMY_STATUS` (INAC, ACTV, FRST, KILD), `CAST_STATUS` (C_INAC, C_ACTV, C_FRST, C_KILD), `PROG_MODE`, and `Result` for game outcomes (ON_GOING, WIN, LOSE, DRAW).
*   **`Fighter.h` / `Fighter.cpp`**: These files define and implement the `Fighter` enemy type. `Fighter`s attack the `Castle` or the `Super_Sol`. Their `CalculatePriority()` method determines their threat level based on power, health, and distance. The `Act()` method applies damage to their target, with a damage multiplier `K` if their current health falls below half. They also have a `ReloadCounter` for attack frequency.
*   **`Freezer.h` / `Freezer.cpp`**: These files define and implement the `Freezer` enemy type. `Freezer`s focus on freezing the `Castle`. Their `Act()` method applies an "ice amount" to the `Castle` (`AddIce`), which depends on their power, distance, and current health. A freezing factor `F` is applied if their health is below half. They also adhere to a `ReloadCounter` for their actions.
*   **`Healer.h` / `Healer.cpp`**: These files define and implement the `Healer` enemy type. `Healer`s have a unique `Move()` behavior, oscillating between `MinDistance` and `MaxDistance` from the castle, and moving at half speed if their health is not at maximum. Their `Act()` method identifies and heals nearby active enemies within a specific distance, prioritizing closer targets. The healing amount is influenced by the healer's health, power, and the distance to the healed enemy.
*   **`Super_Sol.cpp`**: Implements the `Super_Sol` (Super Soldier) class, a powerful unit that assists the castle. It's activated when the castle's health drops below a certain threshold. Its `Moving()` method guides it towards an "optimal fighting distance" (`MaxDistofEnemies`). The `Actt()` (and `Act()`) methods allow it to instantly "kill" up to three nearby active enemies. It is designed to be immune to freezing, as indicated by its `AddIce` method.
*   **`Main.cpp`**: The application's entry point. It initializes a `Battle` object, loads simulation data from a specified file ("Sample 5.txt"), and starts the `RunSimulation()`. After the simulation completes, it attempts to execute three Python scripts (`Exceling.py`, `Cleaning.py`, `Visualizing.py`) located in an "Analysis" subdirectory, implying a workflow for post-simulation data processing and visualization.

## Build System: Unknown

The project does not include a specified build system (e.g., CMake, Makefiles). Manual compilation is assumed.

## Requirements

To build and run this project, you will need:
*   **C++ Compiler**: A C++11 or C++14 compliant compiler (e.g., g++ for GCC, clang++ for Clang, or MSVC for Visual Studio).
*   **C++ Standard Library**: The code uses standard libraries like `iostream`, `fstream`, `string`, `cmath`, `ctime`, `cstdlib`.
*   **Windows-specific Libraries**: The `windows.h` header is used for `Sleep` and `CreateDirectory` functions, meaning the project is designed for Windows environments.
*   **Custom Data Structures and GUI**: The project relies on custom data structure implementations (like `Queue.h`, `ArrayStack.h`, `priQueue.h`) and a GUI library (`GUI.h`), which are included in the header files but their source is not provided in this specific set. These are assumed to be available alongside the given files.

## How to Clone

To clone this repository, use the following command:
```bash
git clone https://github.com/Hazem-74/Enemy-Castle-Simulator.git
```
(Note: Replace `repo-name.git` with the actual repository name on GitHub if different.)

## How to Build and Run

**1. Navigate to the Project Directory:**
Open your terminal or command prompt and change to the project's root directory:
```bash
cd /path/to/Enemy-Castle-Simulator/Project
```
(Replace `/path/to/Enemy-Castle-Simulator/Project` with the actual path to your cloned project directory.)

**2. Compile (Example using g++ on Windows/MinGW):**
Assuming you have all necessary `.cpp` and `.h` files for `Castle`, `Enemy`, `GUI`, and generic data structures (`Queue`, `ArrayStack`, `priQueue`) in the same or accessible directories, you can compile the project using `g++`:

```bash
g++ Main.cpp Battle.cpp Fighter.cpp Freezer.cpp Healer.cpp Super_Sol.cpp -o EnemyCastleSimulator -I. -Wall -std=c++11 -lwinmm
```
*   `-o EnemyCastleSimulator`: Specifies the output executable name.
*   `-I.`: Includes the current directory for header files.
*   `-Wall`: Enables all common warnings (good practice).
*   `-std=c++11`: Compiles using C++11 standard. You might need `c++14` or `c++17` if more recent features are used in the omitted files.
*   `-lwinmm`: Links the Windows Multimedia library, often required for `Sleep` and other Windows-specific functions if not automatically linked.

**3. Prepare Input File:**
Ensure that an input file (e.g., `Sample 5.txt`, or any other `.txt` file with battle scenario data) is present in the same directory as the executable, or provide its full path in `Main.cpp`.

**4. Run the Executable:**
After successful compilation, run the generated executable:
```bash
./EnemyCastleSimulator
```

**5. Post-Simulation Analysis (Optional):**
If you have Python installed and the Python scripts (`Exceling.py`, `Cleaning.py`, `Visualizing.py`) are correctly placed in an `Analysis` subdirectory relative to your executable, the program will attempt to run them automatically after the simulation.

## Example Output or Usage

Upon running, the simulator will present a graphical window (GUI) displaying the battle. Depending on the chosen simulation mode (selected via the GUI at startup), the interaction will vary:

*   **Interactive Mode**: The simulation pauses at each time step, waiting for a mouse click from the user to proceed to the next step. The GUI will update to show the current state of enemies and the castle.
*   **Step-by-Step Mode**: The simulation automatically advances one time step every second, updating the GUI with each step.
*   **Silent Mode**: The simulation runs without a GUI or pauses, processing all time steps as quickly as possible.
*   **Demo Mode (Simulator)**: The simulation runs at a fixed, fast pace (e.g., 10ms delay per step as seen in `Battle.cpp`), updating the GUI continuously.

During execution, the GUI's status bar will display messages, current time step, and counts of inactive, active, frosted, and killed enemies.

After the simulation concludes (either the castle is destroyed or all enemies are killed), a `Statistics.txt` file will be generated in the project directory, containing detailed game results, enemy statistics (ID, first-shot delay, kill delay, life time), total damage to the castle, and overall averages. Additionally, in `Simulator` mode, a `Game_data` directory will be created, populated with `.txt` files for each time step, detailing the state of the battle.

Finally, in the console, you will see messages about the Python scripts being run (if configured), followed by a "Press any key to continue..." prompt.