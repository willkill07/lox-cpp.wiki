# Goals / Outcomes

1. Create a C++ project that leverages CMake for building
2. Design an entrypoint driver for lox which can either (1) open a file and read it or (2) read input from standard input.
   - Lines should be read one-at-a-time (emulating a Read-Evaluate-Print loop)
   - Input should be copied to standard output.

## Topics covered:
### Outcome 1
- CMake overview
  - Project definition
  - `cmake_minimum_version`
  - `add_executable` / `add_library`
  - `target_sources`
  - `target_compile_options`
  - `target_link_libraries`
- Integrate third-party libraries via CPM / FetchContent
  - fmtlib/fmt -- better printing
  - tl-expected -- `std::expected` < C++23
  - tl-optional -- `std::optional` with monadic interface < C++23
  - a library of your choice for argument parsing
### Outcome 2
- File Input
  - opening a file (`std::ifstream`, `FILE*`, or `mmap`-ed buffer -- the choice is yours)
  - reading contents of a file
    - Reference `std::getline()`, `::getline()`, `std::string_view::find_first_of()`
- Simple Execution of C++
  - main entrypoint
  - argument parsing
  - function dispatch
  - loops
