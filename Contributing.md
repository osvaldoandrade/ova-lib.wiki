# Contributing

The contribution path should stay short.

Build the project with CMake. Run the CTest suite. Update the relevant docs when a public contract changes. Keep one logical change per pull request.

Public API changes belong in the matching header under `include/`, the matching test under `test/`, and the matching page in this wiki or in the repository docs.

The project is strict about contracts. If a change affects naming, ownership, callback semantics, return values, or supported enum behavior, document that change in the same patch.
