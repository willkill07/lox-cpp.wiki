# Goals / Outcomes

1. Create a C++ project that leverages CMake for building
2. Design an entrypoint driver for lox which can either (1) open a file and read it or (2) read input from standard input.
   - Lines should be read one-at-a-time (emulating a Read-Evaluate-Print loop)
   - Input should be copied to standard output.

## Topics covered:
### Outcome 1
- CMake overview
- Integrate a third-party library via CPM / FetchContent
  - fmtlib/fmt -- better printing
  - tl-expected -- `std::expected` < C++23
  - tl-optional -- `std::optional` with monadic interface < C++23
### Outcome 2
- File Input
- Simple Execution of C++
