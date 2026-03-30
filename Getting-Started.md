# Getting Started

The shortest path through the project has 4 steps. First, identify the module. Second, read the matching wiki page. Third, confirm the exact contract in the public header under `include/`. Fourth, inspect the matching test under `test/` if you need a concrete call pattern.

The build uses CMake and produces both static and shared libraries. The repository also wires 22 test programs into CTest.

For orientation, continue with [[Architecture|Architecture]]. For contract rules that apply across the whole codebase, continue with [[API-Conventions|API Conventions]]. For module-level reading, jump straight to [[Containers|Containers]], [[Associative-Structures|Associative Structures]], [[Graphs|Graphs]], or [[Numerics-and-Optimization|Numerics and Optimization]].
