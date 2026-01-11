# Copilot Instructions for This Codebase

## Overview
This is a minimal Pascal project containing a single program file: `program Hello;.pas`. The project demonstrates a basic "Hello, World" example in Pascal.

## Project Structure
- `program Hello;.pas`: Main Pascal source file. Contains the entry point and all logic.
- `program Hello;.exe`: Compiled executable output.
- `program Hello;.o`: Object file generated during compilation.

## Build & Run Workflow
- **Compilation**: Use a Pascal compiler (e.g., Free Pascal `fpc`) to build the project:
  ```sh
  fpc "program Hello;.pas"
  ```
  This produces `program Hello;.exe` and `program Hello;.o` in the same directory.
- **Execution**: Run the compiled executable:
  ```sh
  ./ "program Hello;.exe"
  ```
  (On Windows, you can also double-click the file or run `"program Hello;.exe"` in a terminal.)

## Conventions & Patterns
- The Pascal file uses the standard `program ... begin ... end.` structure.
- All logic is contained in a single file; there are no modules or units.
- Output is written to the console using `writeln`.
- The program waits for user input with `readln` before exiting.

## Key Files
- `program Hello;.pas`: Reference for Pascal syntax and structure in this project.

## Notes for AI Agents
- No tests, build scripts, or external dependencies are present.
- If expanding the project, follow Pascal conventions for file naming and structure.
- If adding new features, keep code simple and in the same style unless otherwise specified.

---
For questions or changes to project structure, consult the project owner.
