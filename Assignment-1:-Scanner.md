# Goals / Outcomes

1. Implement a Scanner which consumes input and yields lexemes
2. Create unit tests for Scanner

## Topics Covered
### Outcome 1
- Object-oriented design
  - Classes (rule of 0 or 5)
    - Move vs Copy
    - Destructor
    - Member functions
      - `const` (accessor) + `[[nodiscard]]`
      - mutator
- Ownership
  - avoiding raw pointers
  - `std::shared_ptr` vs `std::unique_ptr` vs local allocation
- Enums
  - `enum` vs `enum class`
- C++ Standard Library Containers (e.g. `vector`)
  - `push_back` vs `emplace_back`
- Error reporting
  - exceptions vs `std::expected`
### Outcome 2
- GTest build system integration
- CTest integration via CMake
- Unit testing with GTest
