# Goals / Outcomes

1. Create a C++ project that leverages CMake for building
   - CMake overview
   - Integrate a third-party library via CPM / FetchContent
2. Design an entrypoint driver for lox which can either (1) open a file and read it or (2) read input from standard input
   - File Input
   - Execution
3. Implement a Scanner which consumes input and yields lexemes
   - Object-oriented design
   - Ownership
   - Enums
   - C++ Standard Library Containers (e.g. `vector`)
   - Error reporting
4. Create unit tests for Scanner
   - GTest integration
   - CTest integration
   - Unit testing with GTest